# 第 4 章 安全通道 — 第 4.19–4.20 节：BTP 与 PAFTP

> 本文为《Matter 1.6.1 核心规范》（`23-27349-012_Matter-1.6.1-Core-Specification.pdf`）第 4 章第 4.19 节与第 4.20 节的简体中文译本。

---

## 4.19. Bluetooth 传输协议（Bluetooth Transport Protocol, BTP）

Bluetooth 传输协议（BTP）在 GATT 之上提供了一个类似 TCP 的、可靠的、面向连接的数据传输层。BTP 将单个服务数据单元（Service Data Unit, SDU）消息拆分为多个 BTP 分段，每个分段通过单次 GATT 写入（write）或指示（indication）进行传输（如图 22“MATTERoBLE：Matter 消息 / BTP 分层”所示）。

虽然 BTP 是一个通用协议，但 Matter 专门使用 BTP 来定义 Matter-over-Bluetooth Low Energy（MATTERoBLE）接口。MATTERoBLE 接口必须实现 BTP 作为通用的兼容传输模式。MATTERoBLE 接口必须仅用于传输作为 BTP SDU 的 Matter 消息。

![图 22. MATTERoBLE：Matter 消息 / BTP 分层](figures/figure-022.png)

*图 22. MATTERoBLE：Matter 消息 / BTP 分层（Figure 22. MATTERoBLE: Matter Message / BTP layering）*

BTP 会话握手允许设备在建立 BTP 会话之前检查 BTP 协议版本兼容性并交换其他数据。会话一旦建立，即用于以 BTP 消息分段（BTP Message Segments）的形式发送和接收 BTP SDU（例如 Matter 消息）。BTP 会话可以打开和关闭，而不影响底层 Bluetooth LE 连接的状态，但由外围设备（Peripheral Device）关闭 BTP 会话的情况除外。外围设备（Peripheral）或中心设备（Central）都可以通过关闭底层 BLE 连接来指示 BTP 会话结束。

主要由于资源受限的 BLE 芯片组对设计施加的约束，BTP 以 GATT PDU 为单位为会话的每一端定义了一个接收窗口。每个 GATT Write Characteristic Value（`ATT_WRITE_REQ`）PDU 或 Indication（`ATT_HANDLE_VALUE_IND`）PDU 均附带序列号发送，接收方使用该序列号在 BTP 层确认收到每个数据包，并从发送方的视角打开其接收窗口。

---

### 4.19.1. BTP 会话接口（BTP Session Interface）

从概念上讲，已打开的 BTP 会话作为全双工消息流暴露给上一层会话层。

---

### 4.19.2. BTP 帧格式（BTP Frame Format）

BTP 帧由一个 8 比特头部及其后一个或多个可选字段组成，详见下文。对于长度大于一个字节的任何头部字段，BTP 使用小端序（little endian）编码。

表 28“BTP Packet PDU 格式”定义了 BTP Packet PDU 格式。

未使用的字段必须设为 `'0'`。

**表 28. BTP Packet PDU 格式（Table 28. BTP Packet PDU format）**

| 比特 0–7 | 比特 8–15 |
| --- | --- |
| `Control Flags` | `[Management Opcode]` |
| `[Ack Number]` | `[Sequence Number]` |
| `[Message Length]`（16 比特，跨比特 0–15） | ← |
| `[Segment Payload]...`（可变长，自比特 0 起） | ← |
| `...` | ← |

#### 4.19.2.1. 控制标志（Control Flags）

**表 29. BTP 控制标志（Table 29. BTP Control Flags）**

| bit 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `-` | `H` | `M` | `-` | `A` | `E` | `C` | `B` |

**`H`（Handshake）比特**

对于普通 BTP 数据包设为 `'0'`。当置位时，该比特指示这是一个用于会话建立的 BTP 握手数据包，并采用下文所述的不同数据包格式。

**`M`（Management Message）比特**

指示 `Management Opcode` 字段的存在（`'1'`）或不存在（`'0'`）。同一条消息的所有分段必须将该比特设为相同的值。

**`A`（Acknowledgement）比特**

指示 `Ack Number` 字段是否存在。

**`E`（Ending Segment）比特**

在 BTP SDU 的最后一个分段上设为 `'1'`，并在同一 BTP SDU 的所有其他分段上设为 `'0'`。一个分段可以同时置位 Beginning 和 Ending 比特，指示该消息中包含完整的 BTP SDU。当该比特置位时，分段载荷长度等于剩余未接收消息数据的总长度。当该比特未置位时，分段载荷长度等于最大允许的 BTP 会话数据包大小减去头部开销。

**`C`（Continuing Segment）比特**

在 BTP SDU 的第一个分段上设为 `'0'`，并在同一 BTP SDU 的所有其余分段上设为 `'1'`。

**`B`（Beginning Segment）比特**

在 BTP SDU 的第一个分段上设为 `'1'`，并在同一 BTP SDU 的所有其余分段上设为 `'0'`。它指示 `Message Length` 字段是否存在。

#### 4.19.2.2. Ack Number

第 4.19.4.8 节“数据包确认（Packet Acknowledgements）”中规定的可选字段。

#### 4.19.2.3. Sequence Number

第 4.19.4.6 节“序列号（Sequence Numbers）”中规定的常规数据消息强制字段。

#### 4.19.2.4. Message Length

仅在起始分段（Beginning Segment）中存在的可选字段。该值指示待传输完整消息缓冲区的字节长度。`Message Length` 不包含任何 BTP Packet PDU 字段。

#### 4.19.2.5. Segment Payload

可选字段，包含正在向接收方传输的服务数据单元（SDU）消息的一个分段。

---

### 4.19.3. BTP 控制帧（BTP Control Frames）

BTP 根据 BTP Packet PDU 头部中的 `Management Opcode` 定义不同的控制帧格式。用于 BTP 控制帧的有效 `Management Opcode` 定义于表 30“BTP 控制码”。

**表 30. BTP 控制码（Table 30. BTP Control codes）**

| Management Opcode | Name | Description |
| :---: | --- | --- |
| `0x6C` | `Handshake` | 用于建立 BTP 会话的请求与响应 |

#### 4.19.3.1. BTP 握手请求（BTP Handshake Request）

**表 31. BTP 握手请求格式（Table 31. BTP Handshake Request format）**

| 比特 0–3 | 比特 4–7 | 比特 8–11 | 比特 12–15 |
| --- | --- | --- | --- |
| `Control Flags = 0x65`（比特 0–7） | ← | `Management Opcode = 0x6C`（比特 8–15） | ← |
| `Ver[0]` | `Ver[1]` | `Ver[2]` | `Ver[3]` |
| `Ver[4]` | `Ver[5]` | `Ver[6]` | `Ver[7]` |
| `Requested ATT_MTU`（比特 0–15） | ← | ← | ← |
| `Client Window Size`（比特 0–7） | ← | （未使用） | （未使用） |

> **译注**：表 31 与表 32 中 `Control Flags = 0x65`（二进制 `0b01100101`）除下文列出的 `H`（比特 6）与 `M`（比特 5）外，同时将 `E`（比特 2）和 `B`（比特 0）置为 `1`（对应单个完整帧）。原文在此仅逐项说明了 `H` 和 `M` 比特。

**`H`（Handshake）比特**

对于连接握手消息设为 `'1'`。

**`M`（Management）比特**

对于连接握手消息设为 `'1'`。

**`Ver[i]`（Version）半字节（nibbles）**

用于在设备对之间协商最高版本能力。受支持的版本各列出一次，最新版本在前，按降序排列。未使用的版本字段填充为 `'0'`。

定义了以下取值：

- `0` — 未使用字段
- `4` — Matter v1.0 所定义的 BTP

**`Requested ATT_MTU`**

`Requested ATT_MTU` 是一个 16 比特无符号整数字段，包含发送方能够接收的 GATT PDU 大小（`ATT_MTU`）减去 GATT 头部大小（`3`）。该值通过标准 ATT MTU 交换过程获得（参见 *Bluetooth® Core Specification 4.2 (amended)* Vol 3, Part F, Section 3.4.2 "MTU Exchange"），用于验证 BLE 连接的两端正在使用共同的最小值。如果 BTP 不知道协商后的 GATT MTU，该值必须设为 `'23'`，指示 GATT 所定义的最小 `ATT_MTU`。如果客户端没有偏好，该值可设为 `'0'`。

> **注（NOTE）**：BTP 协议使用的每个 GATT PDU 会引入 3 字节的头部开销，使得该会话的最大 BTP 分段大小等于协商后的 `ATT_MTU-3`。

> **译注**：原文对 `Requested ATT_MTU`（以及第 4.19.3.2 节的 `Selected ATT_MTU`）的表述存在不一致：首句称 `Requested ATT_MTU` 包含 `ATT_MTU` 减去 GATT 头部大小（`3`），但随后又称未知时设为 `'23'`（即 GATT 最小 `ATT_MTU` 本身），且本节备注与第 4.19.4.3 节均以 `ATT_MTU-3` 计算最大 BTP 分段大小。按规范原意保留译文，实现时应参考具体版本与互操作性要求核实。

**`Client Window Size`**

客户端支持的最大接收窗口大小的值，以 BTP 数据包为单位指定，其中每个数据包的长度最多可达 244 字节。选择此最大值是为了使单个 BTP 分段能够装入单个 255 字节的 BLE 链路层 PDU 中，包括来自链路层、L2CAP、GATT 和 BTP 的所有头部。

#### 4.19.3.2. BTP 握手响应（BTP Handshake Response）

**表 32. BTP 握手响应格式（Table 32. BTP Handshake Response format）**

| 比特 0–3 | 比特 4–7 | 比特 8–11 | 比特 12–15 |
| --- | --- | --- | --- |
| `Control Flags = 0x65`（比特 0–7） | ← | `Management Opcode = 0x6C`（比特 8–15） | ← |
| `Final Protocol Version` | `Reserved` | `Selected ATT_MTU (low byte)...`（比特 8–15） | ← |
| `...Selected ATT_MTU (high byte)`（比特 0–7） | ← | `Selected Window Size`（比特 8–15） | ← |

**`H`（Handshake）比特**

对于会话握手消息设为 `'1'`。

**`M`（Management）比特**

对于会话握手消息设为 `'1'`。

**`Final Protocol Version`**

服务端所选定的 BTP 协议版本的值。

**`Reserved`**

必须设为 `'0'`。

**`Selected ATT_MTU`**

服务端为该连接选定的最大 `ATT_MTU` 的值，为 16 比特无符号整数。

**`Selected Window Size`**

服务端支持的最大接收窗口大小的值，以 BTP 数据包为单位指定，其中每个数据包的长度最多可达所选定的分段大小。

---

### 4.19.4. BTP GATT 服务（BTP GATT Service）

#### 4.19.4.1. BTP 通道化（BTP Channelization）

Bluetooth 传输协议在 GATT 之上提供了分组化流接口，但不涉及所传输数据包的实际内容。BTP 服务 UUID 用于指定数据包的实际内容（参见表 33“BTP 服务 UUID”）。

**表 33. BTP 服务 UUID（Table 33. BTP Service UUID）**

| BTP 数据报内容（BTP Datagram Contents） | BTP 服务 UUID（BTP Service UUID） |
| --- | --- |
| Matter 消息帧（Matter Message frames） | `MATTER_BLE_SERVICE_UUID` |

> **注（NOTE）**：使用条款见第 4.19.6 节“Bluetooth 要求（Bluetooth Requirements）”。

虽然在 BTP 客户端与 BTP 服务端之间可能仅存在单条 BTP 连接，但在不同对端之间可以建立多条 BTP 会话。

#### 4.19.4.2. BTP GATT 服务（BTP GATT Service）

BTP GATT 服务由一个包含三个特性（`C1`、`C2` 和 `C3`）的服务组成（参见表 34“BTP GATT 服务”）。客户端必须专门使用 `C1`，通过 GATT `ATT_WRITE_REQ` PDU 发送 BTP 握手请求以发起 BTP 会话，并向服务端发送数据。当客户端已订阅允许通过 `C2` 接收指示时，服务端必须专门使用 `C2`，通过 GATT `ATT_HANDLE_VALUE_IND` PDU 响应 BTP 握手请求并向客户端发送数据。

**表 34. BTP GATT 服务（Table 34. BTP GATT service）**

| 属性（Attribute） | 说明（Description） |
| --- | --- |
| BTP Service | `UUID = MATTER_BLE_SERVICE_UUID` |
| `C1` Characteristic（Client TX Buffer） | `UUID = 18EE2EF5-263D-4559-959F-4F9C429F9D11`<br>Characteristic Properties = Write<br>max length = 244 bytes |
| `C2` Characteristic（Client RX Buffer） | `UUID = 18EE2EF5-263D-4559-959F-4F9C429F9D12`<br>Characteristic Properties = Indication<br>max length = 244 bytes |
| `C3` Characteristic（Additional commissioning-related data） | `UUID = 64630238-8772-45F2-B87D-748A83218F04`<br>Characteristic Properties = Read<br>max length = 512 bytes |

对于从 BTP 客户端发送到 BTP 服务端的所有消息，BTP 必须使用 GATT Write Characteristic Value 子过程。对于从 BTP 服务端发送到 BTP 客户端的所有消息，BTP 必须使用 GATT Indications 子过程。

`C1` 和 `C2` 的值都必须限制在最大长度 244 字节以内。施加此约束是为了与 Bluetooth 4.2 硬件上启用 LE 数据包长度扩展（LE Data Packet Length Extensions, DPLE）时的最大 PDU 大小对齐。根据 *Bluetooth® Core Specification 4.2 (amended)* Vol 3, Part F, Section 3.2.9 "Long Attribute Values"，最大特性值长度为 512 字节。`C1` 和 `C2` 的最大长度可能会在 BTP 规范的未来版本中增加，以在 `ATT_MTU` 超过 247 字节的 BLE 连接上实现更高的吞吐量。

`C3` 是一个可选特性，服务端可以使用它在置备（provisioning）过程中包含所需的附加数据，如第 5.4.2.5.7 节“基于 GATT 的附加数据（GATT-based Additional Data）”所定义。

BTP 客户端必须同步执行某些 GATT 操作，包括 GATT 发现、订阅和取消订阅操作。在前一个操作的结果仍未返回时，不得发起 GATT 发现、订阅或取消订阅。此要求由 GATT 协议施加。

#### 4.19.4.3. 会话建立（Session Establishment）

在发起 BTP 会话之前，中心设备（central）必须首先与外围设备（peripheral）建立 BLE 连接。一旦形成 BLE 连接，中心设备必须担任 BTP 会话建立和数据传输的 GATT 客户端角色，外围设备必须担任 GATT 服务端角色。如果外围设备支持 LE 数据包长度扩展（DPLE）特性，则它宜在建立 GATT 连接之前执行数据长度更新过程。

在建立 BTP 会话之前，GATT 客户端宜执行 GATT Exchange MTU 过程。

此后，BTP 客户端必须执行 GATT 发现过程。GATT 发现过程从主服务发现开始，使用 GATT Discover All Primary Services 子过程或 GATT Discover Primary Services by Service UUID 子过程。

BTP 客户端必须执行 GATT Discover All Characteristics of a Service 子过程或 GATT Discover Characteristics by UUID 子过程，以发现 `C1` 和 `C2` 特性。

BTP 客户端必须执行 GATT Discover All Characteristic Descriptors 子过程，以发现 `C2` 特性的客户端特性配置描述符（Client Characteristic Configuration descriptor, CCCD）。

要发起 BTP 会话，BTP 客户端必须通过 BTP 服务特性 `C1` 上的 `ATT_WRITE_REQ` PDU 向 BTP 服务端发送 BTP 握手请求数据包。握手请求数据包必须包含客户端支持的 BTP 协议版本列表、客户端的 GATT `ATT_MTU` 以及客户端的最大接收窗口大小。受支持的协议版本列表必须按数值降序排列。如果客户端无法确定 BLE 连接的 `ATT_MTU`，它必须为握手请求中的该字段指定值 `'23'`（GATT 支持的最小 `ATT_MTU`）。有关握手请求二进制数据格式的详细规范，请参阅第 4.19.3.1 节“BTP 握手请求”。

在 BTP 客户端确认握手请求数据包已送达（即收到 GATT Write Response）后，BTP 客户端必须通过向 `C2` 的客户端特性配置描述符写入值 `0x01` 来启用 `C2` 特性上的指示，如 *Bluetooth® Core Specification 4.2 (amended)* Vol 3, Part C, Section 10.3.1.1 "Handling of GATT Indications and Notifications" 所述。

> **译注**：原文此处写作写入值 `0x01` 以启用指示（indications）。需注意在 *Bluetooth® Core Specification* 中，CCCD 的 `0x0001` 通常对应通知（Notification），而 `0x0002` 对应指示（Indication）。此处按原文如实保留 `0x01`。

一旦 GATT 服务端收到客户端的 BTP 握手请求并确认客户端已订阅 `C2`，它必须通过 `C2` 上的 `ATT_HANDLE_VALUE_IND` PDU 向客户端发送 BTP 握手响应。此响应必须包含服务端选定的窗口大小、最大 BTP 数据包大小和 BTP 协议版本。有关握手响应二进制数据格式的详细规范，请参阅第 4.19.3.2 节“BTP 握手响应”。

服务端必须选定一个窗口大小，其值等于服务端自身与客户端的最大窗口大小中的最小值。同样，服务端必须通过取 244 字节（`C1` 和 `C2` 的最大特性值长度）、服务端的 `ATT_MTU-3` 以及客户端所声明的 `ATT_MTU-3` 三者中的最小值，来为该 BLE 连接选定最大 BTP 分段大小（maximum BTP Segment Size）。

服务端必须选定它与客户端均支持的最新 BTP 协议版本，其中较新的协议版本号严格大于较旧版本的版本号。握手响应中返回的版本号必须决定客户端和服务端在会话持续期间所使用的 BTP 协议版本。

如果服务端确定其与客户端没有共同支持的 BTP 协议版本，服务端必须关闭其与客户端的 BLE 连接。当客户端发送握手请求时，它必须启动一个全局定义时长为 `BTP_CONN_RSP_TIMEOUT` 秒的定时器。如果该定时器在客户端收到来自服务端的握手响应之前超时，客户端必须关闭 BTP 会话并向应用报告错误。同样，服务端在收到客户端的握手请求时也必须启动一个相同持续时间的定时器。如果该定时器在服务端收到对 `C2` 的订阅请求之前超时，服务端必须关闭 BTP 会话并向应用报告错误。图 23“BTP 会话握手”中的状态机说明了这些定时器作为 BTP 会话建立过程一部分的功能。

![图 23. BTP 会话握手](figures/figure-023.png)

*图 23. BTP 会话握手（Figure 23. BTP session handshake）*

#### 4.19.4.4. 数据传输（Data Transmission）

一旦建立 BTP 会话，两个对端上的上一层应用即可根据各自对端的 GATT 角色，通过 GATT 写入或指示使用此 BLE 连接来发送和接收数据。客户端必须专门使用 GATT Write Characteristic Value 子过程向服务端发送数据，服务端必须专门使用 GATT Indication 子过程向客户端发送数据。

在已打开的 BLE 连接上发送的所有 BTP 数据包都必须遵循“BTP Frame Formats”（第 4.19.2 节）中规定的 BTP Packet PDU 二进制数据格式。所有 BTP 数据包都必须包含头部标志字节和一个 8 比特无符号序列号。所有其他数据包字段均为可选字段。这些可选字段包括一个 8 比特无符号已接收数据包确认号、16 比特无符号缓冲区长度指示，以及可变长度缓冲区段载荷。

本节完全在单个 BTP 会话的范围内定义。同一对端与多个远程主机之间的并发 BTP 会话必须维护各自独立且互不干扰的确认定时器、序列号和接收窗口。

#### 4.19.4.5. 消息分段与重组（Message Segmentation and Reassembly）

当会话层（即 MATTERoBLE）通过 BTP 会话将 Matter 消息作为 BTP SDU 发送时，该 BTP SDU 必须被拆分为有序、互不重叠的 BTP 分段，以便所有 BTP 分段的集合能够重组为原始 BTP SDU（参见图 22“MATTERoBLE：Matter 消息 / BTP 分层”）。每个 BTP 分段必须前置一个 BTP 数据包头部，并作为单个 GATT PDU 的载荷发送。如果一个 BTP SDU 被拆分为多个 BTP 分段，则这些 BTP 分段必须按其在原始 BTP SDU 中的位置顺序发送，从缓冲区头部的 BTP 分段开始。

在任何时间点上，在 BTP 会话的每个方向上只能传输一个 BTP SDU。任何两个 BTP SDU 的 BTP 分段传输不得重叠。如果应用在另一个 BTP SDU 的传输正在进行时尝试发送一个新的 BTP SDU，则该新 BTP SDU 必须被追加到一个先进先出（FIFO）队列中。只有当当前 BTP SDU 的传输完成时——即当前 BTP SDU 的所有 BTP 分段均已通过 GATT 传输并被对端接收后——下一个 BTP SDU 才必须从该队列中出队并传输。

> **译注**：本段原文末尾存在笔误 `current BDP SDU`，按上下文显然指 `current BTP SDU`，译文已按语义译出。

通过 BTP 会话发送的 BTP SDU 的第一个 BTP 分段必须置位其 Beginning Segment 头部标志，以指示新 BTP SDU 的开始（参见表 28“BTP Packet PDU 格式”）。该标志的存在必须指示随后还存在一个 16 比特无符号整数字段 `Message Length`，该字段向接收方提供 BTP SDU 的总长度。给定 BTP SDU 的最后一个 BTP 分段必须置位其 Ending Segment 标志，以指示所传输 BTP SDU 的结束。承载未分段 BTP SDU（即小到足以装入单个 BTP 分段的 BTP SDU）的 BTP 数据包必须同时置位其 Beginning Segment 和 Ending Segment 标志。

通过 BTP 发送的单个 BTP SDU 的大小限制为 64KB，即 BTP 数据包头部中 `Message Length` 字段的最大尺寸。用于发送缓冲区的分段数量不受限制，并由 BTP 数据包头部中的 Beginning Segment 和 Ending Segment 比特界定。上层会对最大 SDU 大小施加更严格的要求，例如第 4.4.4 节“Message Size Requirements”。

未置位 Ending Segment 比特的每个 BTP 分段中的数据载荷长度，必须等于该会话的最大 BTP 数据包大小减去该数据包头部的大小。如果数据包的 Ending Segment 比特已置位，则其 BTP 分段数据载荷长度必须等于原始 BTP SDU 的大小减去该 BTP SDU 之前已传输的所有 BTP 分段的总大小。通过这种方式，SDU 最后一个 BTP 分段的长度由其自身大小隐含确定。

一旦对端收到完整的一组 BTP 分段，它必须按接收顺序将其重组，并验证重组后的 BTP SDU 总长度是否与 Beginning Segment 的 `Message Length` 值所指定的长度相匹配。如果匹配，接收方必须将重组后的 BTP SDU 向上传递给上一层。如果重组后的缓冲区长度与发送方指定的长度不匹配，或者收到的 BTP 分段载荷大小会超过最大 BTP 数据包大小，或者接收方在未收到先前 Beginning Segment 的情况下收到 Ending Segment，或者在另一个 BTP SDU 的传输已在进行时收到 Beginning Segment，则接收方 BTP 必须关闭 BTP 会话并向应用报告错误。

#### 4.19.4.6. 序列号（Sequence Numbers）

所有 BTP 数据包都必须附带序列号发送，无论其是否包含 SDU 分段（例如，不附带分段载荷的数据包确认）。序列号的目的是支持 BTP 接收窗口。BTP 序列号必须定义为无符号 8 比特整数值，给定对端每发送一个数据包，该值就单调递增 1。序列号递增超过 255 时必须回绕到零。

BTP 会话的两个方向必须分别定义序列号。客户端在 BTP 会话握手完成后发送的第一个数据包的序列号必须为零。服务端的 BTP 握手响应隐含序列号为零，因为它在客户端的接收窗口中占用一个槽位。客户端以确认序列号零来确认服务端的 BTP 握手响应。因此，服务端在 BTP 会话握手完成后发送的第一个数据包的序列号必须为 1。

对端必须检查以确保所有收到的 BTP 数据包均正确地将发送方的上一个序列号递增 1。如果此检查失败，对端必须关闭 BTP 会话并向应用报告错误。

#### 4.19.4.7. 接收窗口（Receive Windows）

接收窗口的目的是在 BTP 对端之间于 GATT 会话层实现流量控制。

对于使用“精简型”（"minimal"）BLE 芯片组的嵌入式平台，必须在 GATT 传输层进行流量控制。这些平台的主处理器上用于从 BLE 芯片组接收数据包的空间可能有限。在某些双芯片架构中，写入和指示由 BLE 芯片直接接收和确认，无需主处理器介入。当 BLE 芯片将收到的 GATT PDU 结果发送给主处理器时，如果主处理器没有足够空间接收，该载荷以及相应的 BTP 数据包将永久丢失。因此，传输层以 BTP 接收窗口的形式表示远程主机可靠接收 GATT PDU 的能力。

BTP 会话中的两个对端都必须定义一个接收窗口，窗口大小指示对端在没有会话层确认的情况下能够可靠接收和存储的 GATT PDU（即 BTP 分段）数量。必须作为 BTP 会话握手的一部分为两个对端确立最大窗口大小。为防止序列号回绕，任何对端可支持的最大窗口大小上限为 255。

两个对端都必须维护一个计数器，以反映远程对端接收窗口的当前大小。每个对端在通过 GATT 写入或指示发送数据包时必须将该计数器递减，并在所发送的数据包得到确认时将该计数器递增。

如果本地对端针对远程对端接收窗口的计数器为零，则该窗口必须被视为已关闭，本地对端在窗口重新打开（递增至大于零）之前不得发送数据包。当已关闭的窗口重新打开时，本地对端必须立即恢复任何待发送的 BTP 数据包传输。

如果远程对端的接收窗口仅剩一个开放槽位，且本地对端没有待发送的数据包确认，本地对端也不得发送数据包。这是为了避免两个对端的接收窗口都已满、且双方都无法发送确认来为对方重新打开窗口的情况。因为服务端的握手响应隐含 BTP 序列号零，服务端必须将其针对客户端接收窗口大小的计数器初始化为（协商后的最大窗口大小 - 1）。客户端必须将其针对服务端接收窗口大小的计数器初始化为协商后的最大窗口大小。

两个对端还必须根据其最后收到的数据包与最后确认的数据包之间的序列号差值，维护一个针对自身接收窗口大小的计数器。该计数器用于在自身接收窗口即将关闭时主动提前发送数据包确认。详见第 4.19.4.8 节“数据包确认（Packet Acknowledgements）”。

图 24“接收窗口示例场景”描绘了一个涉及 BTP 接收窗口的示例场景，其中包括第 4.19.4.8 节“数据包确认”中规定的数据包确认。在该场景中，客户端在收到服务端的握手请求后向服务端发送一个包含三个分段的缓冲区。该握手请求在客户端的初始接收窗口中占用一个槽位。服务端的初始接收窗口为空。客户端和服务端的最大窗口大小均为 4。

> **译注**：原文本段两处写作“握手请求（handshake request）”，按上下文及第 4.20.3.7 节（PAFTP）对应表述，此处显然指服务端的**握手响应（handshake response）**。译文按原文如实翻译。

![图 24. 接收窗口示例场景](figures/figure-024.png)

*图 24. 接收窗口示例场景（Figure 24. Example receive window scenario）*

#### 4.19.4.8. 数据包确认（Packet Acknowledgements）

序列号和数据包接收确认的目的是支持 BTP 接收窗口，并在会话空闲时提供保活（keep-alive）信号，以确认远程 BTP 协议栈的健康状况和持续运行。

按照“BTP Frame Formats”（第 4.19.2 节），BTP 数据包接收确认必须作为无符号 8 比特整数值在 BTP 数据包头部中接收。该字段的值必须指示被确认数据包的序列号。

对某个序列号的确认表明前一个序列号（如果它也尚未被确认）也已得到确认。通过归纳可知，对某个给定数据包的确认隐含了对同一 BTP 会话中在该被确认数据包之前所收到的所有数据包的确认。

如果被确认的序列号不对应于一个尚未确认的、已发出的 BTP 数据包序列号，则该确认无效。与 TCP 不同，BTP 确认并非“免费”的。独立确认（stand-alone ack）——即包含数据包接收确认值但不包含缓冲区段载荷的 BTP 数据包——会像任何其他数据包一样占用远程对端窗口中的一个槽位。独立确认数据包必须由远程对端予以确认。第 4.19.4.9 节“空闲连接状态（Idle Connection State）”中探讨了这一设计带来的影响。

每个对端都必须维护一个确认接收定时器（acknowledgement-received timer）。当对端发送任何 BTP 数据包时，如果该定时器尚未运行，它必须启动该定时器。该定时器的持续时间必须全局定义为 `BTP_ACK_TIMEOUT` 秒，称为确认超时间隔（acknowledgement timeout interval）。

当收到除最近发送的未确认数据包之外的任何数据包的有效确认时，对端必须重启其确认接收定时器。如果对端收到其最近发送的未确认数据包的确认，它必须停止其确认接收定时器。如果对端的确认接收定时器超时，或者对端收到无效确认，该对端必须关闭 BTP 会话并向应用报告错误。

由于服务端的握手响应隐含 BTP 序列号零，服务端必须在发送握手响应时启动其确认接收定时器。

每个对端还必须维护一个发送确认定时器（send-acknowledgement timer）。当收到任何 BTP 数据包时，对端必须将该数据包的序列号记录为相应 BTP 会话的待发送确认值，并在发送确认定时器尚未运行的情况下启动该定时器。该定时器的持续时间必须定义为小于确认超时间隔一半的任意值。这确保在健康的 BLE 连接上，对端总是能够在其确认接收定时器超时之前收到所发送数据包的确认。

> **译注**：原文此处存在重复用词 `The timer’s duration timer SHALL be defined as...`，译文已按语义平滑译出。

当任何待发送确认被发出时——无论是作为独立 BTP 数据包，还是捎带（piggybacked）在传出缓冲区段上——对端都必须停止其发送确认定时器。如果该定时器超时且对端有待发送确认，对端必须立即发送该确认。如果对端在该定时器超时之前发送任何数据包，它必须将任何待发送确认捎带在传输的数据包上，并停止发送确认定时器。

由于服务端的握手响应隐含 BTP 序列号零，客户端必须在收到服务端的握手响应时将其待发送确认值设为零，并启动其发送确认定时器。发送确认定时器和确认接收定时器的运行方式在第 4.19.4.11 节“协议状态图”中的图 26“担任 GATT 客户端的中心设备 BTP 会话生命周期”中进行了说明。

> **译注**：原文此处存在多余冠词 `when it receives the server’s a handshake response`，译文已按语义译出。

如果对端检测到其接收窗口已缩减到两个或更少的空闲槽位，它必须立即将任何待发送确认作为独立 BTP 数据包发送。这可防止会话在对端的接收窗口变空与发送确认定时器正常触发之间的间隔内发生停滞。

#### 4.19.4.9. 空闲连接状态（Idle Connection State）

当 BTP 会话的任一方都没有数据要发送时，由于接收先前的数据包或独立确认数据包所生成的确认，每个发送确认间隔仍会交换 BTP 数据包，如第 4.19.4.8 节“数据包确认”所述。在这种情况下，确认接收定时器的行为同时充当保活机制，因为如果远程 BTP 协议栈崩溃或变得无响应，它将使对端自动关闭 BLE 连接。图 25“空闲连接场景”说明了此场景。

![图 25. 空闲连接场景](figures/figure-025.png)

*图 25. 空闲连接场景（Figure 25. Idle connection scenario）*

#### 4.19.4.10. 连接关闭（Connection Shutdown）

要关闭 BTP 会话，GATT 客户端必须取消订阅特性 `C2`。GATT 服务端必须将此操作视为指示关闭与该客户端之间打开的任何 BTP 会话。

如果 BTP 服务端需要关闭 BTP 会话，它必须终止其与客户端的 BLE 连接。

#### 4.19.4.11. 协议状态图（Protocol State Diagrams）

图 26“担任 GATT 客户端的中心设备 BTP 会话生命周期”展示了 BTP 客户端设备的 BTP 会话管理状态机。

![图 26. 担任 GATT 客户端的中心设备 BTP 会话生命周期](figures/figure-026.png)

*图 26. 担任 GATT 客户端的中心设备 BTP 会话生命周期（Figure 26. BTP session lifecycle for Central acting as GATT Client）*

图 27“担任 GATT 服务端的外围设备 BTP 会话生命周期”展示了 BTP 服务端设备的 BTP 会话管理状态机。

![图 27. 担任 GATT 服务端的外围设备 BTP 会话生命周期](figures/figure-027.png)

*图 27. 担任 GATT 服务端的外围设备 BTP 会话生命周期（Figure 27. BTP session lifecycle for Peripheral acting as GATT Server）*

请注意，在图 27“担任 GATT 服务端的外围设备 BTP 会话生命周期”中，GATT 客户端和服务端的状态机是相同的，区别在于客户端通过已确认写入（confirmed writes）向服务端发送数据，而服务端通过指示（indications）向客户端发送数据。

图 28“建立后的 BTP 会话状态图”展示了协议级别的 BTP 会话维护状态机，包括通过保活消息强制实施存活性，以及如果在超时前收到确认时的自动拆除机制。

> **译注**：原文此处写作 `automatic teardown if acknowledgements are received before the timeout`（在超时前收到确认时自动拆除），结合协议逻辑此处应漏掉了否定词 `not`（即超时前未收到确认时自动拆除）。按原文如实翻译并加注说明。

![图 28. 建立后的 BTP 会话状态图](figures/figure-028.png)

*图 28. 建立后的 BTP 会话状态图（Figure 28. State diagram for BTP session post-establishment）*

---

### 4.19.5. 参数与常量（Parameters and Constants）

表 35“常量术语表”是本章所用常量的术语表，以及每个常量的简要说明和默认值。

**表 35. 常量术语表（Table 35. Glossary of constants）**

| Constant Name | Description | Default |
| --- | --- | --- |
| `BTP_CONN_RSP_TIMEOUT` | 发送 BTP 会话握手请求后，在关闭连接之前等待 BTP 会话握手响应的最长时间。 | `5 seconds` |
| `BTP_ACK_TIMEOUT` | 收到分段后，必须发送独立 ACK 之前的最长时间。 | `15 seconds` |
| `BTP_CONN_IDLE_TIMEOUT` | 在中心设备必须关闭 BTP 会话之前，BTP 会话上未发送任何唯一数据的最长时间。 | `30 seconds` |

> **译注**：表 35 中 `BTP_ACK_TIMEOUT` 的描述为“收到分段后发送独立 ACK 的最长时间”，而第 4.19.4.8 节正文将 `BTP_ACK_TIMEOUT` 定义为“确认接收定时器”（发送数据包后等待 ACK 的超时时间），并要求“发送确认定时器”小于其一半。第 4.20.4 节表 42 中的 `PAFTP_ACK_TIMEOUT` 存在相同差异。按原文如实保留。

---

### 4.19.6. Bluetooth 要求（Bluetooth Requirements）

该 UUID 由 Bluetooth SIG, Inc. 提供，仅可由其成员在遵守 Bluetooth SIG, Inc. 发布的所有使用条款和条件的情况下使用。有关更多信息，请访问 https://www.bluetooth.com/specifications/assigned-numbers/16-bit-uuids-for-sdos。

除非产品由同时是 Bluetooth SIG 和 Connectivity Standards Alliance 良好信誉成员的单位同时通过这两个组织的认证，否则严禁使用本规范的 Bluetooth 扩展特性，特别是 `MATTER_BLE_SERVICE_UUID`。

**表 36. SIG UUID 分配（Table 36. SIG UUID assignment）**

| Constant Name | Description | Value |
| --- | --- | --- |
| `MATTER_BLE_SERVICE_UUID` | Bluetooth SIG 为 Matter-over-BLE 服务分配的 UUID。 | `0xFFF6` |

---

## 4.20. 公共动作帧传输协议（Public Action Frame Transport Protocol, PAFTP）

公共动作帧传输协议（PAFTP）类似于 BTP。PAFTP 用于通过 Wi-Fi Public Action Frame 进行配网，而 BTP 用于通过 Bluetooth 进行配网。

与 BTP 一样，PAFTP 在 WFA-USD 服务发现帧（Service Discovery Frame, SDF）Follow-up 消息中 Service Descriptor Extension 属性内的 `Service Specific Info` 字段里，提供了类似 TCP 的、可靠的、面向连接的 Matter 配网消息数据传输层。PAFTP 将 Matter 消息 SDU 拆分为多个 PAFTP 分段，每个分段通过单个 WFA-USD SDF Follow-up 消息进行传输（如图 29“MATTERoPAF：Matter 消息 / PAFTP 分层”所示）。每个 WFA-USD SDF Follow-up 消息通过单个 Wi-Fi Public Action Frame 传输。

Matter 使用 PAFTP 来定义 Matter-over-PAF（MATTERoPAF）接口。MATTERoPAF 接口必须实现 PAFTP。MATTERoPAF 接口必须仅用于传输作为 PAFTP SDU 的 Matter 消息。

![图 29. MATTERoPAF：Matter 消息 / PAFTP 分层](figures/figure-029.png)

*图 29. MATTERoPAF：Matter 消息 / PAFTP 分层（Figure 29. MATTERoPAF: Matter Message / PAFTP layering）*

PAFTP 会话握手允许设备在建立 PAFTP 会话之前检查 PAFTP 协议版本兼容性并交换其他数据。会话一旦建立，即用于以 PAFTP 消息分段（PAFTP Message Segments）的形式发送和接收 PAFTP SDU（例如 Matter 消息）。PAFTP 会话可以打开和关闭，而不影响底层 WFA-USD 连接的状态，但由可配网设备（Commissionable Device）关闭 PAFTP 会话的情况除外。可配网设备或配网方（Commissioner）都可以通过关闭底层 WFA-USD 连接来指示 PAFTP 会话结束。

主要由于支持 WFA-USD 且资源受限的 Wi-Fi 芯片组对设计施加的约束，PAFTP 以 WFA-USD Follow-up 消息 PDU 为单位为会话的每一端定义了一个接收窗口。每个 WFA-USD Follow-up 消息 PDU 均附带序列号发送，接收方使用该序列号在 PAFTP 层确认收到每个数据包，并从发送方的视角打开其接收窗口。

---

### 4.20.1. PAFTP 会话接口（PAFTP Session Interface）

从概念上讲，已打开的 PAFTP 会话作为全双工消息流暴露给上一层会话层。

---

### 4.20.2. PAFTP 帧格式（PAFTP Frame Format）

PAFTP 帧格式与表 28“BTP Packet PDU 格式”所示的 BTP 帧格式相同。PAFTP 帧由一个 8 比特头部及其后一个或多个可选字段组成。对于长度大于一个字节的任何头部字段，PAFTP 使用小端序（little endian）编码。

表 37“PAFTP Packet PDU 格式”定义了 PAFTP Packet PDU 格式。

未使用的字段必须设为 `'0'`。

**表 37. PAFTP Packet PDU 格式（Table 37. PAFTP Packet PDU format）**

| 比特 0–7 | 比特 8–15 |
| --- | --- |
| `Control Flags` | `[Management Opcode]` |
| `[Ack Number]` | `[Sequence Number]` |
| `[Message Length]`（16 比特，跨比特 0–15） | ← |
| `[Segment Payload]...`（可变长，自比特 0 起） | ← |
| `...` | ← |

#### 4.20.2.1. 控制标志（Control Flags）

**表 38. PAFTP 控制标志（Table 38. PAFTP Control Flags）**

| bit 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `-` | `H` | `M` | `-` | `A` | `E` | `C` | `B` |

**`H`（Handshake）比特**

对于普通 PAFTP 数据包设为 `'0'`。当置位时，该比特指示这是一个用于会话建立的 PAFTP 握手数据包，并采用下文所述的不同数据包格式。

**`M`（Management Message）比特**

指示 `Management Opcode` 字段的存在（`'1'`）或不存在（`'0'`）。同一条消息的所有分段必须将该比特设为相同的值。

**`A`（Acknowledgement）比特**

指示 `Ack Number` 字段是否存在。

**`E`（Ending Segment）比特**

在 PAFTP SDU 的最后一个分段上设为 `'1'`，并在同一 PAFTP SDU 的所有其他分段上设为 `'0'`。一个分段可以同时置位 Beginning 和 Ending 比特，指示该消息中包含完整的 PAFTP SDU。当该比特置位时，分段载荷长度等于剩余未接收消息数据的总长度。当该比特未置位时，分段载荷长度等于最大允许的 PAFTP 会话数据包大小减去头部开销。

**`C`（Continuing Segment）比特**

在 PAFTP SDU 的第一个分段上设为 `'0'`，并在同一 PAFTP SDU 的所有其余分段上设为 `'1'`。

**`B`（Beginning Segment）比特**

在 PAFTP SDU 的第一个分段上设为 `'1'`，并在同一 PAFTP SDU 的所有其余分段上设为 `'0'`。它指示 `Message Length` 字段是否存在。

#### 4.20.2.2. Ack Number

第 4.20.3.8 节“数据包确认（Packet Acknowledgements）”中规定的可选字段。

#### 4.20.2.3. Sequence Number

第 4.20.3.6 节“序列号（Sequence Numbers）”中规定的常规数据消息强制字段。

#### 4.20.2.4. Message Length

仅在起始分段（Beginning Segment）中存在的可选字段。该值指示待传输完整消息缓冲区的字节长度。`Message Length` 不包含任何 PAFTP Packet PDU 字段。

#### 4.20.2.5. Segment Payload

可选字段，包含正在向接收方传输的服务数据单元（SDU）消息的一个分段。

---

### 4.20.3. PAFTP 控制帧（PAFTP Control Frames）

PAFTP 根据 PAFTP Packet PDU 头部中的 `Management Opcode` 定义不同的控制帧格式。用于 PAFTP 控制帧的有效 `Management Opcode` 定义于表 39“PAFTP 控制码”。

**表 39. PAFTP 控制码（Table 39. PAFTP Control codes）**

| Management Opcode | Name | Description |
| :---: | --- | --- |
| `0x6C` | `Handshake` | 用于建立 PAFTP 会话的请求与响应 |

#### 4.20.3.1. PAFTP 握手请求（PAFTP Handshake Request）

**表 40. PAFTP 握手请求格式（Table 40. PAFTP Handshake Request format）**

| 比特 0–3 | 比特 4–7 | 比特 8–11 | 比特 12–15 |
| --- | --- | --- | --- |
| `Control Flags = 0x65`（比特 0–7） | ← | `Management Opcode = 0x6C`（比特 8–15） | ← |
| `Ver[0]` | `Ver[1]` | `Ver[2]` | `Ver[3]` |
| `Ver[4]` | `Ver[5]` | `Ver[6]` | `Ver[7]` |
| `Supported Maximum Service Specific Info length`（比特 0–15） | ← | ← | ← |
| `Commissioner Window Size`（比特 0–7） | ← | （未使用） | （未使用） |

**`H`（Handshake）比特**

对于连接握手消息设为 `'1'`。

**`M`（Management）比特**

对于连接握手消息设为 `'1'`。

**`Ver[i]`（Version）半字节（nibbles）**

用于在设备对之间协商最高版本能力。受支持的版本各列出一次，最新版本在前，按降序排列。未使用的版本字段填充为 `'0'`。

定义了以下取值：

- `0` — 未使用字段
- `4` — Matter v1.5 所定义的 PAFTP

**`Supported Maximum Service Specific Info Length`**

`Supported Maximum Service Specific Info Length` 是一个 16 比特无符号整数字段，包含发送方在 WFA-USD SDF Follow-up 消息的 Service Descriptor Extension 属性中的 `Service Specific Info` 字段内能够发送和接收的服务信息的最大尺寸。PAFTP 可以在设备本地查询 WFA-USD 层以确定 `Supported Maximum Service Specific Info Length`。如果 PAFTP 不知道 `Supported Maximum Service Specific Info Length`，该值必须设为 `'350'`。

**`Commissioner Window Size`**

配网方支持的最大接收窗口大小的值，以 PAFTP 数据包为单位指定，其中每个数据包的长度最多可达 `Supported Maximum Service Specific Info Length` 字节减去 PAFTP 头部。选择此最大值是为了使单个 PAFTP 分段能够装入单个 WFA-USD SDF Follow-up 消息 PDU 中。

#### 4.20.3.2. PAFTP 握手响应（PAFTP Handshake Response）

**表 41. PAFTP 握手响应格式（Table 41. PAFTP Handshake Response format）**

| 比特 0–3 | 比特 4–7 | 比特 8–11 | 比特 12–15 |
| --- | --- | --- | --- |
| `Control Flags = 0x65`（比特 0–7） | ← | `Management Opcode = 0x6C`（比特 8–15） | ← |
| `Final Protocol Version` | `Reserved` | `Selected Maximum Service Specific Info Length (low byte)...`（比特 8–15） | ← |
| `...Selected Maximum Service Specific Info Length (high byte)`（比特 0–7） | ← | `Selected Window Size`（比特 8–15） | ← |

**`H`（Handshake）比特**

对于会话握手消息设为 `'1'`。

**`M`（Management）比特**

对于会话握手消息设为 `'1'`。

**`Reserved`**

必须设为 `'0'`。

**`Final Protocol Version`**

可配网设备所选定的 PAFTP 协议版本的值。

**`Selected Maximum Service Specific Info Length`**

可配网设备为此 WFA-USD 连接选定的、在 WFA-USD SDF Follow-up 消息的 Service Descriptor Extension 属性中的 `Service Specific Info` 字段内能够发送和接收的服务信息最大尺寸的值，为 16 比特无符号整数。PAFTP 可以在设备本地查询 WFA-USD 层以确定 `Supported Maximum Service Specific Info Length`。如果 PAFTP 不知道 `Supported Maximum Service Specific Info Length`，该值必须设为 `'350'`。`Selected Maximum Service Specific Info Length` 等于 PAFTP 握手请求中收到的 `Supported Maximum Service Specific Info Length` 与可配网设备本地的 `Supported Maximum Service Specific Info Length` 二者中的最小值。

**`Selected Window Size`**

可配网设备支持的最大接收窗口大小的值，以 PAFTP 数据包为单位指定，其中每个数据包的长度最多可达 `Selected Maximum Service Specific Info Length` 字节减去 PAFTP 头部。

#### 4.20.3.3. 会话建立（Session Establishment）

在发起 PAFTP 会话之前，配网方必须首先与可配网设备建立 WFA-USD 连接。

要发起 PAFTP 会话，配网方必须向可配网设备发送 PAFTP 握手请求数据包。握手请求数据包必须包含配网方支持的 PAFTP 协议版本列表、配网方的 `Supported Maximum Service Specific Info Length` 以及配网方的最大接收窗口大小。受支持的协议版本列表必须按数值降序排列。有关握手请求二进制数据格式的详细规范，请参阅第 4.20.3.1 节“PAFTP 握手请求”。

一旦可配网设备收到 PAFTP 握手请求，它必须向配网方发送 PAFTP 握手响应。此响应必须包含可配网设备选定的窗口大小、最大选定 PAFTP 数据包大小和 PAFTP 协议版本。有关握手响应二进制数据格式的详细规范，请参阅第 4.20.3.2 节“PAFTP 握手响应”。

可配网设备必须选定一个窗口大小，其值等于其自身与配网方的最大窗口大小中的最小值。同样，可配网设备必须通过取 PAFTP 握手请求中收到的 `Supported Maximum Service Specific Info Length` 与可配网设备本地的 `Supported Maximum Service Specific Info Length` 二者中的最小值，来为该 WFA-USD 连接选定包含 PAFTP 头部的最大 PAFTP 分段大小（maximum PAFTP Segment Size including PAFTP header）。

可配网设备必须选定它与配网方均支持的最新 PAFTP 协议版本，其中较新的协议版本号严格大于较旧版本的版本号。握手响应中返回的版本号必须决定可配网设备和配网方在会话持续期间所使用的 PAFTP 协议版本。

如果可配网设备确定其与配网方没有共同支持的 PAFTP 协议版本，可配网设备必须关闭其与配网方的 WFA-USD 连接。当配网方发送握手请求时，它必须启动一个全局定义时长为 `PAFTP_CONN_RSP_TIMEOUT` 秒的定时器。如果该定时器在配网方收到来自可配网设备的握手响应之前超时，配网方必须关闭 PAFTP 会话并向应用报告错误。

![图 30. PAFTP 会话握手](figures/figure-030.png)

*图 30. PAFTP 会话握手（Figure 30. PAFTP session handshake）*

#### 4.20.3.4. 数据传输（Data Transmission）

一旦建立 PAFTP 会话，两个对端上的上一层应用即可使用此 WFA-USD 连接通过 WFA-USD SDF Follow-up 消息来发送和接收 Matter 配网消息。

在 WFA-USD 连接上发送的所有 PAFTP 数据包都必须遵循“PAFTP Frame Formats”（第 4.20.2 节）中规定的 PAFTP Packet PDU 二进制数据格式。所有 PAFTP 数据包都必须包含头部标志字节和一个 8 比特无符号序列号。所有其他数据包字段均为可选字段。这些可选字段包括一个 8 比特无符号已接收数据包确认号、16 比特无符号缓冲区长度指示，以及可变长度缓冲区段载荷。

虽然在一对 PAFTP 节点之间可能仅存在单条 PAFTP 连接，但在不同对端之间可以建立多条 PAFTP 会话。本节完全在单个 PAFTP 会话的范围内定义。同一对端与多个对端之间的并发 PAFTP 会话必须维护各自独立且互不干扰的确认定时器、序列号和接收窗口。

#### 4.20.3.5. 消息分段与重组（Message Segmentation and Reassembly）

当会话层（即 MATTERoPAF）通过 PAFTP 会话将 Matter 消息作为 PAFTP SDU 发送时，该 PAFTP SDU 必须被拆分为有序、互不重叠的 PAFTP 分段，以便所有 PAFTP 分段的集合能够重组为原始 PAFTP SDU（参见图 29“MATTERoPAF：Matter 消息 / PAFTP 分层”）。每个 PAFTP 分段必须前置一个 PAFTP 数据包头部，并置于单个 WFA-USD SDF Follow-up 消息的 Service Descriptor Extension 属性内的 `Service Specific Info` 字段中发送。如果一个 PAFTP SDU 被拆分为多个 PAFTP 分段，则这些 PAFTP 分段必须按其在原始 PAFTP SDU 中的位置顺序发送，从缓冲区头部的 PAFTP 分段开始。

在任何时间点上，在 PAFTP 会话的每个方向上只能传输一个 PAFTP SDU。任何两个 PAFTP SDU 的 PAFTP 分段传输不得重叠。如果应用在另一个 PAFTP SDU 的传输正在进行时尝试发送一个新的 PAFTP SDU，则该新 PAFTP SDU 必须被追加到一个先进先出（FIFO）队列中。只有当当前 PAFTP SDU 的传输完成时——即当前 PAFTP SDU 的所有 PAFTP 分段均已传输并被对端接收后——下一个 PAFTP SDU 才必须从该队列中出队并传输。

通过 PAFTP 会话发送的 PAFTP SDU 的第一个 PAFTP 分段必须置位其 Beginning Segment 头部标志，以指示新 PAFTP SDU 的开始（参见表 37“PAFTP Packet PDU 格式”）。该标志的存在必须指示随后还存在一个 16 比特无符号整数字段 `Message Length`，该字段向接收方提供 PAFTP SDU 的总长度。给定 PAFTP SDU 的最后一个 PAFTP 分段必须置位其 Ending Segment 标志，以指示所传输 PAFTP SDU 的结束。承载未分段 PAFTP SDU（即小到足以装入单个 PAFTP 分段的 PAFTP SDU）的 PAFTP 数据包必须同时置位其 Beginning Segment 和 Ending Segment 标志。

通过 PAFTP 发送的单个 PAFTP SDU 的大小限制为 64KB，即 PAFTP 数据包头部中 `Message Length` 字段的最大尺寸。用于发送缓冲区的分段数量不受限制，并由 PAFTP 数据包头部中的 Beginning Segment 和 Ending Segment 比特界定。上层会对最大 SDU 大小施加更严格的要求，例如第 4.4.4 节“Message Size Requirements”。

未置位 Ending Segment 比特的每个 PAFTP 分段中的数据载荷长度，必须等于该会话的最大 PAFTP 数据包大小减去该 PAFTP 数据包头部的大小。如果数据包的 Ending Segment 比特已置位，则其 PAFTP 分段数据载荷长度必须等于原始 PAFTP SDU 的大小减去该 PAFTP SDU 之前已传输的所有 PAFTP 分段的总大小。通过这种方式，SDU 最后一个 PAFTP 分段的长度由其自身大小隐含确定。

对端必须按分段序列号的升序重组 PAFTP 分段。一旦对端收到完整的一组 PAFTP 分段，它必须验证重组后的 PAFTP SDU 总长度是否与 Beginning Segment 的 `Message Length` 值所指定的长度相匹配。如果匹配，接收方必须将重组后的 PAFTP SDU 向上传递给上一层。如果重组后的缓冲区长度与发送方指定的长度不匹配，或者收到的 PAFTP 分段载荷大小会超过最大 PAFTP 数据包大小，或者接收方在未收到先前 Beginning Segment 的情况下收到 Ending Segment，或者在另一个 PAFTP SDU 的传输已在进行时收到 Beginning Segment，则接收方 PAFTP 必须关闭 PAFTP 会话并向应用报告错误。

#### 4.20.3.6. 序列号（Sequence Numbers）

所有 PAFTP 数据包都必须附带序列号发送，无论其是否包含 SDU 分段（例如，不附带分段载荷的数据包确认）。序列号的目的是支持 PAFTP 接收窗口。PAFTP 序列号必须定义为无符号 8 比特整数值，给定对端每发送一个数据包，该值就单调递增 1。序列号递增超过 255 时必须回绕到零。

PAFTP 会话的两个方向必须分别定义序列号。配网方在 PAFTP 会话握手完成后发送的第一个数据包的序列号必须为零。可配网设备的 PAFTP 握手响应隐含序列号为零，因为它在配网方的接收窗口中占用一个槽位。配网方以确认序列号零来确认可配网设备的 PAFTP 握手响应。因此，可配网设备在 PAFTP 会话握手完成后发送的第一个数据包的序列号必须为 1。

对端必须检查以确保所有收到的 PAFTP 数据包均正确地将发送方的上一个序列号递增 1。如果此检查失败，对端必须关闭 PAFTP 会话并向应用报告错误。

#### 4.20.3.7. 接收窗口（Receive Windows）

接收窗口的目的是在 PAFTP 对端之间于 WFA-USD 层实现流量控制。

对于使用支持 WFA-USD 的“精简型”（"minimal"）Wi-Fi 芯片组的嵌入式平台，必须在 WFA-USD 传输层进行流量控制。这些平台的主处理器上用于从 Wi-Fi 芯片组接收数据包的空间可能有限。当 Wi-Fi 芯片将收到的 WFA-USD SDF Follow-up 消息 PDU 结果发送给主处理器时，如果主处理器没有足够空间接收，该载荷以及相应的 PAFTP 数据包将永久丢失。因此，传输层以 PAFTP 接收窗口的形式表示远程主机可靠接收 WFA-USD SDF Follow-up 消息 PDU 的能力。

> **译注**：原文该句末尾漏写了 `-up`（写作 `WFA-USD SDF Follow message PDUs`），按上下文补译。

PAFTP 会话中的两个对端都必须定义一个接收窗口，窗口大小指示对端在没有会话层确认的情况下能够可靠接收和存储的 WFA-USD SDF Follow-up 消息 PDU（即 PAFTP 分段）数量。必须作为 PAFTP 会话握手的一部分为两个对端确立最大窗口大小。为防止序列号回绕，任何对端可支持的最大窗口大小上限为 255。

两个对端都必须维护一个计数器，以反映远程对端接收窗口的当前大小。每个对端在发送数据包时必须将该计数器递减，并在所发送的数据包得到确认时将该计数器递增。

如果本地对端针对远程对端接收窗口的计数器为零，则该窗口必须被视为已关闭，本地对端在窗口重新打开（递增至大于零）之前不得发送数据包。当已关闭的窗口重新打开时，本地对端必须立即恢复任何待发送的 PAFTP 数据包传输。

如果远程对端的接收窗口仅剩一个开放槽位，且本地对端没有待发送的数据包确认，本地对端也不得发送数据包。这是为了避免两个对端的接收窗口都已满、且双方都无法发送确认来为对方重新打开窗口的情况。因为可配网设备的握手响应隐含 PAFTP 序列号零，可配网设备必须将其针对配网方接收窗口大小的计数器初始化为（协商后的最大窗口大小 - 1）。配网方必须将其针对服务端（即**译注**：可配网设备）接收窗口大小的计数器初始化为协商后的最大窗口大小。

两个对端还必须根据其最后收到的数据包与最后确认的数据包之间的序列号差值，维护一个针对自身接收窗口大小的计数器。该计数器用于在自身接收窗口即将关闭时主动提前发送数据包确认。详见第 4.20.3.8 节“数据包确认（Packet Acknowledgements）”。

图 31“接收窗口示例场景”描绘了一个涉及 PAFTP 接收窗口的示例场景，其中包括第 4.20.3.8 节“数据包确认”中规定的数据包确认。在该场景中，配网方在收到服务端（即**译注**：可配网设备）的握手响应后向可配网设备发送一个包含三个分段的缓冲区。可配网设备的初始接收窗口为空。配网方和可配网设备的最大窗口大小均为 4。

![图 31. 接收窗口示例场景](figures/figure-031.png)

*图 31. 接收窗口示例场景（Figure 31. Example receive window scenario）*

#### 4.20.3.8. 数据包确认（Packet Acknowledgements）

序列号和数据包接收确认的目的是支持 PAFTP 接收窗口及其重排序，并在会话空闲时提供保活（keep-alive）信号，以确认远程 PAFTP 协议栈的健康状况和持续运行。

按照“PAFTP Frame Formats”（第 4.20.2 节），PAFTP 数据包接收确认必须作为无符号 8 比特整数值在 PAFTP 数据包头部中接收。该字段的值必须指示被确认数据包的序列号。

对某个序列号的确认表明前一个序列号（如果它也尚未被确认）也已得到确认。通过归纳可知，对某个给定数据包的确认隐含了对同一 PAFTP 会话中在该被确认数据包之前所收到的所有数据包的确认。

如果被确认的序列号不对应于一个尚未确认的、已发出的 PAFTP 数据包序列号，则该确认无效。与 TCP 不同，PAFTP 确认并非“免费”的。独立确认（stand-alone ack）——即包含数据包接收确认值但不包含缓冲区段载荷的 PAFTP 数据包——会像任何其他数据包一样占用远程对端窗口中的一个槽位。独立确认数据包必须由远程对端予以确认。第 4.20.3.9 节“空闲连接状态（Idle Connection State）”中探讨了这一设计带来的影响。

每个对端都必须维护一个确认接收定时器（acknowledgement-received timer）。当对端发送任何 PAFTP 数据包时，如果该定时器尚未运行，它必须启动该定时器。该定时器的持续时间必须全局定义为 `PAFTP_ACK_TIMEOUT` 秒，称为确认超时间隔（acknowledgement timeout interval）。

当收到除最近发送的未确认数据包之外的任何数据包的有效确认时，对端必须重启其确认接收定时器。如果对端收到其最近发送的未确认数据包的确认，它必须停止其确认接收定时器。如果对端的确认接收定时器超时，或者对端收到无效确认，该对端必须关闭 PAFTP 会话并向应用报告错误。

由于服务端的握手响应隐含 PAFTP 序列号零，服务端必须在发送握手响应时启动其确认接收定时器。

> **译注**：本节多处沿用了 BTP 的术语 `server`（服务端）和 `client`（客户端），在 PAFTP 上下文中分别对应可配网设备（Commissionable Device）和配网方（Commissioner）。此外，本节同样保留了与第 4.19.4.8 节相同的原文笔误（重复词 `duration timer` 及多余冠词 `the server’s a handshake response`）。

每个对端还必须维护一个发送确认定时器（send-acknowledgement timer）。当收到任何 PAFTP 数据包时，对端必须将该数据包的序列号记录为相应 PAFTP 会话的待发送确认值，并在发送确认定时器尚未运行的情况下启动该定时器。该定时器的持续时间必须定义为小于确认超时间隔一半的任意值。这确保在健康的 WFA-USD 连接上，对端总是能够在其确认接收定时器超时之前收到所发送数据包的确认。

当针对除已收到未确认数据包中序列号最大者之外的任何数据包发送待发送确认时——无论是作为独立 PAFTP 数据包，还是捎带在传出缓冲区段上——对端都必须重启其发送确认定时器。当针对已收到未确认数据包中序列号最大者发送待发送确认时——无论是作为独立 PAFTP 数据包，还是捎带在传出缓冲区段上——对端都必须停止其发送确认定时器。如果该定时器超时且对端有待发送确认，对端必须立即发送该确认，且确认号必须为此前所有连续 PAFTP 数据包序列号均已收到的那个 PAFTP 数据包序列号。如果对端在该定时器超时之前发送任何数据包，它必须将任何待发送确认捎带在传输的数据包上，且确认号必须为此前所有连续 PAFTP 数据包序列号均已收到的那个 PAFTP 数据包序列号。如果该定时器尚未超时，对端可以将待发送确认作为独立 PAFTP 数据包发送，且确认号必须为此前所有连续 PAFTP 数据包序列号均已收到的那个 PAFTP 数据包序列号。

由于服务端的握手响应隐含 PAFTP 序列号零，客户端必须在收到服务端的握手响应时将其待发送确认值设为零，并启动其发送确认定时器。发送确认定时器和确认接收定时器的运行方式在第 4.20.3.11 节“协议状态图”中的图 33“配网方的 PAFTP 会话生命周期”中进行了说明。

如果对端检测到其接收窗口已缩减到两个或更少的空闲槽位，它必须立即将任何待发送确认作为独立 PAFTP 数据包发送，且确认号必须为此前所有连续 PAFTP 数据包序列号均已收到的那个 PAFTP 数据包序列号。这可防止会话在对端的接收窗口变空与发送确认定时器正常触发之间的间隔内发生停滞。

#### 4.20.3.9. 空闲连接状态（Idle Connection State）

当 PAFTP 会话的任一方都没有数据要发送时，由于接收先前的数据包或独立确认数据包所生成的确认，每个发送确认间隔仍会交换 PAFTP 数据包，如第 4.20.3.8 节“数据包确认”所述。在这种情况下，确认接收定时器的行为同时充当保活机制，因为如果远程 PAFTP 协议栈崩溃或变得无响应，它将使对端自动关闭 WFA-USD 连接。图 32“空闲连接场景”说明了此场景。

![图 32. 空闲连接场景](figures/figure-032.png)

*图 32. 空闲连接场景（Figure 32. Idle connection scenario）*

#### 4.20.3.10. 连接关闭（Connection Shutdown）

配网方可以终止订阅（subscribe）实例，以关闭 PAFTP 会话。可配网设备可以终止发布（publish）实例，以关闭 PAFTP 会话。

#### 4.20.3.11. 协议状态图（Protocol State Diagrams）

图 33“配网方的 PAFTP 会话生命周期”展示了 PAFTP 配网方设备的 PAFTP 会话管理状态机。

![图 33. 配网方的 PAFTP 会话生命周期](figures/figure-033.png)

*图 33. 配网方的 PAFTP 会话生命周期（Figure 33. PAFTP session lifecycle for Commissioner）*

图 34“可配网设备的 PAFTP 会话生命周期”展示了可配网设备的 PAFTP 会话管理状态机。

![图 34. 可配网设备的 PAFTP 会话生命周期](figures/figure-034.png)

*图 34. 可配网设备的 PAFTP 会话生命周期（Figure 34. PAFTP session lifecycle for Commissionable Device）*

图 35“建立后的 PAFTP 会话状态图”展示了协议级别的 PAFTP 会话维护状态机，包括通过保活消息强制实施存活性，以及如果在超时前收到确认时的自动拆除机制。

> **译注**：同第 4.19.4.11 节图 28 说明，原文此处漏写了否定词 `not`（实际语义应为在超时前**未**收到确认时自动拆除）。按原文如实翻译并加注说明。

![图 35. 建立后的 PAFTP 会话状态图](figures/figure-035.png)

*图 35. 建立后的 PAFTP 会话状态图（Figure 35. State diagram for PAFTP session post-establishment）*

---

### 4.20.4. 参数与常量（Parameters and Constants）

表 42“常量术语表”是本章所用常量的术语表，以及每个常量的简要说明和默认值。

**表 42. 常量术语表（Table 42. Glossary of constants）**

| Constant Name | Description | Default |
| --- | --- | --- |
| `PAFTP_CONN_RSP_TIMEOUT` | 发送 PAFTP 会话握手请求后，在关闭 WFA-USD 连接之前等待 PAFTP 会话握手响应的最长时间。 | `5 seconds` |
| `PAFTP_ACK_TIMEOUT` | 收到分段后，必须发送独立 ACK 之前的最长时间。 | `15 seconds` |
| `PAFTP_CONN_IDLE_TIMEOUT` | 在配网方必须关闭 PAFTP 会话之前，PAFTP 会话上未发送任何唯一数据的最长时间。 | `30 seconds` |

> **译注**：与表 35 相同，表 42 中 `PAFTP_ACK_TIMEOUT` 的描述与第 4.20.3.8 节正文对 `PAFTP_ACK_TIMEOUT`（确认接收定时器）的定义不一致。按原文如实保留。
