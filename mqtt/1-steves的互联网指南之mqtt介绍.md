[toc]
***

# 什么是 MQTT ?

MQTT 是一个轻量级的**发布/订阅**消息协议，专门设计用于低带宽环境中的M2M(machine to machine)遥测。

它在 1999 年由 IBM 的 Andy Stanford-Clark 和 Arlen Nipper 设计，用于通过卫星连接石油管线遥测系统。

它最开始是一个专有协议，在2010年免费发布，在 2014 年称为 OASIS 标准。

MQTT 代表 MQ telemetry tansport, 最开始被称为 message queuing telemetry transport

MQTT 正快速成为 IoT 部署的主要协议之一。

# MQTT 版本

- MQTT v3.1.0 - 

- MQTT v3.1.1 - 常用

- MQTT v5 - 当前受限使用

最初的 MQTT 在 1999 年设计，并且使用了很多年，是设计用于 TCP/IP 网络。

MQTT v3.1.1 是一个常用的版本。

v3.1.1 跟 v3.1.0 之间的差异很小，[这里](Differences-between-3.1.0-and-3.1.1) 讲了他们之间的差异

- [MQTT v3.1 规范]()

- [MQTT协议数据包结构](http://www.steves-internet-guide.com/mqtt-protocol-messages-overview/)

- [MQTT v5 规范](https://www.oasis-open.org/news/announcements/mqtt-v5-0-is-an-approved-oasis-committee-specification) 在 2018 年通过，其新特性[mqttv5](http://www.steves-internet-guide.com/mqttv5/), [Differences-between-3.1.1-and-5.0](https://github.com/mqtt/mqtt.org/wiki/Differences-between-3.1.1-and-5.0)

# MQTT 版本5 支持说明

从 1.6 开始， mosquitto broker 除了支持 MQTT v3.1.1 还支持 MQTT v5.

你可以继续使用旧版本 3.1.1客户端跟最新的 broker

Paho Python 客户端 v1.5 支持 v5

# MQTT SN 说明

MQTT-SN 是 MQTT for Sensor Networks（面向传感器网络的 MQTT 协议）的缩写，是在标准 MQTT 协议基础上优化的轻量级通信协议，专为低带宽、低功耗的物联网传感器设备设计，常用于智能家居、工业监测等场景。

MQTT-SN 在 2013 年指定，旨在在 UDP, ZigBee 和其他传输协议上工作。

MQTT-SN 现在并不流行，其规范很多年没有变化了，但是我预计随着物联网的部署，这种情况会改变。更多

# MQTT 客户端

因为 MQTT 客户端没有地址，例如：邮箱地址，电话号码，等等。因此，你无需给他赋一个地址。

对于 MQTT v3.1.1, 对于主要的操作系统: linux, windows, max, 几乎所有的编程语言，都有可用的客户端软件。

- [Paho Pythong client](http://www.steves-internet-guide.com/into-mqtt-python-client/)

- [Node.js MQTT client-开始指南](http://www.steves-internet-guide.com/using-node-mqtt-client/)

- [JavaScript Websockets client](http://steves-internet-guide.com/using-javascript-mqtt-client-websockets/)

- [c++ client with Arduino](http://www.steves-internet-guide.com/using-arduino-pubsub-mqtt-client/)

Paho client v1.5.1 支持 MQTTv5, [客户端比较表和下载](https://eclipse.dev/paho/index.html?page=downloads.php)

作者使用的是一个 python client [gmqtt](https://github.com/wialon/gmqtt) 支持 v5

# MQTT 代理或服务器

**注意：**
最开始的术语是 broker, 但是现在标准化为了 server, 你会看到两个术语都在使用。

## 术语含义：

**Broker** 在 MQTT 协议中译为 “代理（器）”，是协议架构的核心组件，主要功能是接收设备（客户端）发送的消息，根据消息主题（Topic）进行路由，再将消息转发给订阅了对应主题的其他客户端，起到 “消息中转站” 的作用。

**Server** 即 “服务器”，在物联网场景中，MQTT 代理通常以服务器形式部署（可是物理服务器、云服务器或嵌入式服务器），因此二者常被结合提及，指代实现 MQTT 消息转发与管理功能的服务节点。

## 应用场景

常见的 MQTT 代理 / 服务器软件包括 Eclipse Mosquitto、EMQX、Apache ActiveMQ 等，广泛用于智能家居（如设备间状态同步）、工业物联网（如传感器数据汇聚与分发）、远程监控（如设备指令下发）等场景。更多详情参考: [mqtt-sn](http://www.steves-internet-guide.com/mqtt-sn/)

有很多 MQTT broker 可用，有免费的自托管 broker, 其中最流行的是 [Mosquitto](https://mosquitto.org/), 最流行的商业版本是 [HiveMQ](https://www.hivemq.com/)

Mosquitto 是一个免费开源的 MQTT Broker, 它能运行在 Linux 和 windows 上。

Mosquitto 还推出了专业版（Pro）MQTT 代理，该版本由其开发公司 Cedalo 提供，支持两种部署方式：自托管和云托管。

[Eclipse](https://iot.eclipse.org/projects/getting-started/) 提供了免费的公共 MQTT Broker 和 coap 服务器，你也可以将其用于测试。

**【技术属于与背景】**

Eclipse 提供了免费的公共 MQTT 代理和 COAP 服务器，你也可以将其用于测试。

- **Eclipse**：此处指 Eclipse 基金会（Eclipse Foundation），是全球知名的开源软件组织，主导开发了众多开源技术项目（如 Java 开发工具 Eclipse IDE、物联网协议相关框架等），其提供的公共服务器多为方便开发者测试技术而搭建。

- **public MQTT broker**：“公共 MQTT 代理”，区别于需自行部署的“自托管代理”，这类代理由第三方（如 Eclipse）公开提供，开发者无需搭建服务器即可直接连接，常用于初期功能测试、原型开发，但因面向公众共享，安全性和稳定性通常不满足生产环境需求。

- **COAP server**：“COAP 服务器”，COAP（Constrained Application Protocol，受限应用协议）是专为物联网设备（尤其是资源受限的设备，如传感器、嵌入式设备）设计的轻量级网络协议，功能类似 HTTP 但更节省带宽和硬件资源，常与 MQTT 一同用于物联网数据传输场景，COAP 服务器则是处理该协议通信的服务端程序。

如需查看部署选项列表，请查看 [MQTT Brokers and Servers](http://www.steves-internet-guide.com/mqtt-hosting-brokers-and-servers/), 查看 [Mosquitto 详情](http://www.steves-internet-guide.com/mosquitto-broker/)

# 基于 websocket 的 MQTT

websockets 允许你直接接收 MQTT 数据到浏览器。

这很重要，因为浏览器可以成为显式 MQTT 数据的事实接口。

web 浏览器的 MQTT websocket 支持由 js MQTT 客户端提供。参考 [在 websocket 上使用 mqtt](http://www.steves-internet-guide.com/mqtt-websockets/)

## 技术术语

1.  **Websockets（WebSocket）**：全称为“WebSocket 协议”，是一种在单个 TCP 连接上实现全双工（双向同时通信）的网络通信协议。区别于传统 HTTP 协议“请求-响应”的单向通信模式，WebSocket 能让浏览器与服务器保持长期连接，实时收发数据，非常适合 MQTT 这类需持续传输实时数据（如物联网设备状态、传感器数据）的场景。

2.  **de-facto interface**：“实际标准界面”，指虽未通过官方或行业组织正式制定，但在实际应用中被广泛认可和采用、成为事实通用方案的界面。此处强调浏览器凭借其普适性（无需额外安装客户端软件），大概率会成为用户查看 MQTT 数据（如设备监控面板、实时数据报表）的主流载体。

3.  **Javascript MQTT Client**：“JavaScript MQTT 客户端”，是基于 JavaScript 语言开发的 MQTT 客户端库（如 `mqtt.js` 等主流库）。由于网页浏览器的运行环境仅支持 JavaScript 及相关 Web 标准，无法直接解析原生 MQTT 协议，这类客户端库的核心作用是：将 MQTT 协议数据封装为 WebSocket 可传输的格式，实现浏览器与 MQTT 代理（Broker）之间的通信，从而让网页能接收和处理 MQTT 数据。

# MQTT 安全

MQTT 支持多种认证和数据安全机制。这些机制在 MQTT broker 上配置，是否遵循这些机制，则取决于客户端。

Broker 仅负责 “制定规则” 和 “验证规则”（如拒绝未通过认证的客户端连接），而客户端需主动 “遵守规则”（如在连接时携带正确的用户名密码、使用加密协议连接、仅操作自身有权限的主题）。若客户端未遵循（如使用明文连接、尝试订阅无权限的主题），Broker 会直接拒绝其请求或断开连接。

[MQTT 安全机制介绍](http://www.steves-internet-guide.com/mqtt-security-mechanisms/)

# MQTT 课程

[Step by step guide to MQTT 3.1.1 –MQTT Basics for Beginners Course](http://www.steves-internet-guide.com/mqtt-basics-course/)

# 常见问题

## MQTT 通常使用什么端口？

结合 MQTT 的应用场景，其**通常使用的端口**需根据连接方式(tcp/websoket)和安全性(是否加密)范围以下四类，具体对应关系及说明如下：

| 端口号 | 协议类型               | 加密状态 | 适用场景                                                                 |
|--------|------------------------|----------|--------------------------------------------------------------------------|
| 1883   | MQTT（基于TCP）        | 未加密   | MQTT协议的默认端口，用于设备（如传感器、嵌入式设备）与代理（Broker）的普通TCP连接，适用于内部网络等对安全性要求较低的场景。 |
| 8883   | MQTTs（基于TCP+TLS/SSL）| 加密     | MQTT加密连接的默认端口，通过TLS/SSL协议保障数据传输安全，适用于公网通信或需保护消息隐私的场景（如金融、医疗数据传输）。 |
| 1884   | MQTT over WebSocket    | 未加密   | 用于浏览器端（通过JavaScript MQTT客户端）与Broker的WebSocket连接，协议标识为`ws://`，适用于Web端实时展示MQTT数据的测试或内部场景。 |
| 8884   | MQTT over WebSocket    | 加密     | WebSocket加密连接的常用端口，协议标识为`wss://`，确保浏览器与Broker间的通信安全，适用于公网环境下的Web端MQTT应用（如在线设备监控平台）。 |


### 补充说明：

- 上述端口为**行业通用标准端口**，但**并非强制固定**——实际部署时可根据需求修改（需在MQTT代理和客户端的配置中同步指定自定义端口）。

- 端口的“加密/未加密”属性是关键区分：未加密端口（1883、8083）配置简单但数据以明文传输，存在被窃取或篡改的风险；加密端口（8883、8084）需配置TLS/SSL证书，安全性更高，是生产环境的首选。

- 公共MQTT代理（如Eclipse公共服务器）通常会同时开放这四类标准端口，方便开发者根据测试场景快速选择连接方式。

## MQTT 使用什么协议？

标准版本使用 tcp/ip

## 多个客户端可以发布相同的主题吗？

是的

## 是否知道发布消息的客户端身份？

默认不知道，除非客户端在主题或负载中包含了身份信息。

## 如果发布的信息没有人订阅回发生什么？

他们会被代理丢弃。

## 我如何找到哪些主题已经发布过？

这并非易事，因为代理（Broker）通常不会保存已发布主题的列表，毕竟这些主题并非永久性的。

## 我可以订阅没有任何客户端在发布消息的主题吗？

是的

## 消息存储在服务器吗？

是的，但是是临时的。一旦消息发送给了所有的订阅者，他们会被丢弃。但是，看下一个问题:

## 什么是保留消息？

当你发布一条消息，你可以让服务器存储最后一条发布的消息。这个消息会成为新的订阅者看到的第一条消息。 MQTT 只保留一条消息。见 [理解保留消息](http://www.steves-internet-guide.com/mqtt-retained-messages-example/)

## MQTT 和 Python

Python 是学习 MQTT 的好选择，因为它很容易使用和易于获得。见 [使用 Paho python mqtt client](http://www.steves-internet-guide.com/into-mqtt-python-client/)

## MQTT 和 Node-Red

若你不想进行编程开发，Node-RED 是一款基于 “流”（Flow）的工具，能让你轻松创建 MQTT 相关项目。想要入门，可查看我另一个网站上的[《Node-RED 初学者指南》](https://stevesnoderedguide.com/)

## 其他 MQTT 教程

[这里有一个 mqtt 教程列表](http://www.steves-internet-guide.com/category/mqtt/)

## MQTT 测验

[mqtt 基础测试](steves-internet-guide.com/mqtt-quizzes)

## MQTT vs http

如果你在思考 mqtt 是否是你项目的最好选择，下面有一些我呢张比较了 mqtt 和 http:

- [物联网协议之争：http vs websokets vs mqtt](https://www.linkedin.cn/incareer/pulse/internet-things-http-vs-websockets-mqtt-ronak-singh-cspo/)

- [mqtt vs http: 哪一个更适合物联网](https://medium.com/mqtt-buddy/mqtt-vs-http-which-one-is-the-best-for-iot-c868169b3105)

- [http vs mqtt: 性能测试](https://flespi.com/blog/http-vs-mqtt-performance-tests)

- [mqtt 和 http: 两种物联网协议的比较-内容存在错误，但是图表有用](https://iotdunia.com/mqtt-and-http/)


# 真实世界的 MQTT 部署示例

观察特定技术在实际中的应用即有用又有趣。以下是我遇到的一些例子：

- [福来特农场（Freight Farms）与 MQTT 的应用](https://www.heroku.com/blog/freight-farms-on-heroku/)

- [基于 MQTT 的 IP 探测集群（IP Pinger Swarm）](https://plumbery.readthedocs.io/en/latest/tutorial.mqtt.pinger.swarm.html)

- [如何使用 MQTT——Mosquitto 官方网站（Mosquitto.org）指南](https://mosquitto.org/blog/2012/01/do-you-use-mqtt/)

- [Owntracks—— 基于 MQTT 的位置追踪应用](https://owntracks.org/booklet/guide/whathow/)

# 参考

[mqtt指南](http://www.steves-internet-guide.com/mqtt/)
