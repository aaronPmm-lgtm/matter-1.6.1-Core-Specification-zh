# 附录 B：标签-长度-值（TLV）模式定义

> 原文标题：Appendix B: Tag-length-value (TLV) Schema Definitions（Connectivity Standards Alliance Document 23-27349, Matter Specification R1.6.1, September 16, 2026）

## B.1. 引言

TLV 模式（TLV Schema）为采用 Matter TLV 格式编码的数据结构提供了一种简洁的文本描述。单个 TLV 模式**可以**定义多种不同 TLV 编码载荷的结构。本节描述用于定义 TLV 模式的语法。

### B.1.1. 基本结构

TLV 模式由一系列定义组成。每个定义描述某种构造（construct），例如某种数据类型。每个定义都具有一个关联的可读名称，并通过 `⇒` 符号与定义体分隔。作为助记方式，可将 `⇒` 符号读作“is a”（是一个）。例如，以下定义描述了一种**可以**用于表示传感器采样的数据类型：

示例

```text
  /** Sensor sample structure */
  sensor-sample => STRUCTURE
  {
       timestamp [1] : UNSIGNED INTEGER [ range 32-bits ],
       value [2] : FLOAT64,
  }
```

> **译注**：原文正文中写作 Unicode 符号 `⇒`，而在语法与示例块中均写作 ASCII 序列 `=>`。本译文按原文分别保留。

该示例可读作“sensor-sample is a structure containing a timestamp and value”（`sensor-sample` 是一个包含 `timestamp` 和 `value` 的结构体）。

一个 TLV 模式**可以**包含多个定义。定义在 TLV 模式中的排列顺序无关紧要。

### B.1.2. 关键字

TLV 模式在描述构造时使用各种关键字。这些关键字（例如 `STRUCTURE`、`SIGNED INTEGER` 和 `range`）是模式语言的固有组成部分。TLV 模式中的关键字始终不区分大小写。不过，按照惯例，在纯文本语境中，与类型及其他高层构造相关的关键字采用全大写形式以示强调。

### B.1.3. 命名

TLV 模式中的每个定义都会为所定义的构造指定一个可读名称。该名称既用作描述性标题，也用于在模式中的其他位置引用该构造。

TLV 模式中的名称仅限于 ASCII 字母数字字符，以及连字符（`-`）和下划线（`_`）。此外，所有名称**必须**以字母字符或下划线开头。一般而言，只要不与模式语言所使用的关键字冲突，**可以**使用符合这些规则的任意名称。

### B.1.4. 命名空间

赋予模式构造的名称相对于同一作用域内的所有其他具名构造**必须**唯一。为此，TLV 模式支持类似于 C++ 等语言所提供的命名空间机制。

在命名空间定义中定义的构造名称仅要求在给定命名空间内唯一。命名空间本身**可以**嵌套任意深度。

在其他命名空间中定义的构造**可以**使用包含其外围命名空间及构造名称的名称来引用，各部分之间以点号（`.`）分隔。这种由多部分组成的名称称为作用域名称（scoped name）。例如：

命名空间示例

```text
  namespace a
  {
       x => STRING,
       other-x => b.x
  }

  namespace b
  {
       x => SIGNED INTEGER
  }
```

更多细节参见 `namespace-def`（第 B.2.3 节）。

### B.1.5. 限定符

TLV 模式中的构造**可以**使用限定符（qualifier）标注附加信息。限定符出现在方括号（`[…]`）内，紧跟在其所作用的构造之后。大多数情况下限定符的使用是可选的，但在某些情形下模式语法要求提供限定符。

限定符通常用于限制构造可取值的形式或范围。例如，**可以**使用 `length` 限定符来约束 `STRING` 类型的长度：

```text
  international-standard-book-number => STRING [length 13]
```

方括号内**可以**出现多个限定符，并且**必须**以逗号分隔。

更多细节参见第 B.5 节“限定符”（Qualifiers）。

### B.1.6. 标签

在 TLV 模式中，标签号作为附加在特定具名构造（例如结构体中的字段）上的限定符出现。这种关联反映了标签在 TLV 编码中作为文本名称别名的作用。标签限定符的语法在 `tag`（第 B.5.8 节）中定义。例如：

标签示例

```text
  certificate [my-protocol:1] => STRUCTURE
  {
       serial-num [1] : OCTET STRING,
       ...
  }
```

## B.2. 定义

一个 Matter TLV 模式由一组一个或多个定义组成。模式中**可以**出现的定义包括：

- `type-def`
- `field-group-def`
- `namespace-def`
- `protocol-def`
- `vendor-def`

### B.2.1. 类型定义（type-def）

类型定义语法

```text
  type-name [ qualifier ] => type-or-ref

  type-or-ref:
       type
       type-ref

  type:
       ANY
       ARRAY
       ARRAY OF
       BOOLEAN
       CHOICE OF
       FLOAT32
       FLOAT64
       LIST
       LIST OF
       NULL
       OCTET STRING
       SIGNED INTEGER
       STRING
       STRUCTURE
       UNSIGNED INTEGER

  type-ref:
       type-name
       scoped-type-name

  qualifier:
      tag
```

类型定义将一个名称（`type-name`）与一个表示 TLV 类型或伪类型的模式构造相关联。该名称既用作该类型的描述性标题，也用于在模式中的其他位置引用该类型。

类型定义（`type-def`）通常用于描述直接出现在某种通信中的 TLV 类型。例如，类型定义**可以**定义某条消息载荷中所携带数据的结构。某些类型定义可用于定义通用 TLV 构造，随后在其他类型的定义中使用。

与类型定义相关联的类型（原文括号标注 `type-name`）**可以**是任意一种可用的 TLV 类型或伪类型。或者，类型定义**可以**包含一个作用域类型（`scoped-type-name`），用于引用模式中其他位置出现的另一个类型定义。这种形式称为类型引用（`type-ref`）。类型定义与类型引用在模式中的排列顺序无关紧要，这意味着类型引用**可以**引用在模式中稍后才定义的类型。

> **译注**：原文此句写作“The type (`type-name`) associated with a type definition MAY be any one of the available TLV types or pseudo-type.”，按上下文语法应指定义右侧的 `type-or-ref`（或 `type`），且 `pseudo-type` 为单数笔误。

**可以**对类型定义中的名称应用 `tag` 限定符，以将该名称与一个默认标签相关联。每当编码该类型且未给出显式标签时，将使用该默认标签。

### B.2.2. FIELD GROUP 定义（field-group-def）

`FIELD GROUP` 定义语法

```text
  field-group-name => FIELD GROUP { field-group-members }

  field-group-members:
       field-group-member
       field-group-members, field-group-member

  field-group-member:
       identifier [ id-qualifier ] : type-or-ref                 // field definition
       includes field-group-name                                 // field group include

  id-qualifier:
       tag                                                       // SHALL be present
       optional
```

`FIELD GROUP` 声明一组**可以**包含在 TLV 结构体（Structure）中的字段。`FIELD GROUP` 本身从不直接在 TLV 编码中编码。`FIELD GROUP` 与 `includes` 语句配合使用，用于定义通用的字段模式，以便在不同的 `STRUCTURE` 定义之间复用。

`FIELD GROUP` 定义（`field-group-def`）包含一个字段定义列表，其中每个字段定义给出该字段的类型、标签及关联的文本名称。字段类型**可以**是基本类型、`CHOICE OF` 伪类型、`ANY` 伪类型，或者是对在 `FIELD GROUP` 定义外部定义的这些类型之一的引用。

`FIELD GROUP` 定义还**可以**包含一条或多条 `includes` 语句。每条此类语句标识另一个 `FIELD GROUP`，其字段将被包含在发起引用的 `FIELD GROUP` 中。这种嵌套包含**可以**指定任意深度。

`FIELD GROUP` 中字段的名称与标签所遵循的规则与为 `STRUCTURE` 定义的规则相同。

`FIELD GROUP` 定义示例

```text
  common-sensor-sample-fields => FIELD GROUP
  {
       timestamp [1]                : UNSIGNED INTEGER [ range 32-bits ],
  }

  temperature-sensor-sample => STRUCTURE [tag-order]
  {
       includes common-sensor-sample-fields,

       value [2]                    : FLOAT64,
  }

  humidity-sensor-sample => STRUCTURE [tag-order]
  {
       includes common-sensor-sample-fields,

       value [2]                    : UNSIGNED INTEGER [ range 64-bits ],
  }
```

### B.2.3. 命名空间定义（namespace-def）

命名空间定义语法

```text
  namespace ns-name { ns-scoped-defs }

  ns-name:
       name
       scoped-name

  ns-scoped-defs:
       ns-scoped-def
       ns-scoped-defs, ns-scoped-def

  ns-scoped-def:
       type-def
       field-group-def
       protocol-def
       namespace-def
```

`namespace` 引入一个新的命名作用域。出现在命名空间定义花括号内的定义受限于该命名空间作用域，因此它们的名称仅需在其外围作用域的范围内唯一。命名空间作用域内的定义**必须**以逗号分隔。

一般而言，命名空间内**可以**出现四种形式的定义：类型定义（`type-def`）、`FIELD GROUP` 定义（`field-group-def`）、协议定义（`protocol-def`）以及进一步的命名空间定义（`namespace-def`）。命名空间定义**可以**嵌套任意层级。但是，协议定义受到限制，**禁止**嵌套。因此，仅当命名空间本身在任何层级上均未位于另一个协议定义内部时，该命名空间才能包含协议定义。

命名空间定义中使用的名称**可以**是简单名称（如 `a`），也**可以**是作用域名称（`scoped-name`，如 `a.b.c`）。使用作用域名称时，其效果完全等同于声明了多个嵌套命名空间，每个命名空间分别以该作用域名称的某一部分命名。

在同一作用域内允许存在多个具有相同名称的命名空间定义。其效果等同于仅存在一个包含这些定义并集的命名空间定义。因此，与先前定义同名的命名空间定义**可以**被视为前一个定义的某种延续。

命名空间定义示例

```text
  namespace abc
  {
       property => FLOAT32 [ range 0..50 ],

       point => STRUCTURE
       {
            day [0] : UNSIGNED INTEGER,
            prop [1] : property
       }
  }

  namespace matter.protocols.aaa
  {
       config => STRUCTURE
       {
            points [0] : ARRAY OF abc.point,
            ...
       }
  }
```

### B.2.4. PROTOCOL 定义（protocol-def）

`PROTOCOL` 定义语法

```text
  name => PROTOCOL [ qualifier ] { protocol-scoped-defs }

  qualifier:
       id

  protocol-scoped-defs:
       protocol-scoped-def
       protocol-scoped-defs, protocol-scoped-def

  protocol-scoped-def:
       type-def
       field-group-def
       namespace-def
```

`PROTOCOL` 定义一个 Matter 协议。Matter 协议是一组在逻辑上相关、共同服务于同一目的的 Matter TLV 构造。

与命名空间定义类似，`PROTOCOL` 定义引入一个新的命名作用域，其中可出现进一步的定义。出现在 `PROTOCOL` 花括号内的定义名称的作用域规则，与其出现在命名空间定义中完全相同。同样，`PROTOCOL` 定义外部的构造**可以**使用包含该协议名称的作用域名称来引用协议内的定义。`PROTOCOL` 作用域内的定义**必须**以逗号分隔。

`PROTOCOL` 定义**可以**出现在全局命名作用域或命名空间定义内。但是，`PROTOCOL` 定义**禁止**在任何深度上嵌套于其他 `PROTOCOL` 定义内部。

每个 `PROTOCOL` 定义**必须**包含一个 `id` 限定符，给出该协议的 ID，用于在所有其他协议中唯一标识该协议。`PROTOCOL` 定义中给出的 `id` 相对于模式中的所有其他 `PROTOCOL` 定义**必须**唯一。但是，允许存在多个具有相同协议 ID 的 `PROTOCOL` 定义，前提是它们还具有相同的名称并且位于同一命名作用域内。其效果等同于仅存在一个包含这些定义并集的 `PROTOCOL` 定义。这使得将一个 `PROTOCOL` 定义拆分到多个模式文件中成为可能。

`PROTOCOL` 定义示例

```text
  namespace some.names {

       my-protocol => PROTOCOL [ VENDOR:0x0008 ]
       {
            laser-transducer-metadata [1] => STRUCTURE
            {
                 serial-num [1] : OCTET STRING,
                 ...
            },

            optics-array [2] => ARRAY OF optical-specification
       }

  }
```

> **译注**：此处示例 `PROTOCOL [ VENDOR:0x0008 ]` 省略了 `id` 关键字，且 `VENDOR` 作为示例占位名称未在片段中给出对应 `VENDOR` 定义；关于 `id` 关键字是否省略的规范差异，参见第 B.5.3 节译注。

### B.2.5. VENDOR 定义（vendor-def）

`VENDOR` 定义语法

```text
  name => VENDOR [ qualifier ]

  qualifier:
      id
```

`VENDOR` 将一个名称与一个 Vendor ID 相关联。`VENDOR` 定义**必须**包含一个给出厂商 ID 的 `id` 限定符。

在包含 `VENDOR` 定义的 TLV 模式中，厂商名称**可以**在模式的其他位置用作所关联 Vendor ID 的替代表示。厂商名称可出现的位置之一是 `PROTOCOL` 定义的 `id` 限定符内。

`VENDOR` 定义**仅可以**出现在全局命名作用域中，这意味着它们**禁止**置于 `namespace` 或 `PROTOCOL` 定义体内。

`VENDOR` 定义中使用的名称和 `id` 值在所有此类定义中**必须**唯一。但是，为方便起见，只要名称和 `id` 相同，`VENDOR` 定义**可以**重复出现。

Matter 厂商（`0x00000`）在所有模式中均隐式定义，不过也**可以**显式定义：

> **译注**：原文此处写作 5 位十六进制数 `0x00000`，疑为笔误；紧接其后的示例及 16 位 Vendor ID 规范均为 4 位十六进制数 `0x0000`。

`VENDOR` 定义示例

```text
  Matter => VENDOR [ 0x0000 ]
```

## B.3. 类型

TLV 格式支持 10 种基本类型：整数（有符号和无符号）、浮点数、布尔值、UTF-8 字符串、字节串（octet string）、结构体（structure）、数组（array）、列表（list）和空值（null）。相应地，TLV 模式**可以**使用以下类型构造之一，将编码约束为这些基本类型之一。

### B.3.1. ARRAY / ARRAY OF

`ARRAY` 语法

```text
  ARRAY [ qualifier ] OF type-or-ref                      // uniform array
  ARRAY [ qualifier ] { type-pattern }                    // pattern array

  qualifier (optional):
       length
       nullable

  type-pattern:
      type-pattern-item
      type-pattern, type-pattern-item

  type-pattern-item:
       type-or-ref quantifier                             // unnamed item
       identifier : type-or-ref quantifier                // named item

  quantifier (optional):
       *                                                  // zero or more
       +                                                  // one or more
       { count }                                          // exactly count
       { min..max }                                       // between min and max
       { min.. }                                          // at least min
```

`ARRAY` 和 `ARRAY OF` 声明编码为 TLV Array 的元素。

`ARRAY OF` 声明一种数组，其中数组内的所有元素都属于同一基本类型，或取自同一组可能的类型。这种形式的数组称为**统一数组**（uniform array），通常用于表示值的有序集合。

`ARRAY` 声明一种数组，其中数组元素的类型遵循特定模式。这种形式的数组称为**模式数组**（pattern array）；元素所允许的类型取决于它在数组中的位置。数组中允许的整体类型模式使用称为**线性类型模式**（linear type pattern）的模式构造来声明，其语法类似于正则表达式（见下文）。模式数组通常用于表示向量、元组或路径。

数组上的 `length` 限定符**可以**用于约束数组中元素的最小和最大数量。对于模式数组，所给出的长度约束**必须**与类型模式隐含的元素最小和最大数量一致（即落入该范围内）。当 `length` 限定符对数组长度施加的约束比类型模式所隐含的约束更严格时，以 `length` 限定符约束为准。

> **译注**：原文此句及第 B.3.5 节对应句中将动词 *constrain* 误拼为 *constraint*。

`nullable` 限定符**可以**用于指示**可以**编码一个 TLV Null 来代替 `ARRAY` 或 `ARRAY OF`。注意，从编码角度看，被替换为 Null 的数组与不含任何元素的空数组是不同的。

#### B.3.1.1. 线性类型模式

线性类型模式（linear type pattern）描述**可以**出现在 TLV Array 或 List 元素中的 TLV 类型序列。在最简单的形式下，线性类型模式是一组类型定义或对已定义类型的引用组成的列表，其中每一项约束出现在集合对应位置上的 TLV 类型。类型模式始终锚定于集合的起始位置，第一项类型约束集合中的第一个元素。任意类型或伪类型都**可以**出现在线性类型模式中。

使用量词（quantifier）可以创建更复杂的类型模式。量词出现在类型模式中的某个类型之后，用于指定关联类型**可以**在该集合位置上出现的次数。量词借用常见的正则表达式记法来表示重复：`*` 表示零次或多次，`+` 表示一次或多次，`{ }` 表示具体次数。通过使用量词，可以表达复杂的类型序列，包括一些需要任意前瞻（look-ahead）才能匹配的序列。

#### B.3.1.2. 元素名称

模式数组中的元素或元素组**可以**赋予文本名称。这些名称不会影响数组的编码，而是用作用户文档，或作为代码生成工具的输入。模式数组中的元素名称**必须**唯一。

依据 TLV 数组的编码规则，数组元素**禁止**具有标签。因此，`tag` 限定符**禁止**应用于模式数组中的元素名称。

> **译注**：原文此处写作“applied to an item name with a pattern array”，疑为“within a pattern array”之笔误。

`ARRAY` 示例

```text
  supported-country-codes => ARRAY [ length 0..10 ] OF STRING [ length 2 ]

  weather-tuple => ARRAY
  {
       timestamp                : UNSIGNED INTEGER [ range 32-bits ],
       temperature              : FLOAT64,
       relative-humidity        : UNSIGNED INTEGER [ range 0..100 ],
       precipitation            : UNSIGNED INTEGER [ range 0..100 ],
  }

  named-vector => ARRAY
  {
       name                     : STRING,
                                   FLOAT64 *,
  }
```

### B.3.2. BOOLEAN

`BOOLEAN` 语法

```text
  BOOLEAN [ qualifier ]

  qualifier (optional):
      nullable
```

`BOOLEAN` 声明一个**必须**编码为 TLV Boolean 的元素。

如果给出了 `nullable` 限定符，则**可以**编码一个 TLV Null 来代替它。

`BOOLEAN` 示例

```text
  pathlight-enabled => BOOLEAN
```

### B.3.3. FLOAT32 / FLOAT64

`FLOAT` 语法

```text
  FLOAT32 [ qualifier ]
  FLOAT64 [ qualifier ]

  qualifier (optional):
       range
       nullable
```

`FLOAT32` 声明一个**必须**编码为 TLV 浮点数的元素，其元素类型指示 4 字节 IEEE 754-2019 单精度值。相应地，`FLOAT64` 声明一个**必须**编码为 TLV 浮点数的元素，其元素类型指示 8 字节 IEEE 754-2019 双精度值。

如果给出了 `nullable` 限定符，则**可以**编码一个 TLV Null 来代替该数值。

允许的取值范围可以使用 `range` 限定符加以约束。如果省略，则取值受限于相关 TLV 类型能够表示的范围。

`FLOAT` 示例

```text
  set-value => FLOAT32 [ range 0..50 ]
```

### B.3.4. SIGNED INTEGER / UNSIGNED INTEGER

整数语法

```text
  SIGNED INTEGER [ qualifier ] { enum }
  UNSIGNED INTEGER [ qualifier ] { enum }

  qualifier (optional):
       range
       nullable

  enum:
      identifier = int-value
```

`SIGNED INTEGER` 声明一个**必须**编码为 TLV 整数的元素，其元素类型指示该整数为有符号整数。相应地，`UNSIGNED INTEGER` 声明一个**必须**编码为 TLV 整数的元素，其元素类型指示该整数为无符号整数。

如果给出了 `nullable` 限定符，则**可以**编码一个 TLV Null 来代替该整数。

允许的取值范围**可以**使用 `range` 限定符加以约束。如果省略，则取值受限于相关 TLV 类型能够表示的范围。

`SIGNED INTEGER` 和 `UNSIGNED INTEGER` 定义**可以**包含一组枚举值（`enum`），其中每个枚举值将一个文本名称（`identifier`）与一个常量整数值（`int-value`）相关联。每个值**必须**符合由 `SIGNED INTEGER` 定义的符号及任何 `range` 限定符所给出的允许取值范围。枚举值的存在**不得**限制发送方仅能编码这些值；相反，枚举仅仅为某些值得注意的特定值赋予符号名称。

> **译注**：原文此句仅写出 `SIGNED INTEGER definition`，结合前文上下文，同样适用于 `UNSIGNED INTEGER` 定义，此处按原文如实保留并加以说明。

整数示例

```text
  sensor-value => SIGNED INTEGER [ range -100..100 ]

  counter => UNSIGNED INTEGER [ range 32-bits ]
```

### B.3.5. LIST / LIST OF

`LIST` 语法

```text
  LIST [ list-qualifier ] OF type-or-ref                        // uniform list
  LIST [ list-qualifier ] { type-pattern }                      // pattern list

  list-qualifier (optional):
       length
       nullable

  type-pattern:
       type-or-ref quantifier                                            // unnamed item
       identifier [ qualifier ] : type-or-ref quantifier                 // named item

  quantifier (optional):
       *                                                        // zero or more
       +                                                        // one or more
       { count }                                                // exactly count
       { min..max }                                             // between min and max
       { min.. }                                                // at least min

  qualifier (optional):
      tag
```

`LIST` 和 `LIST OF` 声明编码为 TLV List 的元素。`LIST` 和 `LIST OF` 声明的是同一种基本类型，但区别在于如何表达其元素所允许的类型。

`LIST OF` 声明一种列表，其中列表内的所有元素都属于同一基本类型，或取自同一组可能的类型。这种形式的列表称为**统一列表**（uniform list）。统一列表通常用于表示值的有序集合，其中通过标签来区分值的语义含义。

`LIST` 声明一种**模式列表**（pattern list），其中列表元素的类型遵循特定模式。在这种形式下，元素所允许的类型取决于它在列表中的位置（原文误作“array”）。模式列表通常用于表示类似路径的构造。

> **译注**：原文此处写作“depends on its position in the array”，按上下文应为“list”（疑自第 B.3.1 节复制粘贴所致）。

模式列表中允许的整体类型模式使用称为线性类型模式（linear type pattern）的模式构造来声明。模式列表中线性类型模式的语法与解释与模式数组相同（参见第 B.3.1.1 节“线性类型模式”）。

`length` 限定符**可以**用于约束列表中元素的最小和最大数量。对于模式列表，所给出的长度约束**必须**与类型模式隐含的元素最小和最大数量一致（即落入该范围内）。当 `length` 限定符对列表长度施加的约束比类型模式所隐含的约束更严格时，以 `length` 限定符约束为准。

`nullable` 限定符**可以**用于指示**可以**编码一个 TLV Null 来代替 `LIST` 或 `LIST OF`。注意，从编码角度看，被替换为 Null 的列表与不含任何元素的空列表是不同的。

#### B.3.5.1. 元素名称

与 `ARRAY` 类型一样，模式列表中的元素或元素组**可以**赋予文本名称，以区分其用途。模式列表中的元素名称**必须**唯一。

#### B.3.5.2. 元素标签

模式列表中的元素可以具有 `tag` 限定符，用于指定**必须**随该元素一同编码的特定标签值。具体标签可以是协议特定（protocol-specific）标签、上下文特定（context-specific）标签或匿名（anonymous）标签。不要求模式列表中各元素所分配的标签值唯一。

当未给出显式 `tag` 限定符时（统一列表始终属于此情况），列表中的元素会自动采用其底层类型的默认标签（如果提供了此类标签）。这可能发生在两种情况下：1）底层类型是对声明了默认标签的类型定义的引用；2）底层类型是备选项声明了默认标签的 `CHOICE OF`。更多信息参见“默认标签”（第 B.5.8.2 节）。

如果未给出 `tag` 限定符且没有可用的默认标签，则允许编码器使用其自行选择的任意标签来编码列表元素。

### B.3.6. OCTET STRING

`OCTET STRING` 语法

```text
  OCTET STRING [ qualifier ]

  qualifier (optional):
         length
         nullable
```

`OCTET STRING` 声明一个编码为 TLV Octet String 的元素，特别是其元素类型指示它是一个 Octet String。

可以使用 `length` 限定符约束最小和最大字节数。

`OCTET STRING` 示例

```text
  address => OCTET STRING [ length 8 ]
```

### B.3.7. NULL

`NULL` 语法

```text
  NULL
```

`NULL` 声明一个**必须**编码为 TLV Null 的元素。不存在可与 `NULL` 类型关联的限定符。

`NULL` 示例

```text
  serial-num => CHOICE OF { STRING, UNSIGNED INTEGER, NULL }
```

### B.3.8. STRING

`STRING` 语法

```text
  STRING [ qualifier ]

  qualifier (optional):
       length
       nullable
```

`STRING` 声明一个编码为 TLV UTF-8 String 的元素，特别是其元素类型指示它是一个 UTF-8 String。

如果给出了 `nullable` 限定符，则**可以**编码一个 TLV Null 来代替该字符串。

可以使用 `length` 限定符约束字符串的最小和最大长度。

`STRING` 示例

```text
  name-field => STRING [ length 0..32 ]
```

### B.3.9. STRUCTURE

`STRUCTURE` 语法

```text
  STRUCTURE [ structure-qualifier ] { structure-fields }

  structure-qualifier (optional):
       extensible
       order
       nullable

  structure-fields:
       structure-field
       structure-fields, structure-field

  structure-field:
       identifier [ id-qualifier ] : type-or-ref                 // field definition
       includes field-group-name                                 // field group include

  id-qualifier:
        tag
        optional
```

`STRUCTURE` 声明一个编码为 TLV Structure 的元素。`STRUCTURE` 字段**必须**以逗号分隔。

`STRUCTURE` 定义声明**可以**出现在对应 TLV Structure 中的字段列表。每个字段定义给出该字段的类型、标签及关联的文本名称。字段类型**可以**是基本类型、`CHOICE OF` 伪类型、`ANY` 伪类型，或者是对在 `STRUCTURE` 定义外部定义的这些类型之一的引用。

`STRUCTURE` 定义还**可以**包含一条或多条 `includes` 语句。每条此类语句标识一个 `FIELD GROUP` 定义，其字段将被包含在该 TLV Structure 中，如同它们是在 `STRUCTURE` 定义内部直接声明的一样（参见下文第 B.3.9.3 节“包含 FIELD GROUP”）。

`extensible` 限定符**可以**用于声明某个结构体可以在编码时通过包含未在 `STRUCTURE` 定义中列出的字段来进行扩展。

顺序限定符（`any-order`、`schema-order` 和 `tag-order`）**可以**用于为 TLV Structure 内字段的编码指定特定顺序。

`nullable` 限定符**可以**用于指示**可以**编码一个 TLV Null 来代替该 `STRUCTURE`。

#### B.3.9.1. 字段

`STRUCTURE` 中的字段会被分配文本名称以彼此区分。每个此类名称**必须**不同于在 `STRUCTURE` 内定义或通过 `includes` 语句包含的所有其他字段名称。字段名称不会影响最终 TLV 的编码，但**可以**用作用户文档或代码生成工具的输入。

依据 TLV 规则，TLV Structure 中的所有字段**必须**使用互不相同的 TLV 标签进行编码。字段标签通过在字段名称上放置 `tag` 限定符来声明。`STRUCTURE` 定义中的字段同时允许使用协议特定（protocol-specific）标签和上下文特定（context-specific）标签。

对于给定字段，如果缺少 `tag` 限定符，则其底层类型**必须**提供一个默认标签。这可能发生在两种情况下：

1. 底层类型是对提供了默认标签的类型定义的引用；
2. 底层类型是其备选项提供了默认标签的 `CHOICE OF` 伪类型。

与 `includes` 字段相关联的标签继承自目标 `FIELD GROUP` 定义。

与 TLV Structure 各字段相关联的所有标签**必须**唯一。这不仅适用于在 `STRUCTURE` 定义内直接声明的标签，也适用于与通过 `includes` 语句并入的字段相关联的任何标签。

匿名（`anonymous`）标签**禁止**用作 `STRUCTURE` 定义中字段的标签。

`optional` 限定符**可以**用于声明某个字段在某些情况下可以从结构体编码中省略。

#### B.3.9.2. CHOICE OF 字段

`STRUCTURE` 定义中的字段**可以**定义为 `CHOICE OF`（既可直接写在 `STRUCTURE` 定义内，也可通过类型引用）。在链路上（over the wire），此类字段编码为 `CHOICE OF` 定义中给出的备选类型之一。例如，以下 `STRUCTURE` 中的 `user-id` 字段**可以**编码为 TLV UTF-8 String 或 Unsigned Integer。

包含 `CHOICE OF` 字段的 `STRUCTURE` 示例

```text
  user-information => STRUCTURE [ extensible ]
  {
  user-id [1] : CHOICE OF
       {
            UNSIGNED INTEGER,
            STRING
       }
  }
```

如果为 `CHOICE OF` 字段给出了 `tag` 限定符（例如上面所示的 `[1]`），则在为所有可能的备选项编码该字段时**必须**使用该标签。另一方面，如果未给出 `tag` 限定符，则在编码时**必须**使用与所选 `CHOICE OF` 备选项相关联的默认标签。例如，在以下结构体中，如果 `user-id` 字段为 Unsigned Integer，则会编码上下文标签 `1`；如果该字段为 String，则会编码上下文标签 `2`。

包含带默认标签的 `CHOICE OF` 字段的 `STRUCTURE` 示例

```text
  user-information => STRUCTURE [ extensible ]
  {
  user-id : CHOICE OF
       {
            id [1] : UNSIGNED INTEGER,
            name [2] : STRING
       }
  }
```

请注意，在所有情况下，与 `CHOICE OF` 字段相关联的一个或多个标签在其所属 `STRUCTURE` 的上下文内**必须**唯一。

#### B.3.9.3. 包含 FIELD GROUP

`STRUCTURE` 定义中**可以**使用 `includes` 语句，以并入在 `STRUCTURE` 外部定义的 `FIELD GROUP` 的字段。该 `FIELD GROUP` 的字段会包含进 `STRUCTURE` 中，如同它们已在 `STRUCTURE` 定义本身内列出一样。

在给定的 `STRUCTURE` 内，特定的 `FIELD GROUP` **禁止**被包含超过一次。

所包含的 `FIELD GROUP` 内赋予字段的名称，相对于外围 `STRUCTURE` 中包含的所有其他字段（无论是在 `STRUCTURE` 本身内直接定义的，还是从另一个 `FIELD GROUP` 包含进来的）**必须**互不相同。

同样，所包含的 `FIELD GROUP` 内赋予字段的标签，相对于外围 `STRUCTURE` 中的所有其他字段**必须**互不相同。

## B.4. 伪类型

伪类型（pseudo-types）是类类型构造，为模式定义提供灵活性。某些伪类型（如 `CHOICE OF` 和 `ANY`）允许编码中可能出现的基本 TLV 类型存在变化。另一些则使模式构造更容易在多个上下文中复用。

### B.4.1. ANY

`ANY` 语法

```text
  ANY
```

`ANY` 声明一个可以编码为任意基本 TLV 类型的元素。请注意，`ANY` 本身不是一种基本 TLV 类型，而是一种标识一系列可能编码的伪类型。`ANY` 类型用作包含所有可能基本类型的 `CHOICE OF` 的简写（且完全等价于后者）。

不存在可与 `ANY` 类型关联的限定符。

`ANY` 示例

```text
  app-defined-metadata => ANY
```

### B.4.2. CHOICE OF

`CHOICE OF` 语法

```text
  CHOICE [ qualifier ] OF { alternates }

  qualifier (optional):
        nullable

  alternates:
        alternate
        alternates, alternate

  alternate:
        type-or-ref                                              // unnamed alternate
        identifier [ id-qualifier ] : type-or-ref                // named alternate

  id-qualifier:
      tag
```

`CHOICE OF` 声明一个**可以**是某组 TLV 类型中任意一种的元素。`CHOICE OF` 被视为伪类型而非基本类型，因为 `CHOICE OF` 本身在最终的 TLV 编码中并没有对应表示。

`CHOICE OF` 所允许的 TLV 类型称为备选项（alternates），在定义体中给出。备选项**可以**是任意基本 TLV 类型、`ANY` 伪类型或另一个 `CHOICE OF` 定义（详见下文）。此外，备选项**可以**是一个类型引用（采用作用域类型名称的形式），指向在 `CHOICE OF` 定义外部定义的类型。

`nullable` 限定符**可以**用于指示可以编码一个 TLV Null 来代替该 `CHOICE OF`。这与将 `NULL` 列为备选项之一完全等价。

#### B.4.2.1. 备选项名称与标签

**可以**为备选项分配文本名称以彼此区分。每个此类名称在特定的 `CHOICE OF` 定义内**必须**唯一。备选项名称不会影响最终 TLV 的编码，而是用作用户文档或代码生成工具的输入。

具名 `CHOICE OF` 备选项**可以**包含 `tag` 限定符，为该备选项分配特定的标签值。当以此方式限定时，每当该 `CHOICE OF` 出现在未另行指定标签的上下文中，所给出的标签值便用作该备选项的默认标签。`CHOICE OF` 内分配的标签不要求唯一，但参见下文“歧义备选项”（第 B.4.2.3 节）中的讨论。

> **译注**：原文此句写作“MAY include at tag qualifier”，应为“a tag qualifier”之笔误。

`CHOICE OF` 定义的备选项同时允许使用协议特定（protocol-specific）标签和上下文特定（context-specific）标签。

#### B.4.2.2. 嵌套 CHOICE OF 与 CHOICE OF 合并

允许 `CHOICE OF` 中的某个备选项是另一个 `CHOICE OF` 定义，或指向此类定义的类型引用。在这种情况下，其效果完全等同于将内层 `CHOICE OF` 定义的备选项直接声明在外层定义中。这种 `CHOICE OF` 备选项的合并会在任意嵌套层级上发生，并且**可以**用作声明多个作为其他 `CHOICE OF` 超集的 `CHOICE OF` 的方式。

合并备选项时，会保留它们的名称。如果嵌套的 `CHOICE OF` 定义中出现相同名称，则将外层备选项的名称前置到内层备选项的名称之前，并以点号分隔，从而为合并后的备选项构成唯一名称。在这些情况下，为了确保唯一性，外层备选项在模式中**必须**具有名称。

以下为无效 `CHOICE OF` 语法的示例，在合并备选项时会导致名称冲突：

`CHOICE OF` 无效备选项合并示例

```text
  CHOICE OF {
       CHOICE OF {
            foo: STRING,
            bar: UNSIGNED INTEGER
       },
       CHOICE OF {
            foo: BOOLEAN,
            bar: FLOAT64
       }
  }
```

以下示例展示有效模式应如何编写以避免冲突：

`CHOICE OF` 有效备选项合并示例

```text
  CHOICE OF {
       alt1: CHOICE OF {
            foo: STRING,
            bar: UNSIGNED INTEGER
       },
       alt2: CHOICE OF {
            foo: BOOLEAN,
            bar: FLOAT64
       }
  }
```

#### B.4.2.3. 歧义备选项

一个 `CHOICE OF` **可以**包含多个具有相同基本 TLV 类型的备选项（例如两个备选项都是 `SIGNED INTEGER`）。如果这些备选项还使用相同的标签进行编码，则它们的编码形式实际上彼此无法区分。此类备选项称为**歧义备选项**（ambiguous alternates）。

歧义备选项**可能**因合并嵌套的 `CHOICE OF` 定义而产生（见上文）。在备选项关联的标签被外层上下文中的 `tag` 限定符覆盖的情况下也**可能**出现歧义备选项；例如，当 `STRUCTURE` 包含一个已为其指定特定 `tag` 限定符的 `CHOICE OF` 字段时。

歧义备选项在 TLV 模式中是合法的。但是，在引入歧义备选项时**必须**多加注意，以确保解码器能够正确解释所得的编码。例如，可以通过在编码其他位置包含的某个数据值（例如枚举整数）来指示应采用的正确解释。

## B.5. 限定符

限定符（qualifiers）是提供有关模式构造之用途或解释的附加信息的标注。限定符通常用于对构造可取值的形式或范围施加限制。

### B.5.1. any-order / schema-order / tag-order

顺序限定符语法

```text
  STRUCTURE [ any-order ]
  STRUCTURE [ schema-order ]
  STRUCTURE [ tag-order ]
```

`any-order`、`schema-order` 和 `tag-order` 限定符**可以**用于为 `STRUCTURE` 内字段的编码指定特定顺序。

`any-order` 限定符指定 TLV 结构体的编码器可以自由地以任意期望的顺序编码该结构体的字段。

`schema-order` 限定符指定结构体的字段**必须**按照关联 `STRUCTURE` 定义中给出的顺序进行编码。如果 `STRUCTURE` 定义包含一条或多条 `includes` 语句，则所引用 `FIELD GROUP` 的字段**必须**按照各自 `FIELD GROUP` 定义中给出的顺序编码，并位于 `includes` 语句相对于 `STRUCTURE` 内其他字段所在的位置。

`tag-order` 限定符指定结构体的字段**必须**按照其标签所指定的顺序进行编码，具体顺序定义见第 A.2.4 节“标签的规范排序”（`Section A.2.4, “Canonical Ordering of Tags”`）。

对于给定的 `STRUCTURE` 类型，**仅可以**应用单个顺序限定符。

在没有顺序限定符的情况下，TLV 结构体内的字段通常**可以**按任意顺序编码。但是，`STRUCTURE` 定义的作者如有需要，**可以**选择对部分或全部字段施加自定义排序约束。此类约束**必须**在模式的文字说明文档中清晰描述。

### B.5.2. extensible

`extensible` 限定符语法

```text
  STRUCTURE [ extensible ]
```

`extensible` 限定符仅允许用于 `STRUCTURE` 类型，声明该结构体**可以**通过包含未在其定义中列出的字段来进行扩展。当结构体以此方式扩展时，所包含的任何新字段**必须**使用与已定义或已包含字段相关联的任何标签都不同的标签。

在没有 `extensible` 限定符的情况下，结构体编码**不得**包含超出 `STRUCTURE` 定义中给出的字段。

`extensible` 限定符示例

```text
  user-information => STRUCTURE [ extensible ]
  {
         user-id [1]              : UNSIGNED INTEGER,
         first-name [2]           : STRING,
         last-name [3]            : STRING,
         email-address [4]        : STRING,
  }
```

### B.5.3. id

`id` 限定符语法

```text
  vendor-name => VENDOR [ id uint-value ]

  protocol-name => PROTOCOL [ id uint-value ]

  protocol-name => PROTOCOL [ id uint-value:uint-value ]

  protocol-name => PROTOCOL [ id vendor-name:uint-value ]
```

`id` 限定符用于指定与 `VENDOR` 或 `PROTOCOL` 定义相关联的标识编号。

当应用于 `VENDOR` 定义时，`id` 值是一个 16 位无符号整数，用于指定 Protocol Vendor ID，以唯一标识某个组织或公司。`VENDOR` ID 用于限定其他标识符（例如 `PROTOCOL` ID）的作用域，使得各组织能够独立分配这些标识符而无需担心冲突。

当应用于 `PROTOCOL` 定义时，`id` 值**可以**采用三种形式：

- 32 位无符号整数，由高 16 位的 Protocol Vendor ID 和低 16 位的协议 ID 组成；
- 两个 16 位无符号整数（以冒号分隔），分别指定 Protocol Vendor ID 和协议 ID；
- `vendor-name` 和 16 位协议 ID（以冒号分隔）。该 `vendor-name` 定义**必须**存在于模式的其他位置。

`id` 限定符示例

```text
  MATTER-VENDOR-AB => VENDOR [ 0x00AB ]

  // Equivalent definitions of the protocol introduced by MATTER-VENDOR-AB
  vendor-ab-prot8 => PROTOCOL [ 0x00AB0008 ]
  vendor-ab-prot8 => PROTOCOL [ 0x00AB:0x0008 ]
  vendor-ab-prot8 => PROTOCOL [ MATTER-VENDOR-AB:8 ]
```

> **译注**：本节语法块（以及第 B.5.8.2 节示例）在方括号内显式写出了 `id` 关键字，但本节紧接的示例以及第 B.2.4、B.2.5 节示例均省略了 `id` 关键字；与第 B.5.8 节明确说明“应省略 `tag` 关键字”不同，原文未说明 `id` 关键字是否可省略。

### B.5.4. length

`length` 限定符语法

```text
  type [ length count ]                    // exactly count
  type [ length min..max ]                 // between min and max (inclusive)
  type [ length min.. ]                    // at least min
```

`length` 限定符**可以**用于约束集合类型（如 `ARRAY` 或 `LIST`）中的元素数量，或约束 `STRING` 或 `OCTET STRING` 类型中的字节数。

### B.5.5. nullable

`nullable` 限定符语法

```text
  type [ nullable ]
```

`nullable` 限定符用于 `ARRAY`、`LIST`、`STRUCTURE`、`STRING`、`OCTET STRING`、`BOOLEAN`、`SIGNED INTEGER`、`UNSIGNED INTEGER`、`FLOAT32`、`FLOAT64` 类型。`nullable` 限定符声明在编码的特定位置上，**可以**使用 TLV Null 来代替指定类型的值。例如，在以下 `sensor-sample` 结构体中，`value` 字段**可以**编码为空值（例如，在采样时刻传感器处于离线状态的情况下）：

`nullable` 限定符示例

```text
  sensor-sample => STRUCTURE
  {
       timestamp [1] : UNSIGNED INTEGER,
       value [2]     : FLOAT64 [ nullable ],
  }
```

对某个类型应用 `nullable` 限定符与定义一个包含主类型和 `NULL` 两个备选项的 `CHOICE OF` 类型完全等价。例如，上述传感器采样结构体也可以按如下方式定义：

`nullable` 限定符示例

```text
  sensor-sample => STRUCTURE
  {
       timestamp [1] : UNSIGNED INTEGER,
       value [2] : CHOICE OF
       {
             FLOAT64,
             NULL
        }
  }
```

### B.5.6. optional

`optional` 限定符语法

```text
  ...
  field-name [ optional ] : type-or-ref,
  ...
```

`optional` 限定符声明 `STRUCTURE` 或 `FIELD GROUP` 中的某个字段是可选的，并且编码器**可以**省略该字段。`optional` 限定符**仅可以**出现在 `STRUCTURE` 或 `FIELD GROUP` 内字段定义的名称部分。

请注意，可选字段（`optional`）在语义和编码上都不同于其类型被声明为 `nullable` 的字段。在前一种情况下，该字段**可以**从编码中完全省略；而在后一种情况下，该字段**必须**出现在编码中，但其值**可以**编码为 TLV Null。将某个字段同时声明为 `optional` 和 `nullable` 是合法的。

可以省略可选字段的条件取决于结构体的语义。在某些情况下，字段**可以**完全由发送方自行决定是否省略。在其他情况下，省略某个字段**可能**取决于另一字段中存在的值。在所有情况下，与该字段定义相关的文字说明文档**必须**明确规定在何种规则下可以省略该字段。

`FIELD GROUP` 中允许包含可选字段，并且在被包含进 `STRUCTURE` 时这些字段保留其可选性。

`optional` 限定符示例

```text
  user-information => STRUCTURE [ extensible ]
  {
        user-id [1]                         : UNSIGNED INTEGER,
        first-name [2]                      : STRING,
        middle-name [3, optional]           : STRING,              // MIGHT be omitted
        last-name [4]                       : STRING,
        email-address [5, optional] : STRING,                      // MIGHT be omitted
  }
```

### B.5.7. range

`range` 限定符语法

```text
  integer-type [ range min..max ]                        // explicit constraint (inclusive)
  integer-type [ range 8-bits ]                          // width constraint
  integer-type [ range 16-bits ]
  integer-type [ range 32-bits ]
  integer-type [ range 64-bits ]
```

`range` 限定符**可以**用于约束数值类型（如 `SIGNED INTEGER`、`UNSIGNED INTEGER`、`FLOAT32` 或 `FLOAT64`）的取值范围。支持两种形式：显式约束（explicit constraints）和位宽约束（width constraints）。对于给定类型，**仅可以**应用其中一种形式。

显式约束为该类型给出具体的最小值和最大值（均包含在内）。这些值**可以**是底层类型合法的任意取值。

位宽约束将取值限制在指定字节数能够容纳的范围内。任意一种位宽约束（`8-bits`、`16-bits`、`32-bits` 或 `64-bits`）都**可以**应用于 `SIGNED INTEGER` 和 `UNSIGNED INTEGER` 类型，其中 `8-bits`、`16-bits`、`32-bits` 和 `64-bits` 约束分别对应 1 字节、2 字节、4 字节和 8 字节元素类型；对于 `FLOAT32` 类型**仅可以**应用 `32-bits` 约束，对于 `FLOAT64` 类型**仅可以**应用 `64-bits` 约束。

请注意，位宽约束形式的 `range` 限定符并不要求编码器始终按指定的位数进行编码。依据 TLV 编码规则，发送方始终可以自由地使用任何能够容纳该值的更大或更小的编码长度来编码整数和浮点数值。

`range` 限定符示例

```text
  system-status-event => STRUCTURE
  {
       timestamp [1]                 : UNSIGNED INTEGER [ range 32-bits ],
       num-processes [2]             : UNSIGNED INTEGER [ range 16-bits ],
       percent-busy [3]              : UNSIGNED INTEGER [ range 0..100 ],
  }
```

### B.5.8. tag

`tag` 限定符语法

```text
  identifier [ tag-num ]                              // context-specific tag
  identifier [ protocol-id:tag-num ]                  // protocol-specific tag
  identifier [ protocol-name:tag-num ]                // protocol-specific tag
  identifier [ *:tag-num ]                            // protocol-specific tag (cur. protocol)
  identifier [ anonymous ]                            // no tag
```

`tag` 限定符允许用于类型名称、`STRUCTURE`（见第 B.3.9.1 节“字段”）或 `FIELD GROUP` 中的字段名称、`LIST` 中的元素名称（见第 B.3.5.2 节“元素标签”），以及 `CHOICE OF` 中的备选项名称（原文括号标注 `CHOICE OF Fields`）。

> **译注**：原文括号处写作 `(CHOICE OF Fields)`，对应章节实为第 B.4.2.1 节（`Alternate Names and Tags`）或第 B.3.9.2 节（`CHOICE OF Fields`）。

`tag` 限定符指定编码特定值时要使用的数值标签值。为简洁起见，指定 `tag` 限定符时**必须**省略 `tag` 关键字。作为一种特殊情况，**可以**使用关键字 `anonymous` 来表示某个值**必须**在没有标签的情况下编码。

Matter TLV 支持两种形式的标签：协议特定标签（Protocol-Specific Tags）和上下文特定标签（Context-Specific Tags）。协议特定标签是由冒号分隔的二元组，包含 `protocol-id` 和 `tag-num`。协议 ID 也**可以**通过给出位于模式其他位置的 `PROTOCOL` 定义的名称（`protocol-name`）来间接指定。星号（`*`）**可以**用作简写，引用该 `tag` 限定符所在的 `PROTOCOL` 定义的 ID。该协议称为**当前协议**（current protocol）。

#### B.5.8.1. 显式标签

出现在 `STRUCTURE` 或 `FIELD GROUP` 中某个字段上的 `tag` 限定符，或出现在 `LIST` 中某个元素上的 `tag` 限定符，指定在编码相关字段或元素时要使用的确切标签。此类标签称为**显式标签**（explicit tag），且**可以**是上下文特定标签、协议特定标签或（针对 `LIST` 的）匿名（`anonymous`）标签。

如果某个字段或元素缺少 `tag` 限定符，则编码将使用与底层字段类型相关联的默认标签（如果指定了此类标签）。

#### B.5.8.2. 默认标签

出现在类型定义上，或出现在 `CHOICE OF` 备选项上的 `tag` 限定符，用作**默认标签**（default tag）。当模式中未给出显式标签时，使用默认标签来编码值。

例如，如果 `STRUCTURE` 中的某个字段引用了一个具有默认标签的类型，且该字段本身上未指定 `tag` 限定符，则该字段将使用该默认标签。类似地，出现在 `CHOICE OF` 备选项上的 `tag` 限定符用作在未指定其他标签时要使用的默认标签。

上下文特定标签和协议特定标签都**可以**用作默认标签。`anonymous` 标签**禁止**用作默认标签。

> **译注**：原文此处写作 ``'anonymous` tag``，存在前单引号与后反引号不匹配的排版笔误。

默认标签限定符示例

```text
  vendor-ab-prot8 => PROTOCOL [ id 0x00AB0008 ]
  {
  ec-pub-key [0x00AB0008:1] => OCTET STRING,                // default protocol-specific tag using
                                                            // a numeric protocol id

  ec-priv-key [vendor-ab-prot8:2] => STRUCTURE // default protocol-specific
                                                            // tag using a name
  {
       priv-key [1]           : OCTET STRING,               // explicit context-specific tag

       pub-key [2, optional] : ec-pub-key                   // explicit tag overrides default tag on
                                                            // ec-pub-key

       curve                  : CHOICE OF                   // tag depends on choice of id or name
       {
            id [3]            : UNSIGNED INTEGER,           // default tag if id chosen
            name [4]          : STRING                      // default tag if name chosen
       }
  },

  ecdsa-sig [*:3] => STRUCTURE                              // shorthand for vendor-ab-prot8:3
  {
       r [1]                  : OCTET STRING,
       s [2]                  : OCTET STRING
  }
  } // end vendor-ab-prot8 PROTOCOL
```

### B.5.9. 文档与注释

TLV 模式**可以**包含行内标注，以支持参考文档的自动生成以及带文档注释的代码生成。TLV 模式遵循 Javadoc 风格的标注方式，即文档内容包裹在特殊的多行注释标记 `/**` 与 `*/` 之间。

文档与注释示例

```text
  /** Sensor sample structure */
  sensor-sample => STRUCTURE
  {
       timestamp [1] : UNSIGNED INTEGER,
       value [2] : FLOAT64,
  }
```

在某些情况下，文档标注也**可以**放在构造之后，使用 `/**<` 和 `*/`。

构造后置文档与注释示例

```text
  /** Sensor sample structure */
  sensor-sample => STRUCTURE
  {
       timestamp [1] : UNSIGNED INTEGER, /**< Unix timestamp */
       value [2] : FLOAT64,                        /**< Sensor value */
  }
```

后置标注允许用于 `STRUCTURE` 和 `FIELD GROUP` 成员、`ARRAY` 和 `LIST` 元素、`CHOICE OF` 备选项，以及 `SIGNED INTEGER` 和 `UNSIGNED INTEGER` 枚举值。

非文档注释遵循标准的 C++ 注释风格。

C++ 风格文档与注释示例

```text
  user-information => STRUCTURE [ extensible ]
  {
       user-id [1]              : UNSIGNED INTEGER, // 0 = Unknown user id
       first-name [2]           : STRING,
       last-name [3]            : STRING,
       email-address [4]        : STRING,

       /* TODO: additional fields to be added later */
  }
```
