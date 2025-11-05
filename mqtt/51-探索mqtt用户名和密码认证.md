[toc]
***

# mosquitto 代理配置

## 方法1：创建一个包含用户名称和密码的文本文件

1. 创建一个文本文件，输入用户名称和密码，中间用 : 分隔。一行一个 【用户名:密码】
2. 加密文本文件
```sh
mosquitto_passwd -U passwordfile
```

示例：

```sh
niejinci@P8416176A011:~/playground/mosquitto$ vi p2.txt
niejinci@P8416176A011:~/playground/mosquitto$ cat p2.txt
tt:0621
niejinci@P8416176A011:~/playground/mosquitto$ mosquitto_passwd -U p2.txt
niejinci@P8416176A011:~/playground/mosquitto$ cat p2.txt
tt:$7$101$sESXYaLk4Wrtaxs2$Wc9S/bftQS8D4b5FTd88rReYyEk1/uD5YFcIt57Bm2jFp3sIpHkrWVhtJd/5HKWXG1gNVejhqcf5Eqj87z9wiw==
```

## 方法2：使用 mosquitto_passwd 命令创建密码文件

```sh
mosquitto_passwd -c passwowrdfile username
```
- passwowrdfile: 用实际的文本文件代替
- username: 用实际的用户名称代替

运行该命令后，系统会提示你输入用户的密。

注意：密码不会回显

示例：

```sh
niejinci@P8416176A011:~/playground$ mkdir mosquitto
niejinci@P8416176A011:~/playground$ cd mosquitto/
niejinci@P8416176A011:~/playground/mosquitto$ ll
总计 8
drwxrwxr-x 2 niejinci niejinci 4096  9月  8 10:55 ./
drwxrwxr-x 3 niejinci niejinci 4096  9月  8 10:55 ../
niejinci@P8416176A011:~/playground/mosquitto$ mosquitto_passwd -c p1.txt
Error: -c argument given but password file or username missing.
niejinci@P8416176A011:~/playground/mosquitto$ mosquitto_passwd -c p1.txt taotao
Password:
Reenter password:
niejinci@P8416176A011:~/playground/mosquitto$ cat p1.txt
taotao:$7$101$wzBRA+iL9zmYT9oK$7gFoB00+MfpQjNFOqWsuAVscjGOLjRpNJjiEDjVRVHCk/t6D9lDIh1yGrK9MV6kFyIvG88+bdWcseG/oBX9iaw==
```

现在可以通过命令直接添加用户到文件：
```sh
mosquitto_passwd -b passwordfile user password
```

示例：
```sh
mosquitto_passwd -b p1.txt njc 1009
niejinci@P8416176A011:~/playground/mosquitto$ cat p1.txt
taotao:$7$101$NA+YY9OP1pAWKvbZ$KA9ZBzocrTW+iNGl+EALWDTn6EnmPJ8v9eFNe5GKC41crZj4X3h/5kgQqIPqOXtBD33ib9GFlPhOUlhCv2R8EQ==
njc:$7$101$5HigBvHJPEI+Mvuo$6wZxnK3mEMgLMlhZ0UtZr1qaib/WMDu69a1Ma8Vk6MDsB8FZ0I4CrDBo2WgPK7M2jAkvZsFEEa/gt6ejH43Otg==
```

删除用户
```sh
mosquitto_passwd -D passwordfile username
```

示例:
```sh
 mosquitto_passwd -D p1.txt taotao
niejinci@P8416176A011:~/playground/mosquitto$ cat p1.txt
njc:$7$101$5HigBvHJPEI+Mvuo$6wZxnK3mEMgLMlhZ0UtZr1qaib/WMDu69a1Ma8Vk6MDsB8FZ0I4CrDBo2WgPK7M2jAkvZsFEEa/gt6ejH43Otg==
```

# 使用用户名称和密码认证订阅主题

## 测试环境

mosquitto 代理: 192.168.192.127 (Linux)
mosquitto 客户端: 192.168.192.123 (windows)

## 代理允许远端客户端连接

mosquitto 2.0.11 默认启用了"local only"模式，为了允许远端客户端的连接，需要明确配置一个监听器。
```sh
#/var/log/mosquitto/mosquitto.log
1757309298: mosquitto version 2.0.11 starting
1757309298: Config loaded from /etc/mosquitto/mosquitto.conf.
1757309298: Starting in local only mode. Connections will only be possible from clients running on this machine.
```

查看监听的端口状态：
```sh
niejinci@P8416176A011:~/playground/mosquitto$ sudo netstat -tlnp
激活Internet连接 (仅服务器)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.0.1:1883          0.0.0.0:*               LISTEN      17479/mosquitto
tcp6       0      0 ::1:1883                :::*                    LISTEN      17479/mosquitto
```
Local Address: 127.0.0.1:1883 表示仅监听本地回环接口

添加监听器配置，在代理配置文件 /etc/mosquitto/mosquitto.conf 新增以下配置：
```sh
# 监听器配置 - 允许远程连接
listener 1883 0.0.0.0
```

### 常用监听器配置

1. 监听所有接口
```sh
listener 1883 0.0.0.0
```

2. 仅仅监听本地：
```sh
listener 1883 127.0.0.1
```

3. 监听特定ip
```sh
listener 1883 192.168.1.100
```

4. 多个监听器
```sh
listener 1883 0.0.0.0
listener 8883 0.0.0.0   #ssl/tls 端口
```

## 应用配置

1. 重启 mosquitto 服务
```sh
sudo systemctl restart mosquitto
```

2. 查看端口监听
```sh
niejinci@P8416176A011:~/playground/mosquitto$ sudo netstat -aptn |grep 1883
tcp        0      0 0.0.0.0:1883            0.0.0.0:*               LISTEN      17821/mosquitto
```
没有看到ipv6地址，因为前面配置的监听器指定的是ipv4地址，如果要同时支持ipv4, ipv6地址，配置为: listener 1883 *

3. 检查日志

## 测试远程连接

```sh
#订阅
mosquitto_sub -h <your_server_ip> -p 1883 -u <username> -P <password> -t test/topic

#发布
mosquitto_pub -h <your_server_ip> -p 1883 -u <username> -P <password> -t test/topic -m "Hello"
```

场景1：

1. 客户端1订阅 (在 windows 上使用 mosquitto_sub 工具)
```sh
njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_sub.exe -v -h 192.168.192.124 -u njc -P 1009 -t test/topic
test/topic Hello
```

2. 客户端2发布 (在 Linux 上使用 mosquitto_pub 工具)
```sh
niejinci@P8416176A011:~/playground/mosquitto$ mosquitto_pub -h localhost -p 1883 -u njc -P 1009 -t test/topic -m "Hello"
```

场景2：

1. 客户端1订阅 (在 windows 上使用 mosquitto_sub 工具)
```sh
njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_sub.exe -h 192.168.192.124 -u njc -P 1009 -t test/topic
gugu
```

2. 客户端1发布 (在 windows 上使用 mosquitto_pub 工具)
```sh
njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_pub.exe -h 192.168.192.124 -p 1883 -u njc -P 1009 -t test/topic -m "gugu"
```

3. 客户端2订阅 (在 Linux 上使用 mosquitto_sub 工具)
```sh
niejinci@P8416176A011:~/playground/mosquitto$ mosquitto_sub -h localhost -p 1883 -u njc -P 1009 -t test/topic
gugu
```

# 参考

[mosquitto用户名和密码认证-配置和测试](http://www.steves-internet-guide.com/mqtt-username-password-example/)

