This page attempts to document the features that various MQTT servers (brokers) support. This is specific to their MQTT support. Many of these servers have much wider capabilities beyond just MQTT.

# Capabilities

|Server|QoS 0|QoS 1|QoS 2|auth|[Bridge](bridge_protocol)|[$SYS](conventions#$sys)|SSL|[Dynamic topics](are_topics_dynamic)|cluster|websockets|plugin system|Mqtt 5 support|Active development|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|[Aedes](https://github.com/moscajs/aedes)|✔|✔|✔|Username/Password|**rm**|✔|✔|✔|✔|✔|✔|✘|✔|
|[AWS IoT Services](https://aws.amazon.com/en/iot/)|✔|✔|✔|Client certificates|?|✘|✔|§|✔|✔|✘|✘|✔|
|[Apache ActiveMQ Artemis](http://activemq.apache.org/)|✔|✔|✔|JAAS|✘|✘|✔|✔|✔|✔|✔|✘|✔|
|[BevywiseIoTPlatform](https://www.bevywise.com/iot-platform/)|✔|✔|✔|Key based|✔|✔|✔|✔|✔|✔|**rm**|✘|✔|
|[ClearBlade](https://clearblade.com/)|✔|✔|✔|OAuth based User/Pass & Per-channel authorization|?|✔|✔|✔|✔|✔|?|✘|✔|
|[ejabberd](https://www.process-one.net/en/ejabberd)|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|
|[emitter](https://github.com/emitter-io/emitter)|✔|✘|✘|Per-channel authorization|✘|✘|✔|✔|✔|✔|✘|✘|✔|
|[EMQ X](https://www.emqx.io)|✔|✔|✔|Username/Password, JWT, LDAP, ClientID, ...|✔|✔|✔|✔|✔|✔|✔|✔|✔|
|[flespi](https://flespi.com/mqtt-broker)|✔|✔|✔|✔|✘|✘|✔|✔|✔|✔|✘|✘|✔|
|[GnatMQ / M2MQTT](https://github.com/ppatierno/gnatmq)|✔|✔|✔|Username/Password|✘|✘|✔|✔|✘|✘|✘|✘|✔|
|[HBMQTT](https://github.com/beerfactory/hbmqtt)|✔|✔|✔|Username/Password, Client certificates|✔|✔|✔|✔|✘|✔|✔|✘|✔|
|[HiveMQ](http://www.hivemq.com)|✔|✔|✔|Username/Password|✔|✔|✔|✔|✔|✔|✔|✔|✔|
|[IBM IoT MessageSight](https://www.ibm.com/downloads/cas/QXL3EAWJ)|✔|✔|✔|Username/Password|✔|✔|✔|✔|✔|✔|✔|✘|✔|
|[IBM Watson IoT Platform](https://www.ibm.com/us-en/marketplace/watson-iot-platform-message-gateway)|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|✘|✔|
|[IBM WebSphere MQ Middleware](https://www.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.pro.doc/q001020_.htm)|✔|✔|✔|Username/Password, client certificate|✔|✔|✔|✔|✔|✔|✘|✘|✔|
|[Jmqtt](https://github.com/Cicizz/jmqtt)|✔|✔|✔|Username/Password, Client certificates|✔|✔|✔|✔|✘|✔|✔|✘|✔|
|[JoramMQ](http://mqtt.jorammq.com)|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|✘|✘|
|[Mongoose](https://github.com/cesanta/mongoose)|✔|✔|✔|✔|✔|✘|✔|✔|✘|✔|✔|✘|✔|
|[moquette](https://github.com/andsel/moquette)|✔|✔|✔|?|✔|✘|✔|✔|**rm**|✔|✘|✘|✔|
|[mosca](https://github.com/moscajs/mosca)|✔|✔|✘|✔|✘|✘|✔|✔|✘|✔|✘|✘|✘|
|[mosquitto](https://mosquitto.org/)|✔|✔|✔|✔|✔|✔|✔|✔|§|✔|✔|✔|✔|
|[MQTT.js](https://github.com/mqttjs/MQTT.js)|✔|✔|✔|§|✘|✘|✔|✔|✘|✔|✘|✘|✔|
|[MQTTnet](https://github.com/chkr1011/MQTTnet)|✔|✔|✔|§|§|§|✔|✔|§|§|§|**rm**|✔|
|[MqttWk](https://github.com/Wizzercn/MqttWk)|✔|✔|✔|✔|✔|?|✔|✔|✔|✔|✘|✘|✔|
|[RabbitMQ](http://www.rabbitmq.com/blog/2012/09/12/mqtt-adapter/)|✔|✔|✘|SASL|✘|✘|✔|✔|✔|✔|✔|✘|✔|
|[Software AG Universal Messaging](https://www.softwareag.com/de/products/az/universal_messaging/default.html)|✔|✔|✔|✔|§|✘|✔|✔|§|**rm**|✘|✘|✔|
|[Solace](http://dev.solacesystems.com/tech)|✔|✔|✘|Basic, client certificate, Kerberos|§|✔|✔|✔|✔|✔|✘|✘|✔|
|[SwiftMQ](http://www.swiftmq.com/landing/router/index.html)|✔|✔|✔|✔|✔|✘|✔|✔|✔|✘|✔|✘|✔|
|[TraferoTstack](https://github.com/trafero/tstack)|✔|✔|✔|✔|✘|✘|✔|✔|✘|✘|✘|✘|✘|
|[VerneMQ](https://vernemq.com/)|✔|✔|✔|Username/Password|✔|✔|✔|✔|✔|✔|✔|✔|✔|
|[Waterstream](https://waterstream.io/)|✔|✔|✔|Username/Password, SSL client certificates|✔|✘|✔|✔|✔|✔|✘|**rm**|✔|
|[mmqtt](https://github.com/MrHKing/mmqtt)|✔|✔|✔|✔|✔|✔|✔|✔|✔|✔|§|✘|✔|
# Keys
* ✔ means: Supported
* ✘ means: Not supported
* ? means: Unknown
* § means: See limitations
* **rm** means: Roadmap (planned)

# Deprecated or discontinued software / services
* [2lemetry](http://2lemetry.com/platform/) was secretly bought by Amazon AWS, see [the techcrunch article](https://techcrunch.com/2015/03/12/amazon-has-quietly-acquired-2lemetry-to-build-out-its-internet-of-things-strategy/?guccounter=1).
* [Apache ActiveMQ Apollo](https://github.com/apache/activemq-apollo) is discontinued, see [this link](http://activemq.2283324.n4.nabble.com/Is-Apollo-Support-Cluster-Deployment-td4699916.html).
* [JoramMQ](http://mqtt.jorammq.com) seems to be discontinued.
* [IBM IoT Message gateway](https://developer.ibm.com/iotplatform/messagegateway/) is now [IBM Watson IoT Platform](https://www.ibm.com/us-en/marketplace/watson-iot-platform-message-gateway).
* [mosca](https://github.com/moscajs/mosca) is discontinued.
* RSMB is now [Software AG Universal Messaging](https://www.softwareag.com/de/products/az/universal_messaging/default.html). However, the documentation is very bad.
* [TraferoTstack](https://github.com/trafero/tstack) is not updated since 2017, so not really maintained.

# Limitations
* [AWS IoT Services](https://aws.amazon.com/en/iot/) reserves some topics starting with `$`.
* [ClearBlade](https://clearblade.com/) reserves some topics starting with `$`.
* [mosquitto](https://mosquitto.org/) clustering is achieved on backend level (redis, amqp, etc).
* [MQTT.js](https://github.com/mqttjs/MQTT.js) will accept connections with username and password supplied, but does not actually authenticate the connection.
* [Software AG Universal Messaging](https://www.softwareag.com/de/products/az/universal_messaging/default.html) provides Active/Active clustering (over a proprietary protocol) and bridging (over a proprietary protocol).
* [Solace](http://dev.solacesystems.com/tech) does provide a proprietary bridge solution between brokers.
* [MQTTnet](https://github.com/chkr1011/MQTTnet) provides a client and server implementation. All features can be extended as desired (or left away). This targets mainly .Net developers to build their custom server and client implementations. However, the standard has already a lot of functionality available.

# Potential columns to add
* Last will support
* Additional protocols support (WMQ, AMQP, MQTTs, etc)

_This is in need of expanding. Please add known information about known brokers to this table and include any known limitations, too._

For a broker comparison (Although its outdated for sure now), see also https://github.com/mqtt/mqtt.github.io/issues/37 and the attached PDF file.