## Introduction

In IoT applications, network conditions can be unpredictable, and not every message has the same delivery requirements. Some applications can tolerate occasional data loss, while others need stronger guarantees to ensure important messages reach their destination.

MQTT addresses these different requirements through **Quality of Service (QoS)**, a mechanism that defines how messages are delivered between MQTT clients and brokers.

This guide explains **MQTT QoS 0, 1, and 2**, how each level works, the trade-offs involved, and how to choose the right QoS level for your application.

## What Is QoS in MQTT?

**Quality of Service (QoS)** in MQTT defines the delivery guarantee for an Application Message between a sender and a receiver. It operates at the MQTT protocol level, on top of the underlying network transport.

MQTT provides three QoS levels:

- **QoS 0 – At most once:** The message is sent without an acknowledgment or retransmission. It may arrive once or not at all.
- **QoS 1 – At least once:** The receiver acknowledges the message. If the sender does not receive the acknowledgment, it retransmits the message, so duplicates are possible.
- **QoS 2 – Exactly once:** A multi-step handshake ensures that the message is delivered to the receiver only once at the MQTT protocol level.

As the QoS level increases, the protocol provides stronger delivery guarantees but requires more packet exchanges and additional processing.

![image-20261124-060825.png](https://assets.emqx.com/images/caff5f3b1cb2908d52bc338aefc22877.png)

## MQTT QoS Levels Explained

### MQTT QoS 0: At Most Once

**How it works**

With QoS 0, the sender transmits a PUBLISH packet without waiting for an acknowledgment. The receiver does not send a response, and the sender does not retry if the message is lost.

The message is delivered according to the capabilities of the underlying network. If the connection fails while the message is in transit, the message may be lost.

**Advantages**

- **Low overhead:** Only one PUBLISH packet is required for the delivery attempt.
- **Low latency:** No acknowledgment or retransmission is needed.

**Limitations**

- **No delivery confirmation:** The sender cannot know whether the receiver received the message.
- **No protocol-level retransmission:** A lost message is not automatically sent again.

**Typical use cases**

QoS 0 is suitable for high-frequency, non-critical data where occasional message loss is acceptable. Examples include periodic temperature and humidity readings, frequently updated sensor values, and transient status information that will soon be replaced by newer data.

![image-20261124-060855.png](https://assets.emqx.com/images/0e9ca5f29dcb95da1a378e23e1e57ee7.png)

> **Note:** The broker acts as both a Receiver and a Sender in the end-to-end message flow. The diagrams in this article illustrate only one delivery hop: Client → Broker or Broker → Client.

### MQTT QoS 1: At Least Once

**How it works**

QoS 1 introduces an acknowledgment mechanism to ensure that the receiver accepts the message.

The delivery process works as follows:

1. The sender publishes a PUBLISH packet with QoS 1 and stores the message until it receives an acknowledgment.
2. The receiver responds with a PUBACK packet to acknowledge receipt.
3. If the sender does not receive the PUBACK, it retransmits the PUBLISH packet with the DUP flag set to 1.

The sender retains the message until the corresponding PUBACK is received. This allows it to retry delivery when an acknowledgment is missing, including after a connection interruption if the MQTT session is resumed.

**Advantages**

- **At-least-once delivery:** The protocol ensures that the message is delivered one or more times, subject to the session and connection conditions.
- **Moderate overhead:** It requires one acknowledgment packet, making it less resource-intensive than QoS 2.

**Limitations**

- **Duplicate delivery is possible:** A message may be delivered more than once if the sender retransmits it.
- **Additional protocol overhead:** The acknowledgment and potential retransmission add network traffic and processing.

**Typical use cases**

QoS 1 is suitable for important messages that should not be lost, provided the application can tolerate or handle duplicates. Examples include device status changes, control commands, and business event notifications.

For applications where duplicate processing could cause problems, implement application-level deduplication or idempotent message handling. For example, an application can include a unique event ID in each message and use it to identify messages that have already been processed.

![image-20261124-060913.png](https://assets.emqx.com/images/03ebedbf9e673214c491ded11ca25b0c.png)

#### Why Can MQTT QoS 1 Deliver Duplicate Messages?

QoS 1 guarantees at-least-once delivery, not exactly-once delivery. Duplicate messages can occur when the sender and receiver do not have the same acknowledgment state.

Consider two scenarios:

**Scenario 1: The PUBLISH packet is lost.**

The sender transmits a PUBLISH packet, but it never reaches the receiver. Since no PUBACK arrives, the sender retransmits the packet. The receiver eventually gets the message once.

**Scenario 2: The PUBACK packet is lost.**

The receiver gets the PUBLISH packet and sends a PUBACK. However, the acknowledgment does not reach the sender. The sender therefore assumes that delivery has not been acknowledged and retransmits the PUBLISH packet. The receiver may receive the same application message again.

![image-20261124-060934.png](https://assets.emqx.com/images/a567bf5467116a042e97839a5f10d88f.png)

The DUP flag helps identify a retransmitted PUBLISH packet, but it does not provide application-level deduplication.

In particular, the DUP flag refers to the MQTT control packet, not the Application Message itself. A PUBLISH packet with DUP=1 does not necessarily mean that the receiver has already processed the same application message. Conversely, an application message may be delivered again in a PUBLISH packet with DUP=0.

![image-20261124-061224.png](https://assets.emqx.com/images/def75f95d3bd33f1aa6bc99aa57301c0.png)

This is why applications using QoS 1 should not rely on the DUP flag alone to detect duplicate business events.

### MQTT QoS 2: Exactly Once

**How it works**

QoS 2 provides the highest MQTT delivery guarantee. It uses a four-step handshake to ensure that a message is delivered to the receiver only once within a single MQTT delivery flow.

The exchange involves four control packets:

1. **PUBLISH:** The sender publishes a QoS 2 message and waits for a PUBREC packet.
2. **PUBREC:** The receiver acknowledges receipt of the PUBLISH packet.
3. **PUBREL:** The sender responds with PUBREL to indicate that the message can proceed to completion.
4. **PUBCOMP:** The receiver sends PUBCOMP to confirm that the delivery process is complete.

The sender and receiver maintain the necessary protocol state throughout this exchange. If a packet is lost, the relevant part of the exchange can be retransmitted without delivering the same message to the receiving application again.

**Advantages**

- **Exactly-once delivery at the MQTT protocol level:** Prevents duplicate delivery within the sender-to-receiver exchange.
- **Suitable for sensitive message flows:** Useful when duplicate delivery is difficult or costly for the application to handle.

**Limitations**

- **Higher protocol overhead:** The delivery process involves four control packets.
- **Higher latency:** The additional handshake steps require more round trips.
- **More processing and state management:** Both sender and receiver need to maintain protocol state.

**Typical use cases**

QoS 2 can be considered for critical messages where duplicate delivery must be avoided at the MQTT protocol level and the additional overhead is acceptable. Examples may include certain financial or billing-related events, critical operational commands, and other workflows where duplicate message delivery is particularly costly.

However, QoS 2 does not guarantee that a business operation or database transaction is executed exactly once. Applications still need appropriate transaction handling, idempotency, and recovery mechanisms.

![image-20261124-061248.png](https://assets.emqx.com/images/97d0376675aa8383c3bc7ced7440a907.png)

#### Why Are MQTT QoS 2 Messages Not Duplicated?

The key difference between QoS 1 and QoS 2 is how they manage message state and Packet Identifier reuse.

With QoS 1, the receiver sends PUBACK and can then release the Packet Identifier. If the sender does not receive the acknowledgment, it may retransmit the PUBLISH packet. The receiver may then process the retransmitted message again.

QoS 2 adds a second stage to the acknowledgment process. Instead of releasing the Packet Identifier immediately after PUBREC, the receiver retains the relevant state until it receives PUBREL. It then completes the exchange with PUBCOMP.

This prevents the same in-flight message from being delivered to the receiving application again during the QoS 2 exchange.

![image-20261124-061308.png](https://assets.emqx.com/images/53c675594ac18062fe12f24af144ad3d.png)

The sequence is important:

- Before receiving PUBREC, the sender may retransmit the PUBLISH packet if necessary.
- After receiving PUBREC, the sender sends PUBREL and does not retransmit the original PUBLISH packet.
- The receiver responds to repeated PUBREL packets with PUBCOMP, without delivering the message again.
- The sender can reuse the Packet Identifier after receiving PUBCOMP.

![image-20261124-061322.png](https://assets.emqx.com/images/495c34a3b39aaa4c8fd432fa063c0540.png)

By keeping the sender and receiver synchronized throughout the exchange, QoS 2 avoids the duplicate-delivery scenario possible with QoS 1.

![image-20261124-061336.png](https://assets.emqx.com/images/72e7b00e49aac655383f495cad37c6e3.png)

## MQTT QoS: FAQs and Performance Considerations

### How Do You Deduplicate MQTT QoS 1 Messages?

QoS 1 allows duplicate delivery, so applications should handle potential duplicates at the application level.

A common approach is to assign each application event a unique identifier and store the IDs of processed events. When a message arrives, the application checks whether its ID has already been processed before executing the corresponding operation.

Timestamps or monotonically increasing sequence numbers can also help identify repeated or outdated messages, depending on the application's requirements.

For operations that change application state, designing idempotent processing logic is another effective way to prevent duplicate delivery from causing unintended results.

### Is There a Performance Difference Between MQTT QoS Levels?

Yes. Higher QoS levels generally introduce more protocol overhead and can increase delivery latency.

- **QoS 0** requires no acknowledgment, making it the lowest-overhead option.
- **QoS 1** adds a PUBACK exchange and may require retransmissions.
- **QoS 2** involves a four-packet handshake and additional state management.

The actual performance difference depends on factors such as network latency, message size, connection conditions, the number of in-flight messages, and the implementation of the MQTT client and broker.

Rather than assuming a fixed throughput ratio between QoS levels, evaluate them under representative workloads before making a production decision.

### Can an MQTT Broker Downgrade a Message's QoS?

Yes. The QoS level used for delivery to a subscriber can be lower than the QoS level used by the publisher.

When a client subscribes to a Topic Filter, it specifies the maximum QoS level it is willing to receive. The broker uses this subscription QoS together with the incoming message's QoS to determine the QoS level for onward delivery.

For example, if a publisher sends a message at QoS 2 but a subscriber has subscribed at QoS 1, the broker delivers the message to that subscriber at QoS 1.

This means different subscribers to the same topic can receive messages at different QoS levels.

### Is MQTT QoS End-to-End?

No. MQTT QoS applies to each message delivery hop between a sender and a receiver.

For example, when a publisher sends a message to a broker and the broker forwards it to a subscriber, these are two separate delivery flows. The QoS level used between the publisher and broker may differ from the level used between the broker and subscriber.

The effective QoS for a subscriber is determined by the incoming message's QoS and the maximum QoS granted for that subscriber's subscription.

Therefore, a publisher sending a message at QoS 2 does not automatically mean every subscriber receives it at QoS 2.

### What Is the Default QoS in MQTT?

MQTT does not define a universal default QoS for all clients and applications. The QoS level is specified when a message is published or a subscription is created.

Many MQTT client libraries and tools use QoS 0 as the default when no QoS is explicitly configured. However, this behavior depends on the client implementation.

Always check the default settings of your MQTT client and specify the required QoS level explicitly when message delivery guarantees matter.

### Does MQTT QoS Guarantee Message Ordering?

MQTT QoS defines message delivery guarantees, not a global ordering guarantee across an entire application.

Message ordering can depend on factors such as the MQTT version, QoS level, session state, the number of in-flight messages, and whether messages are sent by the same or different publishers.

If an application requires strict ordering across multiple publishers or asynchronous processing flows, it should implement additional mechanisms, such as sequence numbers and application-level ordering logic.

### Can I Use Different QoS Levels in the Same MQTT Application?

Yes. Different message types can use different QoS levels according to their delivery requirements.

For example, an IoT application might use:

- **QoS 0** for frequent sensor readings, where the latest value is more important than every individual update.
- **QoS 1** for device status changes and control commands, where delivery matters but duplicate handling is possible.
- **QoS 2** for specific critical message flows where duplicate delivery must be prevented at the MQTT protocol level.

This approach helps balance delivery reliability, network overhead, and application performance.

### Is QoS 2 Always Better Than QoS 1?

No. QoS 2 provides a stronger delivery guarantee, but it also requires more packet exchanges and protocol state management.

For many IoT applications, QoS 1 is a practical choice because it provides at-least-once delivery with less overhead than QoS 2. Applications can handle potential duplicates through unique message IDs or idempotent processing.

Choose QoS 2 when its exactly-once protocol guarantee is necessary and the additional overhead is justified.

## Conclusion

MQTT QoS provides three delivery levels to help applications balance reliability and performance:

- **QoS 0:** Use for high-frequency, non-critical data where occasional message loss is acceptable.
- **QoS 1:** Use for important messages that should reach their destination, provided the application can handle potential duplicates.
- **QoS 2:** Use when duplicate delivery must be prevented at the MQTT protocol level and the additional overhead is acceptable.

The right QoS level depends on the importance of each message, the network environment, and the application's ability to handle message loss or duplication. In practice, different message types within the same IoT system can—and often should—use different QoS levels.

Understanding these trade-offs helps you design MQTT-based applications that meet their delivery requirements without introducing unnecessary network and processing overhead.

**Next:** [**Introduction to MQTT Retained Messages**](https://www.emqx.com/en/blog/mqtt5-features-retain-message)

Learn how MQTT retained messages allow brokers to store the latest message on a topic and deliver it to new subscribers when they subscribe.

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
