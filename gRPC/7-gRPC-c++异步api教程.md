[toc]
***

本教程告诉你如何使用 gRPC 的异步/非阻塞api编写简单的c++客户端和服务器。

假定你已经熟悉编写简单的同步 gRPC 代码，如 **D:\byd_agv_njc\gRPC\6-gRPC-c++基础教程.md** 中所示。

本教程使用 [Quick start](https://grpc.io/docs/languages/cpp/quickstart/) 中使用的示例：/opt/grpc/examples/cpp/helloworld

# 概述

gRPC 使用  CompletionQueue api 用于异步操作。基本工作流程如下：

- 绑定一个 CompletionQueue 到 RPC 调用

- 执行读取/写入操作，使用唯一的 void* flag

- 调用 CompletionQueue::next 等待操作完成。如果 flag 出现，则表示对应的操作完成了。

# 异步客户端

要使用异步客户端调用远程方法，首先要创建一个通道和存根，就像在同步客户端中一样 。一旦有了存根，就可以执行以下操作来进行异步调用：

- 启动 RPC 并为其创建句柄，将 RPC 绑定到 CompletionQueue

- 询问回复和最终状态，使用唯一标签
```cpp
Status status;
rpc->Finish(&reply, &status, (void*)1);
```

- 等待完成队列（completion queue）返回下一个标签（tag）。一旦先前传递给相应 Finish() 调用的那个标签被返回，就意味着回复（reply）和状态（status）已经准备就绪。
```cpp
void* got_tag;
bool ok = false;
cq.Next(&got_tag, &ok);
if (ok && got_tag == (void*)1) {
    // 检查返回和状态
}
```
完整的客户端代码：/opt/grpc/examples/cpp/helloworld/greeter_async_client.cc

# 异步服务器

服务器实现会使用一个标签（tag）请求一个 RPC 调用，然后等待完成队列（completion queue）返回该标签。异步处理一个 RPC 的基本流程如下：

- 构建一个服务器，导出异步服务
```cpp
helloworld::Greeter::AsyncService service;
ServerBuilder builder;
builder.AddListeningPort("0.0.0.0:50051", InsecureServerCredentials());
builder.RegisterService(&service);
auto cq = builder.AddCompletionQueue();
auto server = builder.BuildAndStart();
```

- 请求一次 rpc, 提供唯一的标签
```cpp
ServerContext context;
HelloRequest request;
ServerAsyncResponseWriter<HelloReply> responder;
service.RequestSayHello(&context, &request, &responder, &cq, &cq, (void*)1);
```

- 等待完成队列（completion queue）返回该标签（tag）。一旦获取到该标签，上下文（context）、请求（request）和响应器（responder）便准备就绪。
```cpp
HelloReply reply;
Status status;
void* got_tag;
bool ok = false;
cq.Next(&got_tag, &ok);
if (ok && got_tag == (void*)1) {
  // set reply and status
  responder.Finish(reply, status, (void*)2);
}
```

- 等待完成队列（completion queue）返回该标签（tag）。当该标签返回时，RPC 调用即告完成。
```cpp
void* got_tag;
bool ok = false;
cq.Next(&got_tag, &ok);
if (ok && got_tag == (void*)2) {
  // clean up
}
```

## 关闭服务器

我们一直在使用完成队列来获取异步通知。务必注意， 在服务器关闭后再关闭完成队列。

完整服务器示例: /opt/grpc/examples/cpp/helloworld/greeter_async_server.cc

# 参考

[Asynchronous-API tutorial](https://grpc.io/docs/languages/cpp/async/)