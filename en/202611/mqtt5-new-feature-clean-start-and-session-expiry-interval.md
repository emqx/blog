## Introduction

MQTT is designed for communication between devices and applications that may experience intermittent network connectivity. When a client disconnects and reconnects, it may need to restore its subscriptions and recover messages that arrived while it was offline.

To support this, MQTT provides a session mechanism that allows clients and brokers to maintain communication state across network connections.

MQTT 5.0 introduces two connection parameters to give clients more control over the session lifecycle: **Clean Start** and **Session Expiry Interval**. Clean Start determines whether a client starts a new session or resumes an existing one when connecting. Session Expiry Interval specifies how long the broker retains the session after the network connection ends.

In this article, we'll explain how MQTT sessions work, how these two parameters interact, and how to use them in practical applications.

## Why Does MQTT Need a Session Mechanism?

In IoT applications, devices may frequently disconnect due to unstable networks, power interruptions, or other operational conditions. Without a session mechanism, every reconnection would be treated as a completely new communication context.

This creates several problems:

1. **Repeated subscriptions:** Clients would need to subscribe to their Topics again after every reconnection, adding connection and subscription overhead.
2. **Missed messages:** Clients could miss messages published while they were offline.
3. **Interrupted QoS delivery:** Incomplete QoS 1 and QoS 2 message exchanges could not be resumed across connections.

MQTT addresses these issues through sessions. A session allows the client and broker to preserve relevant communication state so that, when the client reconnects, communication can continue without having to start from scratch.

## What Is an MQTT Session?

An MQTT session is a collection of state information maintained by the client and broker. Some session state exists only while the network connection is active, while other state can be retained across multiple connections.

For example, the broker stores a client's subscriptions. If the client disconnects but its session remains valid, the broker can continue matching published messages against those subscriptions and queue eligible messages for later delivery. When the client reconnects and resumes the session, it can receive those messages without subscribing again.

### What Does an MQTT Session Contain?

The MQTT specification defines session state that must be maintained by the client and server.

**The server maintains:**

1. The existence of the session.
2. The client's subscriptions.
3. QoS 1 and QoS 2 messages sent to the client that have not been completely acknowledged.
4. QoS 1 and QoS 2 messages pending transmission to the client, and optionally QoS 0 messages pending transmission.
5. QoS 2 messages received from the client that have not been completely acknowledged.
6. The Will Message and Will Delay Interval, if configured.
7. When the client is disconnected, the time at which the session will expire and its state can be discarded.

**The client maintains:**

1. QoS 1 and QoS 2 messages sent to the server that have not been completely acknowledged.
2. QoS 2 messages received from the server that have not been completely acknowledged.

The session state maintained by the client and server serves different purposes. The broker's stored subscriptions and queued messages help deliver messages to a disconnected client, while the client's stored protocol state allows it to resume incomplete message exchanges.

Not every application needs to retain session state for a long time. For example, an application may only need to preserve state for a few minutes to handle brief network interruptions. Keeping session data indefinitely can consume unnecessary storage and broker resources.

There is also a possibility that the client loses its locally stored session state, such as when a device restarts or its application data is cleared. In this case, the client may need to discard the previous session and establish a new one to avoid inconsistencies between the client and broker.

MQTT 5.0 addresses these requirements with two independent parameters: **Clean Start** and **Session Expiry Interval**.

## Understanding Clean Start

Clean Start is a Boolean field in the Variable Header of the MQTT CONNECT packet. It determines whether the client wants to start a new session or resume an existing one when connecting.

It has two possible values: `0` and `1`.

### Clean Start = 0: Resume an Existing Session

When Clean Start is set to `0`, the client requests to resume an existing session associated with its Client ID.

- **If the broker has an existing session:** It resumes that session, preserving the session state.
- **If no existing session is found:** The broker creates a new session.

The broker indicates whether an existing session was resumed through the Session Present flag in the CONNACK packet:

- `1`: An existing session was resumed.
- `0`: No existing session was found, and a new session was created.

If Session Present is `0`, the client must discard any locally stored session state associated with the previous session, because the broker does not have that session to resume.

### Clean Start = 1: Start a New Session

When Clean Start is set to `1`, the client requests a new session.

The broker discards any existing session associated with the Client ID and creates a new one. The Session Present flag in the CONNACK packet is therefore set to `0`.

This is useful when the client wants to start with a clean state, such as after losing its local session data or when previous subscriptions and message exchanges are no longer relevant.

![](https://assets.emqx.com/images/a385188ee09656ae7c94c127c6efb0ec.png)

## Understanding Session Expiry Interval

While Clean Start determines how a session is handled when a client connects, **Session Expiry Interval** determines how long the broker retains the session after the network connection ends.

Session Expiry Interval is an optional property in the CONNECT packet, measured in seconds. It specifies the maximum period for which the broker retains the session after the network connection is closed. Once the interval expires, the broker discards the session state.

There are three typical configurations:

1. **Not specified or set to** `0`**:** The session expires when the network connection ends. No session state is retained for a subsequent connection.
2. **Set to a value greater than** `0`**:** The session is retained for the specified number of seconds after the network connection ends. If the client reconnects before the interval expires, it can resume the session by setting Clean Start to `0`.
3. **Set to** `0xFFFFFFFF`**:** The session expiry interval is the maximum value allowed by the MQTT specification, meaning the session does not expire automatically due to this interval.

Each MQTT client can specify its own Session Expiry Interval, allowing applications to choose a retention period that matches their requirements. A client that only needs to handle brief network interruptions may retain its session for a few minutes, while a device that needs to receive messages after a longer offline period may require a longer interval.

### Updating Session Expiry Interval When Disconnecting

MQTT 5.0 also allows a client to specify a different Session Expiry Interval in the DISCONNECT packet.

For example, a client may initially connect with a Session Expiry Interval of 300 seconds to preserve its session during temporary network interruptions. When it finishes its work and intentionally disconnects, it can set the Session Expiry Interval in the DISCONNECT packet to `0`, allowing the broker to discard the session immediately.

The DISCONNECT value cannot exceed the Session Expiry Interval originally specified in the CONNECT packet. This mechanism allows a client to shorten its session retention period when it no longer needs the session.

![](https://assets.emqx.com/images/67db5db5901516f240f7c3a0de0b22df.png)

## The Relationship Between Session and Client ID

The broker uses the Client ID to identify an MQTT client and associate it with a session.

To resume an existing session, a client must reconnect using the same Client ID. If it connects with a different Client ID, the broker treats it as a different client and looks for a session associated with that new identifier.

MQTT 5.0 also supports server-assigned Client IDs. If a client connects with an empty Client ID and the broker accepts the request, the broker can assign an identifier and return it in the CONNACK packet through the Assigned Client Identifier property.

A client that wants to resume the same session later must save this assigned identifier and use it in subsequent connections. If it does not retain the identifier, it cannot reliably reconnect to the previous session.

MQTT versions before 5.0 do not support this server-assigned Client ID mechanism. Clients using persistent sessions with MQTT 3.1.1 must therefore provide and retain their own Client IDs.

## Clean Session in MQTT 3.1.1

MQTT 3.1.1 uses a single connection parameter, **Clean Session**, to control session behavior. It has two possible values: `0` and `1`.

- **Clean Session = 0:** The client requests to resume an existing session. If none exists, the broker creates a new session. The session is retained after disconnection, subject to broker policies and resource constraints.
- **Clean Session = 1:** The client requests a new session. The broker discards any existing session associated with the Client ID and does not retain the new session after the network connection ends.

Compared with MQTT 5.0, MQTT 3.1.1 provides less flexibility because it combines session creation and session retention into a single parameter.

![](https://assets.emqx.com/images/cddf9cc9833c76e576d036dd91dd9f2c.png)

The following table shows the closest equivalent configurations:

| MQTT 3.1.1 | MQTT 5.0 | Behavior |
| --- | --- | --- |
| Clean Session = 0 | Clean Start = 0, Session Expiry Interval = `0xFFFFFFFF` | Resume an existing session if available and retain it after disconnection |
| Clean Session = 1 | Clean Start = 1, Session Expiry Interval = `0` | Start a new session and discard it when the connection ends |

These are equivalent in their intended session behavior, but MQTT 5.0 offers additional combinations. For example, a client can set Clean Start to `1` to create a new session and specify a Session Expiry Interval greater than `0` to retain that new session after disconnection.

MQTT 3.1.1 does not provide this level of independent control.

EMQX also provides the `mqtt.session_expiry_interval` configuration option to set a default session expiry interval for MQTT 3.1.1 clients using persistent sessions. This allows administrators to manage session retention and resource consumption even though MQTT 3.1.1 does not include a client-configurable Session Expiry Interval.

## Practical Considerations for MQTT Persistent Sessions

Persistent sessions are useful when clients need to resume communication after temporary disconnections. However, retaining session state consumes broker resources, so session configuration should reflect the application's actual requirements.

### 1. Choose an Appropriate Session Expiry Interval

The longer a session is retained, the longer the broker may need to store its subscriptions and queued messages.

For applications with frequent but brief network interruptions, a short retention period may be sufficient. For devices that are expected to remain offline for longer periods, a longer interval may be necessary.

Avoid setting an unnecessarily long expiry interval for clients that do not need to receive messages after extended offline periods.

### 2. Consider the Number of Queued Messages

Persistent sessions can accumulate messages while a client is offline. The storage required depends on factors such as the number of disconnected clients, message volume, message size, QoS level, and session retention period.

Brokers may also impose limits on the number or size of queued messages per session. For example, EMQX provides configuration options to control message queue limits. These limits help prevent offline clients from consuming excessive resources.

When designing a persistent-session strategy, consider both the session expiry interval and the maximum queue capacity.

### 3. Evaluate Whether Offline Messages Are Still Relevant

Not every application needs to process all messages generated during an offline period.

For example, a device monitoring application may only need the latest status update, while an industrial control application may need to preserve specific commands or events for later processing.

Consider the business requirements when choosing the session expiry interval, message queue limits, and QoS levels. Retaining more messages does not necessarily mean better application behavior, especially when old messages may no longer be useful.

## Demo: Using MQTT 5.0 Persistent Sessions

The following examples demonstrate how Clean Start and Session Expiry Interval work together to preserve subscriptions and deliver eligible messages to an offline client.

To make the behavior clear, we'll use MQTTX and MQTTX CLI.

### Demo with MQTTX

1. Install and open [MQTTX](https://mqttx.app/). In the settings, turn off the **Auto Resubscribe** option. This prevents MQTTX from automatically restoring subscriptions at the application level, allowing us to observe the broker's session behavior.

   ![](https://assets.emqx.com/images/b2c05f310a6dc9c7fefbe1dae2eb5050.png)

2. Create a client connection named `sub` and configure it as follows:
   - MQTT Version: `5.0`
   - Clean Start: Enabled
   - Session Expiry Interval: `300` seconds
   - Client ID: Use a unique, fixed Client ID
   - Broker: Connect to the [EMQX Public MQTT Broker](https://www.emqx.com/en/mqtt/public-mqtt5-broker)
   - Username: `<your-username>`

   Replace `<your-username>` with a unique, hard-to-guess username, for example a long random string, and use the same username in all clients that need to exchange messages.

   After connecting, subscribe to the Topic `mqttx_demo/test` with QoS 1.

   ![](https://assets.emqx.com/images/5660827b20aff1f249f7090a80bd905a.png)

3. Create another client connection named `pub` with the same username. Publish messages to `mqttx_demo/test` with QoS 1. The `sub` client should receive them.

4. Disconnect the `sub` client while keeping the `pub` client connected. Continue publishing messages to `mqttx_demo/test` with QoS 1.

   ![](https://assets.emqx.com/images/f4814a46a0a003edcc0447078321a1b2.png)

5. Reconnect the `sub` client using the same Client ID. Disable Clean Start so that it is set to `0`, and keep the Session Expiry Interval at `300` seconds.

   ![](https://assets.emqx.com/images/4116f9a1c774cee64aa883f8deedbe03.png)

   If the session has not expired, the broker will resume it. The `sub` client should receive the eligible QoS 1 messages published while it was offline, without needing to subscribe to the Topic again.

   ![](https://assets.emqx.com/images/3da396450326c956abd4b45e40153268.png)

### Demo with MQTTX CLI

The same behavior can be demonstrated using [MQTTX CLI](https://mqttx.app/cli).

First, subscribe to the Topic using MQTT 5.0, a fixed Client ID, and a Session Expiry Interval of 300 seconds:

```
mqttx sub -h 'broker.emqx.io' -u '<your-username>' --mqtt-version 5 --client-id mqttx_290c747e \
--session-expiry-interval 300 --topic mqttx_290c747e/test --qos 1
```

After the subscription is successful, press `Ctrl+C` to disconnect the client. Because the session expiry interval is set to 300 seconds, the broker can retain the session after the network connection ends.

Next, publish a QoS 1 message to the same Topic:

```
mqttx pub -h 'broker.emqx.io' -u '<your-username>' --mqtt-version 5 \
--topic mqttx_290c747e/test --message "hello world" --qos 1
```

Finally, reconnect the subscriber using the same Client ID and the `--no-clean` option, which sets Clean Start to `0`:

```
mqttx sub -h 'broker.emqx.io' -u '<your-username>' --mqtt-version 5 --client-id mqttx_290c747e \
--no-clean --session-expiry-interval 300 --topic mqttx_290c747e/test --qos 1
```

If the session is still available, the broker resumes the existing session and delivers the queued message:

```
…  Connecting...
✔  Connected
payload: hello world
✔  Subscribed to mqttx_290c747e/test
```

The client can receive the message through its existing subscription without creating a new one.

**Note:** The shared public broker may be used by other clients. Use a unique Client ID and Topic for your test, and complete the reconnection within the configured session expiry period.

MQTTX and MQTTX CLI are designed to help developers get started with MQTT quickly. They do not expose every protocol-level detail, such as the Session Present flag returned by the broker or the ability to update Session Expiry Interval in the DISCONNECT packet through the examples above.

If you want to explore these behaviors in more detail, see the Python sample code in the [EMQX MQTT Feature Examples repository](https://github.com/emqx/MQTT-Feature-Examples).

## Summary

MQTT sessions allow clients and brokers to preserve communication state across network connections, making it possible to resume subscriptions and deliver eligible messages after temporary disconnections.

MQTT 5.0 provides two parameters to manage this process independently:

- **Clean Start** determines whether a client starts a new session or resumes an existing one when connecting.
- **Session Expiry Interval** determines how long the broker retains the session after the network connection ends.

Together, these parameters give applications greater control over session lifecycle and resource usage. By choosing appropriate settings based on connectivity patterns and message delivery requirements, developers can build more resilient MQTT communication for IoT applications.

**Next:** [**Understanding MQTT QoS 0, 1, and 2**](https://www.emqx.com/en/blog/introduction-to-mqtt-qos)

Learn how MQTT Quality of Service (QoS) levels affect message delivery guarantees, and how to choose the right QoS level for your application.

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
