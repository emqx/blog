MQTT Topics are central to how messages are organized and routed in the MQTT publish-subscribe model. They provide a hierarchical addressing structure that allows publishers to send messages to specific destinations and subscribers to receive the data they need.

MQTT also supports two wildcard characters, `+` and `#`, which allow subscribers to match multiple topics with a single subscription. Understanding how Topics and wildcards work is essential for designing flexible and scalable MQTT communication in IoT applications.

In this guide, we'll explain MQTT Topic structures, explore how wildcard subscriptions work, and look at special Topics and practical use cases. We'll also cover common design practices and answer frequently asked questions to help you build a well-structured MQTT messaging system.

## What Are MQTT Topics?

An MQTT Topic is a UTF-8 encoded string used to identify and route messages between publishers and subscribers.

In the MQTT publish-subscribe model, publishers send messages to specific Topics, while subscribers use Topic Filters to specify which messages they want to receive. The MQTT Broker matches published Topics against subscription filters and forwards messages to matching subscribers.

Unlike some messaging systems, MQTT does not require Topics to be created or registered in advance. A client can publish to a Topic or subscribe to a Topic Filter without explicitly creating the Topic first.

### MQTT Topic Structure

An MQTT Topic is typically organized into multiple levels separated by forward slashes (`/`). Each level represents a category or attribute, such as a device, location, data type, or message type.

For example:

```
chat/room/1
vehicle/car001/location
sensor/10/temperature
factory/device01/status
```

Consider the following example:

If an application subscribes to `sensor/2/temperature`, it will receive messages published to that exact Topic by Sensor 2.

![](https://assets.emqx.com/images/0c35bfdb730f1d29b7f1b7a249c62f8b.png)

A Topic can contain multiple levels, but the MQTT protocol does not assign predefined meanings to them. Developers define the hierarchy according to their application's requirements.

A Topic Name is used when publishing a message, while a Topic Filter is used when subscribing. Topic Filters can include wildcards, which allow subscribers to match multiple Topic Names. We'll explore this distinction in the next section.

## MQTT Wildcards: `+` and `#` Topic Filters

MQTT supports two wildcard characters for subscriptions:

- `+` matches exactly one Topic level.
- `#` matches zero or more Topic levels.

Wildcards can only be used in Topic Filters when subscribing. They cannot be used in Topic Names when publishing messages.

### Single-Level Wildcard (`+`)

The `+` wildcard matches exactly one Topic level. It must occupy an entire level in the Topic Filter.

For example:

```
+                       Valid
sensor/+                Valid
sensor/+/temperature    Valid
sensor+                 Invalid
```

Suppose a client subscribes to `sensor/+/temperature`. It will receive messages published to Topics such as:

```
sensor/1/temperature
sensor/2/temperature
sensor/n/temperature
```

However, it will not match:

```
sensor/temperature
sensor/bedroom/1/temperature
```

The first Topic has no level between `sensor` and `temperature`, while the second has two levels where the wildcard can match only one.

The `+` wildcard is useful when subscribers need data from a specific category across multiple devices or locations.

For example, subscribing to `home/+/temperature` allows an application to receive temperature readings from all rooms without subscribing to each room individually.

### Multi-Level Wildcard (`#`)

The `#` wildcard matches zero or more Topic levels. It must occupy an entire level and appear at the end of the Topic Filter.

For example:

```
#                       Valid
sensor/#                Valid
sensor/bedroom#         Invalid
sensor/#/temperature    Invalid
```

A subscription to `sensor/#` matches Topics such as:

```
sensor
sensor/1/temperature
sensor/bedroom/1/temperature
sensor/bedroom/1/closet/humidity
```

It can match the parent Topic itself as well as Topics with additional levels.

However, it will not match:

```
home/sensor/temperature
```

This Topic does not begin with the required `sensor` level.

The `#` wildcard is useful when an application needs to receive all messages under a particular Topic hierarchy. For example, a monitoring application can subscribe to `factory/line1/#` to receive all messages associated with a production line.

**Important:** A subscription to `#` does not match Topics beginning with `$`, such as `$SYS/brokers`. These Topics require a separate subscription filter beginning with `$`.

## MQTT Topics Beginning with `$`

Some MQTT Topics begin with the `$` character. These are commonly used for broker-specific system information and shared subscriptions.

### System Topics

System Topics provide information about an MQTT Broker's status, metrics, and operational events.

Topics beginning with `$SYS/` are commonly used for this purpose. Although `$SYS/` is not defined by the MQTT specification, it is a widely adopted convention supported by many MQTT Brokers.

For example, EMQX provides system information through Topics such as:

| Topic | Description |
| --- | --- |
| `$SYS/brokers` | List of EMQX cluster nodes |
| `$SYS/brokers/${node}/version` | EMQX Broker version |
| `$SYS/brokers/${node}/uptime` | EMQX Broker uptime |
| `$SYS/brokers/${node}/datetime` | EMQX Broker date and time |
| `$SYS/brokers/${node}/sysdescr` | EMQX Broker system description |

EMQX also provides system Topics for client connection events, statistics, monitoring, and alarms.

For more information, see the [EMQX System Topics documentation](https://docs.emqx.com/en/emqx/latest/observability/mqtt-system-topics.html).

One important rule applies to all Topics beginning with `$`: wildcard subscriptions that do not begin with `$` do not match them. For example, `#` will not match `$SYS/brokers`, but `$SYS/#` will.

### Shared Subscriptions

Shared subscriptions allow multiple subscribers to share a subscription and distribute messages among themselves. They are commonly used to implement load balancing across multiple application instances.

A shared subscription uses the following format:

```
$share/{group}/{topic-filter}
```

For example:

```
$share/processing-group/sensor/temperature
```

Here:

- `$share` indicates a shared subscription.
- `processing-group` identifies the shared subscription group.
- `sensor/temperature` is the actual Topic Filter.

When multiple clients subscribe to the same shared subscription, the Broker distributes matching messages among the group members rather than delivering every message to every subscriber.

Publishers continue to publish to the original Topic, such as `sensor/temperature`. They do not publish to the shared subscription path.

EMQX supports shared subscriptions and also provides the `$queue` prefix as a special form of shared subscription, in which all subscribers belong to the same group.

For more details, see the [EMQX Shared Subscriptions documentation](https://docs.emqx.com/en/emqx/latest/messaging/mqtt-shared-subscription.html).

## MQTT Topics in Different Scenarios

A well-designed Topic hierarchy reflects the structure and communication requirements of an application. The following examples illustrate how MQTT Topics can be organized in different IoT scenarios.

### Smart Home

In a smart home system, sensors may monitor temperature, humidity, and air quality in different rooms.

A Topic hierarchy can organize the data by home, room, and measurement type:

```
myhome/bedroom/temperature
myhome/bedroom/humidity
myhome/bedroom/airquality

myhome/livingroom/temperature
myhome/livingroom/humidity
myhome/livingroom/airquality

myhome/kitchen/temperature
myhome/kitchen/humidity
myhome/kitchen/airquality
```

This structure allows subscribers to retrieve data at different levels:

- `myhome/bedroom/+` receives all measurement types from the bedroom.
- `myhome/+/temperature` receives temperature readings from all rooms.
- `myhome/#` receives all messages under the home hierarchy.

This approach makes it easier to organize device data and adapt subscriptions to different monitoring requirements.

### EV Charging

In an EV charging system, MQTT Topics can organize communication between charging stations and backend applications.

For example:

```
ocpp/cp/cp001/notify/bootNotification
ocpp/cp/cp001/notify/startTransaction

ocpp/cp/cp001/reply/bootNotification
ocpp/cp/cp001/reply/startTransaction
```

In this example, a charging station publishes notifications to the `notify` Topics, while the backend application publishes corresponding responses to the `reply` Topics.

Before sending a request, the charging station subscribes to the relevant response Topic so it can receive the backend's reply.

Organizing Topics by charging station ID and message type helps separate communication flows and makes it easier to manage multiple charging stations.

### Instant Messaging

MQTT Topics can also support real-time messaging between users and groups.

For example:

```
chat/user/${user_id}/inbox
chat/group/${group_id}/inbox
req/user/${user_id}/add
resp/user/${user_id}/add
user/${user_id}/state
```

These Topics can serve different communication purposes:

- **One-to-one messaging:** A user subscribes to their own inbox Topic to receive messages. A sender publishes a message to the recipient's inbox Topic.
- **Group messaging:** Users subscribe to a group's inbox Topic after joining the group. Messages published to that Topic are delivered to its subscribers.
- **Friend requests:** A client publishes a request to the recipient's `req` Topic and subscribes to its own `req` Topic to receive incoming requests.
- **Request responses:** A client subscribes to its own `resp` Topic to receive responses to friend requests.
- **User status:** Clients subscribe to the relevant user status Topics to receive online or offline updates.

This Topic structure separates message delivery, requests, responses, and user status into distinct communication channels.

## MQTT Topic Design Best Practices

A well-designed Topic hierarchy makes an MQTT system easier to maintain, scale, and operate. Consider the following practices when designing Topics for IoT applications.

### 1. Use a Clear and Consistent Hierarchy

Organize Topic levels around meaningful attributes, such as application, device, location, and data type.

For example:

```
factory/line1/device01/temperature
```

A consistent hierarchy makes it easier to understand message destinations and create subscription filters for different parts of the system.

### 2. Avoid Unnecessary Topic Levels

Use only the levels needed to represent your application's data structure and routing requirements.

For example:

```
my-home/room1/data
```

may be more practical than:

```
my/home/room1/data
```

Unnecessary levels make Topic Filters more complex and can increase the effort required to manage subscriptions.

### 3. Avoid Broad Wildcard Subscriptions When Possible

Although `#` is convenient, subscribing to an overly broad Topic hierarchy can result in a client receiving far more messages than it needs.

For example, subscribing to `#` may expose an application to messages from unrelated devices and services. Use the narrowest Topic Filter that meets the application's requirements.

### 4. Choose Topic Levels to Support Subscription Patterns

Think about how applications will subscribe to Topics when designing the hierarchy.

For example, if subscribers need to receive all messages from a specific device, placing the device identifier closer to the root can make subscriptions more straightforward:

```
device/00000001/command/#
```

This may be more convenient than:

```
device/command/00000001/#
```

The best structure depends on the subscription patterns and routing requirements of the application.

### 5. Use Consistent Naming Conventions

Use consistent capitalization and separators across your Topic hierarchy. Avoid spaces and non-ASCII characters when possible to improve readability and interoperability across different development environments.

For example, use `_`, `-`, or camel case to separate words within a Topic level:

```
factory/production_line/device01
factory/production-line/device01
factory/productionLine/device01
```

Choose one convention and apply it consistently throughout the system.

### 6. Keep Topic Names Practical

Long Topic Names and excessive hierarchy levels can increase message overhead and make Topic management more complicated.

Keep Topic Names concise while preserving the information needed for routing and subscription management.

In some cases, it may be more efficient to include certain attributes in the message payload rather than creating additional Topic levels. The right balance depends on whether those attributes are needed for message routing or only for application-level processing.

## MQTT Topics FAQ

### What Is the Difference Between an MQTT Topic and a Topic Filter?

An MQTT Topic is the destination name used by publishers when sending messages. A Topic Filter is used by subscribers to specify which Topics they want to receive.

A Topic Filter can include wildcards such as `+` and `#` to match multiple Topic Names. Publishers must always use a specific Topic Name without wildcards.

### How Do MQTT Wildcards Work?

MQTT supports two wildcard characters:

- `+` matches exactly one Topic level.
- `#` matches zero or more Topic levels and must appear at the end of the Topic Filter.

Both wildcards can only be used in subscriptions, not in published Topic Names.

### How Should I Design MQTT Topics for IoT Applications?

Start with a clear hierarchy based on the application's structure, such as device identity, location, and data type. Consider how subscribers will use Topic Filters, avoid unnecessary levels, and keep naming conventions consistent.

You should also avoid overly broad wildcard subscriptions and keep Topic Names concise.

### What Is the Maximum Length of an MQTT Topic?

According to the MQTT specification, a Topic Name must not exceed 65,535 bytes when encoded as UTF-8. In practice, shorter Topic Names are generally preferable because they reduce message overhead.

The number of Topic levels is not defined by a fixed limit in the MQTT specification, but excessively deep hierarchies can make Topic management and subscription design more complicated.

### Is There a Limit to the Number of MQTT Topics?

The MQTT specification does not define a fixed maximum number of Topics that a Broker can support. The actual limit depends on the Broker implementation, its configuration, and available system resources.

For example, EMQX does not impose a fixed default limit on the number of Topics, but each additional Topic consumes resources. System capacity and workload characteristics should therefore be considered when designing a large-scale Topic hierarchy.

### Do Wildcard Subscriptions Affect MQTT Performance?

Wildcard subscriptions can require additional Topic-matching work compared with exact Topic subscriptions. However, the actual performance impact depends on the Broker implementation, Topic hierarchy, subscription patterns, and message throughput.

In some cases, wildcard subscriptions are the most practical way to organize message delivery. Rather than avoiding them entirely, design Topic Filters carefully and avoid subscribing to broader Topic hierarchies than necessary.

For example, if an application needs data from several related Topics:

```
device/device01/stream1/foo
device/device01/stream1/bar
```

it could subscribe to:

```
device/device01/stream1/#
```

Alternatively, if `foo` and `bar` represent data fields rather than distinct message destinations, they could be included in the message payload, allowing the application to subscribe to a single Topic:

```
device/device01/stream1
```

The better approach depends on whether the data needs to be routed independently.

### What Happens When Multiple Subscriptions Match the Same Message?

A client may subscribe to multiple Topic Filters that match the same published Topic.

For example, a client subscribes to both:

```
#
test
```

When a message is published to `test`, both subscriptions match.

The delivery behavior depends on the MQTT Broker's implementation and protocol version. EMQX delivers a message for each matching subscription, so the client may receive duplicate messages.

MQTT 5.0 subscription identifiers can help clients identify which subscription a delivery corresponds to, making it easier to distinguish messages received through overlapping subscriptions.

### Can I Subscribe to the Same Topic Using Both Shared and Normal Subscriptions?

Yes. A client can have both a normal subscription and a shared subscription that match the same published Topic.

However, this can result in multiple deliveries: one through the normal subscription and another through the shared subscription group. Consider whether both delivery paths are necessary before using them together.

## Summary

MQTT Topics provide the addressing structure for message routing, while wildcard subscriptions allow clients to receive messages across multiple Topics without creating individual subscriptions for each one.

Understanding how Topic hierarchies, `+` and `#` wildcards, and special Topics work helps developers design clearer and more manageable MQTT communication. By aligning Topic structures with application requirements and subscription patterns, you can build IoT messaging systems that are easier to scale and maintain.

For more practical MQTT development guidance, explore the other articles in our [MQTT Guide](https://www.emqx.com/en/blog/category/mqtt-guide).

**Next:** [**Introduction to MQTT Clean Start and Session Expiry Interval**](https://www.emqx.com/en/blog/mqtt5-new-feature-clean-start-and-session-expiry-interval)

Learn how MQTT 5.0 manages client sessions, preserves subscription states across disconnections, and controls how long session data is retained.

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
