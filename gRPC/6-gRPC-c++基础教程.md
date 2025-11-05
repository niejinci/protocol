[toc]
***

gRPC C++ 

本教程为 C++ 程序员提供了一份 gRPC 的基础入门指南。

通过学习本示例，你将学会如何：

- 在 .proto 文件中定义一个服务。

- 使用协议缓冲区（protocol buffer）编译器生成服务端和客户端代码。

- 使用 C++ gRPC API 为你的服务编写一个简单的客户端和服务器。

本教程假定你已经阅读过 gRPC 简介 并熟悉 protocol buffers。请注意，本教程中的示例使用的是 proto3 版本的协议缓冲区语言：你可以在 
[proto3 语言指南 ](https://protobuf.dev/programming-guides/proto3/) 和 [C++ 生成代码指南 ](https://protobuf.dev/reference/cpp/cpp-generated/) 中了解更多信息。

# 为什么使用 gRPC?

我们的示例是一个简单的路线规划应用，它允许客户端获取路线上各个地点的信息、创建路线摘要，并与服务器及其他客户端交换例如交通状况更新之类的路线信息。

借助 gRPC，我们只需在一个 .proto 文件中定义一次服务，便能为任何 gRPC 支持的语言生成客户端和服务器代码。这些代码进而可以运行在从大型数据中心的服务器到你自己的平板电脑等各种环境中——所有不同语言和环境之间复杂的通信问题都由 gRPC 为你处理。同时，我们还能获得使用 protocol buffers 的所有优点，包括高效的序列化、简洁的接口定义语言（IDL）以及便捷的接口更新。

# 示例代码和设置

示例代码位于 grpc 仓库的 examples/cpp/route_guide (/opt/grpc/examples/cpp/route_guide) 目录。获取示例代码，然后编译 gRPC:

1. 本地安装 gRPC (在 D:\byd_agv_njc\gRPC\5-gRPC-c++快速开始.md 已完成)

2. 切换到示例源代码目录

3. make
```sh
mkdir -p cmake/build
cd cmake/build
cmake -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR ../..     # DCMAKE_PREFIX_PATH 用于告知 cmake 去哪里查找依赖: 头文件，库文件
```

# 定义服务

第一步是使用 protocol buffers 定义 gRPC 服务和方法请求和响应类型。完整的 .proto 文件: /opt/grpc/examples/protos/route_guide.proto
```proto
// Copyright 2015 gRPC authors.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

syntax = "proto3";

option java_multiple_files = true;
option java_package = "io.grpc.examples.routeguide";
option java_outer_classname = "RouteGuideProto";
option objc_class_prefix = "RTG";

package routeguide;

// Interface exported by the server.
service RouteGuide {
  // A simple RPC.
  //
  // Obtains the feature at a given position.
  //
  // A feature with an empty name is returned if there's no feature at the given
  // position.
  rpc GetFeature(Point) returns (Feature) {}

  // A server-to-client streaming RPC.
  //
  // Obtains the Features available within the given Rectangle.  Results are
  // streamed rather than returned at once (e.g. in a response message with a
  // repeated field), as the rectangle may cover a large area and contain a
  // huge number of features.
  rpc ListFeatures(Rectangle) returns (stream Feature) {}

  // A client-to-server streaming RPC.
  //
  // Accepts a stream of Points on a route being traversed, returning a
  // RouteSummary when traversal is completed.
  rpc RecordRoute(stream Point) returns (RouteSummary) {}

  // A Bidirectional streaming RPC.
  //
  // Accepts a stream of RouteNotes sent while a route is being traversed,
  // while receiving other RouteNotes (e.g. from other users).
  rpc RouteChat(stream RouteNote) returns (stream RouteNote) {}
}

// Points are represented as latitude-longitude pairs in the E7 representation
// (degrees multiplied by 10**7 and rounded to the nearest integer).
// Latitudes should be in the range +/- 90 degrees and longitude should be in
// the range +/- 180 degrees (inclusive).
message Point {
  int32 latitude = 1;
  int32 longitude = 2;
}

// A latitude-longitude rectangle, represented as two diagonally opposite
// points "lo" and "hi".
message Rectangle {
  // One corner of the rectangle.
  Point lo = 1;

  // The other corner of the rectangle.
  Point hi = 2;
}

// A feature names something at a given point.
//
// If a feature could not be named, the name is empty.
message Feature {
  // The name of the feature.
  string name = 1;

  // The point where the feature is detected.
  Point location = 2;
}

// A RouteNote is a message sent while at a given point.
message RouteNote {
  // The location from which the message is sent.
  Point location = 1;

  // The message to be sent.
  string message = 2;
}

// A RouteSummary is received in response to a RecordRoute rpc.
//
// It contains the number of individual points received, the number of
// detected features, and the total distance covered as the cumulative sum of
// the distance between each point.
message RouteSummary {
  // The number of points received.
  int32 point_count = 1;

  // The number of known features passed while traversing the route.
  int32 feature_count = 2;

  // The distance covered in metres.
  int32 distance = 3;

  // The duration of the traversal in seconds.
  int32 elapsed_time = 4;
}
```
- 简单(一元)rpc: 客户端使用存根发送请求给服务器然后等待响应返回，就像普通的函数调用
    - rpc GetFeature(Point) returns (Feature) {}

- 服务端流式 rpc: 客户端发送请求给服务器，然后获取一个流，从流中读取返回的消息序列。通过在返回类型前面放置关键字 **stream** 来指定服务端流式 rpc
    - rpc ListFeatures(Rectangle) returns (stream Feature) {}

- 客户端流式 rpc: 客户端通过流发送消息序列给服务器，通过在请求类型前面放置关键字 stream 来声明客户端流式 rpc
    - rpc RecordRoute(stream Point) returns (RouteSummary) {}

- 双向流式rpc: 指的是双方都使用一个读写流（read-write stream）来发送一系列消息。这两个流是独立运行的，因此客户端和服务器可以按任何他们喜欢的顺序进行读写：例如，服务器可以等到接收完所有客户端消息后再写入其响应，或者它可以交替地读取一条消息再写入一条消息，或是采用其他读写组合。每个流中消息的顺序都将得到保留。你可以在 .proto 文件中，通过在请求类型和响应类型前都放置 stream 关键字来指定这种方法。
    - rpc RouteChat(stream RouteNote) returns (stream RouteNote) {}
  
.proto 文件中也包含 protocol buffer 消息定义。例如：
```proto
message Point {
  int32 latitude = 1;
  int32 longitude = 2;
}
```

# 生成客户端和服务端代码

接下来，我们需要根据 .proto 中的服务定义生成 gRPC 客户端和服务器接口。我们通过使用 protocol buffer 编译器: protoc 和一个特殊的 gRPC c++ 插件来完成。

为了简单，我们提供了 CMakeLists.txt, 它运行 protoc 和合适的插件，输入和输出(如果你想自己运行这些，请确保你安装了 protoc 和 gRPC 代码)
```sh
niejinci@P8416176A011:/opt/grpc/examples/cpp/route_guide/cmake/build$ make route_guide.grpc.pb.o
Generating route_guide.pb.cc, route_guide.pb.h, route_guide.grpc.pb.cc, route_guide.grpc.pb.h
Building CXX object CMakeFiles/rg_grpc_proto.dir/route_guide.grpc.pb.cc.o
```
实际运行的是
```sh
protoc -I ../../protos --grpc_out=. --plugin=protoc-gen-grpc=`which grpc_cpp_plugin` ../../protos/route_guide.proto
protoc -I ../../protos --cpp_out=. ../../protos/route_guide.proto
```

命令执行成功后，会在当前目录生成以下文件：
- route_guide.pb.h, 声明了你生成的**消息类**
- route_guide.pb.cc, 包含消息类的实现
- route_guide.grpc.pb.h, 声明了你生成的**服务类**
- route_guide.grpc.pb.cc, 包含服务类的实现

他们包含：
- 所有填充，序列化，检索我们请求和响应消息类型的protocol buffer 代码
- 一个叫 RouteGuide 的类：
  - 一个远程接口(或 stub) 用于给客户端调用，其中包含了定义在服务 RouteGuide 中的方法
  - 两个供服务器实现的抽象接口，其中也包含了 RouteGuide 服务中定义的方法。

# 创建服务器

首先，我们来看看如何创建 `RouteGuide` 服务器。如果你只对创建 gRPC 客户端感兴趣，可以跳过本节，直接阅读**创建客户端**部分（不过，你可能还是会觉得这部分内容很有趣！）。

要让我们的 `RouteGuide` 服务正常工作，需要完成两个部分：

*   **实现从我们的服务定义生成的服务接口**：完成我们服务的实际“工作”（即业务逻辑）。
*   **运行一个 gRPC 服务器**：用以监听来自客户端的请求，并返回服务响应。

你可以在 `examples/cpp/route_guide/route_guide_server.cc` 文件中找到我们的 `RouteGuide` 服务器示例。接下来，让我们仔细看看它是如何工作的。

## 实现 RouteGuide

## 启动服务器

# 创建客户端

## 创建一个存根

## 调用服务方法

### 简单rpc
### 流式rpcs

# 尝试一下

# 参考

[A basic tutorial introduction to gRPC in C++.](https://grpc.io/docs/languages/cpp/basics/)