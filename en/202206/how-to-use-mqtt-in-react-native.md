React Native is Facebook’s open-source cross-platform mobile application development framework, a derivative of React for the native mobile application platform, which supports both iOS and Android platforms. React Native uses Javascript, similar to HTML JSX, and CSS to develop mobile applications, allowing technical staff familiar with web front-end development to start working on mobile application development with a minimal learning curve. React Native also offers performance and experience close to that of native applications.

[MQTT](https://mqtt.org/) is a **lightweight IoT messaging protocol** based on a publish/subscribe model that enables stable transmission over severely constrained hardware devices and low-bandwidth, high-latency networks. With its easy implementation, QoS support, and small message size, it has been widely used in the IoT industry.

This article focuses on the use of MQTT in React Native projects to connect, subscribe and unsubscribe, and send and receive messages from clients to [MQTT brokers](https://www.emqx.com/en/blog/the-ultimate-guide-to-mqtt-broker-comparison).

> Learn more: [How to use MQTT on Android](https://www.emqx.com/en/blog/android-connects-mqtt-using-kotlin).

## Create a New React Native Project

Here is an example of creating a project named, RNMQTTDemo, in the macOS development environment and iOS application platform. Refer to [Setting up the development environment](https://reactnative.dev/docs/environment-setup) for details.

After the project is created, execute the following commands to install the required dependencies in the project root environment.

```
npm install @react-native-async-storage/async-storage @rneui/base @rneui/themed
```

## Install the MQTT Client Module

```
npm install react_native_mqtt
```

react_native_mqtt is an [MQTT client](https://www.emqx.com/en/blog/mqtt-client-tools) module used for the React Native project, which supports iOS and Android.

## How to Use MQTT Client Module

**Connecting to an MQTT Server**

We use the [free public MQTT server](https://www.emqx.com/en/mqtt/public-mqtt5-broker) provided by EMQ, which is based on the [MQTT cloud](https://www.emqx.com/en/cloud) of EMQX. The server access information is as follows:

- Broker: `broker.emqx.io`
- TCP Port: **1883**
- Websocket Port: **8083**

<section
  class="promotion-pdf"
  style="border-radius: 16px; background: linear-gradient(102deg, #edf6ff 1.81%, #eff2ff 97.99%); padding: 32px 48px;"
>
  <div style="flex-shrink: 0;">
    <img loading="lazy" src="https://assets.emqx.com/images/b4cff1e553053873a87c4fa8713b99bc.png" alt="Open Manufacturing Hub" width="160" height="226">
  </div>
  <div>
    <div class="promotion-pdf__title" style="
    line-height: 1.2;
">
      A Practical Guide to MQTT Broker Selection
    </div>
    <div class="promotion-pdf__desc">
      Download this practical guide and learn what to consider when choosing an MQTT broker.
    </div>
    <a href="https://www.emqx.com/en/resources/a-practical-guide-to-mqtt-broker-selection?utm_campaign=embedded-a-practical-guide-to-mqtt-broker-selection&from=blog-how-to-use-mqtt-in-react-native" class="button is-gradient">Get the eBook →</a>
  </div>
</section>


**Create a client instance**

```
init({
  size: 10000,
  storageBackend: AsyncStorage,
  defaultExpires: 1000 * 3600 * 24,
  enableCache: true,
  sync : {}
});
const options = {
  host: 'broker.emqx.io',
  port: 8083,
  path: '/testTopic',
  id: 'id_' + parseInt(Math.random()*100000)
};
// broker.emqx.io gives each username its own topic space. Use this
// username in every client that should exchange messages with this one.
const username =
  'emqx-' + Array.from({ length: 16 }, () => Math.floor(Math.random() * 16).toString(16)).join('');
console.log(`Username: ${username}`);
client = new Paho.MQTT.Client(options.host, options.port, options.path);
```

### Connect to the MQTT server

```
  connect = () => {
    this.setState(
      { status: 'isFetching' },
      () => {
        client.connect({
          onSuccess: this.onConnect,
          userName: username,
          useSSL: false,
          timeout: 3,
          onFailure: this.onFailure
        });
      }
    );
  }
```

### Subscribe

```
  subscribeTopic = () => {
    this.setState(
      { subscribedTopic: this.state.topic },
      () => {
        client.subscribe(this.state.subscribedTopic, { qos: 0 });
      }
    );
  }
```

### Publish

```
  sendMessage = () =>{
    var message = new Paho.MQTT.Message(options.id + ':' + this.state.message);
    message.destinationName = this.state.subscribedTopic;
    client.send(message);
  }
```

### Unsubscribe

```
  unSubscribeTopic = () => {
    client.unsubscribe(this.state.subscribedTopic);
    this.setState({ subscribedTopic: '' });
  }
```

### Running the project

The complete RNMQTTDemo project is located at: [https://github.com/emqx/MQTT-Client-Examples/tree/master/mqtt-client-React-Native](https://github.com/emqx/MQTT-Client-Examples/tree/master/mqtt-client-React-Native)

In the project root environment, create two new terminal windows, and execute the following commands:

```
npx react-native start
npx react-native run-ios
```

After that you will see the application run in the iOS emulator, where the client ID is displayed at the top, as follows:

![MQTT React Native](https://assets.emqx.com/images/bbdb1456750727915df96cb60d4f4d0a.png)

## MQTT Connection Test

We will use the [MQTT 5.0 client tool - MQTTX](https://mqttx.app) to perform the relevant tests. Create a connection named react-native-demo, set **Username** to the username that the app prints to the console when it starts, so that MQTTX and the app share one topic space on broker.emqx.io, use the default values for all other configuration items, click the connect button, and add a subscription with the topic name, `testTopic`, after a successful connection, as follows:

![MQTT Client - MQTTX](https://assets.emqx.com/images/b5953d65971448432bd25f305b410fb3.png)

### Connect

Click the CONNECT button in the APP, and the interface will be displayed as below. After a successful connection, the content of the ClientID line at the top will turn green, indicating that the MQTT server has been successfully connected.

![React Native connect MQTT](https://assets.emqx.com/images/1dc2b1675ae2a035048a9412600b0f97.png)

### Subscribe

Enter the topic you want to subscribe to. Here, we take testTopic as an example. Then, click the SUBSCRIBE button. The interface after subscription will be displayed, as follows:

![React Native MQTT subscribe](https://assets.emqx.com/images/01f7c6408f82dd04dcbdba47d3614c33.png)

### Publish

Enter the content of the message to be published, click the PUBLISH button after the input is finished, and the messages received under the present subscribed topic will be listed at the bottom, among which the message with a black background is sent by the present client. The ID of the present client is id_67485, and the interface is shown, as follows:

![React Native MQTT publish](https://assets.emqx.com/images/20159b246e15ba5ef5a2b24fa85f75e0.png)

At the same time, under the react-native-demo connection of MQTTX, we will also publish some messages to the `testTopic` topic. The messages published by client ID id_67458 to the topic can also be seen, which is displayed, as follows:

![MQTT Client - MQTTX](https://assets.emqx.com/images/8be70d496c3332a2481dde78a9962087.png)

### Unsubscribe

Click the UNSCRIBE button in the APP. Then, proceed to post a message with `{ "msg": "hello test" }` to the testTopic topic on MQTTX with the following display:

![MQTT Client - MQTTX](https://assets.emqx.com/images/d3ad89861b5683f3a9c0ca0da1354f4f.png)

After unsubscribing from the testTopic topic, no message will be received from MQTTX for this topic `{ "msg": "hello test" }`.

![React Native MQTT unsubscribe](https://assets.emqx.com/images/9dedf4b4b26b55e4c90d835741bcba07.png)

## Summary

At this point, we have finished building an MQTT app on the iOS platform using React Native, implementing features such as connecting the client to the MQTT server, subscribing to topics, sending and receiving messages, and unsubscribing.

With React Native, developers can use standard iOS platform components and develop apps that perform nearly as well as native apps. The seamless cross-platform allows teams to work faster, while simply saving changes during development, as shown by the actual results in the iOS simulator. Efficient, near-native performance, hot reloading, and broad community support make React Native the best choice for many mobile app developers. Combining React Native with [MQTT protocol](https://www.emqx.com/en/blog/the-easiest-guide-to-getting-started-with-mqtt) and MQTT cloud service, users are also able to develop various interesting and innovative apps.

Next, you can check out [The Easy-to-understand Guide to MQTT Protocol](https://www.emqx.com/en/mqtt-guide) series of articles provided by EMQ to learn about MQTT protocol features, explore more advanced applications of MQTT, and get started with MQTT application and service development.

## Resources

- [How to Use MQTT in Vue](https://www.emqx.com/en/blog/how-to-use-mqtt-in-vue)
- [How to Use MQTT in Angular](https://www.emqx.com/en/blog/how-to-use-mqtt-in-angular)
- [How to Use MQTT in Electron](https://www.emqx.com/en/blog/how-to-use-mqtt-in-electron)
- [How to Use MQTT in Node.js](https://www.emqx.com/en/blog/how-to-use-mqtt-in-nodejs)
- [Connect to MQTT Server with WebSocket](https://www.emqx.com/en/blog/connect-to-mqtt-broker-with-websocket)


<section class="promotion">
    <div>
        Try EMQX Cloud for Free
        <div class="is-size-14 is-text-normal has-text-weight-normal">A fully managed, cloud-native MQTT service</div>
    </div>
    <a href="https://accounts.emqx.com/signup?continue=https://cloud-intl.emqx.com/console/deployments/0?oper=new" class="button is-gradient px-5">Get Started →</a>
</section>
