[toc]
***

MQTT 是如何工作的？- MQTT 是一个消息协议，即它设计用于传输消息，使用发布和订阅模型。

该模型支持发送消息给0,1或多个客户端。

一个有用的类比是电视机或收音机。

tv 广播公司使用特定的频道广播tv程序，观众调整到该频道查看广播。

广播公司和观众之间没有直接连接。

在 MQTT 中，发布者发布关于某个主题的消息，订阅者必须订阅该主题以查看消息。

MQTT 需要使用一个服务器(Broker), 如下图所示：

```mermaid
---
title: MQTT 发布订阅模型
---
flowchart LR
    客户端1 -->|发布消息| Broker
    Broker -->|消息发送给订阅者| 客户端2
    Broker -->|消息发送给订阅者| 客户端3
```

**注意事项**

1. 客户端没有像邮件系统一样的地址，消息也不会发给客户端

2. 消息发布到代理的某个主题

3. mqtt 代理的工作是基于主题过滤消息，然后分发消息给订阅者。

4. 客户端可以通过在同一个代理上订阅某个主题的消息

5. 发布者和订阅者之间没有直接连接

6. 所有客户端都能发布(广播)和订阅(接收)

7. mqtt 代理通常不保存消息

# mqtt 的介绍视频

# mqtt 客户端-代理连接

mqtt 使用 tcp/ip 连接到代理。

tcp 是一个面向连接的协议，具有错误纠正功能，能保证包按序到达。

你可以将 tcp/ip 连接视为类似电话连接，一旦连接建立后，你可以通过它通话，直到一方挂断连接。

大多数 mqtt 客户端会连接到代理并保持连接，即使他们不发送数据。

代理使用 **连接确认消息** 来确认连接。

**除非你已经连接，否则你不能发布和订阅**

## mqtt 消息流
```mermaid
---
title: MQTT 消息流
---
sequenceDiagram
    participant MQTT Client
    participant MQTT Broker

    MQTT Client->>MQTT Broker: Connect
    MQTT Broker-->>MQTT Client: CONNACK

    MQTT Client->>MQTT Broker: Subscribe
    MQTT Broker-->>MQTT Client: SUBACK

    MQTT Client->>MQTT Broker: Publish
    MQTT Broker-->>MQTT Client: PUBACK
```
**注意** mqtt 是一个命令-响应协议，每个命令会被响应。除非你已经连接，否则你不能发布和订阅

mqtt 客户端发布一个 keepalive 消息，通常间隔是 60s, 告诉代理：客户端仍然连接。

# 客户端名称或ID

所有客户端都需要有一个名称或者 ID

mqtt 代理使用客户端名称来跟踪订阅等。

**客户端名称必须唯一**

如果你尝试以相同的名称连接到 mqtt 代理，那么具有同名称的客户端的连接会被删除。

因为大多数客户端会在断连时尝试重连，这会导致断开连接和连接的循环。

下图显示了以相同的名称连接到代理时发生的事情。

# 干净会话

mqtt 客户端默认跟代理建立干净会话。

**干净会话(clean sesssion)** 是这样的一种会话：当代理断开连接时，它不需要记住有关客户端的任何信息。

对于非干净会话，代理会记住客户端订阅，并可能为客户端保留未传递的消息。这取决于订阅主题时使用的**服务质量(qos)**,以及发布到这些主题时使用的服务质量。
[理解干净会话]](https://youtu.be/DwZokX7zcXE)

# 最后的遗属消息

最后的遗属的想法是通知订阅者发布者不可用当网络中断不可用时。

最后的遗属消息由发布者客户端设置，并且是基于主题设置的，这意味着每个主题有自己的最后遗属消息。

这意味着每个主题都可以有自己的最后遗嘱消息与之关联。

消息存储在代理，发送给任何订阅了该主题的客户端，如果连接失败的话。

注意：如果发布者正常断开连接，最后的遗属不会发送。

实际的遗属消息包含在连接请求消息中。

参考 [使用 Python 的 Last Will and Testament 示例](http://www.steves-internet-guide.com/mqtt-last-will-example/)

# python 客户端示例

本教程将带您使用 Paho MQTT 客户端创建客户端连接。

[Working with Client Connections](http://www.steves-internet-guide.com/client-connections-python-mqtt/)

接下来：

[mqtt 主题结构](http://www.steves-internet-guide.com/understanding-mqtt-topics/)

# 资料

- [理解mqtt协议包结构](http://www.steves-internet-guide.com/mqtt-protocol-messages-overview/)

- [mqtt 和 websocket](http://www.steves-internet-guide.com/mqtt-websockets/)

# 参考

[mqtt-works](http://www.steves-internet-guide.com/mqtt-works/)


```cpp
#include <iostream>
#include <string>

template<class T>
T my_sum(T t)
{
    return t;
}

template<class T, typename... Args>
auto my_sum(T t, Args&&... args)
{
    return t + my_sum(args...);
}


int main() {
    std::cout << my_sum(10) << "\n";
    std::cout << my_sum(1,2,3,4,5) << "\n";
}

c++17 定义了4中折叠形式：

1. 一元右折叠
    (pack op ...)
2. 一元左折叠
    (... op pack)
3. 二元右折叠
    (pack op ... op init)
4. 二元左折叠
    (init op ... op pack)
```
