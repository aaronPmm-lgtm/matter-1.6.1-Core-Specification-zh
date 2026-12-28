# 第 6 章 设备认证与运行凭证 — 第 6.3–6.4 节：认证声明（CD）与节点运行凭证规范

> 本文为《Matter 1.6.1 核心规范》（`23-27349-012_Matter-1.6.1-Core-Specification.pdf`）第 6 章第 6.3 节与第 6.4 节的简体中文译本。

---

## 6.3. 认证声明（Certification Declaration）

认证声明（Certification Declaration, CD）是一种密码学文档，允许 Matter 设备断言其协议合规性。它采用 [RFC5652] 中描述的 CMS 格式编码。当某一设备类型成功完成认证后，Connectivity Standards Alliance（连接标准联盟）会为该设备类型创建 CD，以便制造商将其包含在设备固件中。

### 6.3.1. 认证声明（CD）格式（Certification Declaration (CD) Format）

认证声明是一个采用 CMS 编码的 [RFC5652] `SignedData` 载荷（参见 [RFC5652] 第 5 节），其 `EncapsulatedContentInfo` 的 `eContent` 字段包含一个带有匿名标签、采用 TLV 编码的 `certification-elements` 结构体：

**Certification Elements TLV 结构体**

```text
certification-elements => STRUCTURE [ tag-order ]
{
     format_version [0]                   : UNSIGNED INTEGER [ range 16-bits ]
     vendor_id [1]                        : UNSIGNED INTEGER [ range 16-bits ]
     product_id_array [2]                 : ARRAY [ length 1..100 ] OF UNSIGNED INTEGER [ range 16-bits ]
     device_type_id [3]                   : UNSIGNED INTEGER [ range 32-bits ]
     certificate_id [4]                   : STRING [ length 19 ]
     security_level [5]                   : UNSIGNED INTEGER [ range 8-bits ]
     security_information [6]             : UNSIGNED INTEGER [ range 16-bits ]
     version_number [7]                   : UNSIGNED INTEGER [ range 16-bits ]
     certification_type [8]               : UNSIGNED INTEGER [ range 8-bits]
     dac_origin_vendor_id [9, optional]   : UNSIGNED INTEGER [ range 16-bits ]
     dac_origin_product_id [10, optional] : UNSIGNED INTEGER [ range 16-bits ]
     authorized_paa_list [11, optional]   : ARRAY [ length 1..10 ] OF OCTET STRING [ length 20 ]
}
```

Certification Elements TLV 使用数据编码，以构成待签名的 `cd_content` 消息。

```text
cd_content =
{
     format_version (0)         = 1,
     vendor_id (1)              = <vendor_id>,
     product_id_array (2)       = <array of product_id values>,
     device_type_id (3)         = <primary device type identifier>,
     certificate_id (4)         = <globally unique certificate ID issued by Connectivity Standards Alliance>,
     security_level (5)         = 0,
     security_information (6)   = 0,
     version_number (7)         = <version_number>,
     certification_type (8)     = <certification_type>,
     dac_origin_vendor_id (9)   = <Vendor ID associated with the DAC, optional>,
     dac_origin_product_id (10) = <Product ID associated with the DAC, optional>,
     authorized_paa_list (11)   = <array of PAA SKIs, optional>
}
```

`format_version` 字段必须包含值 `1`。

`vendor_id` 字段必须包含与该认证声明关联的 Vendor ID。

`product_id_array` 字段必须包含一个数组，列出由同一项认证所涵盖的若干 Product ID（例如基于相似性的认证）。认证声明的所有其他字段均适用于该数组中的所有产品。

`device_type_id` 字段必须包含设备主要功能的设备类型标识符。例如，如果 `device_type_id` 为 `10`（`0x000A`），则表示该设备的主要功能为门锁（Door Lock）设备类型。另请参见第 4.3.1.3 节“Commissioning Subtypes”中的 `_T` 子类型。

给定认证声明中的 `device_type_id` 字段指示主设备类型，并且宜与 DCL 中关联于该认证声明内 `VendorID` 和 `ProductID` 组合的条目里的 `device_type_id` 值匹配。

`certificate_id` 字段必须包含由 Connectivity Standards Alliance 为该认证声明分配的全局唯一序列号。

`security_level` 和 `security_information` 字段保留供将来使用，读取时必须忽略，签发时必须设为零。

`version_number` 字段必须包含由 Connectivity Standards Alliance 为 CD 本身分配的版本号，该版本号与 Distributed Compliance Ledger（分布式合规账本）中 `DeviceSoftwareVersionModel` 条目所使用的 Vendor ID 和 Product ID 相匹配，且该条目对应于与呈现此 CD 的产品相关联的认证记录。

`version_number` 字段的值并非用于由配网方解释，并且必须按分配值记录。

`version_number` 字段的值与任何相关产品的固件或软件版本号无关，而是 CD 本身的数值版本号。

`certification_type` 字段必须包含此 CD 的认证类型，并按下表解释：

| `certification_type` | 含义（meaning） |
| --- | --- |
| `0` | 用于开发和测试目的 |
| `1` | 暂定（provisional）——用于允许生产和分发与认证并行进行（期间可能通过软件修复产生更高的 `SoftwareVersion` 并最终获得认证） |
| `2` | 正式（official）——在通过认证后分配 |
| 其他值 | 保留 |

关于 `certification_type` 字段在设备认证流程（Device Attestation Procedure）中的用法细节，请参见“failure of Device Attestation Procedure”。

> **译注**：原文此处写作 `see failure of Device Attestation Procedure`，未给出具体的节号链接，按原文保留提示。

如果认证声明可以通过软件更新进行替换，则产品可以在出厂固件中包含 `certification_type=1`（暂定）的认证声明。

`dac_origin_vendor_id` 字段（如果存在）必须包含预期出现在设备认证证书（DAC）主题 DN（subject DN）中的 Vendor ID 值。

`dac_origin_product_id` 字段（如果存在）必须包含预期出现在设备认证证书（DAC）主题 DN（subject DN）中的 Product ID 值。

`dac_origin_vendor_id` 和 `dac_origin_product_id` 必须仅同时出现。

使用 `dac_origin_vendor_id` 和 `dac_origin_product_id` 字段允许设备认证流程的目标设备具有与最终获得认证的实体不同的制造来源。如果存在这两个字段，它们会将给定的认证声明绑定到原始制造商的设备认证信任链上，从而可以在事先不知道最终厂商的情况下，在制造阶段签发 DAC。

可选的 `authorized_paa_list` 字段（如果存在）必须包含一个或多个产品认证机构（Product Attestation Authority, PAA）的列表，这些 PAA（由设备制造商）授权用于签发产品认证中间证书（Product Attestation Intermediate Certificate, PAI），而该 PAI 用于为携带此认证声明的产品签发设备认证证书（DAC）。每个此类 PAA 均通过其证书的 Subject Key Identifier（SKI）扩展值来标识。

上述 Certification Elements schema 中未列出的任何上下文特定标签（context-specific tags）必须保留供将来使用，并且如果无法理解它们的配网方看到这些标签，必须静默忽略。

关于认证声明字段用法的更多细节，请参见第 6.2.3 节“Device Attestation Procedure”。

**Certification Declaration CMS ASN.1 编码格式**

```asn1
CertificationDeclaration ::= SEQUENCE {
     version                     INTEGER ( v3(3) ),
     digestAlgorithm             OBJECT IDENTIFIER sha256 (2.16.840.1.101.3.4.2.1),
     encapContentInfo            EncapsulatedContentInfo,
     signerInfo                  SignerInfo }

EncapsulatedContentInfo ::= SEQUENCE {
     eContentType                OBJECT IDENTIFIER pkcs7-data (1.2.840.113549.1.7.1),
     eContent                    OCTET STRING cd_content }

SignerInfo ::= SEQUENCE {
     version                     INTEGER ( v3(3) ),
     subjectKeyIdentifier        OCTET STRING,
     digestAlgorithm             OBJECT IDENTIFIER sha256 (2.16.840.1.101.3.4.2.1),
     signatureAlgorithm          OBJECT IDENTIFIER ecdsa-with-SHA256 (1.2.840.10045.4.3.2),
     signature                   OCTET STRING }
```

> **译注**：上述 ASN.1 为原文给出的简化示意格式（例如省略了 `[RFC5652]` 中 `SignedData` 的 `SET OF` 包装、`eContent` 的 `[0] EXPLICIT` 标签以及 `SignerIdentifier` 选择结构），实际二进制编码仍须遵循 [RFC5652] 及附录 F.1 的测试向量。

认证声明编码规则：

1. 该格式必须仅支持 CMS 版本 `v3`。
2. `digestAlgorithm` 必须使用 `sha256` 算法。
3. `signatureAlgorithm` 必须使用 `ecdsa-with-SHA256`（ECDSA with SHA256）和 SEC 2 第 2.4.2 节中定义的 `secp256r1` 曲线。
4. `eContentType` 必须使用 `pkcs7-data` 类型。
5. `subjectKeyIdentifier` 必须包含用于生成签名的知名 Connectivity Standards Alliance 证书的主题密钥标识符（SKI）。所支持的密钥标识符格式在认证政策（Certification Policy）中提供。产品可以包含由测试证书签名的认证声明，且其 `certification_type` 标志设为 `0`，以用于认证测试。生产环境中产品使用的认证声明必须由有效的 Connectivity Standards Alliance 证书签名。
6. `eContent` 字段必须包含采用 TLV 编码的 Certification Elements TLV 结构体（参见“Certification Elements TLV 结构体”）。

请注意，认证声明禁止由任何节点生成，而必须由待配网设备在响应 `Attestation Request` 命令传送认证信息（Attestation Information）的过程中存储并发送给配网方。

有关生成认证声明的完整示例，请参见第 F.1 节“Certification Declaration CMS test vector”。

---

### 6.3.2. 固件信息（Firmware Information）

固件信息（Firmware Information）是设备认证信息（Device Attestation Information）的可选组成部分（参见第 6.2.3 节“Device Attestation Procedure”）。

固件信息可以包含一个或多个固件摘要（Firmware Digests），这些摘要对应于在启动过程中被度量并记录的固件组件（例如 bootloader、内核、根文件系统等），并且可以包含其他元数据。固件摘要必须表示对应固件层的哈希值，或者表示在安全启动（secure boot）期间用于验证对应固件层的已签名清单（signed manifest）的哈希值。实现可以选择将所有组件的度量值哈希为一个单一哈希值，并仅在固件信息中包含该哈希值。

仅当设备实现了能够保护设备认证私钥并能够安全收集和报告固件摘要的安全子系统（如图 55“度量启动过程示意图”所示）时，设备才可以报告包含其固件摘要的固件信息。这一过程称为“度量启动（measured boot）”。

理想情况下，度量启动过程宜植根于硅片中，例如启动 ROM（boot ROM），类似于许多片上系统（SoCs）中的安全启动过程。由于许多 SoCs 和微控制器无法在硬件中执行度量启动，该过程宜从尽可能早的固件组件开始（例如下图所示的 bootloader）。在这种情况下，该固件组件本身不被度量，实际上它是度量根（root for measurement）。因此，它必须能够抵御攻破后续固件组件的攻击（例如，ROM 需要验证其真实性（安全启动），或者它可以放置在出厂时锁定、现场软件无法更新的分区中）。

![图 55. 度量启动过程示意图](figures/figure-055.png)

*图 55. 度量启动过程示意图（Figure 55. Illustration of the measured boot process）*

设备安全子系统必须使用设备认证私钥对 `attestation-elements` 和 `NOCSR-elements` 进行签名。设备安全子系统必须使用编译到其镜像中的信息或在度量启动过程中生成的信息来填充 `attestation-elements` 字段。设备安全子系统必须验证所有签名请求，使得当设备软件（而非其安全子系统）遭到攻破时，它无法充当签名预言机（signing oracle）来签署带有伪造固件摘要的认证信息响应（Attestation Information Responses）。

对于未在软件或硬件中实现独立安全子系统（该子系统维护并控制设备认证私钥的使用）的设备，禁止在 `attestation-elements` 中生成 `firmware_information` 字段。

对于支持安全启动的设备，添加度量启动支持是非常直接的。具体来说，必须收集并存储安全启动期间已经按顺序生成并验证的各个固件组件的哈希值以供报告。不支持安全启动的设备可以通过在启动过程中于软件中生成哈希值，并在最早的固件组件中实现度量根来实现度量启动。

如果某个选择发送固件摘要的设备支持行业标准的度量启动架构，并且能够生成已签名的固件认证报告（firmware attestation reports），则该设备中的安全子系统可以在本地验证固件认证报告，并且必须在 `attestation-elements` 中报告原始固件摘要，以使运行特定软件镜像（Software Image）的同型号所有设备在 `attestation-elements` 中的 `firmware_information` 字段具有相同的值。

> **译注**：本段原文句式为 `If a device that chooses to send Firmware Digests and which supports ... and which can generate ..., the secure subsystem in the device MAY ...`，译文在忠实原意的基础上做了通顺整理。

对于在启动链中仅实现单一固件组件的设备，禁止报告固件摘要，因为不存在后续可度量与报告的内容，除非该设备在启动 ROM 中内置了对度量启动的支持。

配网方可以使用报告的固件信息来确认该固件版本已获授权在设备上运行、未被吊销，或者不包含已知漏洞。选择验证此信息的配网方和管理员宜参考权威数据库，例如 Distributed Compliance Ledger（参见第 11.23 节“Distributed Compliance Ledger”），以验证报告的固件信息是否与给定认证声明所关联的已授权软件镜像的预期值相匹配。固件信息在验证时必须作为一个不透明的知名八位字节串（opaque well-known octet string）进行验证。内部语义验证可以应用于错误报告，但确切格式超出本规范的范围。

在配网方或管理员检测到此类无效或有问题的固件版本的情况下，配网方和管理员可以在征询用户意见后，拒绝为设备配网、拒绝向其提供运行凭证或以其他方式操作该设备，直至固件得到更新，以避免使用户面临受损软件带来的风险。

---

### 6.3.3. 固件信息验证示例（Firmware information validation examples）

以下是配网方验证固件信息的示例性操作步骤：

1. 从 `attestation-elements` 中获取 `firmware_information` 字段。
2. 获取待配网设备 Vendor ID 和 Product ID 对应的所有 Distributed Compliance Ledger `DeviceSoftwareVersionModel` 条目。
3. 验证是否存在一个有效的、未被吊销的条目，其 `FirmwareInformation` 字段与 `attestation-elements` 中的 `firmware_information` 字段完全匹配。
4. 如果验证失败，则向用户报告错误。
5. 如果验证成功，则继续进行设备配网。

以下是对应设备端操作步骤的示例。为便于说明，假设设备实现了一个维护设备认证私钥并使用该私钥签署 `attestation-elements` 的安全子系统，但不具备针对度量启动的直接硬件支持。预计这是本版本规范所涵盖的许多设备的常见情况。因此，度量过程只能从上图所示的 bootloader 开始。

> **译注**：原文此处 `measure boot` 为 `measured boot` 的拼写疏漏；下文第 2 步 `stores in a location` 省略了宾语 `it`。

1. 设备 bootloader 使用 RFC 5912 中受支持的哈希算法对 OS 内核生成度量值，并将其传递给安全子系统。
2. 安全子系统接收该度量值，并将其存储在 OS 无法访问的位置。
3. OS 内核生成根文件系统的哈希值，并将该度量值传递给安全子系统。
4. 当安全子系统被要求使用其设备认证私钥签署 `attestation-elements` 结构体时，它会根据这些度量值生成两个 `FirmwareDigests` 或一个合并的 `FirmwareDigest`，使用这些度量值填充 `attestation-elements` 中的 `firmware_information` 字段，填充编译在安全环境中的 CD 二进制块（blob），并对 `attestation-elements` 结构体进行签名。

当在对应的 Distributed Compliance Ledger 条目中报告新的软件镜像条目时，设备厂商负责提供 `FirmwareInformation` 字段。

以下是一个可用于编码固件信息的编码方案的示例性 ASN.1 schema。

**固件信息编码示例（Firmware Information encoding example）**

```asn1
HashAlgorithm ::= SEQUENCE {
    id OBJECT IDENTIFIER,
    params ANY OPTIONAL
}

FirmwareDigest ::= SEQUENCE {
    digestAlgorithm         HashAlgorithm,
    digestHash              OCTET STRING
}

FirmwareInformation ::= SEQUENCE {
    firmwareDigests         SEQUENCE OF FirmwareDigest
}

-- Example HashAlgorithm id
id-sha256        OBJECT IDENTIFIER     ::= {
    joint-iso-itu-t(2) country(16) us(840) organization(1) gov(101)
    csor(3) nistAlgorithms(4) hashalgs(2) 1
}

-- Below is an example value for the above exemplary FirmwareInformation

firmwareInformation FirmwareInformation ::= {
    -- The firmwareDigests contain two values, for two separate components.
    firmwareDigests {
        {
            digestAlgorithm {
              id id-sha256
            },
            digestHash '00112233445566778899AABBCCDDEEFF00112233445566778899AABBCCDDEEFF'H
        },
        {
            digestAlgorithm {
              id id-sha256
            },
            digestHash '101112131415161718191A1B1C1D1E1F101112131415161718191A1B1C1D1E1F'H
        }
    }
}
```

上述示例将生成以下 DER 编码的八位字节串：

```text
30663031 300d0609 60864801 65030402 01050004 20001122 33445566 778899AA
BBCCDDEE FF001122 33445566 778899AA BBCCDDEE FF303130 0D060960 86480165
03040201 05000420 10111213 14151617 18191A1B 1C1D1E1F 10111213 14151617
18191A1B 1C1D1E1F
```

> **译注**：上述 DER 十六进制串按原文逐字保留（包括字母大小写混用，以及 ASN.1 示例中未显式写出 `params` 值而 DER 编码中包含了 `NULL` 即 `0500` 的情况）。

---

## 6.4. 节点运行凭证规范（Node Operational Credentials Specification）

### 6.4.1. 引言（Introduction）

节点运行凭证（Node Operational credentials）是一组使节点能够在 Fabric（信任域）内标识自身的凭证集合。节点运行凭证不同于设备认证凭证（Device Attestation credentials）。节点运行凭证在配网期间安装。

节点运行凭证包含以下项：

- 节点运行密钥对（Node Operational Key Pair）
- 节点运行证书（Node Operational Certificate, NOC）
- 中间证书颁发机构（Intermediate Certificate Authority, ICA）证书（可选）
- 受信任的根证书颁发机构（Trusted Root Certificate Authority, CA）证书（一个或多个）

Fabric 中的每个节点都通过一个节点运行标识符（Node Operational Identifier）进行标识。为了安全地标识节点，节点运行标识符会绑定到节点运行公钥上，因为二者均包含在已签名的 NOC 中。根据“Matter DN Encoding Rules”中描述的规则，节点运行标识符是 NOC 的 `subject` 字段的组成部分。正在建立连接的节点可以验证所接收 NOC 中节点运行公钥和节点运行标识符的有效性，因为该 NOC 由连接节点信任的 CA 签名。与基于证书的认证会话建立（Certificate Authenticated Session Establishment, CASE）结合使用时，这些数据为 Fabric 上的安全通信提供了基础。

> **译注**：原文此处 `Matter DN Encoding Rules` 未提供具体的节号引用。

---

### 6.4.2. 节点运行凭证管理（Node Operational Credentials Management）

来自 Operational Credentials Cluster 的命令用于安装和更新节点运行凭证。

当节点被配网方配网到一个 Fabric 上时，它通过 `AddNOC` 命令接收其初始的一组节点运行凭证。

一旦安装完成，具有适当权限的管理员可以使用 `UpdateNOC` 命令更新节点运行凭证。

一旦安装完成，具有适当权限的管理员可以使用 `RemoveFabric` 命令移除节点运行凭证。移除操作使用 `RemoveFabric`，因为给定节点运行凭证所对应的 Fabric 关联可能支撑着多种绑定和其他以 Fabric 为作用域的配置；如果仅移除节点运行凭证而非整个关联的 Fabric 及数据，这些绑定和配置将处于不一致的状态。

---

### 6.4.3. 节点运行标识符组成（Node Operational Identifier Composition）

节点运行标识符用于在网段内进行节点发现和网络地址解析。节点运行标识符中的 `FabricID` 部分用于作用域划分，以识别给定网段内互不重叠的运行态 Fabric。节点运行标识符中的 `NodeID` 部分是逻辑寻址标识符，用于：

- 消息层消息内的逻辑寻址（参见第 4.4 节“Message Frame Format”）
- 数据模型绑定内用于表示节点间的数据订阅关系（参见第 9 章“System Model Specification”）
- 访问控制列表条目（Access Control List Entries）内，在使用 CASE 会话进行通信时引用单个节点作为访问控制被授权方（主体）（参见第 9.10 节“Access Control Cluster”）

除了 `FabricID` 和 `NodeID` 之外，节点运行标识符还可以包含最多三个 32 比特的 `CASEAuthenticatedTag`（`1.3.6.1.4.1.37244.1.6`）属性，用于标记运行标识符，以实现基于 CASE 认证标签（CASE Authenticated Tags）的访问控制。

Fabric ID 是一个 64 比特的值，用于标识 Fabric，其作用域限定在特定的 Root CA 内。例如，除非两个 Fabric 的 Root CA 相同，否则具有相同 Fabric ID 的两个 Fabric 并不等价。Fabric ID 可以随机选择或通过算法选择，但必须在给定 Root CA 将要为其签发运行证书的所有可能 Fabric ID 集合内唯一分配。在分配 Fabric ID 之前，在当前配网上下文中若从配网方的视角看存在任何适用的现有 Fabric，配网方宜尝试确保复用并加入现有 Fabric。用于确定本地 Fabric ID 是否存在的方法是厂商特定的。

Node ID 是一个 64 比特的值，用于标识 Fabric 内的节点。Node ID 可以随机选择或通过算法选择，但在将其赋予节点或以其他方式使用之前，必须在 Fabric 内唯一分配。Node ID 必须由配网方在节点配网时选择。

Fabric ID 的唯一性约束仅要求在服务于该配网方的 Root CA 的作用域内得到保证。

---

### 6.4.4. 节点运行密钥对（Node Operational Key Pair）

节点运行密钥对由节点运行公钥（Node Operational Public Key）和节点运行私钥（Node Operational Private Key）组成，使用 `Crypto_GenerateKeypair` 函数创建。根据安全要求，每次配网会话都会生成一个新的节点运行密钥对。

---

### 6.4.5. 节点运行凭证证书（Node Operational Credentials Certificates）

节点运行凭证中的所有证书都是符合 [RFC5280] 的 X.509v3 证书，并按照遵循 `Operational_Certificate` 节中约束的方式进行编码。它们可以编码为 X.509v3 [RFC5280] 证书或 Matter 运行证书（Matter Operational Certificates，下文称“Matter Certificates”）。证书的签名字段必须使用该证书的 X.509v3 编码来计算。

> **译注**：原文此处 `Operational_Certificate section` 未给出具体节号引用。

#### 6.4.5.1. 节点运行证书（Node Operational Certificate, NOC）

NOC 必须由 Fabric 内受信任的 Root CA 签发，或由其 ICA 证书直接由该 Root CA 签发的中间证书颁发机构（ICA）签发。NOC 通过节点运行凭证签名请求（Node Operational Credential Signing Request, NOCSR）绑定到节点运行密钥对。

有效期（validity period）指定了 NOC 有效的时间范围。对于缺乏精确时间的受限或休眠设备，可以省略对 NOC 有效期的强制执行。

#### 6.4.5.2. 中间 CA（ICA）证书（Intermediate CA (ICA) Certificate）

在由中间 CA（ICA）签发 NOC 的情况下，ICA 证书用于证明 NOC 的有效性。与 ICA 证书签发者相关联的 Root CA 证书则反过来用于证明 ICA 证书的有效性。

#### 6.4.5.3. 受信任的 Root CA 证书（Trusted Root CA Certificates）

每个节点在其节点运行凭证中都有一个或多个受信任的 Root CA 证书，用于验证其他节点呈现的 ICA 证书和节点运行证书，并按照 [RFC5280] 中的描述将其视为信任锚（trust anchors）。Root CA 证书是自签名的。它们不经过验证，而是因为由受信任的配网方配置而受到信任。

在由 Root CA 直接签发 NOC 的情况下，Root CA 证书用于证明 NOC 的有效性。

设备在验证运行证书时所信任的受信任 Root CA 证书，是存储在该设备 Operational Credentials 集群的 `TrustedRootCertificates` 属性中的那些证书。

设备可以拥有用于运行凭证验证以外其他目的的受信任 Root CA 证书。这些证书禁止出现在任何节点 Operational Credentials 集群的 `TrustedRootCertificates` 属性中。该集群中配置的证书必须仅在配网过程中由配网方添加，或在根轮换（root rotation）操作期间由节点已信任的管理员添加。节点禁止在处理 Operational Credentials 集群命令之外修改 `TrustedRootCertificates` 属性。

下图展示了包含与不包含可选 ICAC 的节点运行证书层级结构。

![图 56 与图 57. 节点运行证书 PKI 层级结构](figures/figure-056-057.png)

*图 56. 包含可选 ICAC 的节点运行证书 PKI 层级结构（Figure 56. Node Operational Certificate PKI hierarchy with optional ICAC）；图 57. 不包含可选 ICAC 的节点运行证书 PKI 层级结构（Figure 57. Node Operational Certificate PKI hierarchy without optional ICAC）*

#### 6.4.5.4. Vendor ID 验证签名者证书（Vendor ID Verification Signer Certificate, VVSC）

Fabric Table Vendor ID Verification Procedure 在某些情况下可能依赖 Vendor Verification Signer Certificate（VVSC）。

> **译注**：本节标题为 `Vendor ID Verification Signer Certificate (VVSC)`，而正文首句写作 `Vendor Verification Signer Certificate (VVSC)`（少了 `ID`）；另见第 6.4.11 节中的 `Vendor ID Verification Signing Certificate`。

这些证书出现在 Distributed Compliance Ledger 的 Operational Trust Anchors Schema 中。

VVSC 允许 Fabric 运营商在密码学上将其 Vendor ID 与 Fabric 关联起来，即使该 Fabric 的信任根在本地是唯一的，且不与所运行场所或运行网络之外的任何人共享也是如此。

---

### 6.4.6. 节点运行凭证流程（Node Operational Credentials Procedure）

以下流程由节点用于获取运行凭证。该流程是配网的一部分。

#### 6.4.6.1. 节点运行证书签名请求（NOCSR）流程（Node Operational Certificate Signing Request (NOCSR) Procedure）

在配网方验证完设备认证信息（Device Attestation Information）后，使用以下流程生成节点运行密钥对并获取 NOCSR：

1. 配网方必须使用 `Crypto_DRBG()` 生成一个名为 `CSRNonce` 的 32 字节随机 nonce。
2. 配网方必须将 `CSRNonce` 发送给节点，并使用 `CSRRequest` 命令请求 NOCSR 信息。
   a. 节点必须使用 `Crypto_GenerateKeyPair()` 创建一个新的候选节点运行密钥对，其在当前正在进行的故障安全上下文（Fail-Safe Context）持续期间有效。
   b. 节点宜验证新生成的候选节点运行密钥对与设备上任何其他现有的节点运行密钥对都不匹配。如果发现此类密钥碰撞，则表明密钥对未正确随机生成。若检测到此类碰撞，该流程必须失败。关于在该情况下生成的错误，请参见第 11.18.6.5 节“CSRRequest Command”。
   c. 候选节点运行密钥对必须仅在下一次 `AddNOC` 命令使用公钥与候选密钥相匹配的节点运行证书成功执行后，才提交至持久存储。
   d. 节点必须遵循 PKCS #10 [RFC2986] 中的格式和流程创建证书签名请求（CSR），其中包括使用节点运行私钥生成的签名（参见 [RFC2986] 第 4.2 节）。
   e. CSR 的 `subject` 可以是任何值，且设备不宜期望最终的运行证书包含 CSR 中的任何主题 DN（subject DN）属性。
3. 节点必须生成 NOCSR 信息（编码见第 11.18.4.9 节“NOCSR Information”），并使用 `CSRResponse` 命令将其返回给配网方。NOCSR 信息包含使用设备认证私钥生成的签名。

**节点运行 CSR 信息验证（Node Operational CSR Information Validation）**

1. 配网方必须验证来自 `CSRResponse` 命令的设备认证签名（`attestation_signature`）字段：

   ```text
   Success = Crypto_Verify(
          publicKey = Public key from DAC,
          message = NOCSR Information TBS (nocsr_tbs),
          signature = Device Attestation Signature (attestation_signature)
   )
   ```

   其中各字段按第 11.18.4.9 节“NOCSR Information”中的描述进行编码。

   - `AttestationChallenge` 必须从 CASE 会话、恢复的 CASE 会话或 PASE 会话中获取，具体取决于用于建立执行设备认证所处安全会话的方法。
   - NOCSR 信息中的 `CSR Nonce` 必须与配网方的 `CSR Nonce` 相匹配。

2. 必须按照 PKCS #10 [RFC2986] 中 CSR 签名的定义，验证 `CSRResponse` 命令的 `NOCSRElements` 字段中 PKCS#10 `csr` 子字段内的内部签名。

![图 58. 节点运行凭证流程](figures/figure-058.png)

*图 58. 节点运行凭证流程（Figure 58. Node Operational Credentials flow）*

---

### 6.4.7. 节点运行证书签名请求（NOCSR）（Node Operational Certificate Signing Request (NOCSR)）

节点响应配网方而创建 NOCSR，以便配网方可以代表该节点向其受信任的证书颁发机构申请 NOC。CSR 本身必须遵循 PKCS #10 [RFC2986] 的编码和规则，并具有以下示例所示的最少属性。

请注意，`subject` 字段可以是任何值。

**NOCSR**

```text
Certificate Request:
     Data:
          Version: 1 (0x0)
          Subject: ...............
          Subject Public Key Info:
               Public Key Algorithm: id-ecPublicKey
                     Public-Key: (256 bit)
                     pub:
                            04:12:3b:90:f5:.......
                     ASN1 OID: prime256v1
                     NIST CURVE: P-256
          Attributes:
          Requested Extensions:
     Signature Algorithm: ecdsa-with-SHA256
          30:46:02:21:00:95:ff:......
```

---

### 6.4.8. 节点运行证书续期（Node Operational Certificate Renewal）

NOC 可以由管理员（对待更新节点具有 `Administer` 权限的节点）续期。管理员通过发送 `CSRRequest` 命令触发该流程。

> **译注**：原文此处 `an CSRRequest Command` 为冠词笔误（应为 `a`）。

---

### 6.4.9. 节点运行证书吊销（Node Operational Certificate Revocation）

节点对其他节点的访问可以通过将其关联的 Node ID 从出现该 Node ID 的访问控制条目（Access Control Entry）主体（subjects）中移除来进行吊销。此操作由具有为其节点更新 Access Control Cluster 权限的管理员执行。

---

### 6.4.10. Fabric 表 Vendor ID 验证流程（Fabric Table Vendor ID Verification Procedure）

> **说明（NOTE）：** 运营运行态 CA 的厂商需要考虑自己是否在运行上与其他厂商共享同一个根。由于链式验证仅针对信任锚（根）执行，这可能导致其他厂商有可能将 NOC 链与不同的厂商关联起来。

Operational Credentials Cluster 的 `Fabrics` 属性包含节点正在运行的所有 Fabric 的列表，使用 `FabricDescriptorStructs` 记录。

`Fabrics` 属性的 `VendorID` 字段可用于标识 Connectivity Standards Alliance 成员中的哪个组织创建了该 Fabric。该信息有助于向最终用户表明是哪个“生态系统”或制造商通过该 Fabric 控制着节点。

由于必须避免错误地宣称某个 Fabric 由用户信任的实体运营（而实际上并非如此），因此需要能够认证某个 Fabric 与给定 Vendor ID 之间的关联声明。

Fabric Table Vendor ID Verification Procedure 旨在验证绑定到由根公钥（root public key）和 Fabric ID 组成的给定 Fabric 引用（Fabric Reference）的 Vendor ID 的真实性。

该流程在各 Fabric 之间是统一的，甚至可以用于验证除执行该流程的访问 Fabric 之外的其他 Fabric 的 Vendor ID 关联。在向最终用户或其他客户端提供设备所加入的所有 Fabric 的相关信息时，这一点尤为重要。

该流程支持所有类型的运行凭证，无论其是否涉及全局运行信任根（即大量 Fabric 共享同一信任根）。

> **说明（NOTE）：** 实现本规范 1.4.2 之前版本的节点不具备执行该流程所需的命令。这是一个已知缺陷，会随着时间推移自行解决，因为该流程是在 1.4.2 中随 Operational Credentials Cluster 修订版 2 一同引入的。除非执行了该流程，否则配网方和管理员不得假定 Fabric 表中某 Fabric 的 Vendor ID 关联是真实的。这包括所有早于该特性的设备情况，这意味着较旧实现的所有 Fabric 都将简单地显示为可能不真实。

该流程由若干组成部分构成：

- `vendor_fabric_binding_message`：将 Fabric 引用与其管理员的 `VendorID` 绑定在一起。
  - 每当执行该流程时，被质询的 Fabric 成员都会使用 NOC 运行密钥对该消息连同新的质询值（fresh challenge）一起进行签名。
- 可选的 `vid_verification_statement`：如果与 NOC 关联的信任根不是全局信任根，则将某个 Fabric 引用认证为与特定 `VendorID` 相关联。
  - 在某些运行凭证链场景中（例如当 Fabric 的信任根仅由本地设备保存，如每个家庭一个根），`vid_verification_statement` 允许委派给公钥受全局信任的独立签名者。这避免了需要将每个信任根都记录在全局信任库中。
- 客户端通过在节点的 Operational Credentials 集群上调用命令来执行该流程，随后将响应与来自节点及 Distributed Compliance Ledger 的其他数据进行交叉验证，以确定该 Fabric 是否确实与该 `VendorID` 相关联。

该流程的构造方式使得：如果 Vendor ID 与 Fabric 的关联通过了验证，那么生成该响应的节点也被验证为确实是该 Fabric 中受信任的一部分。

#### 6.4.10.1. 算法（Algorithm）

参与方有两个：

1. 一个“验证方”（verifier）客户端；
2. 一个候选节点，其在 Fabric 中的成员身份以及该 Fabric 所关联的 `VendorID` 将被验证（下文称“candidate”）。

验证方执行该流程的算法如下：

1. 使用非 Fabric 过滤读取（non-fabric-filtered read）读取 Operational Credentials Cluster 的 `NOCs` 属性。
2. 使用非 Fabric 过滤读取读取 Operational Credentials Cluster 的 `Fabrics` 属性。
3. 使用非 Fabric 过滤读取读取 Operational Credentials Cluster 的 `TrustedRootCertificates` 属性。
4. 在 `Fabrics` 属性中列出的 Fabric 中选择一个待验证其 `VendorID` 字段的 Fabric。
5. 生成一个 32 八位字节的随机质询值 `client_challenge := Crypto_DRBG(32 * 8)`。
6. 使用 `Fabrics` 中待验证 `VendorID` 条目的 `FabricIndex` 以及上一步生成的 `client_challenge`，对候选节点调用 Operational Credential Cluster 的 `SignVIDVerificationRequest` 命令。这将返回 `SignVIDVerificationResponse(fabric_index, fabric_binding_version, signature)`。
7. 根据发送 `SignVIDVerificationRequest` 命令所经会话的安全会话上下文，从 CASE 会话、恢复的 CASE 会话或 PASE 会话中获取 `attestation_challenge`。
8. 按照 `SignVIDVerificationResponse` 中获取的 `fabric_binding_version`，在本地生成 `vendor_fabric_binding_message`。
   - 对于 `fabric_binding_version` 版本 `0x01`，生成 `vendor_fabric_binding_message := fabric_binding_version (0x01) || root_public_key || fabric_id || vendor_id`
     - `root_public_key` 是 `Fabrics` 中待验证 `VendorID` 条目的 `RootPublicKey` 字段的完整八位字节串。
     - `fabric_id` 是 `Fabrics` 中待验证 `VendorID` 条目的 64 比特 `FabricID` 字段，按大端序（big-endian）编码，不省略前导零。
     - `vendor_id` 是 `Fabrics` 中待验证 `VendorID` 条目的 16 比特 `VendorID` 字段，按大端序编码，不省略前导零。
9. 在本地生成 `vendor_id_verification_tbs` 消息：
   - `vendor_id_verification_tbs := fabric_binding_version || client_challenge || attestation_challenge || fabric_index || vendor_fabric_binding_message || <vid_verification_statement>`
     - `fabric_binding_version` 是来自 `SignVIDVerificationResponse` 的值。
     - `client_challenge` 是先前随机生成的 32 八位字节串。
     - `attestation_challenge` 是先前从安全会话上下文获取的认证质询值。
     - `fabric_index` 是来自 `SignVIDVerificationResponse` 的 1 八位字节值。
     - `vendor_fabric_binding_message` 是上一步生成的八位字节串。
     - `vid_verification_statement` 是 `Fabrics` 中待验证 `VendorID` 条目的 `VIDVerificationStatement` 字段的 85 八位字节值（针对密码学原语映射 1.0），如果该字段存在的话。
10. 给定与待验证 Fabric 关联的主题公钥，验证 `Crypto_Verify(noc_public_key, vendor_id_verification_tbs, signature)` 是否成功，否则流程以失败终止。
    - `noc_public_key` 值是从 `NOCs` 中 `FabricIndex` 字段与待验证 Fabric 相匹配的条目的 `NOCValue` 字段中提取的主题公钥。
    - `vendor_id_verification_tbs` 是上一步生成的值。
    - `signature` 是先前接收的 `SignVIDVerificationResponse` 中的值。
11. 使用 `Crypto_VerifyChain()` 针对由 `NOCs` 和 `TrustedRootCertificates` 属性中 `FabricIndex` 字段与待验证 Fabric 相匹配的条目共同重构出的完整证书链，验证该 NOC 链是否有效。如果链无效，则流程以失败终止。
12. 按照以下情况，继续将设备数据与 Distributed Compliance Ledger 的数据进行交叉核对：
    a. 如果待验证 `VendorID` 的 `Fabrics` 条目中存在 `VIDVerificationStatement` 字段：
       i. 按以下步骤查找 `VIDVerificationStatement` 签名者：
          A. 验证 `VIDVerificationStatement` 的 `statement_version` 八位字节，确保其为已知值 `0x21`，否则流程以失败终止。
          B. 从 `VIDVerificationStatement` 中提取 `vid_verification_signer_skid` 字段。
          C. 如果 `NOCs` 属性中 `FabricIndex` 字段与待验证 Fabric 相匹配的条目存在 `VVSC` 字段，则提取该证书作为 `VIDVerificationSignerCertificate`。否则，在 Operational Trust Anchors Schema 中待验证的预期 `VendorID`（`VID` 字段）下，查找 `IsVIDVerificationSigner` 字段为 `true` 且 `SubjectKeyID` 与 `vid_verification_signer_skid` 字段值相匹配的条目作为 `VIDVerificationSignerCertificate`。如果此步骤之后未找到 `VIDVerificationSignerCertificate` 或其为空，则流程以失败终止。
       ii. 验证上一步所得 `VIDVerificationSignerCertificate` 的 `SubjectKeyID` 是否与 `vid_verification_signer_skid` 的值相匹配。如果不匹配，则流程以失败终止。
       iii. 使用 Operational Trust Anchors Schema 中待验证的预期 `VendorID`（`VID` 字段）下的证书验证 `VIDVerificationSignerCertificate` 的证书路径。如果路径无效（例如链中缺少任何元素、任何证书格式错误、任何签名验证失败等），则流程以失败终止。在证书路径验证期间，仅集合中的自签名证书必须被视为信任锚。路径长度不得超过 `3`。验证方可以应用从 Distributed Compliance Ledger 之外获取的关于已吊销实体的信息。
       iv. 按第 6.4.10.3 节“Generation of the vid_verification_statement_tbs message”中的描述在本地生成 `vid_verification_statement_tbs` 消息。使用的版本必须为 `VIDVerificationStatement` 中的值。使用的 `vid_verification_signer_skid` 必须为 `VIDVerificationStatement` 中的值。
       v. 验证 `Crypto_Verify(vid_verification_signer_pk, vendor_id_verification_tbs, signature)` 是否成功，否则流程以失败终止。
          - `vid_verification_signer_pk` 是从 `VIDVerificationSignerCertificate` 中提取的主题公钥。
          - `vendor_id_verification_tbs` 是具有 `vid_verification_statement_tbs` 值的八位字节串。
          - `signature` 是 `VIDVerificationStatement` 的签名部分。
          > **译注**：原文此处调用表达式和参数说明中将第二个参数名写作 `vendor_id_verification_tbs`，但紧随其后的定义明确指出它是指具有 `vid_verification_statement_tbs` 值的八位字节串（参见图 59 与第 6.4.10.2 节，实际验签输入为 `vid_verification_statement_tbs`）。译文按原文保留该参数名。
    b. 否则（即未使用 `VIDVerificationStatement`）：
       i. 在 Operational Trust Anchors Schema 中待验证的预期 `VendorID`（`VID` 字段）下，查找 `IsRoot` 字段为 `true` 且 `SubjectKeyID` 与 `TrustedRootCertificates` 属性中 `FabricIndex` 字段与待验证 Fabric 相匹配条目（即候选 Fabric 的 RCAC）的 `SubjectKeyID` 字段值相匹配的条目。如果此步骤之后未找到匹配的 RCAC 证书或为空，则流程以失败终止。如果找到，将该证书保存为 `GloballyTrustedRoot`。
       ii. 使用 `Crypto_VerifyChain()` 针对从 `NOCs` 属性中 `FabricIndex` 字段与待验证 Fabric 相匹配的条目重构出的完整证书链进行验证，但使用 `GloballyTrustedRoot` 证书填充受信任根，而不是使用 `TrustedRootCertificates` 中与候选 Fabric 关联的值。如果链无效，则流程以失败终止。
13. 若前述所有步骤均成功，则候选 Fabric 的 `VendorID` 必须被视为真实有效。

下图用时序图展示了该流程。

![图 59. Fabric 表 Vendor ID 验证流程时序图](figures/figure-059.png)

*图 59. Fabric 表 Vendor ID 验证流程时序图（Figure 59. Sequence diagram of Fabric Table Vendor ID Verification Procedure）*

#### 6.4.10.2. `VIDVerificationStatement` 消息的生成（Generation of the VIDVerificationStatement message）

`VIDVerificationStatement` 消息允许其公钥证书链可追溯至 Operational Trust Anchors Schema 中预期 `VendorID` 下实体的全局受信任签名者，去认证给定 `VendorID` 与某个 Fabric 引用之间的关联。

这允许使用少量绑定到厂商的签名者来验证大量 Fabric 及其关联的大量 RCAC，从而减少 Distributed Compliance Ledger 中与每个制造商或厂商关联而需存储的 RCAC 数量。

`VIDVerificationStatement` 按如下方式计算：

1. 使用第 6.4.10.3 节“Generation of the vid_verification_statement_tbs message”中的流程在本地生成 `vid_verification_statement_tbs` 消息。
2. 为 `VIDVerificationStatement` 选择一个签发者（签名者）。将关联签发者公钥证书的 20 八位字节 `SubjectKeyID` 扩展值存储为 `vid_verification_signer_skid`。
   - 签发者的证书链必须链回至用于生成 `vid_verification_statement_tbs` 的预期 `VendorID` 下的 Operational Trust Anchors Schema 中的元素。
3. 生成 `vid_verification_statement_signature := Crypto_Sign(signer.private_key, vid_verification_statement_tbs)`。
   - 必须仅使用本规范中现行有效的密码学原语（Cryptographic Primitives）进行签名。
4. 生成 `VIDVerificationStatement := statement_version || vid_verification_signer_skid || vid_verification_statement_signature`。
   - `statement_version` 必须与 `vid_verification_statement_tbs` 中使用的版本相同。

现在可以使用 Operational Credentials Cluster 的 `SetVIDVerificationStatement` 命令将该 `VIDVerificationStatement` 消息值安装到设备上。

该载荷的构造如下图所示：

![图 60. VIDVerificationStatement 的构造](figures/figure-060.png)

*图 60. VIDVerificationStatement 的构造（Figure 60. Construction of VIDVerificationStatement）*

#### 6.4.10.3. `vid_verification_statement_tbs` 消息的生成（Generation of the vid_verification_statement_tbs message）

`vid_verification_statement_tbs` 是在给定与 `vendor_fabric_binding_message` 关联的信息以及 `VIDVerificationStatement` 签发者（签名者）身份的情况下始终可以重构的消息。它参与第 6.4.10.1 节“Algorithm”和第 6.4.10.2 节“Generation of the VIDVerificationStatement message”中的流程。

`vid_verification_statement_tbs` 按如下方式计算：

- `vid_verification_statement_tbs := statement_version || vendor_fabric_binding_message || vid_verification_signer_skid`
  - `statement_version` 是 1 八位字节值 `0x21`，指示与 Matter 密码学原语（Matter Cryptographic Primitives）1.0 版本关联的原始版本。
  - `vendor_fabric_binding_message` 是如第 6.4.10.1 节“Algorithm”中所述的将 Fabric 引用绑定到厂商的八位字节串。
  - `vid_verification_signer_skid` 是用于签署该声明的关联签发者公钥证书的 `Subject Key ID` 扩展值的 20 八位字节串，参见第 6.4.10.2 节“Generation of the VIDVerificationStatement message”。

---

### 6.4.11. 安全考量（Security Considerations）

NOC 是节点在 Fabric 上运行的凭证。它必须受到保护以抵御以下威胁：

1. 节点运行私钥必须受到保护，防止未经授权的访问。
2. 节点运行私钥宜永不离开设备。
3. NOC 禁止包含可能侵犯用户隐私的信息。
4. 如果节点恢复出厂设置，则必须擦除 NOC 链及相关数据（例如运行私钥、Vendor ID Verification Statement、Vendor ID Verification Signing Certificate 等）。
