[toc]
***

在 MQTT 中，发送消息的过程称为发布，接收消息的客户端必须订阅主题。

# MQTT 发布基础

客户端可以自由选择任何主题来发布消息。目前没有任何预留主题。但是代理可以限制对主题的访问。

一个客户端不能直接发布消息给另一个客户端，它也不知道是否有客户端收到了消息。

一个客户端只能向单个主题发布消息，不能向一组主题发布消息。但是一组订阅了相同主题的客户端都可以接收该消息。

## 发布消息的消息流和 qos

MQTT 支持3个等级的 qos: 0, 1, 2

- qos-0 : 默认，不保证消息的送达

- qos-1 : 保证消息送达，但是可能会重复

- qos-2 : 保证消息不重复的送达

任何发布的消息使用以上一种 qos, 默认是 qos-0

如果你想保证订阅者收到消息，即使他们不在线，你需要以 qos1 or qos2 发布消息。

下图显示了客户端，代理之间以不同qos的消息流：

```mermaid
sequenceDiagram
    participant Client
    participant Server/Broker

    title MQTT Message Publishing Message Flow

    %% QoS 0 - At most once %%
    Note over Client,Server/Broker: QoS 0
    Client->>Server/Broker: PUBLISH (QOS=0, DUP=0)
    Note right of Server/Broker: No Ack

    %% QoS 1 - At least once %%
    Note over Client,Server/Broker: QoS 1
    Client->>Server/Broker: PUBLISH (QOS=1, DUP=0, MID)
    Server/Broker-->>Client: PUBACK MID

    %% QoS 2 - Exactly once %%
    Note over Client,Server/Broker: QoS 2
    Client->>Server/Broker: PUBLISH (QOS=2, DUP=0, MID)
    Server/Broker-->>Client: PUBREC MID
    Client->>Server/Broker: PUBREL MID
    Server/Broker-->>Client: PUBCOMP MID
```
以 qos1, qos2 发布的消息会被代理确认。这会导致多条消息被发送：

发布 qos = 0 的消息，只需要一条消息，并且不会被服务器确认。

发布 qos = 1/qos = 2 的消息，会有一个消息ID（MID），MID 用于跟踪消息。

## 发布消息和保留标志

当客户端发布下消息到代理，它需要发送：

- 消息主题
- 消息 qos
- 消息是否该保留的标志(retain flag)

retain 标志设置为 false 时意味着代理无需保留消息。

retain 标志设置为 true 时代理收到的该主题的最后一条消息会被保留。

已发布消息的 qos 不会影响被保留的消息。

保留消息的主要用途是用于状态变化不大且不频繁发布其状态的传感器。

如果你有一个门传感器，例如，它无需每秒钟发布他们的状态，因为大部分时候，他们的状态都是一样的。

但是，如果它仅在状态发生变化时才发布，那么当订阅者订阅该传感器时会发生什么情况呢？

在这种情况下，如果在未设置保留标志的情况下发布了最后一个状态，那么订阅者将无法知道传感器的状态，直到它再次发布状态。

见 [MQTT Retained Messages Explained](http://www.steves-internet-guide.com/mqtt-retained-messages-example/)

# 已发布的消息会发生什么？

## 问题

1. 订阅者收到发布的消息后，已发布的消息上会发生什么？
2. 如果没有订阅者，已发布的消息上会发生什么？

回答该问题时，想想tv 或者 收音机广播。

## 答案和解释

2个问题的答案都是，发布的消息会被删除。

当客户端发布了消息，代理会分发消息给任何订阅了该主题的已连接到代理的客户端。

一旦消息分发到了这些客户端，他们就会被删除。如果没有客户端订阅该主题，他们也会被删除。

总而言之：**代理不会存储消息**

**说明** 保留消息，持久连接和qos级别会导致消息临时存储在代理上。

# 订阅到主题

要接受某个主题上的消息，你需要订阅该主题。

当订阅到主题时，你也需要设置该主题订阅的 qos

qos 的级别及其含义跟发布消息的 qos 一样。

当你订阅到主题时，你有效的告诉了代理，发送该主题的消息给你。

你也可以使用通配符(#, +)订阅多个主题。

所有的订阅都会被代理使用 sub ack 消息确认，它包含一个包标识符，可以用于验证该订阅是否成功

[Paho Python MQTT Client Subscribe With Examples](http://www.steves-internet-guide.com/subscribing-topics-mqtt-client/)

# 发布和订阅的问和答

1. 我可以发布和订阅同一个主题吗？
-是的，在 mqtt v5 中，你可以阻止接收客户端发布的消息(无本地订阅)

2. mqtt 代理能订阅客户端吗？
- 不可以

3. 接收到的消息的qos是否与订阅的消息的qos相同？
- 不一定，因为这取决于已发布消息的 QOS。

4. 我可以订阅指定客户端的消息吗？
- 不可以，你只能订阅到主题。

# 资源

[使用 mosquitto 发布和订阅工具](http://www.steves-internet-guide.com/mosquitto_pub-sub-clients/)

# 参考

[MQTT Publish and Subscribe Beginners Guide](http://www.steves-internet-guide.com/mqtt-publish-subscribe/)