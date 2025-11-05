[toc]
***

# acl

你不仅可以使用用户名和密码来限制对 mqtt **代理**的访问，你也可以使用acl(access control list)来限制对**主题**的访问。

除非你运行在一个开放的代理上，否则你会想要限制对主题的访问，因此只有授权的用户/客户端能发布和订阅到主题。

**主题限制**在代理端配置，跟客户端的配置无关。

**主题限制**在acl文件中完成。

为了启用主题限制，你需要编辑 mosquitto.conf 文件。

**注意**在修改 mosquitto.conf 文件前，记得备份他。

acl 的配置在章节 [Default authentication and topic access control]

你需要添加以下行:
```sh
acl_file /etc/mosquitto/aclfile
```
在安装 mosquitto 的时候会带一个默认的 acfile:
cat /etc/mosquitto/aclfile.example
```sh
# This affects access control for clients with no username.
topic read $SYS/#

# This only affects clients with username "roger".
user roger
topic foo/bar

# This affects all clients.
pattern write $SYS/broker/connection/%c/state
```
默认的 acl 文件限制非常严格，如果按此实施，几乎会限制所有用户和客户端对几乎所有主题的访问。

**一般的规则是，默认情况下，你会被拒绝访问除非显式允许。**

该文件有3个有效的章节：

- 一般章节

- 用户特定章节

- 客户端或用户id章节

## 一般章节

**开始的条目以关键字 topic 开始，它适用于所有没有提供用户名的客户端。**

如果客户端提供了用户名，则此部分中的条目将被忽略。

默认文件中的条目是
```sh
topic read $SYS/#
```
这给任何没有向主题 $SYS/# 提供用户名的客户端提供了读权限。(订阅)

## 用户章节

该章节使用关键字 user

每个用户有主题条目，该条目定义了访问权限。默认文件包含以下条目：
```sh
user roger
topic foo/bar
```
该条目仅仅在客户端提供的用户名时才生效, 否则将被忽略。

**该条目的含义是，名字为 roger 的客户端能发布，订阅到主题 foo/bar，其他用户不能发布，订阅到任何主题。**(类似白名单，只有在白名单中的才可以访问，其他的都是拒绝)

注意：topic foo/bar 跟 topic readwrite foo/bar 一样

## 客户端或id章节

每个客户端会提供一个客户端ID

该章节的条目只适用于具有该客户端ID的客户端。

默认文件的条目是：
```sh
pattern write $SYS/broker/connection/%C/state
```
这意味着名称或ID为 P1 的客户端能发布到主题：
```
$SYS/broker/connection/P1/state
```

名称或ID为 P2 的客户端能发布到主题：
```
$SYS/broker/connection/P2/state
```

P1 不能发布到
```
$SYS/broker/connection/P2/state
```

注意，一般章节和用户章节中的条目也要考虑到，并且可能允许更多的访问权限。

用户id(user id) 的使用方式类似
```
pattern readwrite phone/inbox/%u/#
```
允许用户 roger 发布和订阅到：
```
phone/inbox/roger/#
```

# 检测访问控制限制

遗憾的是，检查 acl 限制并不容易，因为它不会通知客户端。

这意味着，如果一个客户端订阅到某个主题时被 acl 拒绝了，客户端并不知道它被拒绝了，因为它收到了肯定的确认。

此外，如果客户端发布到一个主题时被 acl 拒绝了，客户端再一次不知道他被拒绝了，因为它收到了肯定的确认。(下面的示例会说明)

真正检测问题的唯一方法是定义和发布到一个主题，然后检查发布的消息。

# 访问控制示例 - 一般设置

在下面的示例中，我们会做：

1. 订阅和发布到主题，不带 acl 配置
2. 订阅和发布到主题，带默认 acl 配置
3. 修改默认 aclfile 以允许订阅，然后订阅和发布到主题
4. 修改默认 aclfile 以允许订阅和发布，然后订阅和发布到主题

## 示例1-订阅和发布到主题，不带 acl 配置

不带 acl 配置时，我们可以自由订阅和发布到任何主题。

1. 客户端1 订阅
```sh
njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_sub.exe -h 192.168.192.124 -u njc -P 1009 -t house/#
Hello
```

2. 客户端2 发布
```sh
mosquitto_pub -h localhost -p 1883 -u njc -P 1009 -t house/room1 -m "Hello"
```

## 示例2-订阅和发布到主题，带默认 acl 配置

使用默认 aclfile, 我们被限制为只能读主题: $SYS

下面示例，我们发布到 house/sensor1, 订阅到 house/#

1. 客户端1 订阅
```sh
njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_sub.exe -h 192.168.192.124 -t house/#
```

2. 客户端2 发布
```sh
mosquitto_pub -h localhost -p 1883 -t house/sensor1 -m "sensor1"
```
客户端1没有收到订阅的消息。

查看日志：
```sh
1757318011: New connection from 192.168.192.123:57800 on port 1883.
1757318011: New client connected from 192.168.192.123:57800 as auto-4109998E-55CD-0F64-AD95-60FC27860A95 (p2, c1, k60).
1757318011: No will message specified.
1757318011: Sending CONNACK to auto-4109998E-55CD-0F64-AD95-60FC27860A95 (0, 0)
1757318011: Received SUBSCRIBE from auto-4109998E-55CD-0F64-AD95-60FC27860A95
1757318011:     house/# (QoS 0)
1757318011: auto-4109998E-55CD-0F64-AD95-60FC27860A95 0 house/#
1757318011: Sending SUBACK to auto-4109998E-55CD-0F64-AD95-60FC27860A95
1757318018: New connection from 127.0.0.1:48796 on port 1883.
1757318018: New client connected from 127.0.0.1:48796 as auto-2873037D-3E94-F91E-D855-A07DF41797FE (p2, c1, k60).
1757318018: No will message specified.
1757318018: Sending CONNACK to auto-2873037D-3E94-F91E-D855-A07DF41797FE (0, 0)
1757318018: Denied PUBLISH from auto-2873037D-3E94-F91E-D855-A07DF41797FE (d0, q0, r0, m0, 'house/sensor1', ... (7 bytes))
1757318018: Received DISCONNECT from auto-2873037D-3E94-F91E-D855-A07DF41797FE
1757318018: Client auto-2873037D-3E94-F91E-D855-A07DF41797FE disconnected.
```

## 示例3-订阅和发布到主题-修改aclfile

我们修改默认 aclfile, 以允许订阅到主题 houme/#, 设置为
```sh
topic read house/#
```
发布，订阅的操作同示例2，结果订阅这还是没有收到发布的消息。

## 示例4-订阅和发布到主题-修改aclfile

我们修改默认 aclfile, 以允许订阅和发布到主题 houme/#, 设置为
```sh
topic readwrite house/#
```

1. 客户端1 订阅
```sh
njc@LAPTOP-OOVIOO1M:/mnt/d/mqtt-install-here/mosquitto$ ./mosquitto_sub.exe -h 192.168.192.124 -t house/#
okok1
```

2. 客户端2 发布
```sh
mosquitto_pub -h localhost -p 1883 -t house/sensor1 -m "okok1"
```

操作对应的日志
```sh
1757318518: New connection from 192.168.192.123:65003 on port 1883.
1757318518: New client connected from 192.168.192.123:65003 as auto-8F682227-8C81-DC0F-565E-8799B876F4AE (p2, c1, k60).
1757318518: No will message specified.
1757318518: Sending CONNACK to auto-8F682227-8C81-DC0F-565E-8799B876F4AE (0, 0)
1757318518: Received SUBSCRIBE from auto-8F682227-8C81-DC0F-565E-8799B876F4AE
1757318518:     house/# (QoS 0)
1757318518: auto-8F682227-8C81-DC0F-565E-8799B876F4AE 0 house/#
1757318518: Sending SUBACK to auto-8F682227-8C81-DC0F-565E-8799B876F4AE

1757318525: New connection from 127.0.0.1:51186 on port 1883.
1757318525: New client connected from 127.0.0.1:51186 as auto-D0F11AFC-DF00-9BCD-A37C-AB0730407F05 (p2, c1, k60).
1757318525: No will message specified.
1757318525: Sending CONNACK to auto-D0F11AFC-DF00-9BCD-A37C-AB0730407F05 (0, 0)
1757318525: Received PUBLISH from auto-D0F11AFC-DF00-9BCD-A37C-AB0730407F05 (d0, q0, r0, m0, 'house/sensor1', ... (5 bytes))
1757318525: Sending PUBLISH to auto-8F682227-8C81-DC0F-565E-8799B876F4AE (d0, q0, r0, m0, 'house/sensor1', ... (5 bytes))
1757318525: Received DISCONNECT from auto-D0F11AFC-DF00-9BCD-A37C-AB0730407F05
1757318525: Client auto-D0F11AFC-DF00-9BCD-A37C-AB0730407F05 disconnected.
```

# 访问控制示例 - 用户限制

**用户限制在客户端提供用户名称时触发。**

如果客户端提供了用户名称，那么会检查该用户的 acl 列表。

**用户名称限制会覆盖一般限制**：意思是如果**一般限制**允许访问主题，如果客户端提供了用户名称，而用户名称在acl中并没有条目显式允许其访问主题，那么该用户会被拒绝。**(优先级：用户限制 > 一般限制)**

# 访问控制示例 - 客户端设置

客户端设置通常使用客户端id作为模式匹配的一部分。你通常看到的条目是这样：
```sh
pattern readwrite house/%c/#
```
该设置会允许具有客户端id=python1的客户端发布和订阅主题: house/python1/#

客户端ip=python1的客户端不能发布和订阅到主题: house/lights/#

**客户端设置和一般设置是累加的**这意味着如果客户端设置不允许，但是一般设置允许，结果是允许。(**跟或逻辑一样：任意一个运行结果就是允许**)

**客户端设置会覆盖用户设置**这意味着如果客户端设置允许客户端发布和订阅到主题，那么他们就被允许，而不管用户设置是什么。

下表总结了: 一般，用户，客户端设置：

| 一般设置 | 用户设置 | 客户端发送带用户名称 | 客户端设置 | 结果 |
|----------|----------|----------------------|------------|------|
| 空       | 空       | 否                   | 空         |  拒绝    |
| 配置     | 空或配置 | 否                   | 空         | 取决于一般设置     |
| 空或配置 | 空       | 是                   | 空         | 拒绝     |
| 空或配置 | 配置     | 是                   | 空         | 取决于用户配置     |
| 空或配置 | 空或配置 | 否                   | 配置       | 客户端配置和一般配置的组合     |
| 空或配置 | 空或配置 | 是                   | 配置       |      |

## 表格结构说明

这张图片展示了 Mosquitto MQTT 代理中 ACL (Access Control List) 配置的优先级和结果矩阵。让我详细分析表格中的内容：

### 表格结构说明

这个表格描述了在不同配置组合下的访问控制结果，包含以下列：

- **General Settings**: 全局设置状态
- **User Settings**: 用户级别设置状态  
- **Client sends Username**: 客户端是否发送用户名
- **Client Settings**: 客户端级别设置状态
- **Result**: 最终的访问控制结果

### 逐行分析

#### 第1行：全部空白
- **配置**: 全局空白、用户空白、无用户名、客户端空白
- **结果**: **Denied** (拒绝)
- **分析**: 没有任何配置时，默认拒绝访问

#### 第2行：仅全局配置
- **配置**: 全局已配置、用户空白或已配置、无用户名、客户端空白
- **结果**: **Depends on General settings** (取决于全局设置)
- **分析**: 当没有用户名时，只能依赖全局设置来决定访问权限

#### 第3行：有用户名但用户设置空白
- **配置**: 全局空白或已配置、用户空白、有用户名、客户端空白
- **结果**: **Denied** (拒绝)
- **分析**: 虽然发送了用户名，但没有对应的用户设置，所以拒绝访问 （没有白名单）

#### 第4行：用户设置存在但全局设置优先
- **配置**: 全局空白或已配置、用户已配置、有用户名、客户端空白
- **结果**: **Depends on User settings. General settings don't apply** (取决于用户设置，全局设置不适用)
- **分析**: 用户级设置优先于全局设置

#### 第5行：客户端设置存在，无用户名
- **配置**: 全局空白或已配置、用户空白或已配置、无用户名、客户端已配置
- **结果**: **Combination of General and Client settings** (全局和客户端设置的组合)
- **分析**: 没有用户认证时，结合全局和客户端设置

#### 第6行：完整配置 - 客户端设置优先
- **配置**: 全局空白或已配置、用户空白或已配置、有用户名、客户端已配置
- **结果**: **Client Settings will override user settings and user settings make General settings irrelevant** (客户端设置覆盖用户设置，用户设置使全局设置失效)
- **分析**: 这是优先级最高的情况

## ACL 优先级总结

根据这个表格，Mosquitto 的 ACL 优先级顺序为：

1. **Client Settings** (最高优先级) - 客户端特定设置
2. **User Settings** - 用户级别设置
3. **General Settings** (最低优先级) - 全局默认设置

## 实际应用建议

### 配置策略
```conf
# 全局默认 - 拒绝所有
acl_file /etc/mosquitto/acl.conf

# ACL 文件示例 (/etc/mosquitto/acl.conf)
# 全局默认设置
topic deny #

# 用户级别设置
user alice
topic readwrite sensors/+
topic read logs/#

# 客户端级别设置 (基于 Client ID)
user bob
topic readwrite home/+

# 模式匹配
pattern readwrite $SYS/client/%c
```

### 最佳实践

1. **默认拒绝**: 全局设置默认拒绝所有访问
2. **用户授权**: 为特定用户配置必要的主题访问权限
3. **客户端细化**: 使用客户端 ID 进行更精细的控制
4. **最小权限原则**: 只授予必要的访问权限

这个优先级矩阵帮助理解在复杂环境中如何正确配置 MQTT ACL 规则。


# 设置示例

## 示例1-用户设置

```conf
# 一般设置
readwrite topic #

# 用户设置
user Roger
topic readwrite house/#

# 客户端设置
# 空配置
```

结果：

只有用户 Roger 能发布订阅到 house/#;

如果客户端不发送用户名称，那么该客户端能发布和订阅到所有主题，一般设置： readwrite topic # 起作用

## 示例2-用户和客户端设置

```conf
# 一般设置
# 空配置

# 用户设置
user Roger
topic readwrite house/P1/#

# 客户端设置
pattern readwrite house/%C/#
```

- %C 是 mosquitto 的内置变量，代表 Client ID(客户端标识符)，在运行时会被客户端ID替换。

结果

如果客户端的ID是 Pthon1, 那么他可以发布和订阅到主题 house/Python1/# 而不管用户设置。

但是只有用户 roger 可以发布和订阅到主题: house/P1/#

**注意** 主题名称和用户名称是大小写敏感的。用户 roger 跟用户 Roger 不是同一个，主题 home/Python1/# 跟主题 home/python1/# 不是同一个。

## 场景的问和答

1. 如何知道我发布的消息是被代理拒绝了或者丢失了
- 客户端无法判断

2. acl 用户章节中的用户需要在密码文件中吗？
- 不需要，仅从访问控制列表(acl)功能生效的角度说，无需添加，但是如果同时启用了用户名和密码认证功能，则必须将该用户添加到密码文件中。

### 补充说明（便于理解背景）：
- **ACL（Access Control List，访问控制列表）**：MQTT  broker（如 Mosquitto）中用于限制用户/客户端对主题（Topic）的操作权限（如发布、订阅）的配置，核心是**授权**（判断能否做某事）。

- **用户名密码认证**：用于验证客户端连接时提供的用户名和密码是否合法的机制，核心是**鉴权**（判断是谁、是否有权限连接）。

- 两者逻辑独立：仅配置 ACL 时，只需在 ACL 规则中指定用户名即可生效（无需密码验证）；但如果同时开启了密码认证，系统会先检查密码文件中是否存在该用户及密码是否正确，再执行 ACL 权限判断。(**先鉴权，再授权**)

mosquitto_ctrl 工具是 mosquitto v2 中引入的，用于在 mosquitto 代理中动态更改用户和acl.

它可以有效的替换密码和aclfile和设置，但是默认不启用，并且仅在组织拥有大量且频繁更改的代理时才可能使用。[Using the Mosquitto_ctrl Tool](http://www.steves-internet-guide.com/using-the-mosquitto_ctrl-tool/)

# 总结

你可以通过配置acl限制对代理的访问。

acl 能应用于用户，客户端和主题。

在 mqttv3.1.1 中，从客户端的角度来看，不容易知道是否应用了acl, 因为没有通知。

1. 客户端设置覆盖用户设置
2. 用户设置覆盖一般设置
3. 客户端设置跟一般设置相加


# 参考

[mosquitto acl-配置和测试mqtt主题限制](http://www.steves-internet-guide.com/topic-restriction-mosquitto-configuration/)