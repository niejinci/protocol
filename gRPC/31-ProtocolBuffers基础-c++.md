[toc]
***

一个基础的c++程序员介绍如何使用 protocol buffers.

本教程向c++程序员提供了使用 protocol buffers的基本介绍。通过创建一个简单的示例应用程序，它将向你展示如何：

- 在 .proto 文件中定义格式

- 使用 protocol buffer 编译器

- 使用 c++ 协议缓冲区 api 来写入和读取消息

这不是在 c++ 中使用 protocol buffer 的完整指南。更多详情，参考 

- [Language Guide (proto 3) ](https://protobuf.dev/programming-guides/proto3/)

- [c++ api](https://protobuf.dev/reference/cpp/api-docs/)

- [C++ Generated Code Guide](https://protobuf.dev/reference/cpp/cpp-generated/)

- [Encoding](https://protobuf.dev/programming-guides/encoding/)

# 问题域

我们将要使用的示例是一个非常简单的“地址簿”应用程序，它可以从文件中读取和写入人员的联系方式。地址簿中的每个人都有姓名、ID、电子邮件地址和联系电话。

如何序列化和检索这种结构化数据？有几种方法可以解决这个问题：

- 原始内存数据结构可以以二进制形式发送/保存。随着时间的推移，这种方法会变得脆弱，因为接收/读取代码必须使用完全相同的内存布局、字节序等进行编译。此外，随着文件以原始格式积累数据，以及使用该格式的软件副本四处传播，扩展格式将变得非常困难。

- 您可以发明一种临时方法将数据项编码为单个字符串，例如将 4 个整数编码为“12:3:-23:67”。这是一种简单灵活的方法，尽管它需要编写一次性的编码和解析代码，并且解析过程会产生少量的运行时开销。这种方法最适合编码非常简单的数据。

- 将数据序列化为 XML。这种方法非常有吸引力，因为 XML 在某种程度上易于人类阅读，并且有很多语言的绑定库。如果您想与其他应用程序/项目共享数据，这可能是一个不错的选择。然而，众所周知，XML 占用大量空间，对其进行编码/解码会严重影响应用程序的性能。此外，浏览 XML DOM 树比浏览类中的简单字段通常要复杂得多。

除了这些选项之外，您还可以使用协议缓冲区。协议缓冲区是解决此问题的灵活、高效且自动化的解决方案。使用协议缓冲区，您可以编写一个 .proto 来描述要存储的数据结构。在此基础上，协议缓冲区编译器会创建一个类，该类使用高效的二进制格式实现对协议缓冲区数据的自动编码和解析。生成的类为构成协议缓冲区的字段提供 getter 和 setter 方法，并负责将协议缓冲区作为一个单元进行读写操作。重要的是，协议缓冲区格式支持随时间扩展格式，以便代码仍然可以读取以旧格式编码的数据。

# 定义协议格式

要创建你的地址簿应用，你需要从 .proto 文件开始。.proto 文件中的定义很简单：你为每个你想序列化的数据结构添加一个消息，然后指定消息中每个字段的名称和类型。下面的 .proto 文件定义了你的消息: addressbook.proto

```sh
edition = "2023";

package tutorial;

message Person {
    string name = 1;
    int32 id = 2;
    string email = 3;

    enum PhoneType {
        PHONE_TYPE_UNSPECIFIED = 0;
        PHONE_TYPE_MOBILE = 1;
        PHONE_TYPE_HOME = 2;
        PHONE_TYPE_WORK = 3;
    }

    message PhoneNumber {
        string number = 1;
        PhoneType type = 2;
    }

    repeated PhoneNumber phones = 4;
}

message AddressBook {
    repeated Person people = 1;
}
```
如你所见，其语法类似 c++，逐一解释其各个部分：

1. edition
.proto 文件以 edition 开始。 edition 取代了旧版的 syntax = "proto2" 和 syntax = "proto3" 声明，并提供了一个更灵活的方式来随着时间推移改进语言。

2. package
package 声明能用于防止不同项目之间的名称冲突。在c++中，生成的类会位于跟 package 名称同名的名称空间中。

3. message
message 定义，message 是包含一组不同类型字段的聚合。许多标准简单数据类型可以作为字段类型，包括：bool, int32, float, double, string

你也可以使用定义的消息作为其他消息字段的类型，在上面示例中，消息 Person 中包含消息 PhoneNumber, 消息 AddressBook 中包含消息 Person 。

消息也可以嵌套定义：在一个消息中定义另一个消息 - PhoneNumber 定义在 Person 中。

也可以定义枚举类型。

4. =1， =2
每个字段后面的 =1 标记标识了该字段在二进制编码中使用的唯一字段号。字段编号: 1-15 比更高的编号在编码时使用少一个字节，因此作为一种优化，你可以将这些编号分配给常用或重复的元素，而将编号16及以上留给不常用的元素。

字段可以是以下几种类型之一：

- 单一（singular）：默认情况下，字段是可选的，这意味着该字段可以设置，也可以不设置。如果单一字段未被设置，则会采用类型特定的默认值：数值类型为零，字符串类型为空字符串，布尔类型为 false，枚举类型为第一个定义的枚举值（该值必须为 0）。请注意，不能显式将字段设置为单一类型。上述描述适用于非重复字段。

- 重复（repeated）：该字段可以重复出现任意次数（包括零次）。重复值的顺序会被保留。**可以将重复字段视为动态大小的数组。**

在早期版本的 protobuf 中，曾经存在 required 关键字，但由于其易碎性，现代版本的 protobuf 已不再支持（不过，editions 提供了启用该功能的方式，以实现向后兼容）。

关于如何编写 .proto 文件（包括所有可能的字段类型），你可以参考《Protocol Buffer 语言指南》。不过，不要期待能够像类继承那样的机制——协议缓冲区并不支持该特性。

# 编译你的协议缓冲区

现在你有了一个 .proto 文件，下一件要做的事情是生成你需要读/写 AddressBook 消息的类。为此，你需要在 .proto 文件上运行 protocol buffer 编译器。

1. 安装编译器
2. 运行编译器，指定源目录(如果不指定就是当前目录)，目的目录(你希望生成代码的存放地方)，.proto 文件路径
```sh
# protoc -I=$SRC_DIR --cpp_out=$DST_DIR $SRC_DIR/addressbook.proto

protoc --cpp_out=/home/niejinci/playground/protocol-buffer ./addressbook.proto
```
因为你需要 c++ 类，所以你使用 cpp_out 选项，其他支持的语言提供了类似的选项。

这会在目的目录生成文件：

- addressbook.pb.h,     声明生成类的头文件
- addressbook.pb.cc,    类实现

# protocol buffer api

让我们查看一些生成的代码，看看编译器为你创建了哪些类和函数。查看 addressbook.pb.h ，你会发现在 addressbook.proto 中指定的每条消息都有一个对应的类。仔细查看 Person 类，你会发现编译器为每个字段生成了访问器。例如，对于 name 、 id 、 email 和 phones 字段，有以下方法：
```cpp
  // string name = 1;
  bool has_name() const;
  void clear_name() ;
  const ::std::string& name() const;
  template <typename Arg_ = const ::std::string&, typename... Args_>
  void set_name(Arg_&& arg, Args_... args);
  ::std::string* PROTOBUF_NONNULL mutable_name();
  [[nodiscard]] ::std::string* PROTOBUF_NULLABLE release_name();
  void set_allocated_name(::std::string* PROTOBUF_NULLABLE value);

  private:
  const ::std::string& _internal_name() const;
  PROTOBUF_ALWAYS_INLINE void _internal_set_name(const ::std::string& value);
  ::std::string* PROTOBUF_NONNULL _internal_mutable_name();

  public:
  // string email = 3;
  bool has_email() const;
  void clear_email() ;
  const ::std::string& email() const;
  template <typename Arg_ = const ::std::string&, typename... Args_>
  void set_email(Arg_&& arg, Args_... args);
  ::std::string* PROTOBUF_NONNULL mutable_email();
  [[nodiscard]] ::std::string* PROTOBUF_NULLABLE release_email();
  void set_allocated_email(::std::string* PROTOBUF_NULLABLE value);

  private:
  const ::std::string& _internal_email() const;
  PROTOBUF_ALWAYS_INLINE void _internal_set_email(const ::std::string& value);
  ::std::string* PROTOBUF_NONNULL _internal_mutable_email();

  public:
  // int32 id = 2;
  bool has_id() const;
  void clear_id() ;
  ::int32_t id() const;
  void set_id(::int32_t value);

  private:
  ::int32_t _internal_id() const;
  void _internal_set_id(::int32_t value);
```
如你所见，getter 方法的名称与字段名称完全一致（均为小写），而 setter 方法则以 set_ 开头。对于具有显式存在性跟踪的单一字段，还存在 has_ 方法，用于判断该字段是否已被设置（返回 true 表示已设置）。最后，每个字段都拥有 clear_ 方法，用于将字段重置为默认状态（即取消设置）。

以数值类型的 id 字段为例，其仅具有上述基本的访问器方法；而 name 和 email 字段由于是字符串类型，还多了一些额外方法——比如 mutable_ getter，可获取字符串的直接指针，以及一个额外的 setter。注意，即使 email 字段尚未设置，也可以调用 mutable_email()，它会自动初始化为一个空字符串。如果本例中有一个 repeated 消息字段，它同样会有一个 mutable_ 方法，但不会有 set_ 方法。

重复字段还包含一些特殊方法——以 repeated phones 字段为例，其方法包括：

- 检查重复字段的 _size（即与该 Person 关联的电话号码数量）。
- 通过索引获取指定的电话号码。
- 在指定索引处更新已有的电话号码。
- 向消息中添加一个新的电话号码，随后可以进行编辑（对于重复的标量类型，add_ 方法允许直接传入新值）。

有关协议编译器针对特定字段定义所生成成员的详细信息，请参阅 C++ 生成代码参考文档。

# 枚举和嵌套类

生成的代码中包含了一个 PhoneType 枚举类型，对应于你的 .proto 文件中的枚举。你可以通过 Person::PhoneType 来引用该类型，通过 Person::PHONE_TYPE_MOBILE、Person::PHONE_TYPE_HOME 和 Person::PHONE_TYPE_WORK 来引用其枚举值（虽然具体实现细节稍微复杂一些，但你无需了解这些细节即可正常使用该枚举）。
```cpp
enum Person_PhoneType : int {
  Person_PhoneType_PHONE_TYPE_UNSPECIFIED = 0,
  Person_PhoneType_PHONE_TYPE_MOBILE = 1,
  Person_PhoneType_PHONE_TYPE_HOME = 2,
  Person_PhoneType_PHONE_TYPE_WORK = 3,
  Person_PhoneType_Person_PhoneType_INT_MIN_SENTINEL_DO_NOT_USE_ =
      ::std::numeric_limits<::int32_t>::min(),
  Person_PhoneType_Person_PhoneType_INT_MAX_SENTINEL_DO_NOT_USE_ =
      ::std::numeric_limits<::int32_t>::max(),
};

  static constexpr PhoneType PHONE_TYPE_UNSPECIFIED = Person_PhoneType_PHONE_TYPE_UNSPECIFIED;
  static constexpr PhoneType PHONE_TYPE_MOBILE = Person_PhoneType_PHONE_TYPE_MOBILE;
  static constexpr PhoneType PHONE_TYPE_HOME = Person_PhoneType_PHONE_TYPE_HOME;
  static constexpr PhoneType PHONE_TYPE_WORK = Person_PhoneType_PHONE_TYPE_WORK;
```

编译器还为你生成了一个嵌套类，名为 Person::PhoneNumber。如果查看源码，你会发现实际的类名称是 Person_PhoneNumber，但在 Person 内部定义了一个 typedef，使你可以像使用嵌套类一样来操作它。唯一需要注意的是，如果你希望在其他文件中对该类进行前置声明（forward-declare），由于 C++ 不允许对嵌套类型进行前置声明，你只能对 Person_PhoneNumber 进行前置声明。
```cpp
  using PhoneNumber = Person_PhoneNumber;
  using PhoneType = Person_PhoneType;
```

# 标准消息方法

每个消息类也包含一系列方法，允许你检查或者操作整个消息，包括：

- bool IsInitialized() const; ：检查是否已设置所有必填字段。

- string DebugString() const; ：返回消息的人类可读表示，对于调试特别有用。

- void CopyFrom(const Person& from); ：用给定消息的值覆盖该消息。

- void Clear(); ：将所有元素清除回空状态。

这些方法和下一节描述的 I/O 方法实现了 所有 C++ 协议缓冲区类共享的 Message 接口。更多信息， 参见 [完整的 Message API 文档](https://protobuf.dev/reference/cpp/api-docs/google.protobuf.message/#Message)

# 解析和序列化

最后，每个协议缓冲区类都包含用于使用协议缓冲区二进制格式读写所选类型消息的方法，包括：

- bool SerializeToString(string* output) const; ：序列化消息并将字节存储在给定的字符串中。请注意，这些字节是二进制的，而不是文本；我们仅将 string 类用作便捷的容器。

- bool ParseFromString(const string& data); ：根据给定的字符串解析消息。

- bool SerializeToOstream(ostream* output) const; ：将消息写入给定的 C++ ostream 。

- bool ParseFromIstream(istream* input); ：解析来自给定 C++ istream 消息。

这些只是为解析和序列化提供的几个选项。 查看 [Message API 参考](https://protobuf.dev/reference/cpp/api-docs/google.protobuf.message/#Message)  以获取完整列表。

# 写消息

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include "addressbook.pb.h"
using namespace std;

// This function fills in a Person message based on user input.
void PromptForAddress(tutorial::Person& person) {
  cout << "Enter person ID number: ";
  int id;
  cin >> id;
  person.set_id(id);
  cin.ignore(256, '\n');

  cout << "Enter name: ";
  getline(cin, *person.mutable_name());

  cout << "Enter email address (blank for none): ";
  string email;
  getline(cin, email);
  if (!email.empty()) {
    person.set_email(email);
  }

  while (true) {
    cout << "Enter a phone number (or leave blank to finish): ";
    string number;
    getline(cin, number);
    if (number.empty()) {
      break;
    }

    tutorial::Person::PhoneNumber* phone_number = person.add_phones();
    phone_number->set_number(number);

    cout << "Is this a mobile, home, or work phone? ";
    string type;
    getline(cin, type);
    if (type == "mobile") {
      phone_number->set_type(tutorial::Person::PHONE_TYPE_MOBILE);
    } else if (type == "home") {
      phone_number->set_type(tutorial::Person::PHONE_TYPE_HOME);
    } else if (type == "work") {
      phone_number->set_type(tutorial::Person::PHONE_TYPE_WORK);
    } else {
      cout << "Unknown phone type. Using default." << endl;
    }
  }
}

// Main function:  Reads the entire address book from a file,
//   adds one person based on user input, then writes it back out to the same
//   file.
int main(int argc, char* argv[]) {
  // Verify that the version of the library that we linked against is
  // compatible with the version of the headers we compiled against.
  GOOGLE_PROTOBUF_VERIFY_VERSION;

  if (argc != 2) {
    cerr << "Usage:  " << argv[0] << " ADDRESS_BOOK_FILE" << endl;
    return -1;
  }

  tutorial::AddressBook address_book;

  {
    // Read the existing address book.
    fstream input(argv[1], ios::in | ios::binary);
    if (!input) {
      cout << argv[1] << ": File not found.  Creating a new file." << endl;
    } else if (!address_book.ParseFromIstream(&input)) {
      cerr << "Failed to parse address book." << endl;
      return -1;
    }
  }

  // Add an address.
  PromptForAddress(*address_book.add_people());

  {
    // Write the new address book back to disk.
    fstream output(argv[1], ios::out | ios::trunc | ios::binary);
    if (!address_book.SerializeToOstream(&output)) {
      cerr << "Failed to write address book." << endl;
      return -1;
    }
  }

  // Optional:  Delete all global objects allocated by libprotobuf.
  google::protobuf::ShutdownProtobufLibrary();

  return 0;
}
```

编译命令
```sh
g++ -std=c++17 write_addressbook.cpp addressbook.pb.cc \
    -I/home/niejinci/.local/include \
    -L/home/niejinci/.local/lib \
    -Wl,--start-group \
    -lprotobuf \
    -lutf8_range \
    -labsl_decode_rust_punycode \
    -labsl_throw_delegate \
    -labsl_demangle_rust \
    -labsl_base -labsl_city -labsl_civil_time -labsl_cord -labsl_cord_internal -labsl_cordz_functions -labsl_cordz_handle -labsl_cordz_info -labsl_cordz_sample_token -labsl_crc32c -labsl_crc_cord_state -labsl_crc_cpu_detect -labsl_crc_internal -labsl_debugging_internal -labsl_demangle_internal -labsl_die_if_null -labsl_examine_stack -labsl_exponential_biased -labsl_failure_signal_handler -labsl_flags_commandlineflag -labsl_flags_commandlineflag_internal -labsl_flags_config -labsl_flags_internal -labsl_flags_marshalling -labsl_flags_parse -labsl_flags_private_handle_accessor -labsl_flags_program_name -labsl_flags_reflection -labsl_flags_usage -labsl_flags_usage_internal -labsl_graphcycles_internal -labsl_hash -labsl_hashtablez_sampler -labsl_int128 -labsl_kernel_timeout_internal -labsl_leak_check -labsl_log_flags -labsl_log_globals -labsl_log_initialize -labsl_log_internal_check_op -labsl_log_internal_conditions -labsl_log_internal_fnmatch -labsl_log_internal_format -labsl_log_internal_globals -labsl_log_internal_log_sink_set -labsl_log_internal_message -labsl_log_internal_nullguard -labsl_log_internal_proto -labsl_log_internal_structured_proto -labsl_log_severity -labsl_log_sink -labsl_low_level_hash -labsl_malloc_internal -labsl_periodic_sampler -labsl_poison -labsl_random_distributions -labsl_random_internal_distribution_test_util -labsl_random_internal_entropy_pool -labsl_random_internal_platform -labsl_random_internal_randen -labsl_random_internal_randen_hwaes -labsl_random_internal_randen_hwaes_impl -labsl_random_internal_randen_slow -labsl_random_internal_seed_material -labsl_random_seed_gen_exception -labsl_random_seed_sequences -labsl_raw_hash_set -labsl_raw_logging_internal -labsl_scoped_set_env -labsl_spinlock_wait -labsl_stacktrace -labsl_status -labsl_statusor -labsl_strerror -labsl_str_format_internal -labsl_strings -labsl_strings_internal -labsl_string_view -labsl_symbolize -labsl_synchronization -labsl_time -labsl_time_zone -labsl_tracing_internal -labsl_utf8_for_code_point -labsl_vlog_config_internal \
    -Wl,--end-group \
    -lpthread -ldl -lm \
    -o add_person_cpp
```

编译过程中遇到了 undefined 的错误，依靠 gemini2.5 pro 解决了问题，参考: D:\my-ai-conversations\2025-09-10-如何基于网页内容跟ai提问.md

# 读消息

如果你无法从地址簿中读取信息，地址簿就没啥用了。下面示例程序读取上面示例程序创建的文件，然后打印读取的信息。

```cpp
// read_addressbook.cc

#include <iostream>
#include <fstream>
#include <string>
#include "addressbook.pb.h"
using namespace std;

// Iterates though all people in the AddressBook and prints info about them.
void ListPeople(const tutorial::AddressBook& address_book) {
    for (const auto& person : address_book.people()) {
        std::cout << "Person ID: " << person.id() << "\n";
        std::cout << "\tName: " << person.name() << "\n";
        std::cout << "\tEmail: " << person.email() << "\n";

        for (const auto& phone : person.phones()) {
            switch (phone.type()) {
                case tutorial::Person::PHONE_TYPE_MOBILE:
                    std::cout << "\tMobile phone #: " << phone.number() << "\n";
                    break;
                case tutorial::Person::PHONE_TYPE_WORK:
                    std::cout << "\tWork phone #: " << phone.number() << "\n";
                    break;
                case tutorial::Person::PHONE_TYPE_HOME:
                    std::cout << "\tHome phone #: " << phone.number() << "\n";
                    break;
                default:
                    std::cout << "\tPhone #: " << phone.number() << "\n";
                    break;
            }
        }
    }
}

// Main function:  Reads the entire address book from a file and prints all
//   the information inside.
int main(int argc, char* argv[]) {
  // Verify that the version of the library that we linked against is
  // compatible with the version of the headers we compiled against.
  GOOGLE_PROTOBUF_VERIFY_VERSION;

  if (argc != 2) {
    cerr << "Usage:  " << argv[0] << " ADDRESS_BOOK_FILE" << endl;
    return -1;
  }

  tutorial::AddressBook address_book;

  {
    // Read the existing address book.
    fstream input(argv[1], ios::in | ios::binary);
    if (!address_book.ParseFromIstream(&input)) {
      cerr << "Failed to parse address book." << endl;
      return -1;
    }
  }

  ListPeople(address_book);

  // Optional:  Delete all global objects allocated by libprotobuf.
  google::protobuf::ShutdownProtobufLibrary();

  return 0;
}
```

编译命令
```sh
g++ -std=c++17 read_addressbook.cc addressbook.pb.cc \
    -I/home/niejinci/.local/include \
    -L/home/niejinci/.local/lib \
    -Wl,--start-group \
    -lprotobuf \
    -lutf8_range \
    -labsl_decode_rust_punycode \
    -labsl_throw_delegate \
    -labsl_demangle_rust \
    -labsl_base -labsl_city -labsl_civil_time -labsl_cord -labsl_cord_internal -labsl_cordz_functions -labsl_cordz_handle -labsl_cordz_info -labsl_cordz_sample_token -labsl_crc32c -labsl_crc_cord_state -labsl_crc_cpu_detect -labsl_crc_internal -labsl_debugging_internal -labsl_demangle_internal -labsl_die_if_null -labsl_examine_stack -labsl_exponential_biased -labsl_failure_signal_handler -labsl_flags_commandlineflag -labsl_flags_commandlineflag_internal -labsl_flags_config -labsl_flags_internal -labsl_flags_marshalling -labsl_flags_parse -labsl_flags_private_handle_accessor -labsl_flags_program_name -labsl_flags_reflection -labsl_flags_usage -labsl_flags_usage_internal -labsl_graphcycles_internal -labsl_hash -labsl_hashtablez_sampler -labsl_int128 -labsl_kernel_timeout_internal -labsl_leak_check -labsl_log_flags -labsl_log_globals -labsl_log_initialize -labsl_log_internal_check_op -labsl_log_internal_conditions -labsl_log_internal_fnmatch -labsl_log_internal_format -labsl_log_internal_globals -labsl_log_internal_log_sink_set -labsl_log_internal_message -labsl_log_internal_nullguard -labsl_log_internal_proto -labsl_log_internal_structured_proto -labsl_log_severity -labsl_log_sink -labsl_low_level_hash -labsl_malloc_internal -labsl_periodic_sampler -labsl_poison -labsl_random_distributions -labsl_random_internal_distribution_test_util -labsl_random_internal_entropy_pool -labsl_random_internal_platform -labsl_random_internal_randen -labsl_random_internal_randen_hwaes -labsl_random_internal_randen_hwaes_impl -labsl_random_internal_randen_slow -labsl_random_internal_seed_material -labsl_random_seed_gen_exception -labsl_random_seed_sequences -labsl_raw_hash_set -labsl_raw_logging_internal -labsl_scoped_set_env -labsl_spinlock_wait -labsl_stacktrace -labsl_status -labsl_statusor -labsl_strerror -labsl_str_format_internal -labsl_strings -labsl_strings_internal -labsl_string_view -labsl_symbolize -labsl_synchronization -labsl_time -labsl_time_zone -labsl_tracing_internal -labsl_utf8_for_code_point -labsl_vlog_config_internal \
    -Wl,--end-group \
    -lpthread -ldl -lm \
    -o read_addressbook
```

# 扩展协议缓冲区

在发布使用 Protocol Buffer 的代码后，您迟早会想要“改进” Protocol Buffer 的定义。如果您希望新版本的 Protocol Buffer 向后兼容，而旧版本的 Protocol Buffer 向前兼容（您几乎肯定会希望如此），那么您需要遵循一些规则。在新版本的 Protocol Buffer 中：

- 你不得更改任何现有字段的字段编号。

- 你可以删除 singular（单个）或 repeated（重复）类型的字段。

- 你可以添加新的 singular 或 repeated 字段，但必须使用全新的字段编号（也就是说，这些编号在此协议缓冲区中从未使用过，包括那些已被删除字段使用过的编号）。

（这些规则存在一些例外，但它们很少被使用。）

如果你遵守这些规则，旧代码将能顺利地读取新消息，并直接忽略任何新增的字段。对于旧代码而言，被删除的字段将直接取其默认值，而被删除的重复字段（repeated fields）将为空。新代码同样可以无缝地读取旧消息。但是，请记住，新添加的字段不会出现在旧消息中，因此在使用前，你需要通过检查它们是否持有默认值（例如，空字符串）来判断其是否存在。

# 优化技巧

C++ Protocol Buffers 库经过了极其深度的优化。然而，正确的使用方式还能进一步提升其性能。以下是一些能将该库性能压榨到极致的技巧：

# 参考

1. [Protocol Buffer Basics: C++](https://protobuf.dev/getting-started/cpptutorial/)
2. 翻译提示：
```
我需要你扮演一名专业的翻译，将以下英文文本翻译成简体中文。

# 英文原文
> [Fields can be one of the following:

singular: By default, fields are optional, meaning the field may or may not be set. If a singular field is not set, a type-specific default is used: zero for numeric types, the empty string for strings, false for bools, and the first defined enum value for enums (which must be 0). Note that you cannot explicitly set a field to singular. This is a description of a non-repeated field.

repeated: The field may be repeated any number of times (including zero). The order of the repeated values will be preserved. Think of repeated fields as dynamically sized arrays.

In older versions of protobuf, a required keyword existed, but it has been found to be brittle and is not supported in modern protobufs (though editions does have a feature you can use to enable it, for backward compatibility).

You’ll find a complete guide to writing .proto files – including all the possible field types – in the Protocol Buffer Language Guide. Don’t go looking for facilities similar to class inheritance, though – protocol buffers don’t do that.]

# 翻译要求
1.  **语境 (Context):** 这段文字来自 [一个协议的技术文档]
2.  **目标受众 (Audience):** 译文的读者是 [专业的软件开发者]
3.  **语气和风格 (Tone and Style):** 翻译应保持 [专业严谨] 的风格。
4.  **关键术语 (Key Terms):** 如果有特定术语，请按以下格式指定翻译：
```


