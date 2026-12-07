Establishing a connection to an MQTT broker is the first step in MQTT communication. Before a client can publish or subscribe to messages, it needs to configure connection parameters such as the broker address, Client ID, authentication credentials, and session settings.

These parameters determine how a client connects to the broker, how its connection is maintained, and what happens when it disconnects. Understanding them helps developers build MQTT applications that meet different requirements for connectivity, reliability, and security.

This guide explains how MQTT connections are established and walks through the key connection parameters in MQTT 3.1.1 and MQTT 5.0.

## How an MQTT Connection Is Established

An MQTT connection is initiated by a client and accepted or rejected by a broker. An MQTT client can be a device, application, or service running an [**MQTT client library**](https://www.emqx.com/en/mqtt-client-sdk).

After establishing a network connection to the broker, the client sends an MQTT **CONNECT** packet containing its connection parameters. The broker responds with a **CONNACK** packet indicating whether the connection has been accepted. A successful CONNACK completes the MQTT connection establishment process.

The CONNECT packet carries parameters such as:

- Client ID
- Username and Password
- Keep Alive
- Session settings
- Will Message
- MQTT 5.0 connection properties

The exact parameters available depend on the MQTT protocol version in use.

### MQTT Transport Protocols

The MQTT specification does not mandate a specific underlying transport protocol. MQTT is commonly carried over TCP, with TLS used to secure the connection. It can also run over WebSocket and, in supported implementations, QUIC.

**MQTT over TCP/TLS**

TCP provides reliable, connection-oriented byte-stream delivery. MQTT commonly uses TCP as its transport, while TLS adds encryption and authentication to protect communication between clients and brokers.

This combination is widely used in IoT deployments. The commonly used default ports are 1883 for MQTT over TCP and 8883 for MQTT over TLS, although broker configurations may differ.

**MQTT over WebSocket**

WebSocket enables MQTT communication through web browsers and other environments where direct TCP connections are not available to the application.

For example, a browser-based IoT dashboard can use MQTT over WebSocket to subscribe to device telemetry and display real-time updates. Secure WebSocket connections use TLS.

For a practical walkthrough, see [**Connect to an MQTT Broker with WebSocket**](https://www.emqx.com/en/blog/connect-to-mqtt-broker-with-websocket).

**MQTT over QUIC**

QUIC is a modern transport protocol built on UDP and used by HTTP/3. It supports features such as faster connection establishment, stream multiplexing, and connection migration, which can be beneficial in mobile and unstable network environments.

EMQX supports [**MQTT over QUIC**](https://www.emqx.com/en/blog/mqtt-over-quic), bringing these transport capabilities to MQTT communication. It is worth exploring for IoT and connected-vehicle scenarios where network conditions may change frequently.

## MQTT Connection Parameters

Once the transport protocol is selected, clients need to configure the parameters in the MQTT CONNECT packet and, depending on the client library, additional connection options.

### 1. Broker Address

The broker address identifies the MQTT server the client connects to. It generally consists of a hostname or IP address, port, and transport scheme.

For example:

- `mqtt://broker.emqx.io:1883` — MQTT over TCP
- `mqtts://broker.emqx.io:8883` — MQTT over TLS
- `ws://broker.emqx.io:8083/mqtt` — MQTT over WebSocket
- `wss://broker.emqx.io:8084/mqtt` — MQTT over secure WebSocket

The actual ports and WebSocket path depend on the broker configuration. In a clustered deployment, the address may point to a load balancer or another entry point rather than an individual broker node.

### 2. Client ID

The Client ID identifies an MQTT client to the broker. Each client connecting to the same broker must use a unique Client ID to maintain an independent connection and session.

Client IDs are UTF-8 encoded strings. MQTT 3.1.1 and MQTT 5.0 allow Client IDs up to 65,535 bytes, although brokers may impose shorter limits or additional restrictions.

If a client connects with a Client ID that is already in use, the broker disconnects the existing client and accepts the new connection, subject to its configuration and connection policies.

A Client ID should therefore be stable and unique when an application needs to resume an existing session after reconnecting. MQTT 3.1.1 and MQTT 5.0 also support zero-length Client IDs under specific conditions, allowing the broker to assign an identifier when the client requests one.

### 3. Username and Password

MQTT supports username and password fields in the CONNECT packet for client authentication. The broker validates these credentials according to its configured authentication mechanism.

Some brokers allow anonymous connections, while others require credentials or additional authentication methods. The requirements depend on the broker's security configuration.

**Username and Password should be transmitted over an encrypted connection.** Without TLS, credentials may be exposed to anyone able to observe network traffic. For production deployments, use MQTT over TLS or secure WebSocket, and configure appropriate authentication and access control.

### 4. Connect Timeout

Connect Timeout defines how long the client waits for the broker to complete the MQTT connection handshake. If the client does not receive a CONNACK packet within the configured period, the connection attempt may time out and be closed.

Connect Timeout is generally a client-library setting rather than a parameter carried in the MQTT CONNECT packet.

The appropriate value depends on the network environment. A short timeout can help applications detect connection failures quickly, while a longer timeout may be more suitable for devices operating over high-latency or unstable networks.

### 5. Keep Alive

Keep Alive specifies the maximum interval, in seconds, between MQTT control packets sent by the client. If the client has no other packets to send during this interval, it sends a PINGREQ packet to maintain the connection.

If the broker does not receive any control packet from the client within 1.5 times the Keep Alive interval, it must disconnect the client, as specified by the MQTT protocol.

For example, if Keep Alive is set to 60 seconds, the client should send a control packet at least once within that interval. If it has no application data to send, it can send PINGREQ instead.

A shorter Keep Alive interval allows the broker to detect disconnected clients sooner, but generates more frequent heartbeat traffic. A longer interval reduces heartbeat overhead but may delay the detection of network failures.

MQTT 5.0 also introduces the Server Keep Alive property, which allows the broker to specify a different Keep Alive value for the client to use.

For more details, see [**What Is the MQTT Keep Alive Parameter?**](https://www.emqx.com/en/blog/mqtt-keep-alive).

### 6. Session Settings: Clean Session and Clean Start

Session settings determine whether an MQTT client starts a new session or resumes an existing one when connecting to a broker. The configuration differs between MQTT 3.1.1 and MQTT 5.0.

**MQTT 3.1.1: Clean Session**

MQTT 3.1.1 uses the Clean Session flag:

- `true`: The broker starts a new session and does not resume any existing session associated with the Client ID. Session state is discarded when the network connection ends.
- `false`: The broker resumes an existing session associated with the Client ID, if one exists, or creates a new persistent session. The session state can be retained after the client disconnects.

A persistent session allows the broker to store subscription information and eligible QoS 1 and QoS 2 messages for a disconnected client. When the client reconnects with the same Client ID and Clean Session set to `false`, it can resume that session and receive queued messages, subject to the broker's storage policies and limits.

**MQTT 5.0: Clean Start and Session Expiry Interval**

MQTT 5.0 replaces Clean Session with two separate settings:

- **Clean Start:** Determines whether the broker starts a new session or resumes an existing one when the client connects. `true` starts a new session, while `false` attempts to resume an existing session.
- **Session Expiry Interval:** Determines how long the session remains after the network connection ends. A value of `0` means the session expires when the connection closes. A value greater than `0` specifies the expiry time in seconds. The maximum value, `0xFFFFFFFF`, indicates that the session does not expire automatically.

Together, these settings give clients more control over session lifecycle management. For example, a device that frequently loses connectivity can use Clean Start `false` and a non-zero Session Expiry Interval to resume its session and receive eligible messages after reconnecting.

Learn more in [**MQTT Persistent Session and Clean Session Explained**](https://www.emqx.com/en/blog/mqtt-session) and [**MQTT 5.0 Clean Start and Session Expiry Interval**](https://www.emqx.com/en/blog/mqtt5-new-feature-clean-start-and-session-expiry-interval).

### 7. Will Message

Will Message allows a client to specify a message that the broker publishes if the client disconnects unexpectedly.

The client configures its Will Message in the CONNECT packet. The message includes:

- **Will Topic:** The topic to which the broker publishes the Will Message.
- **Will Payload:** The message content.
- **Will QoS:** The QoS level used to publish the message.
- **Will Retain:** Determines whether the broker retains the Will Message for future subscribers.

For example, an IoT device can configure a Will Message with the topic `devices/device1/status` and the payload `offline`. If the device loses its connection unexpectedly, the broker publishes this message so that subscribed applications can detect its offline status.

The broker does not publish the Will Message when the client disconnects normally using an MQTT DISCONNECT packet. It is intended for unexpected disconnections, such as network failures or sudden power loss.

In MQTT 5.0, the Will Delay Interval property provides additional control over when the broker publishes the Will Message after an unexpected disconnection.

Learn more in [**MQTT Will Message Explained**](https://www.emqx.com/en/blog/use-of-mqtt-will-message).

### 8. MQTT Protocol Version

The MQTT protocol version determines which features and connection parameters are available to the client and broker.

The commonly used versions include MQTT 3.1.1 and MQTT 5.0. MQTT 5.0 introduces additional capabilities such as enhanced session management, reason codes, user properties, and flow control.

Both the client and broker must support the selected protocol version for the connection to succeed. When developing a new MQTT application, MQTT 5.0 is generally a good starting point if the target broker and client library support it. MQTT 3.1.1 remains relevant for compatibility with existing devices and systems.

Explore the [**MQTT 5.0 Guide**](https://www.emqx.com/en/blog/introduction-to-mqtt-5) to learn more about its features.

### 9. MQTT 5.0 CONNECT Properties

In addition to the connection settings described above, MQTT 5.0 introduces CONNECT properties that provide more control over connection behavior and message exchange.

Some useful properties include:

- **Receive Maximum:** Sets the maximum number of QoS 1 and QoS 2 PUBLISH packets that the client is willing to process concurrently without receiving the corresponding acknowledgments.
- **Maximum Packet Size:** Specifies the maximum MQTT packet size the client is willing to accept.
- **Topic Alias Maximum:** Indicates how many topic aliases the client is willing to accept from the broker, helping reduce repeated topic-name transmission.
- **Request Response Information:** Allows the client to indicate whether it requests response information from the broker for request-response use cases.
- **User Properties:** Allows clients to attach custom key-value metadata to the CONNECT packet.

These properties help clients and brokers negotiate capabilities and adapt communication to application requirements. Their availability and behavior depend on the MQTT 5.0 implementation.

## How to Establish a Secure MQTT Connection

Configuring a username and password is not sufficient to secure an MQTT connection. Authentication verifies a client's identity, but the connection also needs protection against eavesdropping and tampering.

**TLS (Transport Layer Security)** protects MQTT communication by encrypting data in transit and verifying the broker's identity through its certificate.

There are two common TLS authentication configurations:

- **One-Way TLS Authentication**

In one-way TLS authentication, the client verifies the broker's certificate. This establishes an encrypted connection and helps ensure that the client is communicating with the intended broker.

Client authentication can be handled separately through username and password credentials or other broker-supported authentication mechanisms.

- **Mutual TLS Authentication (mTLS)**

In mutual TLS authentication, both the client and broker present certificates to authenticate each other. The broker verifies the client's certificate, providing certificate-based client authentication in addition to encrypted communication.

mTLS is useful for deployments that require stronger device identity verification, such as industrial IoT and connected infrastructure.

EMQX supports TLS-based MQTT connections, including one-way and mutual TLS authentication. For configuration details, see the [**EMQX TLS/SSL Configuration Guide**](https://www.emqx.com/en/blog/emqx-server-ssl-tls-secure-connection-configuration-guide).

## Conclusion

Configuring MQTT connection parameters is about more than establishing a connection. Settings such as Client ID, Keep Alive, session behavior, and Last Will determine how clients are identified, how connections are maintained, and how communication behaves when devices go offline.

The right configuration depends on the application's connectivity, reliability, and security requirements. Understanding these parameters provides a solid foundation for building MQTT clients and designing robust IoT communication.

**Next:** [**MQTT Topics and Wildcards: A Beginner's Guide**](https://www.emqx.com/en/blog/advanced-features-of-mqtt-topics)

Learn how MQTT topics organize message routing, how wildcards enable flexible subscriptions, and how to design topic structures for scalable IoT applications.

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
