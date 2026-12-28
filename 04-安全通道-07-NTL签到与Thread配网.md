## 4.21. NFC 传输层（NFC Transport Layer, NTL）

NFC 传输层（NFC Transport Layer, NTL）定义了如何通过 NFC 接口传输 Matter 配网（Commissioning）消息。

> **注（NOTE）**
> NTL 仅在通过 NFC 接口执行设备配网（称为基于 NFC 的配网，NFC-based Commissioning）时使用。NTL 不用于从 NFC Tag 读取入网引导载荷（Onboarding Payload）。

消息按照 ISO/IEC 7816-4 标准封装进应用编程数据单元（Application Programming Data Units, APDU）中。这些 APDU 依据 NFC Forum Digital Specification 定义的 ISO-DEP 协议分块（block）传输。每个分块则使用 NFC Forum Digital Specification 定义的 NFC-A 技术以无线方式发送。

> **译注**：原文将 APDU 全称写作 `Application Programming Data Units (APDU)`，按原文保留。在 ISO/IEC 7816-4 标准中，APDU 的常规全称为 Application Protocol Data Units。

NTL 内部的分层结构见图 36（NFC 传输层协议栈），并在后续各节中详述。

![图 36. NFC 传输层协议栈（NFC Transport Layer stack）](figures/figure-036.png)

NTL 提供一种可靠的、面向数据报的传输接口，并采用非对称角色：一端始终先发送，另一端始终响应。当 NTL 用于 Matter 配网时，配网方（Commissioner）始终先发送，待配网设备（Commissionee）进行响应。

使用 NTL 的设备**必须**同时包含 NFC Tag 规范中所定义的 NFC 入网引导载荷，以确保 NFC 接口提供一致的配网方案。

此外，支持 NTL 的设备**必须**支持一种备选配网通道（例如 BLE、Wi-Fi PAF、Ethernet）。这保证了即使配网方不支持基于 NFC 的配网，配网仍始终可以完成。

---

### 4.21.1. NFC Forum 要求（NFC Forum requirements）

由于 NTL 依赖于 NFC Forum 规范的正确实现：

- 作为配网方实现 NTL 的产品，**必须**符合 NFC Forum 对支持 Type 4A Tag Operation 的 NFC Forum Reader/Writer Module 的要求；
- 作为待配网设备实现 NTL 的产品，**必须**符合 NFC Forum 对 NFC Forum Type 4A Tag Module 或 NFC Forum Type 4A Tag Platform Module（Card Emulation）的要求。

> **注（NOTE）**
> 有资格获得 NFC Forum Certification Mark 的相应 NFC Forum Devices 在 NFC Forum Devices Requirements 中定义。

---

### 4.21.2. NFC-A 技术（NFC-A technology）

支持 NTL 的配网方**必须**作为处于 Poll Mode 的 NFC Forum Type 4A Tag Platform 运行，具体如 NFC Forum Digital Specification 所定义。

支持 NTL 的待配网设备**必须**作为处于 Listen Mode 的 NFC Forum Type 4A Tag Platform 运行，具体如 NFC Forum Digital Specification 所定义。

---

### 4.21.3. ISO-DEP

ISO-DEP 是一种提供重传（retransmission）和分链（chaining）特性的半双工分块传输协议。

完整的 ISO-DEP 协议**必须**按照 NFC Forum Digital Specification 实现。

本节出于资料性说明目的，重点介绍在 Matter 通信上下文中 ISO-DEP 协议的若干特性。

在 NFC 协议激活期间，NFC Reader Device 发送一个 RATS 帧（Frame），其中编码了它所能接收的最大帧大小（`FSD`）；NFC Tag Device 发送一个 ATS 帧，其中编码了它所能接收的最大帧大小（`FSC`）。

> **译注**：原文此处写作 `the maximum frame size it can received (FSC)`，系 `can receive` 的语法笔误，译文按正确语义译出。

![图 37. ISO-DEP 协议激活（ISO-DEP protocol activation）](figures/figure-037.png)

ISO-DEP 层利用该信息，通过 ISO-DEP 分链（chaining）特性对待发送的 APDU 进行分段（segment）。在接收端，ISO-DEP 层负责重新组装经分链传输的分段。

![图 38. 从发起方到响应方的 ISO-DEP 分链（ISO-DEP chaining from initiator to responder）与图 39. 从响应方到发起方的 ISO-DEP 分链（ISO-DEP chaining from responder to initiator）](figures/figure-038-039.png)

默认的最大响应时间由响应方在 RATS 帧中通告；但当响应方需要更多时间作出响应时，它可以通过发送适当的 S-block 来延长发起方的等待时间，如图 40（ISO-DEP 等待时间延长）所示。

> **译注**：原文此处写作 `in the RATS frame`。依据 ISO/IEC 14443-4 及 NFC Forum Digital Specification，帧等待时间（FWT/FWI）实际上由响应方（PICC/Tag）在 **ATS** 帧中返回，而 RATS 帧由发起方（PCD/Reader）发送。此处忠实保留原文表述并予以注明。

![图 40. ISO-DEP 等待时间延长（ISO-DEP Waiting time extension）](figures/figure-040.png)

ISO-DEP 协议还支持在帧未收到或接收有误时进行重传，因此它是一种可靠的传输协议。

---

### 4.21.4. APDU 层（APDU layer）

APDU 层将 Matter 消息封装进符合 ISO/IEC 7816-4 的 APDU 中。它通过一系列命令请求及其对应响应进行隧道封装，从而提供面向数据报的传输接口。

为此，使用表 43 所列的命令：

**表 43. NTL 中使用的 APDU 命令（APDU commands used in NTL）**

| Class | Commands |
|---|---|
| Interindustry | `SELECT`, `GET RESPONSE` |
| Proprietary | `TRANSPORT` |

命令（`C-APDU`）始终由作为 Matter 配网方的 NFC Reader/Writer 发出，而响应（`R-APDU`）始终由作为 Matter 待配网设备的 NFC Listener 发出。

`R-APDU` 始终嵌入一个状态码，并可选地包含响应载荷（Payload）。

部分智能手机的 NFC Reader/Writer 实现将最大 APDU 载荷限制为 256 字节，这不足以传输配网所需的 Matter 消息。为了在限制需支持的情形数量的同时保证与所有 NFC Reader/Writer 的互操作性，NFC Reader/Writer 和 NFC Listener **必须**始终使用 APDU 的短字段编码（short field coding，亦称短长度字段，short length field）。

待配网设备和配网方**必须**同时支持 ISO/IEC 7816-4 中规定的 `C-APDU` 和 `R-APDU` 分链（chaining）。

如果要在 `TRANSPORT` 命令 APDU 中传输的 Matter 消息大小超过该 APDU 所能传输的最大大小，则**必须**使用 ISO/IEC 7816-4 中规定的 APDU 分链流程，即使 `TRANSPORT` 命令属于专有类（Proprietary class）。得益于 APDU 分链流程，该协议能够处理最大 65535 字节的 Matter 消息。不过，实际能够传输的 Matter 消息最大大小仍受限于实现的内存约束以及消息大小要求（Message Size Requirements）。

> **译注**：原文此处写作 `maximum size of Matter Message than can be actually transferred`，其中 `than` 为 `that` 的笔误，译文按正确语义译出。

---

#### 4.21.4.1. SELECT 命令（SELECT command）

Matter 配网**必须**由 NFC Reader/Writer 通过发出 ISO/IEC 7816-4 `SELECT` 命令来发起，其应用标识符（Application Identifier, AID）为 `'A0 00 00 09 09 8A 77 E4 01'`，如表 44 所示。

**表 44. NTL SELECT 命令 APDU（NTL SELECT command APDU）**

| CLA | INS | P1 | P2 | Lc | Data（十六进制字节） | Le |
|---|---|---|---|---|---|---|
| `0x00` | `0xA4` | `0x04` | `0x0C` | `0x09` | `A0:00:00:09:09:8A:77:E4:01` | `0x00` |

处于配网模式时，待配网设备**必须**对正确的 `SELECT` 命令回复一个成功的响应 APDU，如表 45 所示。

**表 45. NTL SELECT 成功响应 APDU（NTL SELECT Successful response APDU）**

| Data: Version（8 比特） | Data: `0x00`（8 比特） | Data: `0x0`（4 比特） | Data: Discriminator（12 比特） | Data: Vendor ID（16 比特） | Data: Product ID（16 比特） | Data: Extended Data（0 或更多比特） | SW1 | SW2 |
|---|---|---|---|---|---|---|---|---|
| `Version` | `0x00` | `0x0` | `Discriminator` | `Vendor ID` | `Product ID` | `Extended Data` | `0x90` | `0x00` |

> **译注**：原文表 45 的表头为跨列合并的 `Data`（涵盖 `Version` 至 `Extended Data` 七个子字段），后接 `SW1` 和 `SW2`。此处展开为标准扁平 Markdown 表头并加上 `Data:` 前缀以保持无损对应。

数据字段（Data fields）说明如下：

- `Version` 是一个 `uint8` 类型字段，**必须**编码待配网设备所支持的 NTL 协议版本。该版本**必须**为 `0x01`。其他值**必须**保留供未来使用。配网方**必须**使用对应的 NTL 协议与待配网设备通信。
- 接下来的 8 个比特清零，为未定义（保留）。
- 随后的 4 个比特清零，用于编码后续字段的格式。
- 其余字段见第 5.4.2.4 节“Discovery Information”中的描述。
  - 出于隐私或其他考虑，设备**可以**选择不同时广播 `Vendor ID` 和 `Product ID`，或者仅不广播 `Product ID`。当选择同时不广播 `Vendor ID` 和 `Product ID` 时，设备**必须**将 `Vendor ID` 和 `Product ID` 字段均设为 `0`。当选择仅不广播 `Product ID` 时，设备**必须**将 `Product ID` 字段设为 `0`。当提供非零 `Product ID` 时，设备**禁止**将 `Vendor ID` 设为 `0`。
  - `Extended Data` **可以**省略。

未处于配网模式时，待配网设备**必须**要么忽略该命令（无响应），要么回复表 46 所示的错误响应 APDU，以指示使用条件未满足（conditions of use are not satisfied）。

**表 46. NTL SELECT 错误响应 APDU（NTL SELECT Error response APDU）**

| Data | SW1 | SW2 |
|---|---|---|
| `Version` | `0x69` | `0x85` |

在其他错误情况下，待配网设备**可以**回复 ISO/IEC 7816-4 中描述的其他错误响应。

---

#### 4.21.4.2. TRANSPORT 命令（TRANSPORT command）

一旦通过 `SELECT` 命令成功发起配网，Matter 消息**必须**使用专有 `TRANSPORT` 命令进行交换。该命令由指令码（INS）`0x20` 定义，参数 `P1` 和 `P2` 用于编码待传输消息的长度。

**表 47. TRANSPORT 命令 APDU（TRANSPORT Command APDU）**

| CLA | INS | P1 | P2 | Lc | Data | Le |
|---|---|---|---|---|---|---|
| `0x80`（未分链，unchained）<br>`0x90`（已分链，chained） | `0x20` | … | … | … | … | … |

- 单八位字节字段 `Lc` **必须**按照 ISO/IEC 7816-4 编码载荷 `Data` 字段的字节长度（以八位字节计）。为优化底层 ISO-DEP 分链，`Lc` **宜**小于或等于 `min(255,FSC-10)`。
- `P1` 和 `P2` **必须**编码待传输完整消息的八位字节数。该长度编码为 2 字节整数，其中 `P1` 为最高有效字节（most significant byte）。当完整消息可放入单个命令中时，该值等于 `Lc`；当消息需要分链时，该值大于 `Lc`。在所有分链命令中**必须**使用相同的值。
- `Data` 字段**必须**包含待传输消息的一个分片（fragment），该分片也可能是唯一分片。
- 单八位字节字段 `Le` **必须**按照 ISO/IEC 7816-4 编码 Reader/Writer 在响应 APDU 中所能接收的最大字节长度（以八位字节计）。为优化底层 ISO-DEP 分链，`Le` **宜**编码为等于 `min(256,FSD-6)` 的值。

响应 APDU 允许响应方向发起方传输一条消息。如果完整消息能够容纳在 `C-APDU` 中 `Le` 所编码的字节数之内，则**必须**通过表 48 中的 `SW1` 和 `SW2` 值指示成功响应。

**表 48. TRANSPORT 成功响应 APDU — 完整消息（TRANSPORT successful Response APDU - Complete）**

| Data | SW1 | SW2 |
|---|---|---|
| 待传输的消息或消息的最后一个分片 | `0x90` | `0x00` |

如果完整消息无法容纳在 `C-APDU` 中 `Le` 所编码的字节数之内，则**必须**通过表 49 中的 `SW1` 值指示成功但未完成的响应，且 `SW2` **必须**编码将在下一次 `GET RESPONSE` `R-APDU` 中发送的消息字节数。

**表 49. TRANSPORT 成功响应 APDU — 未完成消息（TRANSPORT successful Response APDU - Incomplete message）**

| Data | SW1 | SW2 |
|---|---|---|
| 待传输消息的分片 | `0x61` | … |

如果分链消息超过所支持的最大消息大小，则**必须**发出符合表 50 的错误响应，指示“内存空间不足（Not enough memory space）”。

**表 50. TRANSPORT 错误响应 APDU — 内存空间不足（TRANSPORT error Response APDU - Not enough memory space）**

| SW1 | SW2 |
|---|---|
| `0x6A` | `0x84` |

---

#### 4.21.4.3. GET RESPONSE 命令（GET RESPONSE command）

在收到未完成的成功 `R-APDU` 后，**必须**按照 ISO/IEC 7816-4 发出该命令。

**表 51. GET RESPONSE 命令 APDU（GET RESPONSE command APDU）**

| CLA | INS | P1 | P2 | Le |
|---|---|---|---|---|
| `0x00` | `0xC0` | `0x00` | `0x00` | … |

- 单八位字节字段 `Le` **必须**按照 ISO/IEC 7816-4 编码 Reader/Writer 在响应 APDU 中所能接收的最大字节长度（以八位字节计）。为优化底层 ISO-DEP 分链，`Le` **宜**编码为等于 `min(256,FSD-6)` 的值。

成功响应 APDU 见表 52 和表 53：

**表 52. GET RESPONSE 成功响应 APDU — 完整消息（GET RESPONSE successful Response APDU - Complete message）**

| Data | SW1 | SW2 |
|---|---|---|
| 待传输的消息或消息的最后一个分片 | `0x90` | `0x00` |

**表 53. GET RESPONSE 成功响应 APDU — 未完成消息（GET RESPONSE successful Response APDU - Incomplete message）**

| Data | SW1 | SW2 |
|---|---|---|
| 待传输消息的分片 | `0x61` | … |

如果收到 `GET RESPONSE`，但它并未紧跟在“TRANSPORT 成功响应 APDU — 未完成消息”之后，则待配网设备**必须**回复如表 54 所示的错误，以指示使用条件未满足（condition of use is not satisfied）。

**表 54. GET RESPONSE 错误响应 APDU — 使用条件未满足（GET RESPONSE error Response APDU - Condition of use not satisfied）**

| SW1 | SW2 |
|---|---|
| `0x69` | `0x85` |

---

#### 4.21.4.4. APDU 时序图（APDU sequence diagram）

展示 APDU 分链特性的时序图见图 41（NTL APDU 时序图）。

![图 41. NTL APDU 时序图（NTL APDU sequence diagram）](figures/figure-041.png)

---

## 4.22. 签到协议（Check-In Protocol）

签到协议（Check-In Protocol）的目标是提供一种方式，使服务端能够在安全会话之外以私密且安全的方式向客户端通知某个事件或状态。

需要与客户端共享的部分事件或状态由不同的签到协议用例（Check-in Protocol Use Cases）定义。当前列表包括：

- 某个间歇连接设备（ICD）已准备好进行通信。

签到协议是一组可被多个签到协议用例复用的要求与流程。单个设备上可以同时存在多个签到协议用例。签到协议发送一条无会话消息（签到消息，Check-In message），该消息依赖于在客户端注册期间提供给服务端的密钥。

---

### 4.22.1. 要求（Requirements）

#### 4.22.1.1. 服务端要求（Server Requirements）

签到协议的服务端用例**必须**实现以下要求：

- 用于存储密钥（Keys）的持久化数据存储。
- `Check-In Counter` 的实现。

**持久化数据存储（Persistent Data Store）**

为使签到协议有效运行，该协议的用例**必须**提供一种机制来存储并持久化客户端注册信息。**必须**存储和持久化的最少信息是在签到消息加密过程中使用的密钥。

---

#### 4.22.1.2. 客户端要求（Client Requirements）

服务端不会为给定密钥存储 `Check-In Counter` 的起始值。因此，当客户端向服务端注册时，由客户端负责存储该起始值。签到协议的客户端用例**必须**实现一种机制，用于存储包含密钥、`Check-In Counter` 起始值以及相对于 `Check-In Counter` 起始值的最后已知有效偏移量（offset）的集合。已用于注册签到消息的密钥**必须**始终与一个 `Check-In Counter` 起始值以及相对于该起始值的最后已知有效偏移量相关联。

在解密过程中，客户端使用该密钥、其关联的 `Check-In Counter` 起始值以及偏移量来解密和验证收到的签到消息。

---

### 4.22.2. 消息内容（Message Content）

**表 55. 签到载荷（Check-In Payload）**

| Field | Type | Description |
|---|---|---|
| `nonce` | `byte[CRYPTO_AEAD_NONCE_LENGTH_BYTES]` | 首个明文字段 |
| `Check-In Counter` | `uint32` | 加密字段 — 用于生成 `nonce` 的计数器 |
| `Application Data` | `byte[]` | 加密字段 — 可添加到签到消息中的 `Application Data` |
| `MIC` | `byte[CRYPTO_AEAD_MIC_LENGTH_BYTES]` | 消息完整性校验（Message integrity Check） |

---

#### 4.22.2.1. Nonce

用于加密载荷加密字段的 `nonce` **必须**为消息载荷的前 `CRYPTO_AEAD_NONCE_LENGTH_BYTES` 个字节。该 `nonce` 以明文形式包含在消息中。

---

#### 4.22.2.2. 加密段（Encrypted Section）

加密段（encrypted section）**必须**按以下顺序拼接而成：

1. 加密过程中使用的 `Check-In Counter` 值，表示为 4 字节小端序（little-endian）值。
2. `Application Data`（如果用例使用该数据）。

**Check-In Counter**

`Check-In Counter` 值**必须**用于生成 `nonce`。该值**必须**由签到协议用例提供。

**Application Data**

`Application Data` 由签到协议用例定义并提供。不要求签到协议用例必须使用 `Application Data`。如果特定用例不使用 `Application Data`，则在创建签到消息时，**必须**为 `Application Data` 使用零长度字节数组。

---

#### 4.22.2.3. MIC

由 AEAD 生成的消息完整性校验（MIC）附加在加密段之后。它**必须**是最后 `CRYPTO_AEAD_MIC_LENGTH_BYTES` 个字节。

---

### 4.22.3. 算法（Algorithms）

签到消息是一种无会话消息，因为该协议的目标之一是提供一种恢复已丢失安全会话的手段。由于没有可用的会话密钥来加密整条消息，签到消息的加密仅限于载荷的一部分。

签到协议用例提供给加密流程的输入包括：

1. `Check-In Counter` 的值，表示为 4 字节小端序值。在后续步骤中，假定该计数器值已采用正确格式。
2. `Application Data` 字节，表示为字节数组。在后续步骤中，假定该应用数据已采用正确格式。
3. 对称加密密钥，表示为 `CRYPTO_SYMMETRIC_KEY_LENGTH_BYTES` 字节数组。在后续步骤中，假定该密钥已采用正确格式。

---

#### 4.22.3.1. Nonce 生成（Nonce Generation）

为了生成 `nonce`，签到消息**必须**使用基于密钥的哈希消息认证码（Keyed-Hash Message Authentication Code, HMAC）算法。该算法的输入**必须**为密钥（`key`）和 `Check-In Counter` 值，两者均由签到协议用例提供。在生成的哈希结果中，`nonce` **必须**为前 `CRYPTO_AEAD_NONCE_LENGTH_BYTES` 个字节，以匹配 AEAD 的要求。

```text
nonce = Crypto_HMAC(key = key, message = counter)[0..(CRYPTO_AEAD_NONCE_LENGTH_BYTES-1)]
```

---

#### 4.22.3.2. 认证加密（Authenticated encryption）

签到消息的载荷**必须**使用 AEAD 函数加密。该算法的输入**必须**为生成的 `nonce`、密钥（`key`）以及待加密的明文（`plaintext`）。**禁止**使用附加数据（additional data）字段。

```text
Ciphertext = Crypto_AEAD_GenerateEncrypt(
                                      K = key
                                      P = plaintext,
                                      A = "",
                                      N = nonce)
```

> **译注**：原文伪代码中 `K = key` 行末缺少逗号，按原文保留。

---

#### 4.22.3.3. 客户端计数器校验（Client Counter Validation）

收到签到消息时，客户端**必须**通过执行以下步骤来校验收到的计数器：

1. 从签到消息中提供的计数器值中减去已存储的计数器起始值。该减法**必须**作为无符号整数按模 2³² 执行。这确保即使减法发生回绕（rollover），仍能得出正确的偏移量。
2. 如果相对于已存储计数器起始值的已存储最后已知偏移量小于步骤 1 所得的值，则校验**必须**返回 `TRUE`。
3. 否则，校验**必须**返回 `FALSE`。

---

#### 4.22.3.4. 密钥刷新（Key Refreshing）

给定密钥仅对一组 `Check-In Counter` 取值有效。一旦该密钥对应的全部 `Check-In Counter` 值都已使用，该密钥即告失效。对已使用 `Check-In Counter` 值的跟踪作为解密流程的一部分执行。

为避免对给定密钥复用相同的 `nonce` 值，需要在该密钥的所有有效 `Check-In Counter` 值耗尽之前刷新密钥（共享秘密）。如果使用同一密钥复用了某个 `Check-In Counter` 值，复用该计数器的签到消息将被丢弃。为避免因回绕导致关联关系中断，此处规定客户端应当在何时刷新其条目。

**密钥刷新校验（Key Refresh Validation）**

当客户端收到的签到消息中的 `Check-In Counter` 值表明已使用 2³¹ 个计数器值时，客户端**必须**使用新密钥刷新其条目。客户端**必须**通过执行以下步骤来判断是否需要刷新密钥：

1. 检查已存储的计数器偏移量是否大于或等于 2³¹。
2. 如果已存储的计数器偏移量大于或等于 2³¹，则需要刷新密钥。
3. 否则，允许刷新密钥，但非必需。

> **译注**：第 4.22.4.2 节步骤 7 将本小节引用为 `Section 4.22.3.4.1, “Key Refresh Validation”`，但原文此处 `Key Refresh Validation` 为未独立编号的小标题，按原文保留。

---

### 4.22.4. 协议操作（Protocol Operation）

#### 4.22.4.1. 加密流程（Encryption Procedure）

发送签到消息时，服务端**必须**按以下步骤加密应用载荷（即 `Check-In Counter` 和所提供的 `Application Data`）。如果加密流程未能生成签到消息，服务端**禁止**发送对应的签到消息。

1. 服务端**必须**按照第 4.22.3.1 节“Nonce Generation”中的说明生成 `nonce`。
   - a. 如果生成失败，加密流程**必须**返回 `FAILURE`。
   - b. 如果生成成功，服务端**必须**从步骤 2 继续。
2. 服务端**必须**按照第 4.22.3.2 节“Authenticated encryption”中的说明加密明文。
   - a. 明文**必须**按以下顺序拼接而成：
     - i. 加密过程中使用的 `Check-In Counter` 值；以及
     - ii. `Application Data`（如果用例使用该数据）。
   - b. 如果加密失败，加密流程**必须**返回 `FAILURE`。
   - c. 如果加密成功，服务端**必须**从步骤 3 继续。
3. 服务端**必须**通过拼接 `nonce` 与 AEAD 函数的输出来创建载荷字符串：

```text
payload = nonce || Ciphertext
```

**签到协议加密示意图（Check-In Protocol Encryption Diagram）**

![图 42. 签到协议加密图例（Check-In Protocol Encryption Legend）](figures/figure-042.png)

> **译注**：图 42 中绘制的切片为 `Hash[0..12]`（即 13 字节，与第 3 章 AES-128-CCM 的 `CRYPTO_AEAD_NONCE_LENGTH_BYTES = 13` 对应）。

---

#### 4.22.4.2. 解密流程（Decryption Procedure）

当客户端收到签到消息时，客户端**必须**按以下步骤解密并处理该消息：

1. 客户端**必须**将消息拆分为 `nonce` 和 `ciphertext/MIC`：

```text
nonce          = payload[0:CRYPTO_AEAD_NONCE_LENGTH_BYTES]
ciphertext/MIC = payload[CRYPTO_AEAD_NONCE_LENGTH_BYTES:]
```

> **译注**：此处伪代码采用半开区间切片写法 `0:CRYPTO_AEAD_NONCE_LENGTH_BYTES`（表示下标 `0` 至 `CRYPTO_AEAD_NONCE_LENGTH_BYTES - 1`），与第 4.22.3.1 节中的闭区间写法 `[0..(CRYPTO_AEAD_NONCE_LENGTH_BYTES-1)]` 语义一致。

2. 客户端**必须**使用与待测服务端关联的密钥尝试解密消息。当客户端关联了多个服务端时，客户端会对每个潜在服务端关联的密钥依次迭代执行此过程，直到所有可能的服务端关联密钥均失败，或找到一个解密成功的密钥。

```text
Success, Plaintext = Crypto_AEAD_DecryptVerify(
          K = Key,
          C = ciphertext/MIC,
          A = "",
          N = nonce)
```

   - a. 如果解密成功，则与该密钥关联的设备被识别为正在签到的服务端。客户端**必须**从步骤 3 继续。
   - b. 如果解密失败，客户端**必须**按步骤 2 继续尝试下一个候选服务端密钥；如果没有剩余的已注册服务端密钥可供尝试，则丢弃该消息。
3. 从明文中，客户端**必须**提取 `Check-In Counter` 以及 `Application Data`（如果存在）。
4. 客户端**必须**使用提取出的 `Check-In Counter` 与密钥，按照第 4.22.3.1 节“Nonce Generation”计算 `nonce`，从而校验收到的 `nonce` 是否有效。上一步提取出的计数器值已采用正确编码格式。
   - a. 如果计算出的 `nonce` 与收到的 `nonce` 匹配，客户端**必须**从步骤 5 继续。
   - b. 如果计算出的 `nonce` 与收到的 `nonce` 不匹配，客户端**必须**丢弃该消息。
5. 客户端**必须**按照第 4.22.3.3 节“Client Counter Validation”校验收到的 `Check-In Counter` 是否有效。`Check-In Counter` 被转换为无符号 32 位整数。
   - a. 如果收到的计数器值有效，客户端**必须**从步骤 6 继续。
   - b. 如果收到的计数器值无效，客户端**必须**丢弃该消息。
6. 客户端**必须**存储收到的 `Check-In Counter` 值与已存储的 `Check-In Counter` 起始值之间的偏移量。该减法**必须**作为无符号整数按模 2³² 执行。客户端**必须**从步骤 7 继续。
7. 客户端**必须**按照第 4.22.3.4.1 节“Key Refresh Validation”验证是否需要刷新密钥。
   - a. 如果需要刷新密钥，则除非客户端当前已在为该特定服务端刷新该特定密钥，否则客户端**必须**触发一次密钥刷新尝试。无论密钥刷新成功与否，客户端**必须**从步骤 8 继续。
   - b. 如果不需要刷新密钥，客户端**必须**从步骤 8 继续。
8. 客户端**必须**通知应用程序该服务端已签到。此行为的具体含义取决于具体应用。

---

## 4.23. Thread Commissioning Protocol

Thread Commissioning Protocol 用于通过 Thread 进行配网。从待配网设备的角度看，这类似于通过运行态网络（operational network）进行配网。从配网方的角度看，配网消息封装在 Thread 规范所规定的中继命令（Relay commands）之中。尽管 Thread 规范讨论了在 Joiner 与 Commissioner 之间交换 DTLS 载荷，但所发送的载荷被 Joiner Router 和 Border Agent 视为不透明的 UDP 载荷。因此，当 Matter 使用 Thread Commissioning Protocol 时，时序图与 Thread 规范中的时序图略有不同。

> **注（NOTE）**
> 对 Thread Commissioning Protocol 的支持为暂定（provisional）状态。

整个协议可划分为若干独立阶段：

- 成为 Thread Commissioner（Matter 配网方）
- 网络发现与选择
- Matter 发现
- 消息成帧与安全会话建立
- 收尾（Finalization）

> **译注**：原文此处写作 `The overall protocol is can be partitioned into several distinct phases:`，其中 `is` 为多余词，译文按正确语义译出。

图 43（通过 Thread Commissioning Protocol 进行广播通告）展示了 Thread 网络发现与选择以及 Matter 发现的合并流程。

![图 43. 通过 Thread Commissioning Protocol 进行广播通告（Advertising over Thread Commissioning Protocol）](figures/figure-043.png)

---

### 4.23.1. 成为 Thread Commissioner（Becoming a Thread Commissioner）

为了能够发现 Matter 待配网设备，Matter 配网方**必须**成为 Thread Commissioner。该过程在 Thread 规范（第 8.4.1 节和第 8.4.2 节）中有详细说明：

- 配网方使用 mDNS 发现 Thread 网络；
- 配网方与 Thread 网络进行认证；
- 配网方向 Thread 网络发起请愿（petition）以成为 Thread Commissioner。

一旦 Matter 配网方成功成为 Thread Commissioner，它**必须**按照第 4.23.1.1 节“Thread Commissioning Protocol Steering Data”中所述设置 Commissioner Dataset。

---

#### 4.23.1.1. Thread Commissioning Protocol Steering Data

`Steering Data` **必须**使用来自入网引导载荷（Onboarding Payload）的鉴别码（Discriminator）构建。Thread 规范第 8.10.1.9 节规定了针对 IEEE EUI-64 标识符的映射。Matter 配网方**必须**构造一个长度为 8 的八位字节串，并使用该八位字节串来填充布隆过滤器（Bloom filter）。该八位字节串**必须**严格按照表 56（12 比特 Matter 鉴别码映射）和表 57（4 比特 Matter 鉴别码映射）进行构造。

**表 56. 12 比特 Matter 鉴别码映射（Mapping the 12-bit Matter Discriminator）**

| Byte 0 | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|---|---|---|---|---|---|---|---|
| `0x4D` | `0x54` | `0x00` | `0x00` | `0x00` | `0x00` | `Discriminator & 0xFF` | `(Discriminator >> 8) & 0x0F` |

**表 57. 4 比特 Matter 鉴别码映射（Mapping the 4-bit Matter Discriminator）**

| Byte 0 | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
|---|---|---|---|---|---|---|---|
| `0x4D` | `0x54` | `0x00` | `0x00` | `0x00` | `0x00` | `0x00` | `Discriminator & 0x0F` |

---

### 4.23.2. 网络发现与选择（Network Discovery and Selection）

#### 4.23.2.1. 设备角色（Device Role）

可配网设备**必须**实现 Thread 规范第 8.4.4.1 节至第 8.4.4.4 节所规定的 Joiner Protocol。以下各节详细说明了相对于 Thread Joiner 协议的增强与澄清。

---

#### 4.23.2.2. MAC 扩展地址（MAC Extended Address）

可配网设备**必须**为其用于配网的 Thread 网络接口随机生成 MAC 扩展地址。该地址**宜**通过 `Crypto_DRBG(len=64)` 获取。它**必须**在上电时生成，并且**必须**在配网完全完成之前保持不变。具体而言，对于并发连接配网（concurrent connection commissioning），即使切换到运行态网络后，MAC 扩展地址也**禁止**更改。对于非并发连接配网（non-concurrent connection commissioning），在配网连接关闭后，MAC 扩展地址**可以**更改。

注意，Matter 配网不使用 Thread Joiner ID 这一概念（Thread Joiner ID 是从节点 EUI-64 派生出来的固定标识符，供 Thread Commissioner 进行匹配）。Matter 配网方在上层完成匹配。这样避免了暴露该固定标识符。

---

#### 4.23.2.3. Joiner Router 选择（Joiner Router Selection）

待配网设备发送 `Discovery Request`（Thread 规范第 8.4.4.1.1.1 节），其中 IEEE 802.15.4 MAC 头部中的目的 `PAN ID`（Destination PAN ID）设为广播 `PAN ID`（`0xFFFF`），源 `PAN ID`（Source PAN ID）设为一个新随机生成的值。在此上下文中**禁止**使用特定的目的 `PAN ID`。`Discovery Request` **必须**省略 `Discovery Request TLVs`。

在处理 `Discovery Response`（Thread 规范第 8.4.4.1.1.2 节）时，待配网设备**必须**仅尝试在允许加入（allow joining）的网络上进行广播通告。待配网设备**必须**按以下优先级顺序尝试加入 `Discovery Response` 中的 `Steering Data` 相匹配的网络：

1. 入网引导载荷中的 12 比特鉴别码；
2. 鉴别码的高 4 比特（用于配网方使用手动配对码 Manual Pairing Code 的情况）；
3. 允许所有 Joiner 加入（all joiners are permitted to join）。

鉴别码到布隆过滤器的映射见第 4.23.1.1 节“Thread Commissioning Protocol Steering Data”。

当完整的 12 比特鉴别码与 Commissioner Dataset 中的布隆过滤器匹配且该布隆过滤器未全设为 1 时，待配网设备**必须**在 Joiner Router 上保持暂定加入（provisionally joined）状态不少于 3 分钟。

当仅 4 比特鉴别码与 Commissioner Dataset 中的布隆过滤器匹配且该布隆过滤器未全设为 1 时，待配网设备**必须**在 Joiner Router 上保持暂定加入状态不少于 30 秒。

当 Commissioner Dataset 中的布隆过滤器全设为 1 时，待配网设备**必须**在 Joiner Router 上保持暂定加入状态不少于 3750 毫秒。

暂定加入超时后，待配网设备**必须**在监管域（regulatory domain）允许的所有信道上，通过在每个信道上至少发送两次 `Discovery Request` 来尝试发现 Thread 网络。鉴于 Thread 网络相对较低的频率捷变性，待配网设备**可以**建立一个包含活跃 Thread 网络信道的较短列表，并将后续的 `Discovery Request` 仅限制在这些信道上。

待配网设备**必须**持续尝试加入不同的候选 Thread 网络，时间不少于 15 分钟。

---

### 4.23.3. Matter 发现（Matter Discovery）

图 43（通过 Thread Commissioning Protocol 进行广播通告）展示了 Matter 发现的时序图。

---

#### 4.23.3.1. 来自待配网设备的广播通告（Advertisement from Commissionee）

选定 Joiner Router 后，待配网设备**必须**使用 DNS Announcement 使自身可被发现。待配网设备**必须**发送一条 Transaction ID 为 `0` 的非请求（unsolicited）DNS Query Response 消息。该消息**必须**包含第 4.3.1 节“Commissionable Node Discovery”中规定的信息。DNS Announcement **必须**遵循 Thread 配网协议施加的限制发送，即应发送至 Joiner Router 的链路本地地址（link-local address），且目的 UDP 端口为 `Discovery Response` 消息中指定的 `MJ`。不期望配网方对该消息作出响应。

> **译注**：原文后半句 `i.e., it shall be sent` 中 `shall` 为小写，此处按其说明性语义译为“即应发送至”。

发送 DNS Announcement 后，待配网设备**必须**等待入站配网消息（参见第 4.14.1 节“Passcode-Authenticated Session Establishment (PASE)”），等待时间不少于 5000 毫秒。如果在该时间窗口内配网会话未开始建立，设备**宜**重传 DNS Announcement。设备**宜**最多重传 3 次 DNS Announcement，重传间隔为 1250 毫秒。

如果在重传之后配网会话仍未开始建立，设备**宜**使用上一小节所述的流程尝试查找其他 Joiner Router。

> **注（NOTE）**
> 上述选定的超时和重传次数尚待进一步微调。选择 1250 毫秒间隔是为了与典型的网络发现重传模式保持一致。根据 Thread 规范，待配网设备将在每个信道上停留至少 300ms。

---

#### 4.23.3.2. 由配网方执行的发现（Discovery by Commissioner）

配网方接收封装在中继通知（`RLY_RX.ntf`）中的 DNS Announcement。如果 DNS Announcement 的内容符合配网方的意图，配网方**必须**继续建立安全会话。如果 DNS Announcement 的内容不符合配网方的意图，配网方**必须**忽略该 DNS Announcement，且**禁止**与该待配网设备发起配网。由于 DNS Announcement 是一条 Transaction ID 为 `0` 的非请求响应，配网方**禁止**向待配网设备发回任何 DNS 响应。

---

### 4.23.4. 消息成帧与安全会话建立（Message framing and secure session establishment）

图 44（消息交换示例：初始 PASE 消息）展示了通过 Thread Commissioning Protocol 传输的示例 Matter 消息的时序图与封装方式。

![图 44. 消息交换示例：初始 PASE 消息（Example message exchange: initial PASE messages）](figures/figure-044.png)

从待配网设备的角度看，通过 Thread Commissioning Protocol 进行的消息成帧与通过 UDP/MRP 进行的消息成帧相同；这确保了该协议能够在现有 Thread 规范的约束内运行。每条出站消息**必须**调整大小，以便能装入 `RLY_RX.ntf` 消息的 `Joiner DTLS Encapsulation TLV` 中。待配网设备**必须**使用 MRP 状态机来提供可靠传递。

从配网方的角度看，每条消息都作为 CoAP 消息的载荷进行通信：它在 `RLY_RX.ntf` 消息中接收，并在 `RLY_TX.ntf` 消息中发送。相应的 CoAP 消息不以可靠方式传输；配网方**必须**在这些消息内部应用 MRP 协议以提供可靠传递。每条出站消息**必须**小于 `TBD` 字节，以便能装入 `RLY_TX.ntf` 消息的 `Joiner DTLS Encapsulation TLV` 中。

> **译注**：原文此处确为占位符 `TBD`（`less than TBD bytes`），表示该字节上限在 Matter 1.6.1 规范中尚未确定。

---

#### 4.23.4.1. 地址与端口分配（Address and Port Assignments）

Thread 配网协议为 Thread Joiner 提供一个链路本地地址，并使其能够向 Joiner Router 的链路本地地址发送 UDP 数据包，目的端口为 `DiscoveryResponse` 中通告的 `Commissioner UDP Port TLV`。因此，待配网设备**禁止**能够执行任何配网方发现。

待配网设备**必须**在其选择于 DNS Announcement 中广播通告的 UDP 端口上接收传入消息，如图 43（通过 Thread Commissioning Protocol 进行广播通告）及第 4.3.1 节“Commissionable Node Discovery”中所述。

在 Matter 发现阶段之后，配网方**必须**通过在出站 `RLY_TX.ntf` 消息中适当设置 `Joiner UDP Port TLV` 的值，将出站消息寻址到待配网设备所指示的端口。
