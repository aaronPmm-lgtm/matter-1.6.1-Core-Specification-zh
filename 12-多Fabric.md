# 第 12 章 多 Fabric（Multiple Fabrics）

## 12.1. 引言（Introduction）

多 Fabric（Multiple Fabric）特性允许一个节点（Node）被配网（Commissioning）到多个独立管理的 Fabric 中。借助此特性，当前的管理员（Administrator）可以（在获得用户同意的情况下）允许另一个 Fabric 的配网方（Commissioner）将该节点配网至其 Fabric 内。新的配网方**必须**拥有由其可信根证书颁发机构（Trusted Root Certificate Authority, TRCA）签发的节点运行凭证（Node Operational Certificate, NOC）。配网完成且节点得到正确配置后，新加入 Fabric 上的管理员即拥有该节点的访问权限，并可以执行所有管理任务。

每个 Fabric 均由其可信根证书颁发机构（TRCA）作为信任锚点。TRCA **可以**委托一个或多个中间证书颁发机构（Intermediate Certificate Authority, ICA）来签发 NOC。多家厂商或公司可以使用相同的 CA 层级结构，此时它们将受同一个可信根证书颁发机构管辖。

## 12.2. Joint Fabric

### 12.2.1. 引言（Introduction）

当多家厂商或公司使用受同一个可信根证书颁发机构管辖的相同 CA 层级结构时，它们通过 Joint Commissioning Method（JCM）流程创建一个 Joint Fabric。该流程使一组（一家或多家）公司能够使用由该可信根证书颁发机构（TRCA）锚定的单个 Fabric。在 JCM 的语境下，由该 TRCA 锚定的 Fabric 被称为 Anchor Fabric。

无论是由哪一个生态系统的配网方/管理员将设备配网到 Joint Fabric 中，Joint Fabric 架构都允许任意生态系统管理员管理 Joint Fabric 上的设备——此时 Joint Fabric Administrator 的节点运行凭证（NOC）以及被管理的设备均包含含有 `Administrator CAT` 的 ACL 条目。因此，其他生态系统管理员将通过 `Joint Fabric Datastore Cluster` 的 `Joint Fabric`（通知机制）收到通知。

> **译注**：原文此处为 `via Joint Fabric Datastore Cluster Joint Fabric.`，表述似有缺漏；结合下一段内容，其本意很可能是指通过 `Joint Fabric Datastore Cluster` 的 `NodeList` 属性订阅接收通知。

同样，参与 Joint Fabric 的任意生态系统管理员都可以从 Joint Fabric 中移除设备，所有其他生态系统管理员都将通过 `Joint Fabric` 的 `NodeList` 属性订阅收到该设备被移除的通知，且将无法再与该设备通信。移除设备的影响可以得到缓解，因为 Joint Fabric 中其他设备对该设备的任何绑定（binding）或订阅（subscription）在 `Joint Fabric Datastore Cluster` 的上下文中都是已知的，从而可以在移除流程中一并移除，或者中止移除流程。

> **译注**：原文为 `all other Ecosystem Administrator will be notified, via Joint Fabric NodeList Attribute subscriptions`，其中 `Administrator` 原文为单数，`Joint Fabric NodeList Attribute` 实际指 `Joint Fabric Datastore Cluster` 的 `NodeList` 属性。

### 12.2.2. 节点 ID 生成（Node ID Generation）

任何新分配的节点 ID（Node ID）**必须**：

- 大于 `0x0000_0000_0000_0000`，且小于 `0xFFFF_FFEF_FFFF_FFFF`，表示位于运行态 NodeID（Operational NodeID）范围内的值（参见表 4，“Node Identifier Allocations”）；
- 经过检查以确保其在第 11.24 节“Joint Fabric Datastore Cluster”的 `NodeList` 属性中具有唯一性。

如果不满足这些约束条件，**必须**重新生成该节点 ID。

**建议**在有效范围内使用随机分配，以避免不得不重新生成节点 ID。

### 12.2.3. Anchor ICAC 要求（Anchor ICAC requirements）

Anchor ICAC **必须**是与 Anchor Administrator 对应的 ICAC。Anchor ICAC 的 Subject DN 中**必须**包含表 87“Standard DN Object Identifiers”中保留的 `org-unit-name` 属性，且其值为 `jf-anchor-icac`。Anchor ICAC **必须**仅由 Anchor CA 签发给 Anchor Administrator。

### 12.2.4. Joint Fabric ACL 架构（Joint Fabric ACL Architecture）

这是一组定义用于在 Joint Fabric 上下文中使用的 CASE Authenticated Tags（CAT）。结合 Anchor ICAC，这些 CAT 可以提供更高级别的安全性。

#### 12.2.4.1. Administrator CAT

`Administrator CAT` 旨在简化管理员节点组的管理，而不是去维护一个主体节点 ID（subject Node ID）列表。所有参与第 12.2 节“Joint Fabric”的设备**必须**包含一条 ACL 条目，用于向设置为 `Administrator CAT` 的 `CaseSubjectAdmin` 授予 `Administer` 权限。在将任意节点配网到第 12.2 节“Joint Fabric”的过程中，调用 `AddNOC` 命令时**必须**将 `CaseAdminSubject` 字段设置为 `Administrator CAT`。

> **译注**：原文在本节与第 12.2.4.2 节中将 ACL 条目对应的主体字段写作 `CaseSubjectAdmin`，紧随其后在 `AddNOC` 命令上下文中写作 `CaseAdminSubject`。译文均按原文保留。

任何作为第 12.2 节“Joint Fabric”管理员进行广播的节点，其 NOC 中**必须**包含 `Administrator CAT`。包含 `Administrator CAT` 的 NOC **可以**由任意第 12.2 节“Joint Fabric”管理员签发。

任何通过 DNS-SD 发现管理员节点并通过 CASE 连接到该节点的客户端，在对该节点采取任何操作之前，**必须**使用 Peer CASE Authenticated Tags 检查 NOC 中是否存在 `Administrator CAT`。为了验证该节点是否获授权在第 12.2 节“Joint Fabric”中充当管理员，此项检查是**必须**要求的。

如果 `Administrator CAT` 在希望参与第 12.2 节“Joint Fabric”的某个 Fabric 中已被使用，则其管理员首先需要采取必要步骤，将其更新为一个不重叠的 `Administrator CAT`。这可能涉及更新希望参与第 12.2 节“Joint Fabric”的节点上的 ACL 和 NOC。

由于 `Administrator CAT` 是 NOC 中的一个特殊主体可分辨名称（subject distinguished name），且 NOC **必须**仅由管理员签发，因此对其被用于获取未经授权的 `Administer` 访问权限的担忧得以缓解。

由用户发起并授权的对某个管理员管理节点权限的吊销，**必须**通过更新 `Administrator CAT` 来实现。Joint Fabric Anchor Administrator **必须**将 `Administrator CAT` 的版本号递增至高于当前值的值（例如，从 `0x0000` 递增至 `0x0001`），使用新版本的 `Administrator CAT` 更新所有未被吊销的管理员节点的现有凭证（NOC），并将主体列表包含旧版本 `Administrator CAT` 的所有节点的 ACL 条目更新为新版本的 `Administrator CAT`。这会产生吊销任何未收到包含新版本 `Administrator CAT` 的更新凭证（NOC）的管理员节点的 `Administer` 访问权限的效果。完成此操作需要访问第 12.2 节“Joint Fabric”中的所有节点，这项任务可能需要很长时间才能完成，或者如果某些节点永久离线或因其他原因无法访问，则可能永远无法完成。不过，任何永久离线的节点由于该不再受信任的管理员节点无法访问它们，因而可能不会面临风险。

#### 12.2.4.2. Anchor CAT

`Anchor CAT` 旨在将 `Administer` 权限限制在管理第 12.2 节“Joint Fabric”的管理员节点上，从而仅向 NOC 中包含 `Anchor CAT` 的第 12.2 节“Joint Fabric”Anchor 节点授予 `Administer` 访问权限。所有参与第 12.2 节“Joint Fabric”的管理员设备**必须**包含一条 ACL 条目，用于向设置为 `Anchor CAT` 的 `CaseSubjectAdmin` 授予 `Administer` 权限。在将任意管理员节点配网到第 12.2 节“Joint Fabric”的过程中，调用 `AddNOC` 命令时**必须**将 `CaseAdminSubject` 字段设置为 `Anchor CAT`。任何作为第 12.2 节“Joint Fabric”Anchor 或 Datastore 进行广播的节点，其 NOC 中**必须**包含 `Anchor CAT`。包含 `Anchor CAT` 的 NOC **必须**仅由第 12.2 节“Joint Fabric”的 Anchor ICAC 签发。

任何通过 DNS-SD 发现 Anchor 节点并通过 CASE 连接到该节点的客户端，在对该节点执行任何第 12.2 节“Joint Fabric”操作之前，**必须**使用 Peer CASE Authenticated Tags 检查 NOC 中是否存在 `Anchor CAT`，并检查该 NOC 是否链接至 Anchor ICAC。为了验证该节点是否获授权充当第 12.2 节“Joint Fabric”的 Anchor，此项检查是**必须**要求的。

如果 `Anchor CAT` 在希望参与第 12.2 节“Joint Fabric”的某个 Fabric 中已被使用，则其管理员首先需要采取必要步骤，将其更新为一个不重叠的 `Anchor CAT`。这可能涉及更新希望参与第 12.2 节“Joint Fabric”的节点上的 ACL 和 NOC。

### 12.2.5. Joint Commissioning Method (JCM)

支持 Joint Fabric 的配网方（Commissioner）和管理员（Administrator）**必须**实现此方法。

给定一个预先存在的 Matter Fabric（Fabric A），该 Fabric 由具有自身管理员和配网方节点的生态系统 A（Ecosystem A）管理，可以与另一个生态系统 B（Ecosystem B）创建一个 Joint Fabric。这使得生态系统 A 和生态系统 B 的所有设备能够使用单一的运行态信任根（operational root of trust）进行通信。任一生态系统都可以向新的 Joint Fabric 添加设备。Joint Commissioning Management（JCM）是生态系统 B 的管理员从生态系统 A 的 Anchor Administrator 处接收交叉签名（cross-signed）ICAC 的过程。虽然生态系统 A **可以**包含多个管理员节点，但只有 Anchor Administrator **必须**能够执行 JCM。

> **译注**：本段原文将 `JCM` 展开为 `Joint Commissioning Management (JCM)`，而本节标题及第 12.2.1 节均使用 `Joint Commissioning Method (JCM)`。

联合操作确保来自 Fabric A 和 Fabric B 的 ICA 均由 Anchor CA（被选定成为 Anchor Fabric 的那个 Fabric 的根 CA）签发，从而在原始 Fabric A、Fabric B 的所有设备以及所有新添加到“Joint Fabric”的设备之间建立共同信任。

Joint Fabric 包含多个生态系统，这些生态系统的 ICAC 由 Anchor CA 交叉签名。因此，所有参与第 12.2 节“Joint Fabric”的生态系统**必须**使用 ICAC 来签发 NOC。在 Joint Fabric 中，不允许使用不同于 Anchor CA 的根 CA 来签发 NOC。

在下图中，带有 Fabric A 的生态系统 A 充当 Anchor Fabric，带有 Fabric B 的生态系统 B 充当加入方 Fabric（joining fabric），以在这两个生态系统之间创建一个 Joint Fabric。以下是 JCM 步骤：

1. 生态系统 B 的管理员**必须**进入针对 JCM 的可配网（commissionable）状态。这**必须**通过以下两种方法之一实现：
   a. 生态系统 B 中另一个作为管理员的节点，通过 Fabric B 内的 CASE 会话指示生态系统 B 的管理员进入第 11.25.6.5 节“OpenJointCommissioningWindow”。
   b. 生态系统 B 的管理员使用特定于实现的方式调用第 11.25.6.5 节“OpenJointCommissioningWindow”，将自身置于可配网模式。
2. **必须**计算一个新的随机（RANDOM）配网口令（passcode），并使用相应的 PAKE passcode verifier 调用第 11.25.6.5 节“OpenJointCommissioningWindow”。新口令和鉴别码（discriminator）**必须**使用第 5.6.3.1 节“Presentation of Onboarding Payload for ECM”中为 ECM 描述的相同规则呈现给生态系统 A 的配网方。
3. 在生态系统 A 一侧，**必须**让用户知晓其可以选择使用第 5.1 节“Onboarding Payload”来启动 JCM 步骤。一旦选中该选项，生态系统 A 的配网方**必须**与生态系统 B 的管理员开始执行图 47“Commissioning flow diagram”中概述的步骤。
   a. 配网步骤持续推进，直到设备认证流程（Device Attestation Procedure，即初始阶段第 10 步）成功结束，标准错误处理行为保持不变。
4. 引入一个新步骤以验证针对生态系统 B 管理员的信任：
   a. 生态系统 A 的配网方**必须**搜索生态系统 B 管理员所有端点的 `Descriptor` 集群，查找 `Joint Fabric Administrator` 设备类型（该设备类型要求包含 `Joint Fabric Administrator` 集群）。
      i. 如果未找到 `Joint Fabric Administrator` 集群，流程**必须**终止，并**必须**通知用户生态系统 B 缺乏预期的功能。
      ii. 否则，包含 `Joint Fabric Administrator` 集群的端点**必须**保存为 `JointEndPointB`。
   b. 生态系统 A 的配网方**必须**检查由 `JointEndPointB` 上 `Joint Fabric Administrator` 集群的 `AdministratorFabricIndex` 所指示的 Fabric 使用的 NOC 是否包含 `Administrator CAT`。
      i. 如果验证失败，流程**必须**终止，并**必须**通知用户生态系统 B 的管理员不受信任。
   c. 生态系统 A 的配网方**必须**针对由 `JointEndPointB` 上 `Joint Fabric Administrator` 集群的 `AdministratorFabricIndex` 所指示的 Fabric（即与 Fabric B 对应的第 7.13.6 节“FabricIndex”）执行第 6.4.10 节“Fabric Table Vendor ID Verification Procedure”。
      i. 如果验证失败，流程**必须**终止，并**必须**通知用户生态系统 B 的管理员不受信任。
   d. 在生态系统 A 一侧，**必须**询问用户是否同意接入由 `AdministratorFabricIndex` 所指示的 Fabric。至少**必须**向用户呈现与所接入 Fabric 的 `VendorID` 关联的名称。
   e. 生态系统 A 的配网方**必须**将属于由 `AdministratorFabricIndex` 所指示的 Fabric 的 ICAC 的 `SubjectPublicKey` 保存为 `TrustedIcacPublicKeyB`。
5. 图 47“Commissioning flow diagram”**必须**继续执行初始阶段第 11 步与设置阶段第 3 步之间的原始步骤：
   a. 在 `AddNOC` 步骤期间，生态系统 B 的管理员**必须**在 Fabric A 内收到一个包含 `Administrator CAT` 的 NOC。`Administrator CAT` 的版本**必须**是 Fabric B 的 `Joint Fabric Datastore` 所持有的 `GroupList` 属性中相应条目所指示的版本。
      i. 如果该 NOC 不包含 `Administrator CAT`，则此命令**必须**按第 11.18.6.7.2 节“Handling Errors”中所述，通过返回 `StatusCode` 为 `InvalidNOC` 的第 11.18.6.10 节“NOCResponse”来处理错误。流程**必须**终止，并**必须**通知用户。
   b. 在 `AddNOC` 步骤期间，`CaseAdminSubject` 字段**必须**包含一个 `Anchor CAT`，该 `Anchor CAT` 在 Fabric A 中仅向生态系统 A 的 Anchor Administrator 授予对生态系统 B 管理员的 `Administer` 权限。`Anchor CAT` 的版本**必须**是 Fabric B 的 `Joint Fabric Datastore` 所持有的 `GroupList` 属性中相应条目所指示的版本。
      i. 如果 `CaseAdminSubject` 不包含 `Anchor CAT`，则此命令**必须**按第 11.18.6.7.2 节“Handling Errors”中所述，通过返回 `StatusCode` 为 `InvalidAdminSubject` 的第 11.18.6.10 节“NOCResponse”来处理错误。流程**必须**终止，并**必须**通知用户。
6. 引入一个新步骤以验证针对生态系统 A 管理员的信任：
   a. 生态系统 A 的管理员**必须**调用生态系统 B 管理员上属于 `JointEndPointB` 的 `Joint Fabric Administrator` 集群的第 11.25.6.9 节“AnnounceJointFabricAdministrator”命令。`EndpointID` 参数**必须**设置为生态系统 B 管理员上承载 `Joint Fabric Administrator` 的端点的值。
      > **译注**：原文此处写作 `on Ecosystem B Administrator`，但结合紧接着的子项 `i`（生态系统 B 管理员将该 `EndpointID` 保存为 `JointEndPointA`）以及步骤 `b`（生态系统 B 管理员读取生态系统 A 管理员上 `JointEndPointA` 处集群的 `AdministratorFabricIndex` 属性），这里很可能为原文笔误，本意应为 `on Ecosystem A Administrator`。译文按原文如实翻译。
      i. 生态系统 B 的管理员**必须**将该 `EndpointID` 的值保存为 `JointEndPointA`。
   b. 生态系统 B 的管理员**必须**读取生态系统 A 管理员上属于 `JointEndPointA` 的 `Joint Fabric Administrator` 集群的第 11.25.5.1 节“AdministratorFabricIndex”属性，并针对 `AdministratorFabricIndex` 所指示的 Fabric（即与 Fabric A 对应的第 7.13.6 节“FabricIndex”）执行第 6.4.10 节“Fabric Table Vendor ID Verification Procedure”。生态系统 B 的管理员**必须**检查发起访问的 Fabric 的 `RootPublicKey` 和 `FabricID`（位于 `FabricDescriptorStruct` 中）是否与 `AdministratorFabricIndex` 所指示的 Fabric 的 `RootPublicKey` 和 `FabricID` 匹配。
      i. 如果验证失败，流程**必须**终止，并**必须**通知用户生态系统 B 的管理员不受信任。
      > **译注**：本步骤是生态系统 B 管理员验证生态系统 A 管理员的信任关系，但原文此处仍写作 `Ecosystem B Administrator is not trusted`，疑为从步骤 4.b/4.c 复制粘贴时的笔误（本意可能为 `Ecosystem A Administrator is not trusted`）。译文按原文保留。
7. 生态系统 A 的管理员**必须**使用 `TrustedIcacPublicKeyB` 作为输入参数，执行 ICAC 交叉签名步骤。
   a. 若发生错误，流程**必须**终止，并**必须**通知用户。
8. 生态系统 B 的管理员**必须**将交叉签名的 ICAC（参见第 11.25.6.3 节“AddICAC”命令的第 11.25.6.3.1 节“ICACValue”参数）保存为 `JFCrossSignedICAC`。
9. 生态系统 B 的管理员**必须**将其自身 `Joint Fabric Administrator` 集群的第 11.25.5.1 节“AdministratorFabricIndex”属性设置为 Fabric A 在 `FabricDescriptorStruct` 中的索引。
10. **必须**执行第 5.5 节“Commissioning Flows”的设置阶段第 4 步（`CommissioningComplete`）。
11. **可以**通知用户生态系统 B 的管理员现已作为管理员接入与生态系统 A 组成的 Joint Fabric。在此通知中**宜**至少提供生态系统 A 的 `VendorID`，且用户**可以**拥有退出该 Joint Fabric 的选项（例如：用户不希望将生态系统 B 与 A 的 Vendor ID 合并）。

生态系统 B 的管理员现在**可以**使用 `Operational Credentials` 集群中的以下命令更新 Fabric B 中的每个节点以加入 Fabric A：

1. 通过使用第 11.18.6.13 节“AddTrustedRootCertificate”并将 `RootCACertificate` 参数设置为 Fabric A 的 RCAC，来更新第 11.18.5.5 节“TrustedRootCertificates”。
2. 使用 `AddNOC` 更新节点运行凭证（Node Operational Credentials）：
   a. `NOCValue` **必须**包含由 `JFCrossSignedICAC` 签发的 NOC。`NOCValue` 的 Subject DN **必须**编码一个 `matter-fabric-id` 属性，其值**必须**与 `JFCrossSignedICAC` 中 `matter-fabric-id` 属性的值相同。
   b. `ICACValue` 参数**必须**设置为 `JFCrossSignedICAC` 的值。
   c. `IPKValue` 参数**必须**设置为 Fabric A 的 `Joint Fabric Datastore` 所持有的 `GroupKeySetList` 中找到的 IPK 值。
   d. `CaseAdminSubject` **必须**包含一个 `Administrator CAT`，其版本由 Fabric B 的 `Joint Fabric Datastore` 所持有的 `GroupList` 属性中的相应条目指示。
      > **译注**：此处原文第 c 项引述 `Fabric A` 的 `Joint Fabric Datastore`，而第 d 项引述 `Fabric B` 的 `Joint Fabric Datastore`，译文按原文保留。
   e. `AdminVendorId` 字段**必须**设置为本地 Fabric 表中 `AdministratorFabricIndex` 下找到的 `AdminVendorIdValue` 的值。
3. 使用第 11.18.6.12 节“RemoveFabric”命令移除旧的可信根 CA 证书及关联的 Fabric B。

每次从 Fabric B 向 Fabric A 共享新节点或节点子集时，**可能**需要用户同意（User Consent）。在将节点从 Fabric B 移至 Fabric A 的过程中，生态系统 B **必须**在 Fabric B 的 Anchor Administrator 所拥有的 `Joint Fabric Datastore` 集群上调用所需命令以移除这些节点，并在生态系统 A 的 Anchor Administrator 所拥有的 `Joint Fabric Datastore` 集群上调用所需命令以添加这些节点。

![图 111. Joint Commissioning 步骤（Joint Commissioning Steps）](figures/figure-111.png)

#### 12.2.5.1. 用户同意范围（Scope of User Consent）

在配网 `Joint Fabric Administrator` 之前，**必须**请求用户同意在生态系统之间启用 Joint Fabric 功能。每个加入 Joint Fabric 的生态系统在发起 JCM 之前，都**必须**独立地请求用户同意。

#### 12.2.5.2. 发现（Discovery）

用户**必须**能够通过该生态系统中设备的合适界面启用 JCM。例如，移动应用程序、Web 配置界面或设备端界面。

#### 12.2.5.3. Vendor ID 验证（Vendor ID Validation）

Joint Fabric 要求参与 Joint Fabric 的各 Fabric 执行相互的 Vendor ID 验证，以便确信所声明 Vendor ID 的真实性。Vendor ID 验证**必须**通过使用第 6.4.10 节“Fabric Table Vendor ID Verification Procedure”来实现。

#### 12.2.5.4. ICAC 交叉签名（ICAC Cross Signing）

在 Fabric B 中同时充当管理员的加入方设备，一旦按照 Joint Commissioning Method 成为 Fabric A 的管理员，**必须**获得签发链接至 Fabric A 的 Anchor CA 的 NOC 的能力。为简便起见，该加入方设备将被称为加入方管理员（joining Administrator）。

为获得此能力，它**必须**接收由 Fabric A 的 Anchor Administrator 签发的 ICAC。交叉签名意味着链接至 Fabric A 的 Anchor CA 的 ICAC 的 `SubjectPublicKey`，与该加入方管理员的第 11.25.5.1 节“AdministratorFabricIndex”所指示的 Fabric（即 Fabric B）关联的 ICAC 的 `SubjectPublicKey` 相同。

ICA 交叉签名流程的前提条件是针对该加入方管理员的第 11.25.5.1 节“AdministratorFabricIndex”所指示的 Fabric 执行 `Fabric Table Vendor ID Verification Procedure`。此外，该 Fabric 的公开 ICAC **必须**作为受信任的 `SubjectPublicKey` 输入参数传递给该流程，并且**必须**使用 `ec-pub-key`、`pub-key-algo` 和 `ec-curve-id` 的特定规则进行编码。

> **译注**：原文此处存在重复单词拼写错误 `FabricFabric Table Vendor ID Verification Procedure`，译文已按语义还原为 `Fabric Table Vendor ID Verification Procedure`。

ICAC 交叉签名流程由 Fabric A 的 Anchor Administrator 通过向加入方管理员发送第 11.25.6.1 节“ICACCSRRequest”命令来启动。加入方管理员**必须**按 PKCS #10 `[RFC2986]` 所述创建一个证书签名请求（ICA CSR）：

1. ICAC CSR **必须**包含使用其预安装 ICAC 的私钥生成的签名（参见 `[RFC2986]` 第 4.2 节 `SignatureAlgorithm`）。
2. 与用于签署 ICA CSR 的私钥相关联的公钥**必须**出现在 ICA CSR 的 `SubjectPublicKey` 中。
3. **必须**存在的最少属性如下图所示。
4. 一旦创建了 ICAC CSR，**必须**将其以 DER 编码字符串形式放在第 11.25.6.2 节“ICACCSRResponse”命令的 `ICACCSR` 参数中发送。

`ICACSR`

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

> **译注**：原文代码块上方标题拼作 `ICACSR`，其余正文多处写作 `ICAC CSR`、`ICA CSR` 或命令参数名 `ICACCSR`。

ICA 交叉签名要求 Anchor Administrator 接收并验证证书签名请求。验证步骤如下：

1. ICAC CSR 遵循 PKCS #10 `[RFC2986]` 中的编码和规则。
2. **必须**使用受信任的 `SubjectPublicKey` 验证签名。
3. 通过使用 `ec-pub-key`、`pub-key-algo` 和 `ec-curve-id` 的特定规则，将 ICA CSR 的 Subject Public Key Info 转换为等效的 Matter 证书 TLV 值。
   a. `ec-pub-key`、`pub-key-algo`、`ec-curve-id` 的值**必须**与受信任的 `SubjectPublicKey` 中的值匹配。
4. 成功后，ICA 的证书**必须**由 Anchor Administrator 的根 CA 签发，以使该 ICAC 链接至 Anchor Administrator 的 RCAC。
   a. Subject DN **必须**编码一个 `matter-fabric-id` 属性。该属性的值**必须**与 Anchor Fabric 的 Fabric ID 相同。
5. ICAC **必须**在第 11.25.6.3 节“AddICAC”命令的 `ICAC` 字段中返回。如果上述任何验证检查失败，服务端**必须**立即终止流程并通知用户。

### 12.2.6. Anchor Administrator 选择（Anchor Administrator Selection）

Anchor Administrator 选择是由用户选定 `Joint Fabric Administrator` 的过程。鉴于 `Joint Fabric Administrator` 承担着额外职责，例如第 12.2.5.4 节“ICAC Cross Signing”、承载 `Joint Fabric Datastore` 以及作为唯一允许发出 `Joint Fabric Datastore` 更新的实体，该角色的分配**必须**基于用户的意愿和同意。该角色**必须**在使用第 12.2.5 节“Joint Commissioning Method (JCM)”创建 Joint Fabric 时分配，或者**可以**使用转移 Anchor（Transfer Anchor）流程转移给另一个 `Joint Fabric Administrator`，这两种情况均要求遵循第 11.20.3.4 节“Obtaining user consent for updating software”。

> **译注**：原文此处引用第 11.20.3.4 节“Obtaining user consent for updating software”（属于 OTA 软件更新相关章节的交叉引用），译文按原文保留。

转移 Anchor 流程允许将 Anchor Administrator 角色从一个 `Joint Fabric Administrator` 转移到另一个 `Joint Fabric Administrator`。当需要将当前的 Anchor Administrator 替换为另一个 `Joint Fabric Administrator` 时发起此流程，并由用户控制。

当移除某个 Anchor Administrator 并选择新的 Anchor CA 时，用户**必须**提供同意。在下面的示例中，当前 Anchor Administrator 被从 Joint Fabric 中移除，用户已选定一个候选管理员晋升为 Anchor Administrator。为清晰起见，Joint Fabric Anchor Administrator A 正被替换为候选 Joint Fabric Administrator B。

用户同意**必须**是双向的：

- 在管理员 A 一侧，用户同意允许将 Anchor 角色转移给管理员 B。
- 在管理员 B 一侧，用户同意允许从管理员 A 接收 Anchor 角色。

Anchor 转移流程如下：

1. 管理员 B **必须**：
   a. 向管理员 A 发送第 11.25.6.6 节“TransferAnchorRequest”，以将自身设置为 Joint Fabric Anchor Administrator。
   b. 在发送第 11.25.6.6 节“TransferAnchorRequest”命令之前获得用户同意。
2. 管理员 A **必须**：
   a. 检查管理员 B 在 CASE 会话期间使用的 NOC 是否包含 `Administrator CAT`。
   b. 检查用户是否已提供允许将 Anchor 角色转移给其他管理员的同意。如果未提供，则**必须**发送 `StatusCode` 设置为 `TransferAnchorStatusNoUserConsent` 的第 11.25.6.7 节“TransferAnchorResponse”命令，并在此停止流程。
   c. 检查所有类型为 `DatastoreStatusEntryStruct` 的 Datastore 条目。如果其中任何条目的值等于 `Pending` 或 `DeletePending`，则**必须**发送 `StatusCode` 设置为 `TransferAnchorStatusDatastoreBusy` 的第 11.25.6.7 节“TransferAnchorResponse”命令，并在此停止流程。
   d. 通过将 Datastore 的 `StatusEntry` 设置为 `DeletePending`，将 `Joint Fabric Datastore` 置于只读状态。
   e. 停止在 `JF` TXT 键内通过 DNS-SD 广播 Administrator、Anchor 和 Datastore 能力。
3. 所有其他 `Joint Fabric Administrator` **必须**：
   a. 一旦检测到 Datastore 的 `StatusEntry` 等于 `DeletePending`，就停止向 Joint Fabric 配网任何新设备。
4. 管理员 B **必须**：
   a. 从管理员 A 复制（通过属性读取、BDX）`Joint Fabric Datastore`。
   b. 将 Datastore 的 `StatusEntry` 设置为 `Committed`。
   c. 将 Datastore 的 `AnchorNodeId` 属性值设置为其自身节点 ID 的值。
   d. 递增第 12.2.4.1 节“Administrator CAT”的版本。
   e. 在其他 `Joint Fabric Administrator` 上使用 `Operational Credentials` 集群的以下命令：
      i. 通过使用第 11.18.6.13 节“AddTrustedRootCertificate”更新第 11.18.5.5 节“TrustedRootCertificates”。
      ii. 使用 `AddNOC` 更新节点运行凭证（Node Operational Credentials）。NOC **必须**包含更新后的 `Administrator CAT` 版本。
   f. 为自己签发包含更新版本 `Anchor CAT` 的新 NOC。
   g. 通过在 `JF` TXT 键内广播 Administrator、Anchor 和 Datastore 能力，将自身设置为新的 Datastore 提供方和 Anchor Administrator。
   h. 向管理员 A 发送第 11.25.6.8 节“TransferAnchorComplete”，以宣布向 Anchor Administrator 的切换已完成。
5. 所有其他 `Joint Fabric Administrator` **必须**：
   a. 在通过 `JF` TXT 键的服务发现（Service Discovery）发现新的 Datastore 能力后，订阅新的 Datastore 提供方（管理员 B）。
   b. 检查新的 Datastore 提供方（管理员 B）在首次 CASE 会话期间使用的 NOC 是否包含第 12.2.4.2 节“Anchor CAT”，并且该 NOC 是否链接至 Anchor ICAC。
   c. 向通过服务发现（`JF` TXT 键中设置了 Administrator 和 Anchor 标志）发现的新 Joint Fabric Anchor Administrator 请求 ICA 交叉签名。
   d. 使用第 11.18.6.12 节“RemoveFabric”命令从受旧 Anchor CA 管辖的 Fabric 中移除设备。
   e. 开始使用新的 ICAC 签发 NOC，并将设备配网到 Joint Fabric 中。

### 12.2.7. 管理员移除（Administrator Removal）

由于第 12.2 节“Joint Fabric”具有受 Joint Fabric Anchor CA 信任的多个中间 NOC 证书颁发机构（Intermediate NOC Certificate Authorities），因此**必须**执行以下步骤以从第 12.2 节“Joint Fabric”中移除一个中间 NOC 证书颁发机构。

第 11.18.6.12 节“RemoveFabric”概述了一条警告（Warning），该警告**必须**适用于此处移除 `Joint Fabric Administrator` 的操作。

1. Joint Fabric Anchor Administrator **必须**向用户已同意移除的 Joint Fabric Admin 发送第 11.18.6.12 节“RemoveFabric”命令。
2. `Joint Fabric Administrator` **必须**从 `Joint Fabric Datastore` 中移除将要退出的管理员。
3. 将要退出的管理员**必须**移除指定的 Fabric 并删除所有关联的以 Fabric 为作用域（fabric-scoped）的数据。
4. Joint Fabric Anchor Administrator **必须**递增第 12.2.4.1 节“Administrator CAT”的版本并给自己签发一个新的 NOC。
5. 管理员 B **必须**为所有 `Joint Fabric Administrator` 设置新的 NOC。

> **译注**：原文第 5 步突然出现 `Administrator B`（疑为从第 12.2.6 节残留的命名，本意很可能是指 `Joint Fabric Anchor Administrator`）。译文按原文保留。

#### 12.2.7.1. 安全注意事项（Security Consideration）

Matter 目前不包含任何供可信根证书（Trusted Root Certificate）吊销先前已签发 ICAC 的方法。因此，为确保将 `Joint Fabric Administrator` 可靠无误地从 Joint Fabric 中移除，Anchor Administrator **宜**如第 12.2.6 节“Anchor Administrator Selection”中所述触发向新可信根证书的切换。在这种情况下，新的 Anchor 可以由与旧 Anchor 相同的生态系统运行，但新的可信根证书不会向待移除的 `Joint Fabric Administrator` 签发 ICAC。

## 12.3. 用户同意（User Consent）

希望让已配网节点加入另一个 Fabric（从而加入另一个安全域，Security Domain）的用户，通过指示现有管理员来提供同意；该管理员**必须**使用第 5.6.4 节“Open Commissioning Window”中概述的步骤将该节点置于配网模式。管理员**必须**提供一种机制，以便用户能够以此方式向其发出指示。

## 12.4. 管理员辅助配网方法（Administrator-Assisted Commissioning Method）

管理员**必须**支持使用第 5.6.3 节“Enhanced Commissioning Method (ECM)”中描述的强制方法在节点上打开配网窗口（commissioning window）。所有节点**必须**支持使用第 5.6.3 节“Enhanced Commissioning Method (ECM)”中描述的强制方法被打开配网窗口。

如果节点支持第 5.6.2 节“Basic Commissioning Method (BCM)”中描述的可选方法，管理员**可以**使用该可选方法在节点上打开配网窗口。

## 12.5. 节点行为（Node Behavior）

节点**必须**承载第 11.19 节“Administrator Commissioning Cluster”。该集群暴露了允许在规定时间内进入配网模式的命令，且这些命令**必须**通过 CASE 安全通道调用。参见第 11.19.8.1 节“OpenCommissioningWindow”和第 11.19.8.2 节“OpenBasicCommissioningWindow”。在此类配网窗口期间，节点**必须**保持其现有配置（例如其运行态网络连接和身份标识），并且**宜**允许来自其他节点的正常交互。

## 12.6. Fabric Synchronization

### 12.6.1. 引言（Introduction）

Fabric Synchronization 特性支持在无需用户对每个设备逐一干预的情况下，将设备从一个 Fabric 配网到另一个 Fabric。它定义了可供多个生态系统/控制器相互通信的机制，以简化用户体验。

下图展示了两个生态系统/控制器在完成单次设置序列后如何进行通信。

![图 112. 两个已同步 Fabric 的示例（Example of two synchronized fabrics）；图 113. 支持 Fabric Synchronization 的设备组成（Composition of a device supporting Fabric Synchronization）](figures/figure-112-113.png)

> **译注**：提取的插图文件 `figures/figure-112-113.png` 同时包含原书的图 112（上，对应第 12.6.1 节）和图 113（下，对应第 12.6.3 节），且图 112 顶部边缘在原提取图中略有裁切。

### 12.6.2. 术语（Terminology）

生态系统内支持 Fabric Synchronization 的组件将被称为 **Fabric Synchronizing Administrator**。这包括 `Aggregator` 和 `Fabric Administrator` 节点。

在生态系统之间被同步的设备将被称为 **Synchronized Device**。

### 12.6.3. Fabric Synchronization 组成（Fabric Synchronization Composition）

当 `Aggregator` 满足 `FabricSynchronization` 条件，或者一个或多个 `Bridged Node` 满足 `FabricSynchronizedNode` 条件时，即存在 Fabric Synchronization。（参见 Device Library 中的 `Aggregator` 和 `Bridged Node`。）

*图 113（支持 Fabric Synchronization 的设备组成，Composition of a device supporting Fabric Synchronization）见上文 `figures/figure-112-113.png` 下半部分。*

支持 Fabric Synchronization 的 `Aggregator` **必须**由以下组件组成。

#### 12.6.3.1. Matter Fabric Administrator Node

提供 `Aggregator` 的设备**必须**能够在其 Fabric 上配网节点。

#### 12.6.3.2. Aggregator Node

当支持 Fabric Synchronization 时，满足 `FabricSynchronization` 条件的 `Aggregator`（参见 Device Library，`Aggregator`）**必须**在 `Descriptor` 集群的 `PartsList` 包含以下端点的端点上实现。

**Commissioner Control Cluster**

`Commissioner Control Cluster` 使另一个支持 Fabric Synchronization 的设备能够建立双向同步关系，而无需用户为某个设备扫描 QR 码或输入手动配对码（Manual Pairing Code，如 ECM 流程中使用的那样）。

当 `Commissioner Control Cluster` 中的 `SupportedDeviceCategories` 属性设置了 `FabricSynchronization` 位时，**必须**支持 Fabric Synchronization。

**Bridged Node Endpoint(s)**

每个呈现出来的符合 `FabricSynchronizedNode` 条件（参见 Device Library，`Bridged Node`）的 `Bridged Node` 端点，代表一个可被同步的设备（即一个 Synchronized Device）。

满足 `FabricSynchronizedNode` 条件的 `Bridged Node` 通过以下方式支持在 Fabric 之间同步设备：

- `Bridged Node` **必须**包含 `Ecosystem Information Cluster`。（支持发现与目录同步。）
- 当用户同意共享设备时，`Bridged Node` **必须**包含 `Administrator Commissioning Cluster`。（支持在 Fabric 之间同步设备。）
- 如果 Synchronized Device 是间歇连接设备（Intermittently Connected Device, ICD），`Bridged Node` **宜**支持 `Bridged Device Basic Information Cluster` 中的 `BridgedICDSupport` 特性。（支持与 ICD 通信。）

### 12.6.4. 防止设备重复（Preventing Device Duplication）

Fabric Synchronizing Administrator **不宜**将设备配网到它们已经所在的同一个 Fabric 上。为避免这种情况，Fabric Synchronizing Administrator **宜**检查潜在 Synchronized Device 的 `Bridged Device Basic Information Cluster` 中的 `UniqueID`，并且如果 `Bridged Device Basic Information Cluster` 中存在 `VendorID` 和 `ProductID` 字段，**宜**一并检查。如果所提供的 `UniqueID`、`ProductID` 和 `VendorID` 的所有值都与 Fabric Synchronizing Administrator 的 Fabric 上某个已知设备匹配，则它**不宜**尝试配网该设备。

#### 12.6.4.1. 缺失 UniqueID（Missing UniqueID）

`Basic Information Cluster` 中的 `UniqueID` 字段是在本规范初始版本发布之后才成为强制项的。因此，须执行以下操作以支持没有 `UniqueID` 的设备。

当 Fabric Synchronizing Administrator 配网一个 Synchronized Device 时，它**必须**持久化并维护与另一个 Fabric Synchronizing Administrator 所暴露的 `Bridged Device Basic Information Cluster` 中的 `UniqueID` 的关联。

如果 Fabric Synchronizing Administrator 暴露了一个在 `Basic Information Cluster` 中没有 `UniqueID` 的 Synchronized Device，则该 Fabric Synchronizing Administrator **必须**生成并持久化一个新的 `UniqueID`，以用于 `Bridged Device Basic Information Cluster`。

#### 12.6.4.2. 统一生成的 UniqueID（Unifying Generated UniqueID）

当 Fabric Synchronizing Administrator 为了配网而与 Synchronized Device 建立 PASE 会话时，该 Fabric Synchronizing Administrator **宜**按如下方式验证该设备尚未存在于目标 Fabric 上：

- Fabric Synchronizing Administrator **可以**检查 `Basic Information Cluster` 中是否存在 `UniqueID`。如果存在 `UniqueID`，Fabric Synchronizing Administrator 可以跳过以下检查。
- 如果不存在 `UniqueID` 或未进行检查，Fabric Synchronizing Administrator **宜**检查 Fabric 表（Fabric Table）中是否已存在目标 Fabric。
  - 如果已存在，Fabric Synchronizing Administrator **不宜**完成配网，并且**宜**通过持久化另一个 Fabric Synchronizing Administrator 的 `Bridged Device Basic Information Cluster` 所暴露的 `UniqueID`，来避免将来尝试配网该设备（或建立 PASE 会话）。（如果该 Fabric Synchronizing Administrator 通过 `Bridged Node` 端点暴露该设备，则它**宜**通过自身的 `Bridged Device Basic Information Cluster` 暴露该 `UniqueID`。）
  - 如果不存在，Fabric Synchronizing Administrator **可以**继续配网流程。

为了避免陷入反复检查设备并更新 `Bridged Device Basic Information Cluster` 中 `UniqueID` 的潜在循环，需要制定缓存与平局决胜（tie-breaker）策略。如果 Fabric Synchronizing Administrator 由于在 PASE 会话期间检查 Fabric 表时检测到重复而更新了其 `Bridged Device Basic Information Cluster`，则它**宜**执行以下操作：

- Fabric Synchronizing Administrator **宜**创建一个以 Synchronized Device 的 `NodeID` 为作用域的先前已知 `UniqueID` 缓存。该缓存**宜**为每个 `NodeID` 至少提供 5 个条目的空间。
- 如果某个 Fabric Synchronizing Administrator（以下简称 A）从另一个 Fabric Synchronizing Administrator（以下简称 B）的 `Bridged Device Basic Information Cluster` 接收到一个 `UniqueID`，该值与缓存中的某个条目匹配，但不是客户端 Fabric Synchronizing Administrator（A）的 `Bridged Device Basic Information Cluster` 中当前呈现的条目，则 Fabric Synchronizing Administrator（A）**宜**将其 `Bridged Device Basic Information Cluster` 中的 `UniqueID` 设置为缓存中按字典序（lexicographically）小于所有其他条目的值。

### 12.6.5. Synchronized Devices 的设备名称与位置变更（Changes to device and locations of Synchronized Devices）

Fabric 管理员通常拥有有关 Synchronized Devices 拓扑结构或逻辑分组的信息，在与其他管理员共享时，这些信息可能对用户有所帮助。

例如，考虑一个包含 50 盏灯的 Fabric。如果没有位置（如房间）和设备命名信息，用户在已同步的控制器上只会看到一个包含 50 盏灯的列表，而不知道这些灯分别位于哪个位置。

通常，用户有某种方式（例如厂商提供的应用程序）为 Synchronized Devices 分配名称，或者名称可能由管理员自动分配。有时这些名称会被写入设备上的 `Basic Information Cluster`，而有时管理员不会将这些名称写入 `Basic Information Cluster`。

Fabric Synchronizing Administrator **宜**在关联端点的 `Ecosystem Information Cluster` 中暴露此类名称。Fabric Synchronizing Administrator **可以**在关联端点的 `Basic Information Cluster` 中暴露此类名称。

如果 Fabric Synchronizing Administrator 为某个 Synchronized Device 在 `Basic Information Cluster` 中暴露了此类名称，则在 `Ecosystem Information Cluster` 中**必须**暴露相同的关联名称。

类似地，用户通常有某种方式分配和更改位置（例如房间/区域）名称。此类分组**可以**也由管理员自动应用。

Fabric Synchronizing Administrator **宜**如上所述使用 `Ecosystem Information Cluster` 暴露此类分组。

希望收到此类名称或位置变更通知的节点**宜**监听 `Ecosystem Information Cluster` 的变更。

Fabric Synchronizing Administrator **可以**允许（例如通过厂商应用程序）其用户限制是否向该 Fabric 暴露全部或部分 `Ecosystem Information Cluster`。

### 12.6.6. Synchronized Devices 集合变更（Changes to the set of Synchronized Devices）

Matter 设备可以通过特定于管理员的方式添加到 Synchronized Devices 集合中或从中移除。例如，用户可以使用厂商提供的应用程序来禁用特定设备的同步。当 Synchronized Devices 集合发生更新时，Fabric Synchronizing Administrator **必须**：

- 更新 Root Node 端点以及承载 `Aggregator` 设备类型的端点上 `Descriptor` 集群的 `PartsList` 属性。
- 根据新的 Synchronized Devices 集合更新所暴露的端点及其描述符（descriptors）。

希望收到添加/移除设备通知的节点**宜**监听 Root Node 端点以及承载 `Aggregator` 设备类型的端点上 `Descriptor` 集群中 `PartsList` 属性的变更。

Synchronized Devices 的端点分配**必须**按照动态端点分配（Dynamic Endpoint allocation）中的说明执行。

### 12.6.7. Fabric Synchronization 关系（Fabric Synchronized Relationships）

Fabric Synchronizing Administrator 的每个客户端生态系统（每个生态系统可能有多个唯一客户端）都将使用该客户端生态系统的 Fabric 来配网 `Aggregator`。各个客户端生态系统都将拥有自己专用的、相互隔离的 Fabric，该 Fabric 与 `Aggregator` 用于同 Matter 设备交互的 Fabric 相互分离。

这种关系可以在概览图中看到。在该图中，生态系统 E1 可以从生态系统 E1 的 Fabric 直接访问生态系统 E2 的所有设备和 `Aggregator`。这无需在生态系统 E1 的 Fabric 上向生态系统 E2 授予任何访问权限即可实现。

### 12.6.8. Fabric Synchronization 设置流程（Setup flow for Fabric Synchronization）

本节将介绍通用的设置序列，各生态系统**可以**对其进行扩展以提供所需的配置选项级别。

#### 12.6.8.1. Fabric Synchronization 双向认证（Fabric Synchronization Mutual Authentication）

作为启用 Fabric Synchronization 特性的前置条件，各生态系统**可以**等待两个生态系统的双向配网全部完成后，再暴露任何 `Bridged Node`。此时，两个生态系统都已收到来自对方的设备认证（device attestation）。

#### 12.6.8.2. 用户同意范围（Scope of User Consent）

在配网 Fabric Synchronizing Administrator 之前或之后，**必须**请求用户同意在生态系统之间启用 Fabric Synchronization 功能。这与现有的单设备管理员辅助配网（Administrator-Assisted Commissioning）同意模型一致，该模型在共享 Matter 设备时要求获得用户同意。

每个生态系统都**必须**独立地请求用户同意。这可以在配网该设备之前或之后完成。

与多管理员（Multi-Admin）流程类似，在共享操作完成后，第二个管理员现在可以根据用户给予第二个生态系统的同意，对该设备和/或数据执行额外的共享操作。

#### 12.6.8.3. 起始条件（Starting Condition）

为演示设置流程，考虑两个提供 Fabric Synchronization 的生态系统。它们可能在各自的独立 Fabric 上已经配网了现有的 Matter 设备。

![图 114. Fabric Synchronization 设置——起始条件示例（Fabric Synchronization Setup - Example Starting Condition）](figures/figure-114.png)

> **译注**：原提取图 `figures/figure-114.png` 顶部边缘略有裁切。

#### 12.6.8.4. 在两个生态系统之间启用 Fabric Synchronization（Enabling Fabric Synchronization Between Two Ecosystems）

**用户操作摘要（资料性，User Action Summary (Informational)）**

为发起 Fabric Synchronization 的设置，厂商特定的设置流程**宜**包含以下步骤：

1. 扫描待配网方（Commissionee）Fabric Synchronizing Administrator 的 QR 码，或输入其手动配对码（Manual Pairing Code）。这类似于当前针对 Matter 设备的管理员辅助配网（Administrator-Assisted Commissioning）。
2. 在两个生态系统上给予同意并配置关系。（待配网方生态系统**可以**在提供 QR 码或手动配对码之前提供一个配置步骤。）

如果启用了完整的双向 Fabric Synchronization，设置流程的最终结果将类似于引言中的示例。

**发起发现（Initiating Discovery）**

用户**必须**能够通过某生态系统中设备的合适界面，为该生态系统的 Fabric Synchronization 特性启用管理员辅助配网。例如，移动应用程序、Web 配置界面或设备端界面。

通过 DNS-SD 广播其存在的 Fabric Synchronizing Administrator 将被指定为待配网方（Commissionee）。执行服务发现的 Fabric Synchronizing Administrator 将被指定为配网方（Commissioner）。

待配网方**必须**向用户提供手动配对码（Manual Pairing Code），并且**可以**向用户提供 QR 码，以发起配网方对待配网方的配网。

**发现（Discovery）**

待配网方**必须**通过 DNS-SD 广播其存在（参见第 5.4.2.7 节“Using Existing IP-bearing Network”和第 4.3.1 节“Commissionable Node Discovery”）。

配网方**可以**发现该待配网方设备，并在用户采取进一步操作之前向用户提供通知。

![图 115. Fabric Synchronization 设置——已建立配网方关系；图 116. Fabric Synchronization 设置——前向配网完成](figures/figure-115-116.png)

> **译注**：提取的插图文件 `figures/figure-115-116.png` 同时包含原书的图 115（上，对应“发现”步骤之后）和图 116（下，对应“前向配网”步骤之后），且图 115 顶部边缘在原提取图中略有裁切。

**前向配网（Forward Commissioning）**

随后，用户**必须**能够使用来自配网方的已提供 QR 码或手动配对码，在另一个具有 Fabric Synchronization 特性的管理员上发起配网。

配网方**必须**使用并发连接配网流程（Concurrent connection commissioning flow）中概述的步骤对待配网方进行配网。

配网完成后，待配网方 Fabric Synchronizing Administrator 的 `Aggregator` 现在将可在由配网方管理的 Fabric 上访问。

*图 116（Fabric Synchronization Setup - Forward Commissioning Complete）见上文 `figures/figure-115-116.png` 下半部分。*

**反向配网（Reverse Commissioning）**

在配网方完成对待配网方的配网后，配网方**宜**使用 `Commissioner Control Cluster` 发起反向配网（Reverse Commissioning）。

> **说明（NOTE）**：待配网方 Fabric Synchronizing Administrator **可以**选择在启用 Fabric Synchronization 之前要求完成反向配网。

![图 117. Fabric Synchronization 设置——反向配网完成（Fabric Synchronization Setup - Reverse Commissioning Complete）](figures/figure-117.png)

> **译注**：原提取图 `figures/figure-117.png` 顶部边缘略有裁切。

**Fabric Synchronization 配置（Fabric Synchronization Configuration）**

在配网（以及可选的反向配网）之后或之前，用于 Fabric Synchronization 特性的合适设备界面**必须**根据“用户同意范围（Scope Of User Consent）”请求用户同意在 Fabric 之间同步设备。

以下是可配置选项的示例：

- Fabric Synchronization 特性**可以**请求用户对所有 Synchronized Devices 给予同意，或者分别对更小的子集请求同意。
- Fabric Synchronization 特性**可以**请求用户同意在有新的 Synchronized Devices 被配网时自动执行此操作。
- Fabric Synchronization 特性**可以**请求用户同意共享 Synchronized Device 的元数据，例如设备名称和位置。

**Fabric Synchronization**

一旦配网和配置完成，各生态系统现已准备好同步它们的 Fabric。

Fabric Synchronizing Administrator **必须**按照用户的配置配网已同步的设备（synchronized devices）。

Matter 设备的配网**必须**按以下步骤执行：

1. 通过识别 Fabric Synchronizing Administrator 内 `Aggregator` 的 `PartsList` 中指定的端点，发现可供配网的 Synchronized Devices。
2. 通过检查 `Bridged Device Basic Information Cluster` 中是否存在 `BridgedICDSupport` 特性，识别 Synchronized Device 是否支持该特性。
   a. 如果存在 `BridgedICDSupport` 特性，客户端**可以**使用 `BridgedICDSupport` 特性来确保设备处于活动状态。
3. 通过向在 `PartsList` 中指定且存在 `Administrator Commissioning Cluster` 的 `Bridged Node` 设备类型端点上所暴露的 `Administrator Commissioning Cluster` 发送 `OpenCommissioningWindow` 命令，来发起配网。
4. 使用增强配网方法（Enhanced Commissioning Method）完成配网。

![图 118. Fabric Synchronization 设置——设置完成（Fabric Synchronization Setup - Setup Complete）](figures/figure-118.png)

**设备交互摘要（Device Interaction Summary）**

下面的时序图总结了上述步骤中所描述的 Fabric Synchronizing Administrator 之间的交互。

![图 119. Fabric Synchronization 设置——完整流程示例（Fabric Synchronization Setup - Example Complete Flow）](figures/figure-119.png)

> **译注**：原提取图 `figures/figure-119.png` 顶部边缘略有裁切。
