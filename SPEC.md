# TagString Specification

> 轻量、可读、面向 Debug/Logging 的字符串 Tag 约定。

- **规范版本**：0.1
- **状态**：Draft
- **主要用途**：Debug、Logging、诊断信息与 Debug 系统间的轻量信息交换
- **推荐编码**：UTF-8（TagString 本身定义字符语义，不绑定具体传输编码）

---

## 1. 定义

TagString 是一种在普通字符串正文前附加少量、有序 Tag 的文本格式。

基本形式：

```text
[Tag][Key:Value][Tag]Context
```

例如：

```text
[Warning][Network][Recv][uid:1024]Malformed packet.
```

其中：

- `[Warning]`、`[Network]`、`[Recv]` 是 **ValueTag**；
- `[uid:1024]` 是 **KeyValueTag**；
- `Malformed packet.` 是 **Context**。

TagString 的定位不是“缩小版 JSON”，而是：

> **带少量机器可读前缀的普通 Debug 字符串。**

正文仍然是信息主体，Tag 只是帮助人和 Debug 工具更快地识别、分类、展示和交换这条信息。

---

## 2. 设计目标

TagString 优先满足以下目标：

1. **人工易读**：不借助专用 Viewer，也应能直接看懂大部分信息。
2. **人工易写**：Debug 信息通常由开发者直接编写，格式应足够短。
3. **高信息密度**：不重复书写没有实际信息价值的字段。
4. **低解析成本**：Tag 只允许出现在字符串头部，可从左到右顺序读取，遇到 Context 后立即停止解析。
5. **低接入成本**：TagString 本质仍然是 `string`，可以直接经过 Console、Logger、网络、IPC 等既有系统。
6. **可退化**：不认识 TagString 的系统仍然可以把整个字符串当普通文本输出。
7. **保持克制**：不引入嵌套、对象、数组、Schema、复杂类型系统或复杂转义机制。

---

## 3. 非设计目标

TagString **不是通用序列化协议**。

以下需求原则上不应使用 TagString：

- 正式业务数据交换；
- RPC 参数；
- 配置文件；
- 数据库存储格式；
- Save/Load 存档格式；
- 大型结构化日志对象；
- 数组或层级对象；
- 需要 Schema 演进的数据；
- 需要强类型的数据；
- 需要完整转义能力的任意字符串数据；
- 需要安全边界保证的外部控制协议。

遇到这些需求时，应优先考虑 JSON、MessagePack、Protobuf 等正式数据格式。

---

## 4. 适用范围

TagString 推荐用于：

- Debug Log；
- Console Log；
- Unity/Editor/Tool 日志；
- Client、Server 与开发工具之间的诊断字符串；
- 不同 Debug 系统之间的轻量信息交换；
- 临时诊断通道；
- 日志等级、模块、方向、来源等易于阅读的附加信息；
- 日志颜色、分类、过滤等展示信息；
- Profiling / Trace 中的少量文本元数据。

典型示例：

```text
[Error][Network][Recv][conn:42]Invalid packet length.
```

适合 TagString 的关键特征是：

> **Context 仍然是主体，Tag 只是附加信息。**

如果字段本身已经成为信息主体，则应改用正式结构化格式。

---

## 5. 核心语法

逻辑结构：

```text
TagString := TagList Context
TagList   := Tag Tag ...
Tag       := ValueTag | KeyValueTag
```

文本形式：

```text
ValueTag    := [Value]
KeyValueTag := [Key:Value]
```

Tag 必须从字符串第一个字符开始连续出现。

例如：

```text
[Warning][Network]Connection timeout.
```

TagList 为：

```text
[Warning][Network]
```

Context 为：

```text
Connection timeout.
```

---

## 6. ValueTag

### 6.1 定义

ValueTag 是只有 Value、没有显式 Key 的 Tag：

```text
[Info]
[Warning]
[Error]
[Network]
[Recv]
[Send]
[Server]
```

ValueTag 不是“解析器需要补全 Key 的残缺 KV”。

例如：

```text
[Warning][Network][Recv]Packet lost.
```

TagString Core 只需要得到：

```text
ValueTag("Warning")
ValueTag("Network")
ValueTag("Recv")
Context("Packet lost.")
```

它**不要求**恢复为：

```text
level     = Warning
module    = Network
direction = Recv
```

`level`、`module`、`direction` 这些 Key 在 TagString 中可以根本不存在。

### 6.2 ValueTag 的设计原则

如果一个 KV 对删除 Key 后仍然不容易产生歧义，那么应该优先设计成 ValueTag。

例如：

```text
[level:Info]
[level:Warning]
[level:Error]
```

优先写成：

```text
[Info]
[Warning]
[Error]
```

因为对于 Debug 信息来说，`Info`、`Warning`、`Error` 已经非常容易让人联想到“这条信息的重要性/等级”，`level` 本身几乎没有额外信息价值。

同理：

```text
[module:Network]
```

在目标环境中如果 `[Network]` 已经足够明确，则优先：

```text
[Network]
```

以及：

```text
[direction:Recv]
[direction:Send]
```

如果 `Recv` / `Send` 已经不言自明，则优先：

```text
[Recv]
[Send]
```

### 6.3 ValueTag 依赖约定俗成

ValueTag 不追求形式上的完整自描述。

它依赖的是：

- 开发者已有认知；
- 当前项目语境；
- 领域中的自然习惯；
- Value 本身足够明显的含义。

例如 `[Network]` 从严格数据建模角度可能被解释为：

- module = Network；
- category = Network；
- subsystem = Network；
- source = Network。

但如果这些 Key 的区别在当前 Debug 信息中根本不重要，那么真正有价值的信息只有：

```text
Network
```

此时就应该写：

```text
[Network]
```

而不是人为增加一个无价值 Key。

### 6.4 ValueTag 不需要 Registry

TagString Core 不要求建立类似：

```text
Warning -> level
Network -> module
Recv    -> direction
```

的类型注册表。

某个具体消费者当然可以直接识别某些 ValueTag，例如让 `[Warning]` 显示为黄色，但这是消费者对 **Value 本身** 的约定，而不是 Parser 恢复出了一个隐藏 Key。

### 6.5 ValueTag 的判断方法

假设准备书写：

```text
[key:value]
```

删除 `key:`：

```text
[value]
```

然后判断：

> 熟悉当前系统的开发者看到它，是否仍然能够快速、自然地理解这条信息？

如果答案明显为“是”，则 SHOULD 使用 ValueTag。

例如：

```text
[level:Error]     -> [Error]
[module:Network]  -> [Network]
[direction:Recv]  -> [Recv]
[side:Server]     -> [Server]
```

但是：

```text
[uid:12345]
```

通常不能改成：

```text
[12345]
```

因为 `12345` 本身不具备足够语义。

TagString 的目标不是“尽量消灭 Key”，而是：

> **删除没有信息价值的 Key，保留真正用于消除歧义的 Key。**

---

## 7. KeyValueTag

当 Value 本身不足以表达意义，或者删除 Key 会明显制造歧义时，应使用 KeyValueTag：

```text
[uid:12345]
[port:443]
[retry:3]
[cost:16ms]
```

不推荐：

```text
[12345][443][3][16ms]
```

因为读者无法可靠判断这些值分别代表什么。

### 7.1 Key

历史设计要求 Key 满足正则语义：

```regex
\w+
```

Key：

- MUST NOT 为 `null`；
- MUST NOT 为空；
- MUST NOT 仅为空白字符；
- MUST NOT 为保留名称 `context`（大小写不敏感）。

为了跨语言、跨运行时获得一致行为，互操作实现 SHOULD 将公共 Key 收敛到：

```regex
[A-Za-z0-9_]+
```

避免依赖不同正则引擎对 Unicode `\w` 的差异解释。

### 7.2 Value

KeyValueTag 使用第一个 `:` 分隔 Key 与 Value：

```text
[Key:Value]
```

例如：

```text
[url:https://example.com/test]
```

应解析为：

```text
Key   = url
Value = https://example.com/test
```

而不是继续按照后续 `:` 分割。

Value：

- MAY 省略；
- MAY 为空；
- MUST NOT 包含未转义的 `]`；
- 默认按原始文本保存；
- 大小写敏感；
- TagString Core 不推断其数据类型。

TagString Core 不判断 `123` 是整数还是字符串，也不判断 `true` 是否是布尔值。

类型语义由具体使用者自行约定。

---

## 8. Context

Tag 区结束后的所有内容称为 **Context**。

例如：

```text
[Info][Network]hello [world]
```

解析结果：

```text
ValueTag("Info")
ValueTag("Network")
Context = "hello [world]"
```

### 8.1 Tag 只能位于字符串头部

Tag 必须从字符串开头连续出现。

一旦 Context 开始，后续内容无论长得多像 Tag，都不再解析为 Tag。

例如：

```text
[Info]hello[Warning]world
```

只有：

```text
[Info]
```

是 Tag。

Context 是：

```text
hello[Warning]world
```

这条规则非常重要，它使 Parser 无需扫描整个字符串寻找 Tag。

### 8.2 Context 可以为空

以下形式允许存在：

```text
[Info]
```

即一个 TagString 可以只有 Tag 而没有正文。

### 8.3 `context` 保留名称

`context` 是保留 Key，且判断时大小写不敏感。

以下 Key 都不得作为普通 KeyValueTag 使用：

```text
[context:x]
[Context:x]
[CONTEXT:x]
```

实现可以把 Context 暴露为虚拟属性，例如：

```csharp
Get("context")
```

返回正文内容。

---

## 9. Tag 顺序

Tag 的顺序具有阅读意义。

TagString **不是一个无序 Dictionary 的文本表示**。

例如：

```text
[Error][Network][Recv][uid:18342]Malformed packet.
```

通常比：

```text
[uid:18342][Recv][Network][Error]Malformed packet.
```

更容易阅读。

前者自然形成：

```text
重要程度 -> 模块 -> 行为/方向 -> 具体辅助数据 -> Context
```

### 9.1 规范要求

- Parser MUST 保留 Tag 原始顺序；
- Formatter SHOULD 保留 Tag 原始顺序；
- 中间处理系统 SHOULD NOT 无理由重新排序；
- Writer SHOULD 有意识地组织 Tag 的书写顺序。

### 9.2 顺序首先服务于人类阅读

Tag 顺序可以体现：

- 信息优先级；
- 阅读路径；
- 分类层次；
- 视觉结构。

通常应把：

1. 最重要；
2. 最容易快速分类；
3. 最适合扫视；

的信息放在前面。

更具体、低频、辅助性质的数据放在后面。

TagString Core 不要求业务程序依据位置恢复某个隐藏字段类型，但具体项目可以在自己的约定中建立推荐顺序。

---

## 10. 不要堆砌 Tag

TagString 支持多个 Tag，并不意味着应该把所有可结构化信息“一股脑”塞进 Tag。

不推荐：

```text
[Warning][Network][Recv][TCP][IPv4][Thread8][uid:193][port:443][retry:2][Async]...
```

即使这些字段每个都有意义，也可能已经破坏阅读效果。

TagString 的原则不是：

> 能 Tag 化的信息全部 Tag 化。

而是：

> **只把对分类、识别、过滤、展示或 Debug 阅读明显有价值的信息放进 Tag。**

良好的 Tag 选择与排序能够提高日志阅读效率；过度 Tag 化只会制造新的视觉噪声。

---

## 11. 唯一性

### 11.1 KeyValueTag

同一 TagString 中，同一 Key 不应重复出现。

例如：

```text
[uid:1][uid:2]Hello
```

属于不规范输出。

严格校验器 SHOULD 报告重复 Key。

### 11.2 ValueTag

完全相同的 ValueTag SHOULD NOT 重复书写：

```text
[Warning][Warning]Hello
```

通常没有意义。

对于：

```text
[Info][Warning]
```

这种是否语义冲突的问题，TagString Core 不负责判断。

如果某个项目认为 `Info` / `Warning` / `Error` 互斥，应由项目自己的 Debug 约定负责校验。

---

## 12. 不支持嵌套

TagString 不支持嵌套 Tag。

例如：

```text
[player:[hp:10][mp:20]]
```

不得被解释为层级数据。

TagString 只有单层 Tag 前缀。

当数据需要对象、数组或层级结构时，应改用正式结构化格式。

---

## 13. 转义原则

TagString 当前不提供通用转义系统。

`]` 用于结束 Tag，因此 Value 中不能直接无歧义地携带 `]`。

这是有意保留的限制，而不是待补齐的“功能缺陷”。

如果某个 Tag 开始需要：

- 任意字符串；
- 任意控制字符；
- 完整转义；
- 二进制数据；
- 嵌套数据；

通常意味着这个数据已经超出 TagString 的适用范围。

此时应更换数据格式，而不是继续扩展 TagString。

---

## 14. 空 Tag

历史实现允许：

```text
[]
```

并将其视为空 Tag 后自动丢弃。

为了兼容旧数据：

- Parser MAY 忽略 `[]`；
- Writer SHOULD NOT 主动生成 `[]`。

空 Tag 不应被当作 Context。

---

## 15. 顺序解析

TagString 只允许顺序读取。

概念算法：

```text
从 index = 0 开始

while当前位置可以读取出一个 Tag:
    读取 Tag
    保存 Tag 及其顺序
    前进到 Tag 后一个字符

剩余字符串全部作为 Context
```

例如：

```text
[Warning][Network][uid:12]packet [abc:test]
```

读取：

```text
Warning
Network
uid = 12
```

之后停止 Tag 解析。

Context：

```text
packet [abc:test]
```

Parser 不应在 Context 中继续搜索 `[abc:test]`。

---

## 16. 解析失败与退化行为

Debug 系统必须优先保证原始日志不丢失。

原则：

> **当无法可靠辨识 TagString 内容时，直接保留或输出完整原始字符串。**

例如：

```text
[Warning
```

如果无法解析，则至少应原样输出：

```text
[Warning
```

而不是静默丢弃日志。

TagString 是 Debug 辅助协议，因此“保留信息”比“强制拒绝输入”更加重要。

---

## 17. Strict Validation 与 Fast Path

TagString 区分两种目标不同的行为：

- **Strict Validation**：尽早发现开发者编写的非法 TagString；
- **Fast Detection / Fast Parsing**：在高频 Debug/Logging 路径中尽量减少额外开销。

### 17.1 Strict Validation

开发期、测试期或 TagString Builder 可以进行严格检查，例如：

- Tag 结构是否合法；
- Key 是否符合约定；
- 是否使用保留 Key `context`；
- 是否存在重复 Key；
- 是否存在重复 ValueTag；
- Value 是否包含非法结束字符；
- 项目定义的互斥 ValueTag 是否冲突。

其主要作用是尽早发现程序员书写错误。

### 17.2 Fast Detection

Release 或高频日志路径可以使用非常廉价的启发式检查。

历史实现示例：

```csharp
static bool IsPossiblyTagString(string? str)
{
    return !(str == null
        || str == ""
        || str[0] != '['
        || str.IndexOf(']') <= 1);
}
```

也可写成：

```csharp
static bool IsPossiblyTagString(string? str)
{
    return !(string.IsNullOrEmpty(str)
        || str[0] != '['
        || str.IndexOf(']') <= 1);
}
```

这个函数只意味着：

```text
该字符串“可能”是 TagString
```

它不是完整格式验证器。

某些异常输入通过快速检查是允许的。

### 17.3 Debug 与 Release 的一致性

严格模式和快速模式可以具有不同检查强度，但对于合法 TagString：

> **两种模式必须得到相同的语义结果。**

Strict Validation 用于发现非法数据，不应改变合法数据本身的含义。

---

## 18. 推荐内部数据模型

因为 Tag 顺序有意义，所以实现不应只用一个无序 Dictionary 作为唯一内部表示。

推荐概念模型：

```csharp
public sealed class TagString
{
    public IReadOnlyList<Tag> Tags { get; }
    public string Context { get; }
}
```

Tag 可以抽象为：

```csharp
public enum TagKind
{
    Value,
    KeyValue
}

public sealed class Tag
{
    public TagKind Kind { get; }
    public string Text { get; }
    public string? Key { get; }
    public string? Value { get; }
}
```

实现 MAY 额外建立 Dictionary / Lookup 索引以提高按 Key 查找速度，但原始有序 TagList 应予保留。

---

## 19. 推荐 API 语义

实现可以提供类似：

```csharp
bool IsPossiblyTagString(string? text);
bool TryParse(string text, out TagString result);

bool HasValueTag(string value);
string? GetValue(string key);

IReadOnlyList<Tag> Tags { get; }
string Context { get; }
```

如果实现保留历史 `context` 虚拟 Key 设计，则：

```csharp
GetValue("context")
```

可以返回：

```csharp
Context
```

但 `context` 不能作为普通 KeyValueTag 出现在输入中。

---

## 20. 示例

### 20.1 单 ValueTag

```text
[Info]Game started.
```

### 20.2 多 ValueTag

```text
[Warning][Network][Recv]Packet lost.
```

### 20.3 ValueTag + KeyValueTag

```text
[Error][Network][Recv][uid:18342]Malformed packet.
```

### 20.4 Value 中包含冒号

```text
[Error][url:https://example.com/test]Request failed.
```

第一个 `:` 分隔 Key 和 Value，后续 `:` 属于 Value。

### 20.5 Context 中出现类似 Tag 的文本

```text
[Info]Received text: [abc:def]
```

只有 `[Info]` 是 Tag。

Context 为：

```text
Received text: [abc:def]
```

### 20.6 不适合改成 ValueTag 的值

推荐：

```text
[uid:12345][port:443]Connected.
```

不推荐：

```text
[12345][443]Connected.
```

---

## 21. 与 JSON 的边界

TagString：

```text
[Warning][Network][uid:123]Timeout.
```

适合表达：

> 一条普通日志 + 少量辅助诊断属性。

而如果数据已经类似：

```json
{
  "level": "Warning",
  "module": "Network",
  "user": {
    "id": 123
  },
  "request": {
    "retry": 3,
    "timeout": 5000
  }
}
```

则说明字段本身已经成为数据主体，应使用正式结构化格式。

简单判断原则：

> **Tag 是正文的附加信息时使用 TagString；数据本身已经成为主体时使用结构化格式。**

---

## 22. 项目级 Tag Convention

TagString Core 只定义格式和基本行为，不应该不断加入所有项目的具体业务 Tag。

项目可以自行约定常用 ValueTag，例如：

```text
Severity:
    [Trace]
    [Debug]
    [Info]
    [Warning]
    [Error]
    [Fatal]

Direction:
    [Send]
    [Recv]

Side:
    [Client]
    [Server]
```

这类列表的作用主要是统一团队书写习惯，而不是要求 Parser 把 ValueTag 重新转换成隐藏 Key。

项目还可以规定推荐阅读顺序，例如：

```text
Severity -> Subsystem -> Operation -> Identifier -> Context
```

于是：

```text
[Warning][KCP][Recv][conv:1234]Unexpected packet.
```

就能形成稳定、易扫视的日志结构。

---

## 23. Console / Viewer 展示扩展

TagString 可以被 Console、Unity Console、日志 Viewer 等消费者用于展示增强。

例如：

```text
[Warning][Network]Connection timeout.
```

Viewer 可以约定：

- `[Warning]` 使用黄色；
- `[Error]` 使用红色；
- `[Network]` 作为过滤标签。

这些都属于消费者行为，不属于 TagString Core。

历史上也曾尝试直接解析类似：

```text
[<color=blue>ikcp_recv</color>]123456
```

并在 Console 中改变颜色。

标准 TagString 更推荐把“语义 Tag”和“显示实现”分离，例如：

```text
[Network][Recv]123456
```

至于 Viewer 用何种颜色显示，由 Viewer 自己决定。

---

## 24. 历史设计

### 24.1 `※` 分隔符

早期曾考虑使用 Unicode 字符：

```text
※
```

作为分隔符。

相关编码：

```text
Unicode: U+203B
UTF-8:   E2 80 BB
```

其优点是视觉上明显、普通正文中较少出现。

### 24.2 ASCII 控制分隔符

之后曾考虑使用 ASCII 控制字符中的分隔符：

| 名称 | 十进制 | 十六进制 | Unicode | 常见缩写 |
|---|---:|---:|---:|---|
| File Separator | 28 | `0x1C` | `U+001C` | FS |
| Group Separator | 29 | `0x1D` | `U+001D` | GS |
| Record Separator | 30 | `0x1E` | `U+001E` | RS |
| Unit Separator | 31 | `0x1F` | `U+001F` | US |

其中曾选用 `US / 0x1F` 作为候选分隔符，因为它极少与普通文本冲突。

### 24.3 放弃不可见分隔符的原因

不可见控制字符虽然理论上适合机器分隔，但对于 Debug 字符串存在明显问题：

- 人工输入困难；
- 编辑器显示不一致；
- Copy/Paste 后难以确认；
- 某些日志平台可能过滤控制字符；
- Console 表现不可预测；
- Debug 时难以直接观察原始内容。

当前规范因此使用可见的：

```text
[ValueTag]
[Key:Value]
```

作为核心文本表示。

---

## 25. 设计约束

TagString 应长期保持以下性质：

```text
无嵌套
无递归解析
无对象/数组
无 Schema
无通用类型系统
无复杂转义
Tag 只位于字符串头部
只需顺序读取
遇到 Context 即停止
```

任何新功能如果明显破坏这些性质，应优先选择：

> **不把该功能加入 TagString。**

而不是继续把协议扩展得越来越像 JSON。

---

## 26. 核心设计原则总结

### 26.1 Tag 是正文的辅助信息

Context 仍然是信息主体。

### 26.2 信息价值优先于形式完整

如果：

```text
[level:Info]
```

中的 `level` 没有提供实际价值，应写：

```text
[Info]
```

### 26.3 不以消灭 Key 为目标

如果：

```text
[12345]
```

无法说明含义，就应该保留：

```text
[uid:12345]
```

### 26.4 ValueTag 不需要恢复隐藏 Key

`[Warning]` 的价值就是 `Warning` 本身。

### 26.5 Tag 顺序服务于阅读

不要把 Tag 当成一个可以任意打乱的 Dictionary。

### 26.6 不要堆砌 Tag

只加入真正能改善 Debug 阅读、分类、过滤或展示的信息。

### 26.7 解析失败时保留原文

Debug 信息不应因为辅助格式解析失败而丢失。

### 26.8 保持简单

当需求开始要求复杂转义、数组、对象、Schema、类型系统时，应换用其他格式。

---

## 27. 一句话定义

> **TagString 是一种为 Debug 信息设计的、以有序轻量 Tag 作为字符串前缀的文本约定；它优先考虑人工阅读、书写效率、信息密度和低解析成本，而非完整的数据自描述能力。**
