[Part 1 of this series](https://www.emqx.com/en/blog/designing-message-history-table) covered the decisions to make before the first write. Once a mapping is running and rows are landing in EMQX Tables, the next question is what you can ask of them. [The launch article](https://www.emqx.com/en/blog/emqx-cloud-message-history) covers the basics: the latest records, one device's recent readings, and a per-device average for the last hour. This post goes further, with four queries that turn stored messages into answers about how devices behave over time.

Run each query in Data Explorer, in the EMQX Tables deployment linked to your mapping, with the `public` database selected. They use the `sensor_history` table from the launch article, where `factory/+/telemetry` maps `device_id` as a Tag, `temperature` and `pressure` as Float Fields, and the device's own `recorded_at` value as the timestamp.

Data Explorer is the quickest way in because it's built into the console, but EMQX Tables is a database, and the same queries run anywhere you can send SQL. Applications can query it through MySQL- or PostgreSQL-compatible drivers or the HTTP API, client tools such as DBeaver connect the same way, and visualization tools such as Grafana can chart the results on a dashboard. The [EMQX Tables integration guide](https://docs.emqx.com/en/cloud/latest/emqx_tables/integration/emqx_tables_integration_guide.html) covers each option.

The results come from generated demo data: four presses reporting every 10 minutes for a week, with one press running gradually hotter, one missing several hours of readings, and one going quiet. All results were captured in a single run. Your numbers will differ, but you can adapt each query to another Message History table.

## 1. Trend a Device Over Seven Days

Raw readings every 10 minutes are too dense to read across a week. EMQX Tables supports range queries, which group readings into fixed time windows and calculate a value for each one. This query returns one average temperature per hour for press-17 over the last seven days:

```sql
SELECT "timestamp", device_id,
  round(avg(temperature) RANGE '1h', 2) AS avg_temp
FROM sensor_history
WHERE device_id = 'press-17'
  AND "timestamp" >= now() - '7 days'::INTERVAL
ALIGN '1h' BY (device_id)
ORDER BY "timestamp";
```

Three parts do the work:

- `RANGE '1h'` sets the window each average covers.
- `ALIGN '1h'` sets how often a new window starts, so each row lines up on the hour.
- `BY (device_id)` keeps each device's windows separate. Drop the `device_id` filter and the same query returns an hourly trend for every device in the table.

Wrapping the aggregate in `round(..., 2)` keeps the results readable, and the `AS` alias gives the column a clean name. Without it, the column header shows the full expression.

Because windows line up on the clock and `now()` usually doesn't, the first and last windows can cover only part of an hour, and the row count can change by one depending on when you run the query. Keep that in mind if you sum or count per window, where a partial window reads low.

Windows with no readings don't appear in the result, so a chart draws a straight line across an outage. To keep the empty windows, add `FILL NULL` after the range, as in `avg(temperature) RANGE '1h' FILL NULL`, and they come back with empty values.

Switch Data Explorer from the table view to the chart view to see the week's trend as a line.

![The hourly trend for press-17 in Data Explorer's chart view.](https://assets.emqx.com/images/795b2d5da64661c7f71eaa24f9b058c0.png)

<center>The hourly trend for press-17 in Data Explorer's chart view.</center>

For a daily view, change both values to `'1d'`. The same rise in press-17 shows up as one row per day:

```sql
SELECT "timestamp", device_id,
  round(avg(temperature) RANGE '1d', 2) AS avg_temp
FROM sensor_history
WHERE device_id = 'press-17'
  AND "timestamp" >= now() - '7 days'::INTERVAL
ALIGN '1d' BY (device_id)
ORDER BY "timestamp";
```

| Day (UTC) | avg_temp |
| --- | --- |
| Dec 1 | 71.92 |
| Dec 2 | 72.47 |
| Dec 3 | 73.04 |
| Dec 4 | 73.59 |
| Dec 5 | 74.23 |
| Dec 6 | 74.77 |
| Dec 7 | 75.33 |

![The same week as one row per day.](https://assets.emqx.com/images/402a773ceb7562613cdcc051009b7c0e.png)

<center>The same week as one row per day.</center>

The daily average climbs by about 0.6 degrees every day, a change too small to notice from one reading to the next.

## 2. Find Gaps in a Device's Data

A device that reports every 10 minutes should not go much longer than that between stored readings. To find longer gaps, compare each reading with the one before it. The `lag()` window function returns the previous row's value within each device's readings, so subtracting the two timestamps gives the gap:

```sql
SELECT device_id, prev_reading, next_reading,
  round(gap_seconds / 60.0, 1) AS gap_minutes
FROM (
  SELECT device_id,
    lag("timestamp") OVER (PARTITION BY device_id ORDER BY "timestamp") AS prev_reading,
    "timestamp" AS next_reading,
    to_unixtime("timestamp")
      - to_unixtime(lag("timestamp") OVER (PARTITION BY device_id ORDER BY "timestamp")) AS gap_seconds
  FROM sensor_history
  WHERE "timestamp" >= now() - '2 days'::INTERVAL
) AS readings
WHERE gap_seconds > 30 * 60
ORDER BY gap_seconds DESC;
```

The query flags any stretch longer than 30 minutes between readings, which at a 10-minute interval means at least three missed in a row. Set the threshold to fit your own reporting interval. On the demo data, one gap comes back:

| device_id | prev_reading (UTC) | next_reading (UTC) | gap_minutes |
| --- | --- | --- | --- |
| press-12 | Dec 6, 17:41 | Dec 7, 00:51 | 430.0 |

press-12 has no stored readings for a little over seven hours. The query shows where the gap occurred, but not why. The device may have stopped producing data, or its messages may never have reached the table. Because the table uses the device's own timestamp, readings a device buffers and publishes late still land in their original time slots, so a gap that remains is one no delayed message has filled.

The query only sees gaps inside its window, so a gap that started before the window begins doesn't show up at all, because the first reading inside the window has no earlier reading to compare with. It also finds only gaps that have ended. A device that's still silent has no next reading, so it won't appear. [Part 3](https://www.emqx.com/en/blog/mqtt-device-went-quiet) covers that case: finding the device that went quiet and working out what happened.

![The gap query returns one stretch of 430 minutes without a stored reading.](https://assets.emqx.com/images/4f1aeb7187b037913545e8fe69e6984e.png)

<center>The gap query returns one stretch of 430 minutes without a stored reading.</center>

## 3. Get the Latest Reading from Every Device

The launch article's first query returns the 10 most recent rows in the table, which on a busy fleet may all come from a few devices. To get one row per device with its most recent values, use `last_value()` ordered by the timestamp:

```sql
SELECT device_id,
  max("timestamp") AS last_reading,
  last_value(temperature ORDER BY "timestamp") AS temperature,
  last_value(pressure ORDER BY "timestamp") AS pressure
FROM sensor_history
WHERE "timestamp" >= now() - '1 day'::INTERVAL
GROUP BY device_id
ORDER BY device_id;
```

| device_id | last_reading (UTC) | temperature | pressure |
| --- | --- | --- | --- |
| press-08 | Dec 7, 23:42 | 69.9 | 117.1 |
| press-12 | Dec 7, 23:41 | 70.0 | 116.5 |
| press-17 | Dec 7, 23:42 | 75.8 | 118.5 |
| press-21 | Dec 7, 17:42 | 70.6 | 117.4 |

Each value comes from that device's own latest row, so the result works as a fleet status table. In the demo data, it shows press-21 six hours behind the rest. The time filter keeps the scan to recent data, but it also means a device that's been silent longer than the window drops out of the result entirely. On a fleet of four, a missing row is easy to spot. On a fleet of hundreds, finding silent devices takes a comparison with a wider window or a known device list, which [Part 3](https://www.emqx.com/en/blog/mqtt-device-went-quiet) covers.

![One row per device, each with its own latest values.](https://assets.emqx.com/images/b91fd1e9cac12146516affb5a9155236.png)

<center>One row per device, each with its own latest values.</center>

## 4. Compare Two Time Windows

Comparing time periods can show which devices changed the most. It's also one way to build the comparisons that [this solar fleet example](https://www.emqx.com/en/blog/queryable-equipment-history-emqx-tables) suggests for application reports. This query averages temperature for the last 24 hours and the 24 hours before, side by side, using `FILTER` to split one scan into two windows:

```sql
SELECT device_id,
  round(avg(temperature) FILTER (WHERE "timestamp" >= now() - '1 day'::INTERVAL), 2) AS last_24h,
  round(avg(temperature) FILTER (WHERE "timestamp" < now() - '1 day'::INTERVAL), 2) AS previous_24h,
  round(avg(temperature) FILTER (WHERE "timestamp" >= now() - '1 day'::INTERVAL)
    - avg(temperature) FILTER (WHERE "timestamp" < now() - '1 day'::INTERVAL), 2) AS change
FROM sensor_history
WHERE "timestamp" >= now() - '2 days'::INTERVAL
GROUP BY device_id
ORDER BY change DESC NULLS LAST;
```

| device_id | last_24h | previous_24h | change |
| --- | --- | --- | --- |
| press-17 | 75.33 | 74.77 | 0.56 |
| press-21 | 71.00 | 70.79 | 0.20 |
| press-08 | 69.49 | 69.51 | -0.02 |
| press-12 | 70.19 | 70.36 | -0.18 |

Sorting by the change puts the largest increase at the top, so press-17's drift leads the list without anyone having to know to look for it. To rank by the size of the change in either direction, sort by `abs(change)` instead. A device with no readings in one of the two windows gets an empty change, and `NULLS LAST` keeps it from jumping to the top of the list. The change is calculated from the unrounded averages, so it can differ by 0.01 from subtracting the two rounded columns.

The same pattern compares any two back-to-back periods, such as this week against last week. Change the intervals, and keep the outer `WHERE` filter wide enough to cover both.

![Sorted by change, press-17's increase leads the list.](https://assets.emqx.com/images/7fed9600acfa51475dac67f7e11ecb75.png)

<center>Sorted by change, press-17's increase leads the list.</center>

## Tips for Querying Message History

- **Bound every query in time.** Every query above filters on `"timestamp"`. A tight window limits how much data each query reads, which matters more as the table grows.
- **Windows can't reach past the table's time to live (TTL).** A 90-day comparison needs a table whose TTL was set long enough when it was created (see [Part 1](https://www.emqx.com/en/blog/designing-message-history-table)).
- **Daily windows follow the session time zone.** With `ALIGN '1d'`, each window starts at midnight in the time zone of the session running the query, so clients in different time zones can get different daily rows. The results in this post were captured in UTC. To set the day boundaries yourself, add a `TO` origin with a UTC offset, as in `ALIGN '1d' TO '2026-12-01T00:00:00-08:00' BY (device_id)`, which starts each day at midnight Pacific Standard Time. Data Explorer shows timestamps in your browser's time zone. Click the timestamp column header to switch between a readable time and epoch milliseconds.
- **Check a slow query with Explain.** Data Explorer's Explain Query shows the plan for any query, with the time spent in each step.

## Next in the Series

This is Part 2 of the Message History series. [Part 3](https://www.emqx.com/en/blog/mqtt-device-went-quiet) puts these queries to work on a real problem: a device that went quiet, and how to tell whether the device, the network, or the pipeline is responsible.

Have questions about querying your own data? Join the Message History webinar on Thursday, December 17, to see how Message History works and how teams query their stored MQTT data. Bring your questions for the live Q&A. [Register for the webinar](https://www.emqx.com/en/events/emqx-cloud-message-history).

Message History is available on EMQX Cloud Dedicated and Dedicated Flex deployments running EMQX 6.1.4 or later. New to EMQX Tables? [Explore EMQX Tables](https://www.emqx.com/en/cloud/emqx-tables) and start a 14-day trial. On Dedicated Flex? [Request a free month](https://go.emqx.com/mqtt-message-history) while the offer runs. Already on Dedicated or Dedicated Flex? [Create your first mapping](https://docs.emqx.com/en/cloud/latest/deployments/message_history.html).

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
