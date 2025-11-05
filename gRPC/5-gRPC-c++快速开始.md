[toc]
***

本教程用一个简单的工作示例让你快速开始在c++中使用 gRPC

在c++的世界中，没有通用的可被接受的管理项目依赖的标准。你需要构建和安装 gRPC 在构建和运行本教程的示例程序(hello world)之前。

# 构建和本地安装 gRPC 和 protocol buffers

## 设置

选择一个目录保存本地安装的包。我们用环境变量 MY_INSTALL_DIR 保存这个目录路径。例如：
- Linux/Macos
```sh
export MY_INSTALL_DIR=$HOME/.local
```

确保目录存在
```sh
mkdir -p $HOME/.local
```

添加本地 bin 到 path 变量:
```sh
export PATH="$MY_INSTALL_DIR/bin:$PATH"
```

## 安装 cmake

你需要 3.16及以后的 cmake 版本。如果本地没有 cmake, 用 下面命令安装:
- Linux
```sh
sudo apt install -y cmake
```

检查 cmake 的版本
```sh
niejinci@P8416176A011:~$ cmake --version
cmake version 3.30.3

CMake suite maintained and supported by Kitware (kitware.com/cmake).
```

在 Linux 系统下，系统级 CMake（全系统范围内的 CMake）的版本往往过旧。你可以按以下方法，将较新版本的 CMake 安装到你的本地安装目录中：
```sh
wget -q -O cmake-linux.sh https://github.com/Kitware/CMake/releases/download/v3.30.3/cmake-3.30.3-linux-x86_64.sh
sh cmake-linux.sh -- --skip-license --prefix=$MY_INSTALL_DIR
rm cmake-linux.sh
```

因为我的 ubuntu 不能访问 github，我是在 windows 系统下载 https://github.com/Kitware/CMake/releases/download/v3.30.3/cmake-3.30.3-linux-x86_64.sh
然后将其上传到 Linux 系统，重命名 cmake-3.30.3-linux-x86_64.sh 为 cmake-linux.sh，然后再运行脚本，运行完成后删除脚本。

## 安装其他的必须依赖

安装构建 gRPC 需要的基础工具：

- Linux
```sh
sudo apt install -y build-essential autoconf libtool pkg-config
```

## 克隆 gRPC 仓库

```sh
git clone --recurse-submodules -b v1.74.0 --depth 1 --shallow-submodules https://github.com/grpc/grpc
```

因为我的 ubuntu 不能访问 github, 我在 windows 上克隆 gRPC 仓库，然后将其打成 grpc.zip 包，上传到 Linux 的目录: /opt

## 构建和安装 gRPC 和 protocol buffers

虽然并非强制，但是 gRPC 通常使用 protocol buffers 进行服务定义和数据序列化，本次的示例代码用的是 proto3

以下命令构建和本地安装了 gRPC 和 protocol buffers :

- Linux & Macos
```sh
cd /opt
unzip grpc.zip

cd gRPC
mkdir -p cmake/build
pushd cmake/build # 切换到 cmake/build 目录，并记住前一个目录
cmake -DgRPC_INSTALL=ON \
      -DgRPC_BUILD_TESTS=OFF \
      -DCMAKE_CXX_STANDARD=17 \
      -DCMAKE_INSTALL_PREFIX=$MY_INSTALL_DIR \
      ../..
make -j 4
make install
popd    # 回到前面记住的目录
```

**注意**强烈建议本地安装 grpc - 通过合理设置 CMAKE_INSTALL_PREFIX(cmake 安装路径前缀), 因为如果全局安装 grpc, 那么会很难卸载它。

**更多信息**

- 你可以在[《从源代码构建》（Building from source）](https://github.com/grpc/grpc/blob/master/BUILDING.md#build-from-source)文档中，找到构建 gRPC C++ 版本的完整步骤说明。

- 关于如何将 gRPC 作为依赖项添加到你的 C++ 项目中的通用指导，请参阅[《开始使用 gRPC C++》（Start using gRPC C++）](https://github.com/grpc/grpc/tree/master/src/cpp#to-start-using-grpc-c)文档。

# 构建示例程序

示例代码是 grpc 仓库源代码的一部分。

1. 切换到示例目录
```sh
cd /opt/grpc/examples/cpp/helloworld
```

2. 使用 cmake 构建示例
- Linux & Macos
```sh
mkdir -p cmake/build/
pushd cmake/build
cmake -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR ../..
make -j 4
```
命令解释: cmake -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR ../..
- -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR 告诉cmake 去 $MY_INSTALL_DIR 这里查找依赖，前面说到， gRPC 以及 protocol buffers 是安装到了环境变量 MY_INSTALL_DIR 包含的目录路径。
- ../.. 告诉 cmake 去哪里读取 CMakeLists.txt 文件

实际的构建：
```sh
niejinci@P8416176A011:/opt/grpc/examples/cpp/helloworld/cmake/build$ sudo cmake -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR ../..
-- The C compiler identification is GNU 11.4.0
-- The CXX compiler identification is GNU 11.4.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Looking for pthread.h
-- Looking for pthread.h - found
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE
-- Using protobuf 31.1.0
-- Using gRPC 1.74.0
-- Configuring done
-- Generating done
-- Build files have been written to: /opt/grpc/examples/cpp/helloworld/cmake/build
niejinci@P8416176A011:/opt/grpc/examples/cpp/helloworld/cmake/build$ sudo make -j 4
[  5%] Generating helloworld.pb.cc, helloworld.pb.h, helloworld.grpc.pb.cc, helloworld.grpc.pb.h
[ 11%] Building CXX object CMakeFiles/hw_grpc_proto.dir/helloworld.grpc.pb.cc.o
[ 16%] Building CXX object CMakeFiles/hw_grpc_proto.dir/helloworld.pb.cc.o
[ 22%] Linking CXX static library libhw_grpc_proto.a
[ 22%] Built target hw_grpc_proto
[ 27%] Building CXX object CMakeFiles/greeter_server.dir/greeter_server.cc.o
[ 33%] Building CXX object CMakeFiles/greeter_client.dir/greeter_client.cc.o
[ 38%] Building CXX object CMakeFiles/greeter_callback_server.dir/greeter_callback_server.cc.o
[ 44%] Building CXX object CMakeFiles/greeter_callback_client.dir/greeter_callback_client.cc.o
[ 50%] Linking CXX executable greeter_server
[ 55%] Linking CXX executable greeter_client
[ 61%] Linking CXX executable greeter_callback_client
[ 66%] Linking CXX executable greeter_callback_server
[ 66%] Built target greeter_client
[ 66%] Built target greeter_callback_client
[ 72%] Building CXX object CMakeFiles/greeter_async_client.dir/greeter_async_client.cc.o
[ 77%] Building CXX object CMakeFiles/greeter_async_client2.dir/greeter_async_client2.cc.o
[ 77%] Built target greeter_server
[ 83%] Building CXX object CMakeFiles/greeter_async_server.dir/greeter_async_server.cc.o
[ 83%] Built target greeter_callback_server
[ 88%] Linking CXX executable greeter_async_client
[ 94%] Linking CXX executable greeter_async_client2
[100%] Linking CXX executable greeter_async_server
[100%] Built target greeter_async_client
[100%] Built target greeter_async_client2
[100%] Built target greeter_async_server
```
**注意**构建失败了？目前来看，大部分问题都是由安装不当导致的。请确保你使用的是正确版本的 CMake，并仔细重新检查你的安装过程。

# 尝试一下

进入到示例构建目录：/opt/grpc/examples/cpp/helloworld/cmake/build
1. 运行服务器
```sh
niejinci@P8416176A011:/opt/grpc/examples/cpp/helloworld/cmake/build$ ./greeter_server
Server listening on 0.0.0.0:50051
```

2. 在另一个终端运行客户端
```sh
niejinci@P8416176A011:/opt/grpc/examples/cpp/helloworld/cmake/build$ ./greeter_client
Greeter received: Hello world
```

# 更新 gRPC 服务

现在我们来看看如何为应用程序进行更新：在服务端添加一个额外的方法，供客户端调用。我们的 gRPC 服务是使用 protocol buffers 定义的。

本次的示例使用的 proto 文件是: /opt/grpc/examples/protos/helloworld.proto 里面有一个 SayHello() 方法。本次我们新增一个 SayHelloAgain() 方法，跟 SayHello() 相同的请求和响应类型。

```proto
// The greeting service definition.
service Greeter {
  // Sends a greeting
  rpc SayHello (HelloRequest) returns (HelloReply) {}

  rpc SayHelloAgain (HelloRequest) returns (HelloReply) {}

  // ...
}
// ...
```

**完整的 proto 文件**

niejinci@P8416176A011:/opt/grpc/examples/protos$ pwd
/opt/grpc/examples/protos
niejinci@P8416176A011:/opt/grpc/examples/protos$ cat helloworld.proto
```proto
// Copyright 2015 gRPC authors.
// ...

syntax = "proto3";

option java_multiple_files = true;
option java_package = "io.grpc.examples.helloworld";
option java_outer_classname = "HelloWorldProto";
option objc_class_prefix = "HLW";

package helloworld;

// The greeting service definition.
service Greeter {
  // Sends a greeting
  rpc SayHello (HelloRequest) returns (HelloReply) {}

  rpc SayHelloStreamReply (HelloRequest) returns (stream HelloReply) {}

  rpc SayHelloBidiStream (stream HelloRequest) returns (stream HelloReply) {}
}

// The request message containing the user's name.
message HelloRequest {
  string name = 1;
}

// The response message containing the greetings
message HelloReply {
  string message = 1;
}
```

# 重新生成 gRPC 代码

在使用新增的方法前需要重新编译，进入到 build 目录： /opt/grpc/examples/cpp/helloworld/cmake/build ，运行:
- Linux
```sh
make -j 4 # 可能要用 sudo make -j 4
```

这会重新生成 helloworld.pb.{h,cc} 和 helloworld.grpc.pb.{h,cc} 两个文件组，其中包含自动生成的客户端与服务端类，以及用于填充、序列化和解析请求与响应类型的相关类。

# 更新和运行应用程序

你已经有了新生成的服务端和客户端代码，但仍需在示例应用的人工编写代码部分，实现这个新方法并完成调用。

## 更新服务器

打开 /opt/grpc/examples/cpp/helloworld/greeter_server.cc, 找到 SayHello() 方法，在其后新增一个方法 SayHelloAgain()
```cpp
// Logic and data behind the server's behavior.
class GreeterServiceImpl final : public Greeter::Service {
  Status SayHello(ServerContext* context, const HelloRequest* request,
                  HelloReply* reply) override {
    std::string prefix("Hello ");
    reply->set_message(prefix + request->name());
    return Status::OK;
  }

  Status SayHelloAgain(ServerContext* context, const HelloRequest* request,
                  HelloReply* reply) override {
    std::string prefix("Hello Again ");
    reply->set_message(prefix + request->name());
    return Status::OK;
  }
};
```

## 更新客户端

现在，存根（stub）中已新增 SayHelloAgain() 方法。我们将沿用与现有 SayHello() 方法相同的实现模式，在 GreeterClient 类中添加这个新的 SayHelloAgain() 方法：

**补充说明：**
- stub（存根）：gRPC 中的核心概念，译为 “存根”。对于客户端而言，stub 是服务端的 “本地代理”—— 客户端通过调用 stub 中的方法，即可间接发起对远程服务端的 RPC 调用，无需关心网络通信细节（如连接建立、数据传输等），仿佛调用本地函数一般。

```cpp
class GreeterClient {
 public:
  GreeterClient(std::shared_ptr<Channel> channel)
      : stub_(Greeter::NewStub(channel)) {}

  // Assembles the client's payload, sends it and presents the response back
  // from the server.
  std::string SayHello(const std::string& user) {
    // Data we are sending to the server.
    HelloRequest request;
    request.set_name(user);

    // Container for the data we expect from the server.
    HelloReply reply;

    // Context for the client. It could be used to convey extra information to
    // the server and/or tweak certain RPC behaviors.
    ClientContext context;

    // The actual RPC.
    Status status = stub_->SayHello(&context, request, &reply);

    // Act upon its status.
    if (status.ok()) {
      return reply.message();
    } else {
      std::cout << status.error_code() << ": " << status.error_message()
                << std::endl;
      return "RPC failed";
    }
  }

    std::string SayHelloAgain(const std::string& user) {
    // Data we are sending to the server.
    HelloRequest request;
    request.set_name(user);

    // Container for the data we expect from the server.
    HelloReply reply;

    // Context for the client. It could be used to convey extra information to
    // the server and/or tweak certain RPC behaviors.
    ClientContext context;

    // The actual RPC.
    Status status = stub_->SayHelloAgain(&context, request, &reply);

    // Act upon its status.
    if (status.ok()) {
      return reply.message();
    } else {
      std::cout << status.error_code() << ": " << status.error_message()
                << std::endl;
      return "RPC failed";
    }
  }

 private:
  std::unique_ptr<Greeter::Stub> stub_;
```

最后，在 main() 中调用新增的方法：
```cpp
// ...
  reply = greeter.SayHelloAgain(user);
  std::cout << "Greeter received: " << reply << std::endl;
// ...
```

## 运行

在目录 /opt/grpc/examples/cpp/helloworld/cmake/build 下运行命令：
1. 构建客户端和服务器
```sh
niejinci@P8416176A011:/opt/grpc/examples/cpp/helloworld/cmake/build$ sudo make -j 4
```

2. 运行服务器
```sh
niejinci@P8416176A011:/opt/grpc/examples/cpp/helloworld/cmake/build$ ./greeter_server
Server listening on 0.0.0.0:50051
```

3. 在另一个终端运行客户端
```sh
niejinci@P8416176A011:/opt/grpc/examples/cpp/helloworld/cmake/build$ ./greeter_client
Greeter received: Hello world
Greeter received: Hello Again world
```

**注意**
如果你对异步版本的客户端和服务器有兴趣，你可以在目录 /opt/grpc/examples/cpp/helloworld 下找到 greeter_async_{client,server}.cc

## 接下来做什么？

- 在 [Introduction to gRPC](https://grpc.io/docs/what-is-grpc/introduction/) 和 [Core concepts, architecture and lifecycle](https://grpc.io/docs/what-is-grpc/core-concepts/) 学习 gRPC 是如何工作的。

- 完成 [A basic tutorial introduction to gRPC in C++.](https://grpc.io/docs/languages/cpp/basics/) 中的实操练习

- 查阅 [GRPC C++  1.74.0](https://grpc.io/docs/languages/cpp/api)

# 参考

[Quick start](https://grpc.io/docs/languages/cpp/quickstart/)