# 附录 C：Tag-length-value (TLV) 载荷文本表示格式

> 原文标题：*Appendix C: Tag-length-value (TLV) Payload Text Representation Format*
> 文档来源：`Matter Specification R1.6.1`, Connectivity Standards Alliance Document `23-27349`（September 16, 2026）

## C.1. 引言

本节描述一种以更便于用户阅读的文本形式表示 TLV 载荷的方法。

## C.2. 格式规范

### C.2.1. 标签/值（Tag/Value）

TLV 元素为标签/值（tag/value）对。因此，其通用文本表示形式如下：

```text
tag = value
```

### C.2.2. 上下文特定标签（Context-Specific Tags）

上下文特定标签（context-specific tag）的基本表示形式是单个标量数字。

使用上下文特定标签的 TLV 条目可以仅使用该基本表示形式：

```text
2 = "hello"
```

如果该标签在关联的 Schema 中具有名称，则可以使用该名称来表示。基本表示形式也可以附加在圆括号（`(`、`)`）中：

```text
name (2) = "hello"
```

### C.2.3. 协议特定标签（Protocol-Specific Tags）

协议特定标签（protocol-specific tag）的基本表示形式必须是完全限定的，使用 `::` 分隔 Vendor ID 与协议编号（protocol number），使用 `:` 分隔协议编号与标签编号（tag number）。Vendor ID、协议编号和标签编号各自均使用十六进制表示法下的单个标量数字来表示。

```text
0x0000::0x0000:0x01 = 10
```

如果该标签在关联的 Schema 中具有名称，则可以使用该名称来表示。基本表示形式也可以附加在圆括号（`(`、`)`）中：

```text
SmartSensorsCompany::SensingProtocol:Extension (0x00ef::0x00aa:0x01) = 10
```

### C.2.4. 匿名标签（Anonymous Tags）

使用匿名标签（anonymous tag）的 TLV 条目必须仅显示其值：

```text
"hello"
```

### C.2.5. 基本类型（Primitive Types）

有符号整数（Signed Integer）：

```text
duration = 20
```

无符号整数（Unsigned Integer）：

```text
duration = 20U
```

如果该值是已定义的常量或枚举值，则也可以同时提供字符串字面量：

```text
mode = FAST (20U)
```

UTF-8 字符串（UTF-8 string）：

```text
name = "Jonah"
```

八位字节串（Octet String，以 8 位十六进制数字列出）：

```text
data = 2f 2a fd 11 33 e2 ...
```

浮点数（Floats）：

```text
temp = 20.234
```

布尔值（Booleans）：

```text
isOn = false

isOn = true
```

空值（Null）：

```text
temp = null
```

### C.2.6. 复杂类型：结构体（Structure）

必须使用花括号（`{ … }`）来表示结构体作用域的开始和结束，成员之间以逗号（`,`）分隔：

```text
user-record = {
      name = "Jonah",
      pin = 1122
}
```

### C.2.7. 复杂类型：数组（Arrays）

必须使用方括号（`[ … ]`）来表示数组作用域，数组中的元素之间以逗号（`,`）分隔。由于要求数组中的元素必须是匿名的，因此每个元素必须仅显示其值：

```text
temp-samples = [20, 30, 40]
```

### C.2.8. 复杂类型：列表（List）

必须使用双方括号（`[[ … ]]`）来表示列表作用域，列表中的元素之间以逗号（`,`）分隔。由于列表中可以使用多种类型的标签（包括重复标签），因此标签必须始终存在并显式列出：

```text
AttributePath = [[ EndpointId = 20, ClusterId = 40 ]]
```

## C.3. 示例

### C.3.1. TLV Schema

以下是用于定义示例 TLV 载荷的示例 TLV Schema。

```text
temp-sample => STRUCTURE
{
      timestamp [1]         : UNSIGNED INTEGER [ range 32-bits ],
      temperature [2] : FLOAT64,
}
```

```text
accel-sample => STRUCTURE
{
     x [1] : SIGNED INTEGER [ range 16-bits ],
     y [2] : SIGNED INTEGER [ range 16-bits ],
     z [3] : SIGNED INTEGER [ range 16-bits ]
}

temp-features-enum => UNSIGNED INTEGER [ range 0...3 ]
{
     HAS_TEMP_COMPENSATION = 1,
     SUPPORTS_THRESHOLD_TRIGGERS = 2
}

accel-features-enum => UNSIGNED INTEGER [ range 0...3 ]
{
     SUPPORTS_HIGH_SAMPLING = 1,
     SUPPORTS_THRESHOLD_TRIGGERS = 2
}

sensor-state => STRUCTURE
{
     temperature-samples [1] : ARRAY OF temperature-sample,
     accel-samples [2] : ARRAY OF accel-sample,
     manufacturer-name [3]: STRING,

     // List of lists. If present, one or more of the feature lists will be present.
     feature-map [4,optional] : LIST {temp-features[1]: ARRAY OF temp-features-enum, accel-features[2]: ARRAY OF accel-features-enum},

     supports-idle [5] : BOOLEAN,

     num-power-modes[6]: UNSIGNED INTEGER [ range 8-bits ],

     supported-extensions[7] : LIST OF STRING
}
```

> **译注**：原文 C.3.1 示例 Schema 中存在以下命名与排版细节，均按原文保留：`sensor-state` 的字段 `temperature-samples` 引用了 `temperature-sample`，而前文定义的结构体名称为 `temp-sample`；`temp-features-enum` 与 `accel-features-enum` 的注释取值范围为 `0...3`（仅列出了 `1` 和 `2`）；代码块中行内注释 `// List of lists. If present, one or more of the feature lists will be present.` 意为“列表的列表。若存在，则将包含一个或多个特性列表。”；另 PDF 原文在 `feature-map` 声明处因版面宽度换行，此处已合并为单行以便阅读。

### C.3.2. TLV 载荷

#### C.3.2.1. 温度采样示例（Temperature Sample）

```text
temperature-sample-example =
{
    timestamp (1) = 2023423U,
    temperature (2) = 72.0
}
```

#### C.3.2.2. 加速度计采样示例（Accelerometer Sample）

```text
accelerometer-sample-example =
{
     x (1) = 10,
     y (2) = 20,
     z (3) = 30
}
```

#### C.3.2.3. 传感器状态示例（Sensor State）

```text
sensor-state-example =
{
     temperature-samples (1) =
     [
          {
               timestamp (1) = 2023423U,
               temperature (2) = 72.0
          },
          {
               timestamp (1) = 2023U,
               temperature (2) = 69.2
          },
     ],

     accel-samples (2) =
     [
          {
               x (1) = 10,
               y (2) = 20,
               z (3) = 30,
          },
          {
               x (1) = 1,
               y (2) = 2,
               z (3) = 3,
          },
     ],

     manufacturer-name (3) = "SmartSensors Ltd",

     feature-map (4) =
     [[
           temp-features (1) =
           [
                HAS_TEMP_COMPENSATION (1),
                SUPPORTS_THRESHOLD_TRIGGERS (2)
           ],

           accel-features (2) =
           [
                SUPPORTS_THRESHOLD_TRIGGERS (2)
           ]
     ]],

     supports-idle (5) = false,

     num-power-modes (6) = 2U,

     supported-extensions (7) =
     [[
           SMARTSENSORS::SensingProtocol:Extension (0x00ef::0x00aa:0x01) = "SUPPORTS_SMART_AVERAGING"
     ]]
}
```

> **译注**：原文 C.3.2.3 示例中，各数组/结构体最后一个元素后保留了尾随逗号（如 `},`、`z (3) = 30,`、`z (3) = 3,`）；厂商前缀名在 C.2.3 中写作 `SmartSensorsCompany`，而在本节写作 `SMARTSENSORS`（且 `manufacturer-name` 为 `"SmartSensors Ltd"`），均按原文如实保留。此外，PDF 原文 `supported-extensions` 内的赋值行因版面宽度换行，此处已合并为单行以便阅读。
