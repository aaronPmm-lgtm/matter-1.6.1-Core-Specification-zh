# 附录 D：状态报告消息（Status Report Messages）

> 原文标题：*Appendix D: Status Report Messages*
> 文档来源：`Matter Specification R1.6.1`, Connectivity Standards Alliance Document `23-27349`（September 16, 2026）

## D.1. 概述

`StatusReport` 是一种核心消息，用于封装响应方（responder）对发起方（initiator）所发送请求的操作结果，它使用安全通道协议（Secure Channel Protocol，Protocol ID = `PROTOCOL_ID_SECURE_CHANNEL`）的通用消息进行发送。

本节详细说明作为 Matter 消息格式（Matter Message Format）载荷编码的标准状态报告消息格式。

## D.2. 状态报告元素（Status Report elements）

状态报告消息用于描述特定协议的操作结果或状态。

无论实际生成该状态报告的是哪个协议，状态报告消息都必须具有以下消息头部值（依据头部标志规则，其中部分值在协议消息内可能被省略）：

- Protocol Vendor ID 设为 `0`（Matter 通用 Vendor ID）
- Protocol ID 设为 `0x0000`（`PROTOCOL_ID_SECURE_CHANNEL`）
- Protocol Opcode 设为 `0x40`（`StatusReport`）

该报告消息的应用载荷（Application Payload）必须由以下部分组成：

- 一个强制性的 `GENERAL CODE` 字段，提供所报告状态的通用描述。
- 一个强制性的 `PROTOCOL SPECIFIC STATUS` 字段，提供附加详情。
- 一个可选的协议特定数据部分，其中可以包含协议所需的任何附加信息。
  - 各具体协议负责定义该数据部分的内容及其处理方式。

## D.3. 消息格式（Message Format）

下表展示小端序（little-endian）结构体布局：

| 长度（Length） | 字节 0（Octet 0） | 字节 1（Octet 1） |
|---|---|---|
| `2 octets`（2 字节） | `GeneralCode`（合并占 2 字节） | `GeneralCode`（续） |
| `4 octets`（4 字节） | `ProtocolId of Protocol-Specific Status`（协议特定状态的 `ProtocolId`，共 4 字节） | `...` |
| `2 octets`（2 字节） | `ProtocolCode of Protocol-Specific Status`（协议特定状态的 `ProtocolCode`，合并占 2 字节） | `ProtocolCode`（续） |
| `Variable`（可变长度） | 可选的 `ProtocolData`，用于协议特定的附加详情，可以为空 | （续） |

> **译注**：原文版面中 `Structure, little-endian` 为跨 `Octets 0–1` 的表头说明行，`GeneralCode`、`ProtocolId of Protocol-Specific Status`（下接一行 `...`）、`ProtocolCode of Protocol-Specific Status` 以及 `Optional ProtocolData for protocol-specific additional details, MAY be empty` 均为跨列合并单元格。

### D.3.1. 通用状态码（GeneralCode）

`GeneralCode` 字段中承载的通用状态码是统一的状态码，用于传达成功和失败状态。

定义的通用状态码如下：

| 状态码（Code） | 数值（Numeric Value） | 描述（Description） |
|---|---|---|
| `SUCCESS` | `0` | 操作成功完成。 |
| `FAILURE` | `1` | 通用失败，协议特定状态中可能包含附加详情。 |
| `BAD_PRECONDITION` | `2` | 由于系统处于无效状态，操作被系统拒绝。 |
| `OUT_OF_RANGE` | `3` | 某个值超出了要求的范围。 |
| `BAD_REQUEST` | `4` | 请求无法识别或格式错误。 |
| `UNSUPPORTED` | `5` | 收到了无法识别或不支持的请求。 |
| `UNEXPECTED` | `6` | 当前时刻未预期该请求。 |
| `RESOURCE_EXHAUSTED` | `7` | 资源不足，无法处理给定请求。 |
| `BUSY` | `8` | 设备忙，当前无法处理此请求。 |
| `TIMEOUT` | `9` | 发生超时。 |
| `CONTINUE` | `10` | 特定于上下文的继续信号。 |
| `ABORTED` | `11` | 失败，可能由并发错误引起。 |
| `INVALID_ARGUMENT` | `12` | 提供了无效/不支持的参数。 |
| `NOT_FOUND` | `13` | 未找到所请求的某个实体。 |
| `ALREADY_EXISTS` | `14` | 发送方尝试创建已存在的对象。 |
| `PERMISSION_DENIED` | `15` | 发送方没有足够的权限执行所请求的操作。 |
| `DATA_LOSS` | `16` | 发生了不可恢复的数据丢失或损坏。 |
| `MESSAGE_TOO_LARGE` | `17` | 消息大小超出接收方所能处理的范围。 |

如果上述具体状态码均不适用于应用用途，协议必须使用 `FAILURE`，并在 `ProtocolId` 和 `ProtocolCode` 子字段中编码提供更多信息。

### D.3.2. 协议特定状态码（ProtocolId 和 ProtocolCode）

`StatusReport` 消息中与协议特定的部分由完全限定的 `ProtocolId` 组成，该 `ProtocolId` 用于限定后续 `ProtocolCode` 的命名空间。

`ProtocolId` 编码为一个 32 位值，由 Protocol Vendor ID（高 16 位）和该 Protocol Vendor ID 下的 Protocol ID（低 16 位）组成，这与消息的 Protocol ID 和 Protocol Vendor ID 在协议头部（Protocol Header）中的编码方式相似。

以下规则适用于协议特定字段 `ProtocolCode` 的编码：

- 当 `GeneralCode` 为 `SUCCESS`（`0`）或 `CONTINUE`（`10`）时，`ProtocolCode` 值 `0x0000` 必须保留用作成功占位符。
- `ProtocolCode` 值 `0xFFFF` 必须保留用于表示没有可用的附加协议特定状态码。
- 当 `GeneralCode` 为 `FAILURE` 时，不宜使用 `ProtocolCode` 值 `0xFFFF`，因为传达具体的错误码有助于故障排查。
- `ProtocolCode` 值 `0x0001` 至 `0xFFFE` 必须用于传达协议特定的状态指示。

由于协议特定状态报告旨在比通用状态码传达更多信息，因此建议始终使用具体的 `ProtocolCode` 值而不是 `0xFFFF`，除非确实没有可传达的附加详情。

### D.3.3. 协议特定数据（ProtocolData）

`StatusReport` 消息的 `ProtocolData` 部分由 `ProtocolCode` 字段之后的全部数据组成。如果收到长度为 `N` 字节的 `StatusReport` 消息，则载荷的前 `8` 个字节用于编码 `GeneralCode`、`ProtocolId` 和 `ProtocolCode`，其余 `N - 8` 个字节表示协议特定的 `ProtocolData`。

载荷中 `ProtocolData` 部分的编码取决于 `ProtocolId`，并可能取决于 `ProtocolCode`。要解码此数据，需要检查 `ProtocolId`，并必须按照该协议规范进行解码。例如：

- 厂商特定协议会在 `ProtocolData` 中编码附加的自定义错误元数据。
- 大数据传输（BDX）协议不需要附加错误信息，`ProtocolData` 将始终为空。

> **译注**：原文此处写作 `The Bulk transfer (BDX) protocol`，与核心规范其他章节通常使用的 `Bulk Data Exchange (BDX)` 为同一协议。

## D.4. 在协议规范中呈现 StatusReport 消息

为简化对 `StatusReport` 消息的引用，在给定协议的描述性文本中将使用以下助记符编码（mnemonic encoding）。

对 `StatusReport` 消息的引用采用以下两种形式之一：

- 不存在 `ProtocolData`：
  - `StatusReport(GeneralCode: <value>, ProtocolId: <value>, ProtocolCode: <value>)`
    - 示例 1：`StatusReport(GeneralCode: FAILURE, ProtocolId: BDX, ProtocolCode: START_OFFSET_NOT_SUPPORTED)`
      - 编码为：`01 00 02 00 00 00 52 00`

    - 示例 2：`StatusReport(GeneralCode: SUCCESS, ProtocolId: {VendorID=0xFFF1, ProtocolId=0xAABB}, ProtocolCode: 0)`
      - 编码为：`00 00 BB AA F1 FF 00 00`
- 存在附加 `ProtocolData`：
  - `StatusReport(GeneralCode: <value>, ProtocolId: <value>, ProtocolCode: <value>, ProtocolData: <value>)`
    - 示例：`StatusReport(GeneralCode: FAILURE, ProtocolId: {VendorID=0xFFF1, ProtocolId=0xAABB}, ProtocolCode: 9921, ProtocolData: [0x55, 0x66, 0xEE, 0xFF])`
      - 编码为：`01 00 BB AA F1 FF C1 26 55 66 EE FF`
