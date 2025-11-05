[toc]
***

本教程演示如何控制对代理的访问，如何使用不同的安全机制保护你的数据。

要意识到，这些安全机制由代理发起，但是取决于客户端是否遵循这些机制。

同样需要主要的是，在规划实施的安全性时，你必须考虑mqtt客户端的功能。

本教程将使用苗费的 mosquitto 代理和 Paho python mqtt 客户端来说明这些机制。

本教材分为2个部分，第一部分概述了机制，第二部分介绍了示例方案。

# 概述

## 客户端认证

mosquitto 使用3种方式来验证 mqtt 客户端的身份：

1. 客户端id
2. 用户名和密码
3. 客户端证书

### 客户端 ids

所有 mqtt 客户端必须提供一个客户端 id

当一个客户端订阅到主题时，客户端id将主题与客户端和tcp连接关联起来。

对于持久存储，代理记住客户端id和订阅的主题

当配置一个 mqtt 客户端，你需要分配一个名字/id给客户端，通常情况下，名称是什么不重要，只要唯一即可。

但是， mosquitto 允许你对客户端名称施加id前缀限制，这提供了基本的客户端安全。

例如，你可以为客户端id选择一个前缀: C1-, 因此，客户端id C1-python1 是被允许的，但是客户端id python2 是不被允许的。

你会在 mosquitto.conf 的安全设置章节找到该配置：
```sh
clientid_prefixes C1-
```

### 用户名和密码

mqtt 代理能要求客户端提供一个有效的用户名和密码，在连接被允许之前。

用户名和密码的组合以明文方式传输，因为没有传输加密，这是不安全的。但是，它确实提供了一种限制代理访问的简便方法，并且可能是最常用的身份验证方式。

用于身份验证的用户名也能用于限制对主题的访问。

在 Mosquitto 代理上，您需要配置两个设置才能使其正常工作。同样，您可以在 mosquitto.conf 文件的 security 部分找到这些设置。

他们是 allow_anonymous 和 password_file. 如果要求用户名/密码，那么 allow_anonymous 应该为 false, 并且 password_file 应该包含有效的密码文件。示例设置：
```sh
allow_anonymous false
password_file c:\mosquitto\password.txt #windows machine
```
要创建密码，你需要使用随 mosquitto 代理一起提供的 mosquitto_passwd 实用程序。

参考 [ Exploring Username and Password Authentication – MQTT by example](http://www.steves-internet-guide.com/mqtt-username-password-example/)


### x509 客户端证书

这是最安全的客户端身份验证方法，但也是最难实现的，因为您需要在多个客户端上部署和管理证书。

这种身份验证方式实际上仅适用于少数需要高级别安全性的客户端。

参考 [SSL and SSL Certificates Explained](http://www.steves-internet-guide.com/ssl-certificates-explained/)

## 限制对主题的访问

你可以控制哪个客户端能订阅和发布到主题。

主要的控制机制是用户名(注意：无需密码)，你也可以使用 client id

除非你使用开放的代理，否则该种限制是常见的。参考 [Configuring and exploring Topic Restrictions on Mosquitto](http://www.steves-internet-guide.com/topic-restriction-mosquitto-configuration/)

## 保护数据

为了保护 mqtt 消息中的内容，你可以使用：

- tls or ssl 安全
- 负载加密

### TLS 安全

TLS 安全(更为人知的是 ssl 安全)是用在 web 上的技术。该安全是 tcp/ip 协议的部分，而不是 mqtt

tls 安全会提供一个加密的管道，供 mqtt 消息流传输。这可以保护整个mqtt消息，而不仅仅是负载。

问题是这需要客户端支持，并且这种支持在简单的客户端上是不可得的。

有3中方法可以实现这点：

1. [使用自生成的证书](http://www.steves-internet-guide.com/mosquitto-tls/)
2. [使用免费的商业证书](http://www.steves-internet-guide.com/using-lets-encrypt-certificate-mosquitto/)
3. 使用付费的商业证书

### 负载加密

这是在应用层面完成的而不是在代理。这意味着你无需配置代理就能加密数据。也意味着数据加密是端到端的，而不仅仅是在代理和客户端之间。

mqtt 毕竟是一种消息传递协议。但是这种加密方式不保护连接本身的密码(如果使用)

由于它不涉及任何代理配置或支持，因此很可能成为一种非常流行的数据保护方法。

参考 [Encrypting The MQTT Payload Python Example](http://www.steves-internet-guide.com/encrypting-the-mqtt-payload-python-example/) 和 [SSL or Payload Encryption Discussion Post](http://www.steves-internet-guide.com/ssl-or-payload-encryption-discussion-post/)

# 示例场景

## 身份验证如何在 MQTT 网络中提供安全性

流氓客户端想要监控代理流量，就需要连接到代理，才能发布/订阅到主题。

要求用户名和密码使得连接到 mqtt 代理更困难。

## ACL 如何提供安全性

恶意客户端要想监控 Broker 流量，不仅需要连接到 Broker，还需要发布和订阅主题。

使用 ACL 限制主题访问会使这一操作更加困难。

## SSL 如何提供安全性

ssl 使得具有权限访问网络流量以监控 mqtt 流量的行为变得更困难以提供保护。

如果 MQTT 连接未使用 SSL，监控网络流量可能会泄露该连接上的用户名、密码和数据。

在无线网络上监控网络流量比在有线网络上更容易。

然而，无线网络使用 SSL 来保护网络流量，因此监听设备也必须是可信的网络设备才能监控网络流量。

## 连接互联网

除非绝对必要，否则 mqtt 代理(mosquitto) 不应该暴露到互联网。

互联网连接应该总是使用 ssl, 以及身份验证(用户名和密码)和 acl

一个桥接代理应该使用防火墙并且只允许连接到该ip地址。


## 访问示例

## 防火墙限制

# 总结

有多种机制可用于保护 MQTT 连接。

安全限制由 MQTT 代理强制执行，客户端必须进行相应的配置。

所需的安全级别取决于您发送的数据类型以及您使用的是公共网络还是私有网络。

使用 MQTT 进行控制时，安全性至关重要，应仔细考虑。

# 参考

[Introduction to MQTT Security Mechanisms](http://www.steves-internet-guide.com/mqtt-security-mechanisms/)