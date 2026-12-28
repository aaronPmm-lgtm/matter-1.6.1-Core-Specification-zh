# 第 14 章 传输层安全（Transport Layer Security）

## 14.1. 引言（Introduction）

传输层安全（Transport Layer Security，`TLS`）是一种用于在计算机网络上保障数据传输安全的密码学协议，广泛用于确保数据的隐私保护、完整性与真实性。Matter `TLS` 兼容性旨在为应用层提供一种机制，使其能够使用 `TLS` 与 Matter `Fabric` 外部的设备或服务端进行安全通信。

由于 `TLS` 采用数字证书来认证服务端与客户端双方的身份，本章讨论如何为节点（Node）配置 `X.509` 数字证书，以及如何为节点配置促成 `TLS` 通信所需的其他 `TLS` 端点信息。

节点**可以**（MAY）选择在其他非 Matter 上下文中使用 `TLS`。因此，在本章中，凡提及支持或使用 `TLS` 的节点，以及为管理 `TLS` 连接而定义的各种机制，仅适用于依赖 `TLS` 的 Matter 特性中对 `TLS` 的使用。

## 14.2. 通用约定（Common Conventions）

本章使用以下约定。

### 14.2.1. 传输层安全（Transport Layer Security (TLS)）

支持 `TLS` 的节点**必须**（SHALL）实现 `1.3` 版本（如 [RFC8446] 所定义）或更高版本，且**不得**（SHALL NOT）支持任何更早版本。Matter 对 `TLS` 的使用**必须**（SHALL）仅支持提供完全前向安全性（Perfect Forward Security）的密钥交换/密码套件。

> **译注**：原文写作 `Perfect Forward Security`（密码学中常见术语亦作 Perfect Forward Secrecy，完全前向保密性）。

由于 Matter `TLS` 连接本质上用于连接 Matter `Fabric` 外部的服务，因此 `TLS` 连接**可以**（MAY）使用 `IPv4` 传输。实现与 Matter 关联的 `TLS` 服务的生态系统**宜**（SHOULD）确保其 `TLS` 服务同时具备 `IPv6` 和 `IPv4` 连通性。

### 14.2.2. `TLS` 证书（TLS Certificates）

本章使用的 `TLS` 证书**必须**（SHALL）基于符合 [RFC5280] 定义的 `X.509v3` 证书。本章使用的 `TLS` 证书**必须**（SHALL）采用 X.690 所定义的区分编码规则（Distinguished Encoding Rules，`DER`）格式进行编码。

#### 14.2.2.1. `X.509` 证书指纹（X.509 Certificate Fingerprint）

`X.509` 证书指纹通过对 `X.509` 证书的二进制数据应用密码学哈希函数生成，以便于比对和验证。本章使用的 `X.509` 证书指纹**必须**（SHALL）采用 [RFC6234] 所定义的 `SHA-256` 哈希算法，基于证书的 `DER`（二进制）编码格式进行计算。

#### 14.2.2.2. 证书颁发机构（Certificate Authority (CA)）

证书颁发机构（`CA`）是签发数字证书的可信实体。这些数字证书用于公钥基础设施（`PKI`）中，以促成安全通信。

#### 14.2.2.3. `TLS` 根 `CA` 证书（TLS Root CA Certificate (TLSRCAC)）

`TLS` 根 `CA` 证书（`TLSRCAC`）是一种特殊类型的数字证书，在公钥基础设施（`PKI`）中起着基础性作用。它是证书链层级结构中最顶层的证书，拥有最高级别的信任度。`TLS` 客户端在握手过程中使用 [RFC4158] 所描述的“信任链（Chain of Trust）”，借助 `TLSRCAC` 来认证服务端。

#### 14.2.2.4. `TLS` 客户端证书（TLS Client Certificate）

`TLS` 客户端证书是一种在 `TLS` 握手期间用于认证客户端的数字证书。在 `TLS` 中使用客户端证书的方法参见 [RFC8446]（或更高版本）。

#### 14.2.2.5. 证书签名请求（Certificate Signing Request (CSR)）

实体使用证书签名请求（`CSR`）向 `CA` 请求为其签发数字证书。`CSR` 包含该实体的公钥信息，且**可以**（MAY）包含其他相关信息。本章中的所有 `CSR` **必须**（SHALL）按照 `PKCS #10` [RFC2986] 中的格式与规程创建。

### 14.2.3. `TLS` 端点（TLS Endpoint）

`TLS` 端点是指可按 [RFC8446]（或更高版本）定义建立 `TLS` 通信的特定网络地址或主机名，因此代表了从节点到另一台设备的潜在连接。`TLS` 端点既可以是 `TLS` 客户端（即发起连接的 `TLS` 端点），也可以是 `TLS` 服务端（即为 `TLS` 客户端请求提供服务的 `TLS` 端点）。在本章中，假定节点作为 `TLS` 客户端，而 `TLS` 服务端是节点希望连接的某个其他 `TLS` 端点。

在本章语境下，`TLS` 端点用于指代 `TLS` 主机名（TLS Hostname）与 `TLS` 端口号（TLS Port Number）以及若干其他细节的组合，用来表示一个 `TLS` 服务端。

`TLS` 端点由 `TLS Client Management` 集群（TLS Client Management Cluster）进行管理。

#### 14.2.3.1. `TLS` 主机名（TLS Hostname）

`TLS` 主机名**必须**（SHALL）是域名或 `IP` 地址。对于基于云端的 `TLS` 服务端，这**可以**（MAY）是公开可解析的 `DNS` 名称。对于位于同一广播域上的本地 `TLS` 服务端或本地可达的 `IP` 地址，这**可以**（MAY）是基于多播 `DNS` 的 `.local` 名称，或其他可解析的私有名称。

#### 14.2.3.2. `TLS` 端口号（TLS Port Number）

`TLS` 端口号是指专用于 `TLS` 连接的网络端口。如果省略端口号，则**必须**（SHALL）假定其值为 `443`。

### 14.2.4. `TLS` 连接（TLS Connection）

`TLS` 连接定义为两个 `TLS` 端点之间的连接，其中一方作为 `TLS` 客户端侧，另一方作为 `TLS` 服务端侧。所有 `TLS` 连接的建立与使用均采用 [RFC8446]（或更高版本）中定义的标准规程。`TLS` 客户端连接定义为节点作为 `TLS` 客户端侧的 `TLS` 连接。

使用本章中的集群和命令时，**必须**（SHALL）仅允许 `TLS` 客户端连接。

## 14.3. 描述（Description）

`TLS` 兼容性将通过以下特性启用。

### 14.3.1. `TLS` 证书管理（TLS Certificate Management）

该集群允许配置供 `TLS` 协议实现使用的 `X.509` 根证书，以及创建和管理 `X.509` 客户端证书。

希望将 `TLS` 作为 Matter 一部分使用的节点**必须**（SHALL）支持 `TLS Certificate Management` 集群。

由于标准 Web `PKI` 与 `TLS` 策略会对证书链中的所有 `X.509` 证书执行时间和日期验证，因此支持 `TLS Certificate Management` 的节点**必须**（SHALL）支持时间同步集群（Time Synchronization Cluster），并启用 `NTPClient` 或 `TimeSyncClient` 特性之一。有关时间信息如何设置和更新的更多详情，请参阅第 11.17.11 节“配网时的时间同步（Time Synchronization at Commissioning）”与第 11.17.12 节“运行期间的时间同步（Time Synchronization during operation）”。

#### 14.3.1.1. `TLS` 根 `CA` 证书管理（TLS Root CA Certificate Management）

对服务端进行认证可确保客户端连接到正确的服务端而非冒充者。`TLS` 在握手过程中使用根 `CA` 证书来认证服务端。

希望提供根 `CA` 证书管理功能的节点**必须**（SHALL）支持 `TLS Certificate Management` 集群。此外，节点**必须**（SHALL）提供以下内容。

**证书颁发机构 ID（Certificate Authority ID (CAID)）**

证书颁发机构 ID（`CAID`）用于唯一标识节点上与某个 `Fabric` 关联的已配置 `TLSRCAC`。

节点**必须**（SHALL）提供一种机制，使得 `CAID` 可用于获取、更新或移除与该 `CAID` 关联的 `TLSRCAC`（请参阅 `TLS Certificate Management` 命令）。

#### 14.3.1.2. `TLS` 客户端证书管理（TLS Client Certificate Management）

某些 `TLS` 服务端**可以**（MAY）选择实现客户端证书认证。为方便实现这一点，节点**可以**（MAY）选择配置与某个 `Fabric` 关联的客户端证书详情（`TLSClientCertificateDetailStruct`），以供 `TLS` 通信使用。客户端证书详情（`CCD`）用于指代在客户端认证期间完成 `TLS` 握手所需的客户端证书、私钥和中间证书链的组合。

希望提供客户端证书管理功能的节点**必须**（SHALL）支持 `TLS Certificate Management` 集群。

**客户端证书详情 ID（Client Certificate Details ID (CCDID)）**

客户端证书详情 ID（`CCDID`）用于唯一标识节点上与某个 `Fabric` 关联的客户端证书详情。

对于特定的 `CCDID`，节点**必须**（SHALL）仅存储一份客户端证书详情。节点**必须**（SHALL）提供一种机制，使得 `CCDID` 可用于检索、更新或移除与该 `CCDID` 关联的 `CCD`（请参阅 `TLS Client Management` 命令）。

> **译注**：原文此处写作 `(see TLS Client Management Commands)`，但实际上检索、更新或移除 `CCD` 的命令（`FindClientCertificate`、`ProvisionClientCertificate`、`RemoveClientCertificate`）定义于第 14.4.6 节 `TLS Certificate Management` 集群命令中，而非 `TLS Client Management` 集群。

**`TLS` 客户端证书签名请求（CSR）规程（TLS Client Certificate Signing Request (CSR) Procedure）**

`TLS` 客户端证书可以通过 `ClientCSR` 和 `ClientCSRResponse` 命令进行生成、安装和轮换。

`TLS` 客户端证书签发过程使用新鲜性校验：除了 `X.509` 证书签名请求内部返回的签名之外，还要求客户端发送一个必须被签名的随机数（Nonce）值。

**`TLS` 客户端 `CSR` 生成、验证与配置流程（TLS Client CSR Generation, Validation, and Provisioning process）**

1. 客户端**必须**（SHALL）使用 `Crypto_DRBG()` 生成一个 32 字节的随机随机数（Nonce）。
2. 客户端**必须**（SHALL）向节点发送该随机数，并使用 `ClientCSR` 命令请求 `CSR`。如果执行轮换，则**必须**（SHALL）提供现有的 `CCDID`。
3. 客户端**必须**（SHALL）按照 `PKCS #10` [RFC2986] 中对 `CSR` 签名的定义，验证 `ClientCSRResponse` 中 `CSR` 字段的 `PKCS #10` [RFC2986] 内部签名。
4. 客户端**必须**（SHALL）使用其在对应 `ClientCSR` 命令中提供的随机数（Nonce）值，验证 `ClientCSRResponse` 中的 `NonceSignature` 字段是否有效。
5. 客户端**必须**（SHALL）验证用于 `NonceSignature` 的公钥与 `CSR` 字段的 `PKCS #10` [RFC2986] 内部签名所用的是同一个公钥。
6. 客户端执行本规范未涵盖的规程，基于返回的 `CSR` 字段创建并签署一份 `TLS` 客户端证书。
7. 客户端**必须**（SHALL）使用 `ClientCSRResponse` 中返回的 `CCDID` 值，通过 `ProvisionClientCertificate` 命令将生成的 `TLS` 客户端证书及任何中间证书链配置到节点（`NODE`）中。

> **译注**：原文第 7 步写作全大写的 `NODE`，按语义即指节点（Node）。

### 14.3.2. `TLS` 客户端管理（TLS Client Management）

具有使用 `TLS` 客户端连接的应用集群或实用集群的节点**必须**（SHALL）支持以下内容：

1. `TLS Client Management` 集群
2. `TLS Certificate Management` 集群
3. `Time Synchronization` 集群

此举旨在允许在节点上配置足够的信息，以促成后续的 `TLS` 客户端连接并验证这些连接中由服务端出示的证书。

#### 14.3.2.1. `TLS` 端点（TLS Endpoints）

`TLS` 端点**必须**（SHALL）使用 `ProvisionEndpoint` 命令进行配置，并在不再需要时使用 `RemoveEndpoint` 命令移除。此外，节点**必须**（SHALL）提供以下内容：

> **译注**：原文在此处“In addition, Nodes SHALL provide the following:”后未列出任何条目，直接进入了第 14.3.3 节。

### 14.3.3. `TLS` 最低要求（TLS Minimum Requirements）

本节描述支持各个 `TLS` 集群时的最低要求。

#### 14.3.3.1. `TLS` 证书的最低存储要求（Minimum storage for TLS Certificates）

节点**必须**（SHALL）为节点上每个 `Fabric` 提供至少可存储 `5` 张根证书的空间。某些设备类型**可以**（MAY）选择提高此最低要求。

节点**必须**（SHALL）为节点上每个 `Fabric` 提供至少可存储 `2` 份客户端证书详情的空间。某些设备类型**可以**（MAY）选择提高此最低要求。

#### 14.3.3.2. `TLS` 端点的最低存储要求（Minimum storage for TLS Endpoints）

节点**必须**（SHALL）为每个 `Fabric` 提供至少可配置 `2` 个 `TLS` 端点的存储空间。某些设备类型**可以**（MAY）选择提高此最低要求。此外，节点**必须**（SHALL）能够使用已配置的 `TLS` 端点为每个 `Fabric` 至少维持 `2` 个并发 `TLS` 客户端连接。

## 14.4. `TLS` 证书管理集群（TLS Certificate Management Cluster）

本集群用于在节点上管理 `TLS` `CA` 根证书与客户端证书，随后这些证书被其他集群用来配置和管理其对 `TLS` 的使用。

为精简测试矩阵，本集群中的命令统一使用大消息（Large Message）限定符，即使某些命令本身并不需要它。

当设备类型要求时，本集群**必须**（SHALL）存在于根节点端点上；其他情况下**可以**（MAY）存在于该端点上；且**不得**（SHALL NOT）存在于任何节点的任何其他端点上。

### 14.4.1. 修订历史（Revision History）

全局 `ClusterRevision` 属性值**必须**（SHALL）为下表中的最高修订号。

| Revision | Description |
| --- | --- |
| 1 | 初始发布（Initial Release） |

### 14.4.2. 分类（Classification）

| Hierarchy | Role | Scope | PICS Code |
| --- | --- | --- | --- |
| Base | Utility | Node | `TLSCERT` |

### 14.4.3. 集群 ID（Cluster ID）

| ID | Name |
| --- | --- |
| `0x0801` | `TLS Certificate Management` |

### 14.4.4. 数据类型（Data Types）

#### 14.4.4.1. `TLSCAID` 类型（TLSCAID Type）

此数据类型派生自 `uint16`，表示已配置的证书颁发机构证书，有效值为 `0` 到 `65534`。该值**宜**（SHOULD）从 `0` 开始，并在节点每次配置新分配时单调递增 `1`。超过 `65534` 后递增的值**宜**（SHOULD）回绕至 `0`。节点**必须**（SHALL）验证新值与该类型的任何其他值均不匹配。如果发现匹配项，则**必须**（SHALL）更改该值，直到找到唯一值。

#### 14.4.4.2. `TLSCCDID` 类型（TLSCCDID Type）

此数据类型派生自 `uint16`，表示已配置的客户端证书，有效值为 `0` 到 `65534`。该值**宜**（SHOULD）从 `0` 开始，并在节点每次配置新分配时单调递增 `1`。超过 `65534` 后递增的值**宜**（SHOULD）回绕至 `0`。节点**必须**（SHALL）验证新值与该类型的任何其他值均不匹配。如果发现匹配项，则**必须**（SHALL）更改该值，直到找到唯一值。

#### 14.4.4.3. `TLSCertStruct` 类型（TLSCertStruct Type）

此结构体对 `TLSCAID` 与关联根证书之间的映射进行编码。

**访问修饰符（Access Modifier）**：`Fabric Scoped`

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `0` | `CAID` | `TLSCAID` | `0 to 65534` | | | | `M` |
| `1` | `Certificate` | `octstr` | `max 3000` | | | | `O` |

**`CAID` 字段（CAID Field）**

此字段**必须**（SHALL）为表示唯一证书颁发机构 ID 的 `TLSCAID`。

**`Certificate` 字段（Certificate Field）**

此字段**必须**（SHALL）为一个八位字节串，表示采用 `DER` 编码的证书。

当此字段存在且通过支持大消息（Large Message）的传输进行读取时，**必须**（SHALL）包含该字段。当此字段存在且通过不支持大消息的传输进行读取时，**不得**（SHALL NOT）包含该字段。要获取证书的完整详情，请使用 `FindRootCertificate` 命令。

#### 14.4.4.4. `TLSClientCertificateDetailStruct` 类型（TLSClientCertificateDetailStruct Type）

此结构体对 `TLS` 客户端证书及对应的 `ICAC` 链进行编码。

**访问修饰符（Access Modifier）**：`Fabric Scoped`

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `0` | `CCDID` | `TLSCCDID` | `0 to 65534` | | | | `M` |
| `1` | `ClientCertificate` | `octstr` | `max 3000` | `X` | | | `O` |
| `2` | `IntermediateCertificates` | `list[octstr]` | `max 10 [max 3000]` | | | | `O` |

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为表示唯一客户端证书 ID 的 `TLSCCDID`。

**`ClientCertificate` 字段（ClientCertificate Field）**

此字段**必须**（SHALL）为一个八位字节串，表示采用 `DER` 编码的 `TLS` 客户端证书。

当此字段存在且通过支持大消息（Large Message）的传输进行读取时，**必须**（SHALL）包含该字段。当此字段存在、为非 `NULL` 且通过不支持大消息的传输进行读取时，**不得**（SHALL NOT）包含该字段。要获取证书的完整详情，请使用 `FindClientCertificate` 命令。

值为 `NULL` 表示 `TLS` 客户端证书签名请求（`CSR`）规程尚未完成。

**`IntermediateCertificates` 字段（IntermediateCertificates Field）**

此字段**必须**（SHALL）为一个八位字节串列表，表示一个或多个 `ICAC`（同样采用 `DER` 编码），这些 `ICAC` 构成一条直至但不包括 `TLSRCAC` 的证书链。

当此字段存在且通过支持大消息（Large Message）的传输进行读取时，**必须**（SHALL）包含该字段。当此字段存在、非空且通过不支持大消息的传输进行读取时，**不得**（SHALL NOT）包含该字段。要获取证书的完整详情，请使用 `FindClientCertificate` 命令。

值为空表示 `TLS` 服务端验证 `ClientCertificate` 时不需要中间证书。

### 14.4.5. 属性（Attributes）

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `0x0000` | `MaxRootCertificates` | `uint8` | `5 to 254` | `F` | | `RV` | `M` |
| `0x0001` | `ProvisionedRootCertificates` | `list[TLSCertStruct]` | `max MaxRootCertificates` | `N` | | `RVS` | `M` |
| `0x0002` | `MaxClientCertificates` | `uint8` | `2 to 254` | `F` | | `RV` | `M` |
| `0x0003` | `ProvisionedClientCertificates` | `list[TLSClientCertificateDetailStruct]` | `max MaxClientCertificates` | `N` | | `RVS` | `M` |

#### 14.4.5.1. `MaxRootCertificates` 属性（MaxRootCertificates Attribute）

此属性**必须**（SHALL）包含此节点上每个 `Fabric` 可安装的 `TLSRCAC` 最大数量。

#### 14.4.5.2. `ProvisionedRootCertificates` 属性（ProvisionedRootCertificates Attribute）

此属性**必须**（SHALL）为当前安装在此节点上的所有已配置 `TLSCertStruct` 的列表。当通过不支持大消息（Large Message）的传输读取此属性时，**不得**（SHALL NOT）包含 `Certificate` 字段。要获取证书的完整详情，请使用 `FindRootCertificate` 命令。

#### 14.4.5.3. `MaxClientCertificates` 属性（MaxClientCertificates Attribute）

此属性**必须**（SHALL）包含此节点上每个 `Fabric` 可安装的客户端证书最大数量。

#### 14.4.5.4. `ProvisionedClientCertificates` 属性（ProvisionedClientCertificates Attribute）

此属性**必须**（SHALL）为当前安装在此节点上的所有已配置 `TLSCCDID` 的列表。当通过不支持大消息（Large Message）的传输读取此属性时，**不得**（SHALL NOT）包含 `ClientCertificate` 和 `IntermediateCertificates` 字段。要获取客户端证书的完整详情，请使用 `FindClientCertificate` 命令。

> **译注**：原文此处写作 `TLSCCDID`，但第 14.4.5 节属性表中该属性的类型实际定义为 `list[TLSClientCertificateDetailStruct]`，且下文提及 `ClientCertificate` 与 `IntermediateCertificates` 字段亦对应 `TLSClientCertificateDetailStruct`。

### 14.4.6. 命令（Commands）

| ID | Name | Direction | Response | Access | Quality | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0x00` | `ProvisionRootCertificate` | `client ⇒ server` | `ProvisionRootCertificateResponse` | `AF` | `L` | `M` |
| `0x01` | `ProvisionRootCertificateResponse` | `client ⇐ server` | `N` | | `L` | `M` |
| `0x02` | `FindRootCertificate` | `client ⇒ server` | `FindRootCertificateResponse` | `OF` | `L` | `M` |
| `0x03` | `FindRootCertificateResponse` | `client ⇐ server` | `N` | | `L` | `M` |
| `0x04` | `LookupRootCertificate` | `client ⇒ server` | `LookupRootCertificateResponse` | `OF` | `L` | `M` |
| `0x05` | `LookupRootCertificateResponse` | `client ⇐ server` | `N` | | `L` | `M` |
| `0x06` | `RemoveRootCertificate` | `client ⇒ server` | `Y` | `AF` | `L` | `M` |
| `0x07` | `ClientCSR` | `client ⇒ server` | `ClientCSRResponse` | `AF` | `L` | `M` |
| `0x08` | `ClientCSRResponse` | `client ⇐ server` | `N` | | `L` | `M` |
| `0x09` | `ProvisionClientCertificate` | `client ⇒ server` | `Y` | `AF` | `L` | `M` |
| `0x0A` | `FindClientCertificate` | `client ⇒ server` | `FindClientCertificateResponse` | `OF` | `L` | `M` |
| `0x0B` | `FindClientCertificateResponse` | `client ⇐ server` | `N` | | `L` | `M` |
| `0x0C` | `LookupClientCertificate` | `client ⇒ server` | `LookupClientCertificateResponse` | `OF` | `L` | `M` |
| `0x0D` | `LookupClientCertificateResponse` | `client ⇐ server` | `N` | | `L` | `M` |
| `0x0E` | `RemoveClientCertificate` | `client ⇒ server` | `Y` | `AF` | `L` | `M` |

#### 14.4.6.1. `ProvisionRootCertificate` 命令（ProvisionRootCertificate Command）

此命令**必须**（SHALL）根据 `CAID` 字段的内容，配置新提供的证书或轮换现有证书。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `Certificate` | `octstr` | `max 3000` | | | `M` |
| `1` | `CAID` | `TLSCAID` | `all` | `X` | | `M` |

**`Certificate` 字段（Certificate Field）**

此字段**必须**（SHALL）为一个八位字节串，表示采用 `DER` 编码的证书。

**`CAID` 字段（CAID Field）**

此字段**必须**（SHALL）为表示唯一证书颁发机构 ID 的 `TLSCAID`。`null` 表示请求添加新证书，非 `null` 表示允许更新/轮换现有证书。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果时间同步集群（Time Synchronization Cluster）的 `UTCTime` 属性为 `null`：
  - 使用状态码 `INVALID_IN_STATE` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入的 `Certificate` 是无效的 `TLS` 证书：
  - 使用状态码 `DYNAMIC_CONSTRAINT_ERROR` 使该命令失败，并结束处理，不产生其他副作用。
- 如果在 `ProvisionedRootCertificates` 中找到与 `Certificate` 相关的现有条目，且该条目同时具有匹配的指纹（Fingerprint）和与访问 `Fabric` 相匹配的关联 `Fabric`：
  - 使用状态码 `ALREADY_EXISTS` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入的 `CAID` 为 `null`：
  - 如果 `ProvisionedRootCertificates` 列表中关联 `Fabric` 与访问 `Fabric` 相匹配的条目数量等于 `MaxRootCertificates` 的值：
    - 使用状态码 `RESOURCE_EXHAUSTED` 使该命令失败，并结束处理，不产生其他副作用。
  - 生成一个新的 `TLSCAID`。
  - 创建并填充一个关联到访问 `Fabric` 的 `TLSCertStruct`，包含生成的 `TLSCAID` 与传入的 `Certificate` 字段。
  - 将生成的 `TLSCertStruct` 添加到 `ProvisionedRootCertificates` 列表中。
- 否则，如果传入的 `CAID` 不为 `null`：
  - 如果在 `ProvisionedRootCertificates` 列表中未找到与传入 `CAID` 匹配的条目：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 如果该条目的关联 `Fabric` 不等于访问 `Fabric`：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 使用传入的 `Certificate` 字段更新该条目的 `Certificate` 字段（原文重复写作 `Certificate Field field`）。
- 在对应的 `ProvisionRootCertificateResponse` 命令中将该 `TLSCAID` 作为 `CAID` 字段返回。

注：使用此命令进行证书轮换时，更新后的证书将仅用于在此调用之后建立的新的底层 `TLS` 连接。

#### 14.4.6.2. `ProvisionRootCertificateResponse` 命令（ProvisionRootCertificateResponse Command）

此命令**必须**（SHALL）作为对 `ProvisionRootCertificate` 命令的响应而生成。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CAID` | `TLSCAID` | `0 to 65534` | | | `M` |

**`CAID` 字段（CAID Field）**

此字段**必须**（SHALL）为表示唯一证书颁发机构 ID 的 `TLSCAID`。

#### 14.4.6.3. `FindRootCertificate` 命令（FindRootCertificate Command）

此命令**必须**（SHALL）根据 `CAID` 字段的内容，返回指定的 `TLS` 根证书，或返回访问 `Fabric` 的所有已配置 `TLS` 根证书。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CAID` | `TLSCAID` | `all` | `X` | | `M` |

**`CAID` 字段（CAID Field）**

此字段**必须**（SHALL）为一个 `TLSCAID`，表示要返回的唯一证书颁发机构 ID；若为 `null`，则返回所有已配置的根证书。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedRootCertificates` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入的 `CAID` 为 `null`：
  - 创建一个空的 `TLSCertStruct` 列表。
  - 对于 `ProvisionedRootCertificates` 中的每个条目：
    - 如果该条目的关联 `Fabric` 与访问 `Fabric` 相匹配：
      - 将该 `CAID` 对应的已填充 `TLSCertStruct` 条目添加到结果列表中。
  - 如果结果列表没有条目：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 否则，如果传入的 `CAID` 不为 `null`：
  - 如果 `ProvisionedRootCertificates` 列表中没有 `CAID` 字段与传入 `CAID` 匹配的条目：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 如果该条目 `TLSCertStruct` 的关联 `Fabric` 不等于访问 `Fabric`：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 创建一个包含单个 `TLSCertStruct` 的列表，并使用该条目的值进行填充。
- 在对应的 `FindRootCertificateResponse` 命令中返回该结果列表。

#### 14.4.6.4. `FindRootCertificateResponse` 命令（FindRootCertificateResponse Command）

此命令**必须**（SHALL）作为对 `FindRootCertificate` 命令的响应而生成。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CertificateDetails` | `list[TLSCertStruct]` | `1 to MaxRootCertificates` | | | `M` |

**`CertificateDetails` 字段（CertificateDetails Field）**

此字段**必须**（SHALL）为至少包含一个 `TLSCertStruct` 的 `TLSCertStruct` 列表。

#### 14.4.6.5. `LookupRootCertificate` 命令（LookupRootCertificate Command）

此命令**必须**（SHALL）返回所传入指纹对应的 `CAID`。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `Fingerprint` | `octstr` | `max 64` | | | `M` |

> **译注**：尽管第 14.2.2.1 节规定本章使用的 `X.509` 证书指纹采用 `SHA-256`（摘要长度为 32 字节），但此命令与第 14.4.6.13 节 `LookupClientCertificate` 中 `Fingerprint` 字段的约束均为 `max 64`。

**`Fingerprint` 字段（Fingerprint Field）**

此字段**必须**（SHALL）为一个表示证书指纹的八位字节串。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedRootCertificates` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedRootCertificates` 列表中没有具有匹配 `Fingerprint` 的条目，或者该条目的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 在对应的 `LookupRootCertificateResponse` 命令中返回该条目的 `CAID`。

#### 14.4.6.6. `LookupRootCertificateResponse` 命令（LookupRootCertificateResponse Command）

此命令**必须**（SHALL）作为对 `LookupRootCertificate` 命令的响应而生成。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CAID` | `TLSCAID` | `0 to 65534` | | | `M` |

**`CAID` 字段（CAID Field）**

此字段**必须**（SHALL）为表示唯一证书颁发机构 ID 的 `TLSCAID`。

#### 14.4.6.7. `RemoveRootCertificate` 命令（RemoveRootCertificate Command）

生成此命令**必须**（SHALL）用于请求服务端移除配置到所提供证书颁发机构 ID 的证书。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CAID` | `TLSCAID` | `0 to 65534` | | | `M` |

**`CAID` 字段（CAID Field）**

此字段**必须**（SHALL）为表示唯一证书颁发机构 ID 的 `TLSCAID`。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedRootCertificates` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedRootCertificates` 列表中没有 `CAID` 字段与传入 `CAID` 匹配的条目：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果该条目 `TLSCertStruct` 的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入的 `CAID` 等于 `TLS Client Management` 集群中 `ProvisionedEndpoints` 列表内任意条目的 `CAID`：
  - 使用状态码 `INVALID_IN_STATE` 使该命令失败，并结束处理，不产生其他副作用。
- 从 `ProvisionedRootCertificates` 列表中移除传入 `CAID` 对应的条目。

#### 14.4.6.8. `ClientCSR` 命令（ClientCSR Command）

生成此命令**必须**（SHALL）用于请求节点为新的 `TLS` 密钥对生成证书签名请求，或使用现有的 `CCDID` 进行证书轮换。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `Nonce` | `octstr` | `32` | | | `M` |
| `1` | `CCDID` | `TLSCCDID` | `0 to 65534` | `X` | | `M` |

**`Nonce` 字段（Nonce Field）**

此字段**必须**（SHALL）为一个八位字节串，表示要由 `CSR` 中所用私钥签署的随机数（Nonce），生成的签名将在 `ClientCSRResponse` 的 `NonceSignature` 字段中返回。

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为表示唯一客户端证书详情 ID 的 `TLSCCDID`。若为 `NULL`，将生成新的密钥对和 `CCDID`。若为非 `NULL`，将使用该 `CCDID` 对应的现有密钥对。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果传入的 `CCDID` 为 `NULL`：
  - 如果 `ProvisionedClientCertificates` 列表中关联 `Fabric` 与访问 `Fabric` 相匹配的条目数量等于 `MaxClientCertificates` 的值：
    - 使用状态码 `RESOURCE_EXHAUSTED` 使该命令失败，并结束处理，不产生其他副作用。
  - 使用 `Crypto_GenerateKeypair` 生成新的密钥对。
  - 如果检测到与任何其他 `TLS` 密钥对或运行凭证（Operational credential）密钥对发生密钥碰撞：
    - 丢弃新的密钥对。
    - 使用状态码 `DYNAMIC_CONSTRAINT_ERROR` 使该命令失败，并结束处理，不产生其他副作用。
  - 生成一个新的 `TLSCCDID` 值。
  - 创建一个与访问 `Fabric` 关联的新 `TLSClientCertificateDetailStruct`。
  - 将 `CCDID` 字段设置为新创建的 `TLSCCDID` 值，并将密钥对与其关联。
  - 将 `ClientCertificate` 和 `IntermediateCertificates` 字段设置为 `NULL`。
  - 将该 `TLSClientCertificateDetailStruct` 添加到 `ProvisionedClientCertificates` 列表中。
- 否则，如果传入的 `CCDID` 不为 `NULL`：
  - 如果 `ProvisionedClientCertificates` 列表中没有 `CCDID` 与传入 `CCDID` 匹配的条目：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 如果该条目的关联 `Fabric` 不等于访问 `Fabric`：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 按照 `PKCS #10` [RFC2986] 中的格式与规程，使用该 `TLS` 密钥对生成一个 `tls_csr`，其中包含使用与 `CSR` 的 `subjectPublicKey` 字段公钥相对应的私钥生成的签名（参见 [RFC2986] 第 4.2 节）。`CSR` 的主体（subject）**可以**（MAY）为任意值，且设备**不宜**（SHOULD NOT）期望最终证书包含 `CSR` 的任何主体 `DN` 属性。
- 使用 `Crypto_Sign()` 计算传入 `Nonce` 的 `ec-signature`，并将结果编码为八位字节串存入 `tls_nonce_signature`。

```
tls_nonce_signature = Crypto_Sign(
        message = Nonce,
        privateKey = TLS Private Key
)
```

- 在对应的 `ClientCSRResponse` 命令中，将 `CCDID` 作为 `CCDID` 返回，将 `DER` 编码的 `tls_csr` 作为 `CSR` 返回，将 `tls_nonce_signature` 作为 `NonceSignature` 返回。

#### 14.4.6.9. `ClientCSRResponse` 命令（ClientCSRResponse Command）

此命令**必须**（SHALL）作为对 `ClientCSR` 命令的响应而生成。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CCDID` | `TLSCCDID` | `0 to 65534` | | | `M` |
| `1` | `CSR` | `octstr` | `max 3000` | | | `M` |
| `2` | `NonceSignature` | `octstr` | `max 128` | | | `M` |

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为表示唯一客户端证书详情 ID 的 `TLSCCDID`。

**`CSR` 字段（CSR Field）**

此字段**必须**（SHALL）为 `PKCS #10` [RFC2986] 格式证书签名请求的 `DER` 编码八位字节串。

**`NonceSignature` 字段（NonceSignature Field）**

此字段**必须**（SHALL）为对应 `ClientCSR` 命令中 `Nonce` 字段的 `ec-signature` 八位字节串。

#### 14.4.6.10. `ProvisionClientCertificate` 命令（ProvisionClientCertificate Command）

生成此命令**必须**（SHALL）用于请求节点配置新提供的客户端证书详情，或轮换现有客户端证书。

此命令通常在使用 `ClientCSR` 请求的 `CSR` 创建新客户端证书后，携带 `ClientCSRResponse` 返回的 `TLSCCDID` 调用。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CCDID` | `TLSCCDID` | `0 to 65534` | | | `M` |
| `1` | `ClientCertificate` | `octstr` | `max 3000` | | | `M` |
| `2` | `IntermediateCertificates` | `list[octstr]` | `0 to 10 [max 3000]` | | | `M` |

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为表示唯一客户端证书详情 ID 的 `TLSCCDID`。

**`ClientCertificate` 字段（ClientCertificate Field）**

此字段**必须**（SHALL）为一个八位字节串，表示采用 `DER` 编码的 `TLS` 客户端证书。

**`IntermediateCertificates` 字段（IntermediateCertificates Field）**

此字段**必须**（SHALL）为一个八位字节串列表，表示一个或多个 `ICAC`（同样采用 `DER` 编码），这些 `ICAC` 构成一条直至但不包括 `TLSRCAC` 的证书链。值为空表示不需要中间证书。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedClientCertificates` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedClientCertificates` 列表中已存在与传入 `ClientCertificate` 对应的条目，且该条目同时具有匹配的指纹（Fingerprint）和等于访问 `Fabric` 的关联 `Fabric`：
  - 使用状态码 `ALREADY_EXISTS` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedClientCertificates` 列表中没有 `CCDID` 与传入 `CCDID` 匹配的条目：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果该条目的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入的 `ClientCertificate` 或 `IntermediateCertificates` 中存在任何无效的 `TLS` 证书：
  - 使用状态码 `DYNAMIC_CONSTRAINT_ERROR` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入 `ClientCertificate` 的公钥与匹配条目的私钥不相对应：
  - 使用状态码 `DYNAMIC_CONSTRAINT_ERROR` 使该命令失败，并结束处理，不产生其他副作用。
- 将该条目的 `ClientCertificate` 和 `IntermediateCertificates` 字段更新为传入的 `ClientCertificate` 和 `IntermediateCertificates`。
- 返回 `SUCCESS`。

注：使用此命令进行客户端证书轮换时，只有在此操作处理完成后建立的新的底层 `TLS` 连接才会使用更新后的证书。

#### 14.4.6.11. `FindClientCertificate` 命令（FindClientCertificate Command）

此命令**必须**（SHALL）根据 `CCDID` 字段的内容，返回所传入 `CCDID` 对应的 `TLSClientCertificateDetailStruct`，或返回访问 `Fabric` 的所有 `TLS` 客户端证书。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CCDID` | `TLSCCDID` | `all` | `X` | | `M` |

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为表示唯一客户端证书详情 ID 的 `TLSCCDID`。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedClientCertificates` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入的 `CCDID` 为 `null`：
  - 创建一个 `TLSClientCertificateDetailStruct` 列表。
  - 对于 `ProvisionedClientCertificates` 中的每个条目：
    - 如果该条目的关联 `Fabric` 与访问 `Fabric` 相匹配：
      - 将所传入 `CCDID` 对应的已填充 `TLSClientCertificateDetailStruct` 条目添加到结果列表中。

        > **译注**：原文在 `If the passed in CCDID is null:` 分支的循环体中写作 `for the passed in CCDID`，疑为复制粘贴笔误，按上下文应指当前遍历到的该条目。

  - 如果结果列表没有条目：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 否则，如果传入的 `CCDID` 不为 `null`：
  - 如果 `ProvisionedClientCertificates` 列表中没有 `CCDID` 与传入 `CCDID` 匹配的条目：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 如果该条目的关联 `Fabric` 不等于访问 `Fabric`：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 创建一个包含单个 `TLSClientCertificateDetailStruct` 的列表，并使用所请求 `CCDID` 对应条目的值进行填充。
- 在对应的 `FindClientCertificateResponse` 命令中将该列表作为 `CertificateDetails` 字段返回。

注：如果返回列表中的某个条目具有空的 `ClientCertificate` 字段，表示已调用 `ClientCSR` 命令，但尚未调用对应的 `ProvisionClientCertificate`。

> **译注**：原文此处写作 `an empty ClientCertificate field`，但第 14.4.4.4 节与第 14.4.6.8 节定义尚未完成 `CSR` 规程时 `ClientCertificate` 字段值为 `NULL`（该字段具有 `X` 可空质量标记）。

#### 14.4.6.12. `FindClientCertificateResponse` 命令（FindClientCertificateResponse Command）

此命令**必须**（SHALL）作为对 `FindClientCertificate` 命令的响应而生成。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CertificateDetails` | `list[TLSClientCertificateDetailStruct]` | `1 to MaxClientCertificates` | | | `M` |

**`CertificateDetails` 字段（CertificateDetails Field）**

此字段**必须**（SHALL）为至少包含一个条目的 `TLSClientCertificateDetailStruct` 列表。

#### 14.4.6.13. `LookupClientCertificate` 命令（LookupClientCertificate Command）

此命令**必须**（SHALL）返回所传入 `Fingerprint` 对应的 `CCDID`。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `Fingerprint` | `octstr` | `max 64` | | | `M` |

**`Fingerprint` 字段（Fingerprint Field）**

此字段**必须**（SHALL）为一个表示证书指纹的八位字节串。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedClientCertificates` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedClientCertificates` 列表中没有 `Fingerprint` 与传入 `Fingerprint` 匹配的条目：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果该条目的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 在对应的 `LookupClientCertificateResponse` 命令中将匹配条目的 `CCDID` 字段作为 `CCDID` 字段返回。

#### 14.4.6.14. `LookupClientCertificateResponse` 命令（LookupClientCertificateResponse Command）

此命令**必须**（SHALL）作为对 `LookupClientCertificate` 命令的响应而生成。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CCDID` | `TLSCCDID` | `0 to 65534` | | | `M` |

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为表示唯一客户端证书详情 ID 的 `TLSCCDID`。

#### 14.4.6.15. `RemoveClientCertificate` 命令（RemoveClientCertificate Command）

此命令**必须**（SHALL）用于请求节点移除所提供 `CCDID` 对应的所有已存储信息。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `CCDID` | `TLSCCDID` | `0 to 65534` | | | `M` |

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为表示唯一客户端证书详情 ID 的 `TLSCCDID`。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedClientCertificates` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedClientCertificates` 列表中没有 `CCDID` 与传入 `CCDID` 匹配的条目：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果该条目的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入的 `CCDID` 等于 `TLS Client Management` 集群中 `ProvisionedEndpoints` 列表内任意条目的 `CCDID`：
  - 使用状态码 `INVALID_IN_STATE` 使该命令失败，并结束处理，不产生其他副作用。
- 从 `ProvisionedClientCertificates` 列表中移除传入 `CCDID` 对应的条目。
- 移除属于传入 `CCDID` 的 `TLS` 密钥对。

## 14.5. `TLS` 客户端管理集群（TLS Client Management Cluster）

本集群用于配置包含足够信息的 `TLS` 端点，以促成后续连接。

为精简测试矩阵，本集群中的命令统一使用大消息（Large Message）限定符，即使某些命令本身并不需要它。

当设备类型要求时，本集群**必须**（SHALL）存在于根节点端点上；其他情况下**可以**（MAY）存在于该端点上；且**不得**（SHALL NOT）存在于任何节点的任何其他端点上。

### 14.5.1. 修订历史（Revision History）

全局 `ClusterRevision` 属性值**必须**（SHALL）为下表中的最高修订号。

| Revision | Description |
| --- | --- |
| 1 | 初始发布（Initial Release） |

### 14.5.2. 分类（Classification）

| Hierarchy | Role | Scope | PICS Code |
| --- | --- | --- | --- |
| Base | Utility | Node | `TLSCLIENT` |

### 14.5.3. 集群 ID（Cluster ID）

| ID | Name |
| --- | --- |
| `0x0802` | `TLS Client Management` |

### 14.5.4. 数据类型（Data Types）

#### 14.5.4.1. `TLSEndpointID` 类型（TLSEndpointID Type）

此数据类型派生自 `uint16`，表示已配置的端点，有效值为 `0` 到 `65534`。该值**宜**（SHOULD）从 `0` 开始，并在节点每次配置新分配时单调递增 `1`。超过 `65534` 后递增的值**宜**（SHOULD）回绕至 `0`。节点**必须**（SHALL）验证新值与该类型的任何其他值均不匹配。如果发现匹配项，则**必须**（SHALL）更改该值，直到找到唯一值。

#### 14.5.4.2. `TLSEndpointStruct` 类型（TLSEndpointStruct Type）

此结构体对有关 `TLS` 端点的详情进行编码。

**访问修饰符（Access Modifier）**：`Fabric Scoped`

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `0` | `EndpointID` | `TLSEndpointID` | `0 to 65534` | | | | `M` |
| `1` | `Hostname` | `octstr` | `4 to 253` | | | | `M` |
| `2` | `Port` | `uint16` | `1 to 65535` | | | | `M` |
| `3` | `CAID` | `TLSCAID` | `0 to 65534` | | | | `M` |
| `4` | `CCDID` | `TLSCCDID` | `all` | `X` | | | `M` |
| `5` | `ReferenceCount` | `uint8` | `all` | | | | `M` |

**`EndpointID` 字段（EndpointID Field）**

此字段**必须**（SHALL）表示唯一的 `TLS` 端点 ID。

**`Hostname` 字段（Hostname Field）**

此字段**必须**（SHALL）表示一个 `TLS` 主机名。

**`Port` 字段（Port Field）**

此字段**必须**（SHALL）表示一个 `TLS` 端口号。

**`CAID` 字段（CAID Field）**

此字段**必须**（SHALL）为表示关联证书颁发机构 ID 的 `TLSCAID`。

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为表示关联客户端证书详情 ID 的 `TLSCCDID`。值为 `NULL` 表示该端点不使用客户端证书。

**`ReferenceCount` 字段（ReferenceCount Field）**

此字段**必须**（SHALL）指示当前使用此 `TLS` 端点的实体数量的引用计数。节点**必须**（SHALL）在运行时重新计算此字段以反映正确的值（例如，在重启后从持久化值恢复时）。

### 14.5.5. 状态码（Status Codes）

#### 14.5.5.1. `StatusCodeEnum` 类型（StatusCodeEnum Type）

此数据类型派生自 `enum8`。

| Value | Name | Summary |
| --- | --- | --- |
| `0x02` | `EndpointAlreadyInstalled` | 该端点已安装。 |
| `0x03` | `RootCertificateNotFound` | 该 `CAID` 不存在根证书。 |
| `0x04` | `ClientCertificateNotFound` | 该 `CCDID` 不存在客户端证书。 |
| `0x05` | `EndpointInUse` | 该端点正在使用中，无法移除。 |
| `0x06` | `InvalidTime` | 尚未进行时间同步。 |

### 14.5.6. 属性（Attributes）

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `0x0000` | `MaxProvisioned` | `uint8` | `5 to 254` | `F` | | `RV` | `M` |
| `0x0001` | `ProvisionedEndpoints` | `list[TLSEndpointStruct]` | `desc` | `N` | | `RVS` | `M` |

> **译注**：本表中 `MaxProvisioned` 的约束下限为 `5`（`5 to 254`），与第 14.3.3.2 节规定的最低存储要求（每个 `Fabric` 至少 `2` 个 `TLS` 端点）存在不一致。

#### 14.5.6.1. `MaxProvisioned` 属性（MaxProvisioned Attribute）

此属性**必须**（SHALL）指示此节点上每个 `Fabric` 可安装的 `TLSEndpoints` 最大数量。

#### 14.5.6.2. `ProvisionedEndpoints` 属性（ProvisionedEndpoints Attribute）

此属性**必须**（SHALL）指示此节点上当前已配置的 `TLS` 端点列表。读取时此列表的最大长度为 `MaxProvisioned` 的值。

### 14.5.7. 命令（Commands）

| ID | Name | Direction | Response | Access | Quality | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0x00` | `ProvisionEndpoint` | `client ⇒ server` | `ProvisionEndpointResponse` | `AF` | `L` | `M` |
| `0x01` | `ProvisionEndpointResponse` | `client ⇐ server` | `N` | | `L` | `M` |
| `0x02` | `FindEndpoint` | `client ⇒ server` | `FindEndpointResponse` | `OF` | `L` | `M` |
| `0x03` | `FindEndpointResponse` | `client ⇐ server` | `N` | | `L` | `M` |
| `0x04` | `RemoveEndpoint` | `client ⇒ server` | `N` | `AF` | `L` | `M` |

#### 14.5.7.1. `ProvisionEndpoint` 命令（ProvisionEndpoint Command）

此命令用于为所提供的 `Hostname` / `Port` 组合配置一个 `TLS` 端点。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0x00` | `Hostname` | `octstr` | `4 to 253` | | | `M` |
| `0x01` | `Port` | `uint16` | `1 to 65535` | | | `M` |
| `0x02` | `CAID` | `TLSCAID` | `0 to 65534` | | | `M` |
| `0x03` | `CCDID` | `TLSCCDID` | `all` | `X` | | `M` |
| `0x04` | `EndpointID` | `TLSEndpointID` | `all` | `X` | | `M` |

**`Hostname` 字段（Hostname Field）**

此字段**必须**（SHALL）表示一个 `TLS` 主机名。

**`Port` 字段（Port Field）**

此字段**必须**（SHALL）表示一个 `TLS` 端口号。

**`CAID` 字段（CAID Field）**

此字段**必须**（SHALL）为用于将 `TLSRCAC` 与此端点关联的 `TLSCAID`。

**`CCDID` 字段（CCDID Field）**

此字段**必须**（SHALL）为用于将客户端证书详情与此端点关联的 `TLSCCDID`。值为 `NULL` 表示不关联客户端证书。

**`EndpointID` 字段（EndpointID Field）**

此字段**必须**（SHALL）表示唯一的 `TLS` 端点。值为 `NULL` 时会创建新端点，非 `NULL` 值允许更新现有端点。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果时间同步集群（Time Synchronization Cluster）的 `UTCTime` 属性为 `null`：
  - 使用集群特定状态码 `InvalidTime` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedRootCertificates` 列表中不存在传入 `CAID` 对应的条目：
  - 使用集群特定状态码 `RootCertificateNotFound` 使该命令失败，并结束处理，不产生其他副作用。
- 如果该匹配条目的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用集群特定状态码 `RootCertificateNotFound` 使该命令失败，并结束处理，不产生其他副作用。
- 如果传入的 `CCDID` 不为 `NULL`，且 `ProvisionedClientCertificates` 列表中传入 `CCDID` 对应条目的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用集群特定状态码 `ClientCertificateNotFound` 使该命令失败，并结束处理，不产生其他副作用。

  > **译注**：原文此条未显式列出“当传入 `CCDID` 不为 `NULL` 且 `ProvisionedClientCertificates` 列表中完全不存在该 `CCDID` 条目”的分支（对比上方 `CAID` 检查明确分成了两步）；实现中同样应留意该情况。

- 如果传入的 `EndpointID` 为 `NULL`：
  - 如果 `ProvisionedEndpoints` 的长度等于 `MaxProvisioned` 的值：
    - 使用状态码 `RESOURCE_EXHAUSTED` 使该命令失败，并结束处理，不产生其他副作用。

    > **译注**：对比第 14.4.6.1 节与第 14.4.6.8 节，此处原文未显式限定仅统计关联 `Fabric` 等于访问 `Fabric` 的条目数量，但第 14.5.6.1 节定义 `MaxProvisioned` 为每个 `Fabric` 可安装的最大数量。

  - 如果 `ProvisionedEndpoints` 列表中已存在 `Hostname` / `Port` 组合相同且关联 `Fabric` 等于访问 `Fabric` 的条目：
    - 使用集群特定状态码 `EndpointAlreadyInstalled` 使该命令失败，并结束处理，不产生其他副作用。
  - 生成一个新的 `TLSEndpointID`。
  - 创建并填充一个关联到访问 `Fabric` 的 `TLSEndpointStruct`，包含传入的值。
  - 将 `EndpointID` 字段设置为新生成的 `TLSEndpointID`。
  - 将 `ReferenceCount` 字段设置为 `0`。
  - 将生成的 `TLSEndpointStruct` 添加到 `ProvisionedEndpoints` 列表中并存储结果。
- 否则，如果传入的 `EndpointID` 不为 `NULL`：
  - 如果 `ProvisionedEndpoints` 列表中未找到传入 `EndpointID` 对应的条目：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 如果该匹配条目的关联 `Fabric` 不等于访问 `Fabric`：
    - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
  - 如果 `ProvisionedEndpoints` 列表中存在另一个具有传入 `Hostname` / `Port` 组合且关联 `Fabric` 等于访问 `Fabric` 的条目：
    - 使用集群特定状态码 `EndpointAlreadyInstalled` 使该命令失败，并结束处理，不产生其他副作用。
  - 使用传入的值更新该匹配条目的各字段并存储结果。
- 在对应的 `ProvisionEndpointResponse` 命令中将该 `TLSEndpointID` 作为 `EndpointID` 字段返回。

**一般说明（General Notes）**

当节点向此 `TLS` 端点发起 `TLS` 连接时，**必须**（SHALL）使用由 `CAID` 表示的 `TLSRCAC` 来认证该 `TLS` 端点。

当节点发起具有非 `NULL` `CCDID` 的 `TLS` 连接时，**必须**（SHALL）在 `TLS` 握手的客户端认证过程中使用由 `CCDID` 表示的客户端证书详情。此外，当 `TLS` 端点上配置了 `CCDID` 时，如果该 `TLS` 服务端未要求对该连接进行 `TLS` 客户端认证，则节点**必须**（SHALL）使连接该 `TLS` 服务端失败。

#### 14.5.7.2. `ProvisionEndpointResponse` 命令（ProvisionEndpointResponse Command）

此命令用于报告 `ProvisionEndpoint` 命令的结果。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `EndpointID` | `TLSEndpointID` | `0 to 65534` | | | `M` |

**`EndpointID` 字段（EndpointID Field）**

此字段**必须**（SHALL）为由 `ProvisionEndpoint` 命令创建或更新的 `TLS` 端点 ID。

#### 14.5.7.3. `FindEndpoint` 命令（FindEndpoint Command）

此命令用于按 ID 查找 `TLS` 端点。

此命令**必须**（SHALL）返回传入 `EndpointID` 对应的 `TLSEndpointStruct`。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `EndpointID` | `TLSEndpointID` | `0 to 65534` | | | `M` |

**`EndpointID` 字段（EndpointID Field）**

此字段**必须**（SHALL）为待查找的 `TLS` 端点 ID。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedEndpoints` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedEndpoints` 列表中未找到传入 `EndpointID` 对应的匹配条目：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果该匹配条目的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 在对应的 `FindEndpointResponse` 命令中将该条目作为 `Endpoint` 字段返回。

#### 14.5.7.4. `FindEndpointResponse` 命令（FindEndpointResponse Command）

此命令用于报告 `FindEndpoint` 命令的结果。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `Endpoint` | `TLSEndpointStruct` | `0 to 65534` | | | `M` |

> **译注**：原文此表中 `Endpoint` 字段（类型为结构体 `TLSEndpointStruct`）的 `Constraint` 列写作 `0 to 65534`，疑为从 `EndpointID`（类型为 `TLSEndpointID`）复制粘贴时遗留的笔误。

**`Endpoint` 字段（Endpoint Field）**

此字段**必须**（SHALL）为包含所请求条目的 `TLSEndpointStruct`。

#### 14.5.7.5. `RemoveEndpoint` 命令（RemoveEndpoint Command）

此命令用于按 ID 移除 `TLS` 端点。

生成此命令**必须**（SHALL）用于请求节点移除任意 `TLS` 端点。

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `EndpointID` | `TLSEndpointID` | `0 to 65534` | | | `M` |

**`EndpointID` 字段（EndpointID Field）**

此字段**必须**（SHALL）表示要移除的 `TLS` 端点的唯一 `TLSEndpointID`。

**接收时的处理（Effect on Receipt）**

服务端收到此命令时，**必须**（SHALL）遵循以下流程：

- 如果 `ProvisionedEndpoints` 列表为空：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果 `ProvisionedEndpoints` 列表中未找到传入 `EndpointID` 对应的匹配条目：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果该匹配条目的关联 `Fabric` 不等于访问 `Fabric`：
  - 使用状态码 `NOT_FOUND` 使该命令失败，并结束处理，不产生其他副作用。
- 如果该匹配条目的 `ReferenceCount` 大于 `0`：
  - 使用状态码 `INVALID_IN_STATE` 使该命令失败，并结束处理，不产生其他副作用。

  > **译注**：尽管第 14.5.5.1 节 `StatusCodeEnum` 中定义了集群特定状态码 `0x05`（`EndpointInUse`，“该端点正在使用中，无法移除”），但此处原文指定返回通用状态码 `INVALID_IN_STATE`。

- 从 `ProvisionedEndpoints` 列表中移除该条目并存储结果。
