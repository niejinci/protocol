[toc]
***

# 概述

Protocol buffers 是一个语言中立，平台中立的扩展机制，用于序列化结构化数据。

它类似 json, 但是它更小，更快，并且产生本地语言绑定。定义一次数据结构化方式，然后可以使用特殊生成的代码轻松的在各种数据流中写入和读取结构化数据，并且可以使用各种语言。

Protocol buffers 是一个包含了 定义语言(在 .proto 文件中创建)，proto 编译器生成的用于跟数据交互的代码，语言特定的运行时库，写入到文件(或发送到网络)的数据的序列化格式以及最终序列化的数据的组合。

# Protocol Buffers 解决了哪些问题？

Protocol Buffers 为类型化、结构化的数据包提供了一种序列化格式，这些数据包的大小可达几兆字节。该格式既适用于短暂的网络流量，也适用于长期的数据存储。Protocol Buffers 可以进行扩展以加入新信息，而不会使现有数据失效，也无需更新代码。

Protocol Buffers 是 Google 内部最常用的数据格式。它们被广泛用于服务器间的通信以及磁盘上数据的归档存储。Protocol Buffer 的消息（messages）和服务（services）是通过工程师编写的 .proto 文件来描述的。

以下是一个消息示例：

# 

# 参考

[protocol buffers](https://protobuf.dev/overview/)