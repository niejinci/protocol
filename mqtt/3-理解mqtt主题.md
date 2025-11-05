[toc]
***

MQTT 主题是一种形式的地址，它允许 MQTT 客户端共享信息。

MQTT 主题以一种层次结构组织，类似系统中的文件夹和文件，使用正向斜杠作为分隔符。

使用主题可以创建用户友好的，自描述的名称结构。

主题名称是：

- 大小写敏感

- 使用 utf-8 字符串

- 至少包含一个字符

除了 $SYS, 没有默认或标准的主题结构。代理默认不会创建主题。

所有主题由客户端的订阅或发布创建，他们不是永久的。

主题只在以下情况下存在：

1. 有客户端订阅了主题

2. 代理有该主题的保留消息

3. 存储了该主题的遗属消息

# $SYS 主题

这是大多数 MQTT 使用的一个保留的主题，用于发布关于代理的信息。

他们对于 MQTT 客户端是**只读**的。关于该主题的结构没有标准，但是这里有一个大多数代理实现遵循的[指南](https://github.com/mqtt/mqtt.org/wiki/SYS-Topics)

\$SYS 是 MQTT 协议中的一个特殊主题层次结构，用于发布关于 MQTT broker 自身状态和统计信息的系统消息，在 mosquitto 中，这些提供了丰富的监控和诊断信息。

## Broker 信息

```sh
# broker 版本信息
$SYS/broker/version

# broker 启动时间
$SYS/broker/timestamp

# broker 运行时间
$SYS/broker/uptime
```

## 客户统计

```sh
# 当前连接的客户端数量
$SYS/broker/clients/connected

# 断开连接的客户端数量
$SYS/broker/clients/disconnected

# 客户端总数
$SYS/broker/clients/total

# 最大连接数
$SYS/broker/clients/maximum
```

## 消息统计

```sh
# 接收的消息总数
$SYS/broker/messages/received

# 发送的消息总数
$SYS/broker/messages/sent

# 存储的消息数量
$SYS/broker/messages/stored

# 丢弃的消息数量
$SYS/broker/messages/dropped
```

## 订阅统计

```sh
# 订阅总数
$SYS/broker/subscriptions/count
```

## 网络字节统计

```sh
# 接收的字节数
$SYS/broker/bytes/received

# 发送的字节数
$SYS/broker/bytes/sent
```

## 负载统计

```sh
# 1分钟平均负载
$SYS/broker/load/messages/received/1min
$SYS/broker/load/messages/sent/1min

# 5分钟平均负载
$SYS/broker/load/messages/received/5min
$SYS/broker/load/messages/sent/5min

# 15分钟平均负载
$SYS/broker/load/messages/received/15min
$SYS/broker/load/messages/sent/15min
```

## 使用示例

```sh
njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_sub.exe -h 192.168.192.124 -t '$SYS/broker/version' -v
$SYS/broker/version mosquitto version 2.0.11

njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_sub.exe -h 192.168.192.124 -t '$SYS/#' -v
$SYS/broker/version mosquitto version 2.0.11
$SYS/broker/uptime 60698 seconds
$SYS/broker/load/messages/received/1min 5.28
$SYS/broker/load/messages/received/5min 2.73
$SYS/broker/load/messages/received/15min 1.70
$SYS/broker/load/messages/sent/1min 6.19
$SYS/broker/load/messages/sent/5min 2.90
$SYS/broker/load/messages/sent/15min 1.62
$SYS/broker/load/publish/sent/1min 1.35
$SYS/broker/load/publish/sent/5min 0.37
$SYS/broker/load/publish/sent/15min 0.13
$SYS/broker/load/bytes/received/1min 81.32
$SYS/broker/load/bytes/received/5min 30.18
$SYS/broker/load/bytes/received/15min 15.37
$SYS/broker/load/bytes/sent/1min 83.48
$SYS/broker/load/bytes/sent/5min 26.02
$SYS/broker/load/bytes/sent/15min 10.78
$SYS/broker/load/sockets/1min 2.05
$SYS/broker/load/sockets/5min 0.76
$SYS/broker/load/sockets/15min 0.39
$SYS/broker/load/connections/1min 2.05
$SYS/broker/load/connections/5min 0.76
$SYS/broker/load/connections/15min 0.39
$SYS/broker/messages/received 277
$SYS/broker/messages/sent 263
$SYS/broker/store/messages/bytes 199
$SYS/broker/heap/maximum 48152
$SYS/broker/publish/messages/sent 5
$SYS/broker/publish/bytes/sent 65
$SYS/broker/bytes/received 1118
$SYS/broker/bytes/sent 741

# 查看订阅总数
njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_sub.exe -h 192.168.192.124 -t '$SYS/broker/subscriptions/count' -v
$SYS/broker/subscriptions/count 1
$SYS/broker/subscriptions/count 2
$SYS/broker/subscriptions/count 1
```

## 注意事项

1. 主题 $SYS 要用单引号包裹起来
2. 权限控制：$SYS 主题默认是只读的，**普通客户无法发布到这些主题。**
3. 性能影响：频繁订阅$SYS/#可能产生大量消息，注意性能影响。
4. 安全考虑：在生产环境中，可能需要限制对 $SYS 主题的访问权限

# 订阅主题

一个客户端可以订阅单个或多个主题。

当订阅多个主题时，可以使用2个通配符，他们是：

```sh
# - 多级通配符

+ - 单级通配符
```
通配符只能用于指示一个多多个层级，例如： /home/# ，不能用于名字的一部分来指示多个字符，例如： home# 是不合法的。

他们的使用规则为：

| 通配符 | 用途 | 必须满足的条件 |
|--------|------|----------------|
| `+`    | 匹配单个层级 | 不能作为主题开头或结尾，必须放在`/`分隔的层级中间（如`a/+/c`） |
| `#`    | 匹配所有子层级 | 必须作为主题最后一个字符，且前面必须有`/`（如`a/b/#`） |

不符合这些规则的订阅（如`house+`、`house#`）会被MQTT broker直接拒绝，返回"无效主题订阅"错误。

# 主题名称实例

## 合法的主题名称

- /
- /house
- house/room/main-light
- house/room/side-light

## 使用通配符

订阅到主题: house/#

覆盖：

- house/room1/main-light
- house/room1/alarm
- house/garage/main-light
- house/main-door
- house/
- house
- ...

订阅到主题: house/+/main-light

覆盖：

- house/room1/main-light
- house/room2/main-light
- house/garage/main-light

不覆盖：

- house/room1/side-light
- house/room2/side-light

## 不合法的主题订阅

- house+
- house#

他们不合法的原因都是：没有主题层级

# 发布到主题

客户端只能发布到单个主题

# 主题什么时候创建

主题是动态创建的，当：

- 客户端订阅到主题

- 客户端发布到主题，且设置了保留消息标志为 true

# 主题什么时候从代理删除

- 当订阅该主题的最后一个客户端从代理断开时，并且设置了干净会话

- 当客户端连接到代理，且设置了干净会话标志为 true

# 重新发布主题数据

当需要修改或合并主题命名规则时，通常会进行主题数据重发布操作。

其核心逻辑是：客户端先订阅一个主题（例如 hub1/sensor1），然后使用新的主题名称（例如 house1/main-light）重新发布该主题下的数据。

# 简单的主题指南

- 因为主题是大小写敏感的，因此只用小写的主题

- 使用前缀分隔命令主题和响应主题，例如：command/ 和 response/

- 不要使用带空格的主题

- 只使用由字母和下划线组成的主题

- 在主题结构中包含路由信息

# 常见问题和答复

1. 如何订阅全部主题？
- 订阅 #

2. 如何订阅所有的 $SYS 主题
- 订阅 $SYS/#

3. 应该以 / 开始主题吗？
- 不必须

4. 我能获取代理上所有主题的列表吗？
- 不能，除非你订阅了所有的主题，然后遍历他们

5. 我能区分谁订阅了主题吗？
- 不能

6. 如何发现主题？
- 目前尚无专门的主题发现机制，唯一的方法是如 **问题4** 中所述的方式。

# 参考

[Understanding MQTT Topics](http://www.steves-internet-guide.com/understanding-mqtt-topics/)