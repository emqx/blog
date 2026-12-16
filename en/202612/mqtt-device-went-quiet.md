[Part 2 of this series](https://www.emqx.com/en/blog/querying-message-history-sql) used SQL to find trends, gaps, and fleet-wide changes in stored readings. Its gap query, as that post pointed out, only finds gaps that have ended. A device that's still silent has no next reading to measure against, so it never shows up.

That's often the case that matters most, since a device that's silent right now may need someone on site. Before anyone goes, it helps to know where the problem is. The device may have stopped producing data, the network between the device and the broker may have dropped, or the device may still be publishing while its messages never reach the table. Each leaves different evidence, and most of it is already in the stored readings, Event History, and the rest of the fleet.

This post follows one case from first sign to verdict: press-21, one of four presses in the `sensor_history` table from the [launch article](https://www.emqx.com/en/blog/emqx-cloud-message-history), which stopped reporting on December 8.

The readings come from generated demo data at a 10-minute interval. The week of history was written straight to the table, and since press-21's last reading, the other three presses have published live over MQTT through the mapping. The connection events come from a real client session on the demo deployment, with the client ID press-21. All results were captured at 23:29 UTC on December 8. Your numbers will differ, but the steps apply to any Message History table.

## 1. Find the Device That Stopped Reporting

[Part 2's latest-reading query](https://www.emqx.com/en/blog/querying-message-history-sql#_3-get-the-latest-reading-from-every-device) looked back one day, so a device silent for longer than that dropped out of the result. To catch devices that have been quiet for a while, widen the window and calculate how long each device has been silent:

```sql
SELECT device_id,
  max("timestamp") AS last_reading,
  round((to_unixtime(now()) - to_unixtime(max("timestamp"))) / 60.0, 0) AS minutes_silent
FROM sensor_history
WHERE "timestamp" >= now() - '7 days'::INTERVAL
GROUP BY device_id
ORDER BY last_reading;
```

| device_id | last_reading (UTC) | minutes_silent |
| --- | --- | --- |
| press-21 | Dec 8, 18:42 | 287 |
| press-12 | Dec 8, 23:21 | 7 |
| press-17 | Dec 8, 23:22 | 7 |
| press-08 | Dec 8, 23:22 | 7 |

Sorting by the last reading puts the quietest device first. The rest of the fleet reported within the last 10 minutes, as expected, while press-21 has been silent for 287 minutes, almost five hours. Because the table uses each device's own timestamp, this comparison with `now()` assumes the device clocks are set correctly.

On a large fleet, return only the devices that have been silent longer than a threshold. At a 10-minute interval, a device silent for more than 30 minutes has missed at least three readings in a row:

```sql
SELECT device_id, max("timestamp") AS last_reading
FROM sensor_history
WHERE "timestamp" >= now() - '7 days'::INTERVAL
GROUP BY device_id
HAVING max("timestamp") < now() - '30 minutes'::INTERVAL
ORDER BY last_reading;
```

The seven-day window sets how far back the query looks, and it won't return anything older than the table's time to live (TTL), the period it keeps data. A device with no readings inside the window doesn't appear at all, so keep a list of the device IDs you expect, such as an export from your device registry, and compare it with the result. Any ID on the list that's missing from the result is a device that's been silent for the whole window.

![press-21 leads the list, silent for 287 minutes while the rest of the fleet keeps reporting.](https://assets.emqx.com/images/b7c63e6c90b41cf3d4d655302636092c.png)

<center>press-21 leads the list, silent for 287 minutes while the rest of the fleet keeps reporting.</center>

## 2. Check Whether It Faded or Stopped

A device that's failing often gives warning first: a reading drifting out of range, or gaps that get longer before the data stops. A device that loses power or its connection just stops. press-21's last stored readings show which:

```sql
SELECT "timestamp", temperature, pressure
FROM sensor_history
WHERE device_id = 'press-21'
  AND "timestamp" >= now() - '7 days'::INTERVAL
ORDER BY "timestamp" DESC
LIMIT 6;
```

| timestamp (UTC) | temperature | pressure |
| --- | --- | --- |
| Dec 8, 18:42 | 70.8 | 117.7 |
| Dec 8, 18:32 | 70.0 | 117.2 |
| Dec 8, 18:22 | 69.8 | 117.3 |
| Dec 8, 18:12 | 69.7 | 117.6 |
| Dec 8, 18:02 | 70.4 | 117.9 |
| Dec 8, 17:52 | 69.7 | 117.7 |

The seven-day window matches step 1, so the query still finds the last readings of a device that's been silent for days. The readings were recorded every 10 minutes up to the last one. To judge whether the values themselves were normal, compare them with the device's own range over the week:

```sql
SELECT round(avg(temperature), 2) AS avg_temp,
  min(temperature) AS min_temp, max(temperature) AS max_temp,
  round(avg(pressure), 2) AS avg_pressure,
  min(pressure) AS min_pressure, max(pressure) AS max_pressure
FROM sensor_history
WHERE device_id = 'press-21'
  AND "timestamp" >= now() - '7 days'::INTERVAL;
```

| avg_temp | min_temp | max_temp | avg_pressure | min_pressure | max_pressure |
| --- | --- | --- | --- | --- | --- |
| 70.79 | 69.1 | 72.4 | 118.3 | 116.6 | 120.1 |

Every one of the last readings sits well inside the week's range, with no missed readings before the last one. Nothing in the data points to press-21 fading out: it recorded a normal reading at 18:42, and no reading after it, including the one due at 18:52, was ever stored. The readings can't say why they stopped. For that, look at the connection.

![press-21's last readings, on schedule and within its normal range.](https://assets.emqx.com/images/76d814ea9f6d0f9bf2702e3ecf47b358.png)

<center>press-21's last readings, on schedule and within its normal range.</center>

## 3. Check the Connection in Event History

Message History stores what a device published. [Event History](https://docs.emqx.com/en/cloud/latest/deployments/event_history.html) records what happened to its connection: connects, authentication results, disconnects, and the reason for each disconnect. In the Broker deployment, open **Diagnostics > Event History**, enter the device's client ID in the **Client ID** filter, and search.

In the demo, each press's `device_id` matches its MQTT client ID. If yours don't match, map `clientid` as a Tag too, as [Part 1 suggests](https://www.emqx.com/en/blog/designing-message-history-table#_2-decide-what-becomes-a-tag), so every row tells you which client to look up. Devices that publish through a gateway share the gateway's client ID, so Event History shows the gateway's connection, not the device's.

For press-21, the latest event is a **Client Disconnected** at 18:46:48 UTC with the reason `ssl_closed`, and no **Client Connected** event follows it. The last reading was recorded at 18:42, and the next was due at 18:52, so the connection closed between the two. With Event History on the whole time, the missing **Client Connected** event means press-21 hasn't reconnected since.

![The newest event for press-21: the connection closed at 18:46:48 UTC, and nothing has followed it. The IP address is blurred.](https://assets.emqx.com/images/3506fe1a3ba5b26b25a0e0f5fe3367ba.png)

<center>The newest event for press-21: the connection closed at 18:46:48 UTC, and nothing has followed it. The IP address is blurred.</center>

The reason on a **Client Disconnected** event shows how the connection ended:

| Reason | What happened | Where to look |
| --- | --- | --- |
| `normal` | The client sent an MQTT DISCONNECT and left on purpose | The device's own shutdown or restart logic |
| `keepalive_timeout` | The client stopped responding, and EMQX closed the connection when the keepalive ran out | Power, network loss, or firmware that's hung |
| `tcp_closed` / `ssl_closed` | The connection was closed from the client's side of the network without an MQTT DISCONNECT | The device, or the network equipment between it and the broker |
| `discarded` / `takenover` | Another client connected with the same client ID | Duplicate client IDs in the fleet |

`ssl_closed` points to the device and network side. The connection closed from press-21's side without an MQTT DISCONNECT, which fits a restart, a crash in the device's software, or a gateway or firewall dropping the session. One event can't say which of those it was, but it does say the broker didn't end the session on its own terms, as it would after a keepalive timeout.

Two things to know before you rely on Event History:

- **It has to be on before the incident.** Event History records only events that happen after it's enabled, and it uses some of the deployment's data integration TPS.
- **Check it soon.** It keeps events on local disk with no fixed retention period, so an investigation that starts days later may find nothing. Message History keeps readings for the table's full TTL, which is why the readings in step 2 are still there when the connection events may not be.

## 4. Rule Out the Pipeline

A disconnect explains the silence, but it's still worth checking the storage path, especially when the evidence is less clear. The quickest check uses the data itself. Every press publishes on a topic matched by the same mapping, `factory/+/telemetry`, and its readings land in the same table through the same rule and action. If that shared path had failed, the other devices would have stopped too. This query counts readings recorded since just after press-21's last one, at 18:42:02 UTC:

```sql
SELECT device_id, count(*) AS readings
FROM sensor_history
WHERE "timestamp" > '2026-12-08T18:42:03Z'
GROUP BY device_id
ORDER BY device_id;
```

| device_id | readings |
| --- | --- |
| press-08 | 29 |
| press-12 | 28 |
| press-17 | 28 |

The three other presses kept writing on schedule, one reading every 10 minutes from 18:42 to 23:22, and press-21 doesn't appear at all. press-08 shows one more because its first reading after the cutoff came at 18:42:11, nine seconds in. Those readings arrived over MQTT and went through the mapping, so every shared part of the path was working: the mapping, its rule and action, the connection to EMQX Tables, and the table. If the other presses share press-21's site network, it also rules out a site-wide outage, which narrows the problem to press-21 or its own link.

The pattern also tells you when the pipeline *is* the likely cause:

- **Every device on the mapping stops at once.** Look at the storage path first, starting with the [launch article's checklist for a missing row](https://www.emqx.com/en/blog/emqx-cloud-message-history#what-a-stored-record-does-and-does-not-prove).
- **One device stops, but Event History shows it still connected.** Being connected doesn't mean it's publishing, so check that first: run a Log Trace on its client ID, or subscribe to its topic from **Diagnostics > MQTT Client**. If its messages are arriving but not stored, check the topic still matches the mapping, then look for conversion failures, which the mapping's metrics don't count ([Part 1](https://www.emqx.com/en/blog/designing-message-history-table#_5-know-what-happens-when-the-payload-changes) shows where they appear).

## 5. The Verdict

Put together, the evidence for press-21 points one way:

| Question | Evidence | Answer |
| --- | --- | --- |
| Did it fade before stopping? | Last readings on schedule and within the week's range | No sign of it |
| Is it still connected? | Client Disconnected, `ssl_closed`, no reconnect | No, the connection closed from its side |
| Is the shared pipeline healthy? | Every other device on the same mapping kept writing | Yes |

The problem is at press-21 or in the network between it and the broker. The next step is a visit or a call to the site, with an exact time to start from: the last good reading at 18:42 UTC and the disconnect at 18:46:48.

Each piece of that investigation lives inside EMQX Cloud. Message History stores the selected payload fields, and EMQX Tables keeps them queryable with SQL, so you can check a device against its own past and against the rest of the fleet. Event History records what happened to each connection, with the reason for every disconnect. Correlating the readings with the connection events narrows the problem down to the device, the network, or the pipeline, without exporting telemetry or logs to external troubleshooting tools.

## Next in the Series

This is Part 3 of the Message History series. The fleet check in step 4 worked because every press goes through one mapping, with a rule and action that Message History creates and maintains. Many teams already store telemetry through a rule and action they built and maintain themselves. Part 4 covers moving that kind of pipeline to a mapping: running the two side by side, comparing what each one stores, and deciding when to switch off the old rule.

Have questions about troubleshooting your own devices? Join the Message History webinar on Thursday, December 17, to see how Message History works and how teams use the stored data to troubleshoot devices. Bring your questions for the live Q&A. [Register for the webinar](https://www.emqx.com/en/events/emqx-cloud-message-history).

Message History is available on EMQX Cloud Dedicated and Dedicated Flex deployments running EMQX 6.1.4 or later. New to EMQX Tables? [Explore EMQX Tables](https://www.emqx.com/en/cloud/emqx-tables) and start a 14-day trial. On Dedicated Flex? [Request a free month](https://go.emqx.com/mqtt-message-history) while the offer runs. Already on Dedicated or Dedicated Flex? [Create your first mapping](https://docs.emqx.com/en/cloud/latest/deployments/message_history.html).

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
