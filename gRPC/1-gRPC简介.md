[toc]
***

Protocol buffers: 协议缓冲区

介绍 gRPC 和协议缓冲区。

gRPC 可以使用协议缓冲区作为其接口定义语言 （IDL） 和基础消息 交换格式。

# 概述

在 gRPC 中，一个客户端应用程序可以直接调用位于另一台计算机上的服务器应用程序的方法，其过程如同调用本地对象一样，这使得创建分布式应用程序和服务变得更加容易。与众多 RPC 系统类似，gRPC 的核心理念是定义一个服务，并明确指定可被远程调用的方法及其参数和返回类型。在服务器端，由服务端实现此接口并运行一个 gRPC 服务器来处理客户端的调用。在客户端，客户端则拥有一个存根（stub），它提供与服务器端相同的方法（在某些编程语言中，该存根也被直接称为“客户端”）。

![alt text](image.png)

gRPC 的客户端和服务器可以在多种环境中运行并相互通信——从 Google 内部的服务器到您自己的桌面设备——并且可以使用任何 gRPC 支持的语言来编写。因此，举例来说，您可以轻易地用 Java 创建一个 gRPC 服务器，并同时使用 Go、Python 或 Ruby 语言编写的客户端与其交互。此外，最新的 Google API 也将提供其接口的 gRPC 版本，让您可以轻松地将 Google 的功能构建到您的应用程序中。


# 使用协议缓冲区

默认情况下，gRPC 使用 Protocol Buffers，这是 Google 开发的一种成熟的开源机制，用于序列化结构化数据（尽管也可以使用如 JSON 等其他数据格式）。下面将简要介绍其工作原理。如果您已经熟悉 protocol buffers，可以直接跳到下一节。

使用 protocol buffers 的**第一步**，是在一个 proto 文件中定义您需要序列化的数据结构。这是一种扩展名为 .proto 的普通文本文件。Protocol buffer 的数据以“消息（message）”的形式进行结构化，其中每个消息都是一个包含一系列被称为“字段（field）”的键值对的小型逻辑信息记录。下面是一个简单的示例：

```proto
message Person {
    string name = 1;
    int32 id = 2;
    bool has_ponycopter = 3;
}
```

**接着**，一旦您指定了数据结构，就可以使用 protocol buffer 编译器 protoc，根据您的 proto 定义，为您选择的语言生成数据访问类。这些类为每个字段提供了简单的访问器（accessor），如 name() 和 set_name()，同时还提供了将整个结构序列化为原始字节或从原始字节解析回结构的方法。因此，举例来说，如果您选择的语言是 C++，对上述示例运行编译器将会生成一个名为 Person 的类。然后，您就可以在应用程序中使用这个类来填充、序列化和检索 Person protocol buffer 消息。

您可以在普通的 proto 文件中定义 gRPC 服务，其中的 RPC 方法参数和返回类型被指定为 protocol buffer 消息：

```proto
// 服务定义
service Greeter {
    rpc SayHello (HelloRequest) return (HelloResponse) {}
}

// 请求消息定义
message HelloRequest {
    string name = 1;
}

// 响应消息定义
message HelloResponse {
    string message = 1;
}
```
gRPC 使用 protoc 并配合一个特殊的 gRPC 插件来从您的 proto 文件生成代码：您将获得生成的 gRPC 客户端和服务器代码，以及用于填充、序列化和检索您的消息类型的常规 protocol buffer 代码。要了解更多关于 protocol buffers 的信息，包括如何在您选择的语言中安装 protoc 及 gRPC 插件，请参阅 protocol buffers 的官方文档。[ protocol buffers documentation](D:\byd_agv_njc\gRPC\3-protocol-buffers.md)

# 协议缓冲区版本

尽管 protocol buffers 对开源用户来说已经推出了一段时间，但本站的大多数示例使用的都是 protocol buffers 第 3 版（proto3）。它拥有更简化的语法、一些实用的新功能，并支持更多种语言。目前，通过 protocol buffers 的 GitHub 仓库，Proto3 已支持 Java、C++、Dart、Python、Objective-C、C#、一个精简版运行时（Android Java）、Ruby 和 JavaScript，并且 Go 语言的生成器也已通过官方包 golang/protobuf 提供，同时还有更多语言正在开发中。您可以在 proto3 语言指南以及各语言的参考文档中找到更多信息。参考文档中还包含了 .proto 文件格式的正式规范。

总的来说，尽管您也可以使用 proto2（当前默认的 protocol buffers 版本），我们仍然建议您在 gRPC 中使用 proto3，因为这能让您使用 gRPC 支持的所有语言，并且可以避免 proto2 客户端与 proto3 服务器之间（反之亦然）的兼容性问题。

# 参考

1. [ gRPC 简介](https://grpc.io/docs/what-is-grpc/introduction/)
2. 翻译提示：
```
我需要你扮演一名专业的翻译，将以下英文文本翻译成简体中文。

# 英文原文
> [In gRPC, a client application can directly call a method on a server application on a different machine as if it were a local object, making it easier for you to create distributed applications and services. As in many RPC systems, gRPC is based around the idea of defining a service, specifying the methods that can be called remotely with their parameters and return types. On the server side, the server implements this interface and runs a gRPC server to handle client calls. On the client side, the client has a stub (referred to as just a client in some languages) that provides the same methods as the server.]

# 翻译要求
1.  **语境 (Context):** 这段文字来自 [一个协议的技术文档]
2.  **目标受众 (Audience):** 译文的读者是 [专业的软件开发者]
3.  **语气和风格 (Tone and Style):** 翻译应保持 [专业严谨] 的风格。
4.  **关键术语 (Key Terms):** 如果有特定术语，请按以下格式指定翻译：
```