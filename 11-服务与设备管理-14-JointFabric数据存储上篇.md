## 11.24. Joint Fabric 数据存储集群（Joint Fabric Datastore Cluster）

Joint Fabric 数据存储集群（Joint Fabric Datastore Cluster）是一个为 Joint Fabric 管理员（Administrator）提供管理机制的集群，用于管理 Joint Fabric 中的节点（Node）集合、组（Group）集合以及各节点间的组成员关系。

当生态管理员节点（Ecosystem Administrator Node）配网加入 Joint Fabric 时，该生态管理员节点并不知道当前存在哪些节点和组，也不了解用户所提供的与 Joint Fabric 相关的设置信息。为解决这一信息缺失问题，Joint Fabric Datastore 提供了所有生态管理员维持对 Joint Fabric（包括节点、组、设置和权限）一致性视图所需的信息。

Joint Fabric Datastore 包含 Joint Fabric 的访问控制配置——包括组、组密钥、组成员关系（通过绑定（Binding）和 ACL 条目表示），以及每个组的 `CAT` 值和版本。本节描述了如何通过 Joint Fabric Datastore 对 Joint Fabric 访问控制配置执行所有变更：变更首先写入 Datastore，其中受影响的各节点配置会被标记为待处理（pending）；随后 Datastore 负责将该变更传播至所有受影响的节点，并将其逐节点（有时还包括逐端点）的待处理状态更新为已提交（committed）。

Joint Fabric Datastore 集群服务端**必须**（SHALL）仅在充当 Joint Fabric 锚点管理员（Joint Fabric Anchor Administrator）的节点上可访问。当不充当 Joint Fabric 锚点管理员时，Joint Fabric Datastore 集群**不得**（SHALL NOT）可访问。

对 Joint Fabric Datastore 集群服务端的 `Admin` 级访问权限**必须**（SHALL）仅限于使用 Administrator `CAT` 标识的 `JF` 管理员节点。

### 11.24.1. 修订历史（Revision History）

全局 `ClusterRevision` 属性值**必须**（SHALL）为下表中的最高修订号。

| Revision | Description |
| --- | --- |
| 1 | 初始修订版 |

### 11.24.2. 分类（Classification）

| Hierarchy | Role | Scope | PICS Code |
| --- | --- | --- | --- |
| Base | Utility | Node | `JFDS` |

### 11.24.3. 集群 ID（Cluster ID）

| ID | Name |
| --- | --- |
| `0x0752` | `Joint Fabric Datastore Cluster` |

### 11.24.4. 使用要求（Usage Requirements）

本节描述了 Joint Fabric 管理员在执行向 Joint Fabric 添加和移除节点以及管理 Joint Fabric 上的组和组成员关系等常见操作时所必需遵循的流程。

Joint Fabric 管理员执行的许多流程需要向 Datastore 发送命令，以使 Datastore 与 Fabric 上的节点和组保持同步更新。尽管 Joint Fabric 管理员**必须**（SHALL）将对节点和组所做的变更更新至 Datastore，但在 Datastore 不可达时，它**可以**（MAY）完成这些配置和配网任务。如果更新 Datastore 的尝试因临时状况（如可达性问题、`BUSY` 响应错误、`RESOURCE_EXHAUSTED` 错误等）而失败，配网方（Commissioner）**必须**（SHALL）定期重试所尝试的命令，直至成功。

Datastore **可以**（MAY）使用 `RESOURCE_EXHAUSTED` 错误来表明 Datastore 的存储容量已达上限，并且**必须**（SHALL）通过本规范之外的专有方式（例如电子邮件、屏幕通知等）向用户通知此情况，同时**必须**（SHALL）为用户提供清除与未使用节点相关信息的方法。

#### 11.24.4.1. 向 Joint Fabric 添加节点（Adding a Node to the Joint Fabric）

在将节点配网加入 Joint Fabric 的过程中，执行配网的 Fabric 管理员首先向 Datastore 填充数据，以确保该新节点能够被 Fabric 上用户已授予访问权限的任何客户端发现。具体而言，在完成配网流程之前，配网方**必须**（SHALL）调用 `AddPendingNode` 命令向 Datastore 添加一条节点条目（由于设备配网尚未完成，该条目将被标记为 `"pending"` 状态），并遵循第 11.24.4.9 节“为控制器添加/移除访问权限（Adding/Removing access privileges for a Controller）”中定义的规则，以确保整个 Joint Fabric 中的访问权限得到一致管理。在完成配网及相关配置后，配网方**必须**（SHALL）调用 `RefreshNode` 命令以指示配网完成，并促使 Datastore 使用从该节点读取的状态更新 `DatastoreNodeInformationEntryStruct`，同时将该条目标记为 `"committed"`。通过分两步执行此操作（先标记为 pending 状态，后标记为 committed 状态），该设计可以防止节点加入 Fabric 却未出现在 Datastore 中的错误场景。

> **译注**：本节正文中的 `"pending"` 和 `"committed"` 为小写引号表述；在 `DatastoreStateEnum`（第 11.24.5.1 节）中对应的正式枚举成员名为 `Pending` 与 `Committed`。

**配网流程 - Datastore 影响（Commissioning Flow - Datastore Impact）**

1. 常规流程：配网方获取入网引导载荷（Onboarding Payload），发现设备，并完成配网中的 `PASE` 部分。
2. Datastore 步骤：配网方**必须**（SHALL）向 Datastore 添加一个 `DatastoreNodeInformationEntryStruct`（参见第 11.24.7.10 节“AddPendingNode Command”）。
3. 常规流程：配网方通过 `CASE` 完成最终配网。

如果最终配网步骤失败，配网方从 Datastore 中移除该待处理节点（参见第 11.24.7.13 节“RemoveNode Command”）。

如果最终配网步骤成功，配网方**必须**（SHALL）通过调用 `RefreshNode` 命令指示完成。

#### 11.24.4.2. 从 Joint Fabric 移除节点（Removing a Node from the Joint Fabric）

从 Joint Fabric 移除节点时，**必须**（SHALL）遵循以下步骤：

1. Joint Fabric 管理员**必须**（SHALL）首先移除该节点的访问权限（参见第 11.24.4.9 节“为控制器添加/移除访问权限（Adding/Removing access privileges for a Controller）”）。
2. **必须**（SHALL）使用 `RemoveNode` 命令从 Joint Fabric Datastore 中移除对应的 `DatastoreNodeInformationEntryStruct`。

#### 11.24.4.3. 待处理数据清理（Pending Data Cleanup）

Datastore **必须**（SHALL）定期检查其处于 `Pending` 和 `PendingDeletion` 状态的数据，并尝试联系对应的节点以应用这些更新。可能处于此类状态的配置示例包括：

1. 节点 `GroupKey` 的添加和移除。
2. 节点端点组成员关系的添加和移除。
3. 节点针对组的 ACL 添加、更新和移除，包括与 `CAT` 版本更新相关的变更。
4. 节点针对组的 Binding 添加和移除。

有关每一步的详细说明，参见第 11.24.7.11 节“RefreshNode Command”。管理员**可以**（MAY）随时调用此命令，以请求 Datastore 立即对指定节点执行此操作。

当新节点条目滞留在 pending 状态时，Joint Fabric 管理员可能无法确定配网是已完成还是已失败。在此场景下，Joint Fabric 管理员必须持续监控并尝试对该节点执行维护职责，直至该节点条目被另一位 Joint Fabric 管理员或用户移除。

> **译注**：本节有两处原文细节值得注意：(1) `PendingDeletion` 在 `DatastoreStateEnum`（第 11.24.5.1 节）中对应的枚举成员名为 `DeletePending`；(2) 最后一段中的“必须”对应原文小写非规范性用语 `must`，而非全大写 RFC 2119 关键词 `MUST`/`SHALL`；此外原文引用处的 `"RefreshNode Command" command` 存在重复词 `command`。

#### 11.24.4.4. 向组中添加节点（Adding a Node to a Group）

向组中添加节点时，如果已设置 `GroupKeySetID`，则 Joint Fabric 管理员**必须**（SHALL）使用 `AddGroupIDToEndpointForNode` 命令为节点更新新组成员关系所需的 KeySet 与 Group 关联关系。

当该组成员关系用于对该节点进行控制时，Joint Fabric 管理员**必须**（SHALL）使用 `AddACLToNode` 命令为节点更新适当的 ACL。

当该组成员关系用于由该节点发起控制时，Joint Fabric 管理员**必须**（SHALL）使用 `AddBindingToEndpointForNode` 命令为节点更新适当的 Binding。

#### 11.24.4.5. 从组中移除节点（Removing a Node from a Group）

当该组成员关系曾用于对该节点进行控制时，Joint Fabric 管理员**必须**（SHALL）使用 `RemoveACLFromNode` 命令从节点移除相应的 ACL。

当该组成员关系曾用于由该节点发起控制时，Joint Fabric 管理员**必须**（SHALL）使用 `RemoveBindingFromEndpointForNode` 命令从节点移除相应的 Binding。

从组中移除节点时，如果已设置 `GroupKeySetID`，则 Joint Fabric 管理员**必须**（SHALL）使用 `RemoveGroupIDFromEndpointForNode` 命令，以确保从节点移除 KeySet 与 Group 关联关系，并使 Datastore 反映新的组成员关系。

对于具有访问控制考量的组，Joint Fabric 管理员**必须**（SHALL）使用 `UpdateGroup` 命令更新 `GroupKeySetID`（如已设置）并递增 `GroupCATVersion`。如果该节点是控制器（Controller），则 Joint Fabric 管理员还**必须**（SHALL）更新该组的 `GroupCATVersion`。

#### 11.24.4.6. 将节点设为组控制器（Making a Node a Group Controller）

在此开关（On/Off Light Switch）控制组的示例中，节点 `N` 的端点 `E`（On/Off Light Switch）应控制使用组密钥集 `K` 的组 `G`：

1. 通过使用参数 `N`、`E` 和 `G` 调用 `AddGroupIDToEndpointForNode` 命令，确保节点 `N` 位于组 `G` 中。
2. 通过使用参数 `N`、`E` 以及所需的 Binding 调用 `AddBindingToEndpointForNode` 命令，在节点 `N` 的端点 `E` 上添加绑定。

#### 11.24.4.7. 向 Fabric 添加 Joint Fabric 管理员节点（Adding a Joint Fabric Administrator Node to a Fabric）

当节点为 Joint Fabric 管理员时，其组成员关系无需由 Datastore 管理，因为它能够监控 Datastore 并随时为自己的管理员节点签发运行凭证（operational certs）。因此，**必须**（SHALL）通过 `AddAdmin` 命令将这些节点添加至 `AdminList`，而不是通过 `AddPendingNode` 命令添加到常规的 `NodeList` 属性中。

显式追踪 Joint Fabric 管理员的厂商 ID（Vendor ID）非常重要，这样控制该 Fabric 根运行证书（Root Operational Cert）的 Joint Fabric 管理员就可以签发中间证书，供该 Joint Fabric 管理员用来签发运行凭证。

> **译注**：本节第二段原文中两次出现语法笔误 `an Joint Fabric Administrator`（应为 `a Joint Fabric Administrator`）。

#### 11.24.4.8. 添加/更新/移除组（Adding/Updating/Removing a Group）

添加组时，客户端必须在节点与组之间添加成员关系关联之前，先在 `GroupList` 属性中创建 `DatastoreGroupInformationEntryStruct` 条目。

> **译注**：本句中的“必须”对应原文小写非规范性用语 `must`，而非全大写 RFC 2119 关键词 `MUST`/`SHALL`。

**添加组（Adding a Group）**

使用 `AddKeySet` 命令添加组密钥集条目（如适用），随后使用 `AddGroup` 命令添加 `DatastoreGroupInformationEntryStruct` 条目。

**更新组（Updating a Group）**

如果 `GroupKeySetID` 发生变化，使用 `UpdateKeySet` 命令更新 `GroupKeySetList` 属性中的 `DatastoreGroupKeySetStruct`。使用 `UpdateGroup` 命令更新 `GroupList` 属性中的 `DatastoreGroupInformationEntryStruct` 条目。通过这些命令执行的 KeySet 和 Group 更新将促使 Datastore 尝试将这些变更更新至该组的所有成员节点。任何未能完成的节点变更（例如节点不可达）都将导致 `DatastoreNodeInformationEntryStruct` 中的数据处于 `Pending` 状态。

**移除组（Removing a Group）**

使用 `UpdateGroup` 命令移除 `GroupList` 属性中的 `DatastoreGroupInformationEntryStruct` 条目。如果该组正在被任何节点使用（且不处于 `PendingDelete` 状态），此命令将失败。

如果已设置 `GroupKeySetID`，使用 `RemoveKeySet` 命令移除 `GroupKeySetList` 属性中的 `DatastoreGroupKeySetStruct`。如果此 KeySet 正在被任何组使用，此命令将失败。

> **译注**：本节“移除组”中有两处原文异常：(1) 原文写作使用 `UpdateGroup` 命令移除 `DatastoreGroupInformationEntryStruct` 条目（疑为 `RemoveGroup` 命令的笔误，请结合第 11.24.7 节命令定义核对）；(2) 原文写作 `PendingDelete` 状态，而 `DatastoreStateEnum`（第 11.24.5.1 节）中定义的枚举成员名为 `DeletePending`。

#### 11.24.4.9. 为控制器添加/移除访问权限（Adding/Removing access privileges for a Controller）

为确保 Joint Fabric 上管理员的访问控制方式保持一致，Joint Fabric 管理员**必须**（SHALL）使用 Datastore 中的组来管理对节点的访问。此方法的一个目标是避免在节点上创建引用单个 `NodeID` 的 ACL 条目，因为随着控制器 `NodeID` 数量的增加，这种方式不具备可扩展性。相反，ACL 可以根据预期的访问类型引用组的 `CAT` 标签或组的 `GroupID`。Datastore 中的每个组可以包含用于对组成员进行单播访问的 `CAT` 标签，也可以包含用于对组成员进行广播访问的 KeySet。

为了向 `ControllerB` 授予对 `NodeA` 的新访问权限，Joint Fabric 管理员**必须**（SHALL）确定一个用于此次授权的组（如有需要，使用第 11.24.7.4 节“AddGroup Command”创建新组），并调用第 11.24.7.15 节“AddGroupIDToEndpointForNode Command”和第 11.24.7.19 节“AddACLToNode Command”，以配置 `NodeA` 允许该组进行访问。接下来，管理员**必须**（SHALL）向该控制器提供包含指定组 `CAT` 标签的 `NOC`。

为了移除 `ControllerB` 对 `NodeA` 的访问权限授权，Joint Fabric 管理员**必须**（SHALL）吊销 `ControllerB` 对该组的访问权限（参见第 11.24.4.5 节“从组中移除节点（Removing a Node from a Group）”），并在此过程中确保递增 `GroupList` 属性中给定 `GroupID` 对应 `DatastoreGroupInformationEntryStruct` 条目的 `CAT` 版本。

### 11.24.5. 数据类型（Data Types）

#### 11.24.5.1. `DatastoreStateEnum` 类型（DatastoreStateEnum Type）

此数据类型派生自 `enum8`。

| Value | Name | Summary | Conformance |
| --- | --- | --- | --- |
| 0 | `Pending` | 目标设备操作待处理 | `M` |
| 1 | `Committed` | 目标设备操作已提交 | `M` |
| 2 | `DeletePending` | 目标设备删除操作待处理 | `M` |
| 3 | `CommitFailed` | 目标设备操作已失败 | `M` |

#### 11.24.5.2. `DatastoreStatusEntryStruct` 类型（DatastoreStatusEntryStruct Type）

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `State` | `DatastoreStateEnum` | `all` | | | `RV` | `M` |
| 1 | `UpdateTimestamp` | `epoch-s` | `all` | | | `RV` | `M` |
| 2 | `FailureCode` | `Status Code` | `all` | | | `RV` | `M` |

**`State` 字段**

此字段**必须**（SHALL）包含目标设备操作的当前状态。

**`UpdateTimestamp` 字段**

此字段**必须**（SHALL）包含最近一次更新的时间戳。

**`FailureCode` 字段**

当 `State` 字段设置为 `CommitFailure` 时，此字段**必须**（SHALL）包含最近一次失败操作的状态码（Status Code）。

> **译注**：`FailureCode` 字段说明中的原文为 `CommitFailure`，而 `DatastoreStateEnum`（第 11.24.5.1 节）中定义的枚举成员名为 `CommitFailed`。

#### 11.24.5.3. `DatastoreNodeKeySetEntryStruct` 类型（DatastoreNodeKeySetEntryStruct Type）

| ID | Name | Type | Constraint | Quality | Default | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `NodeID` | `node-id` | `all` | | | `RV` | `M` |
| 1 | `GroupKeySetID` | `uint16` | `all` | | | `RV` | `M` |
| 2 | `StatusEntry` | `DatastoreStatusEntryStruct` | | | | `RV` | `M` |

**`NodeID` 字段**

节点的唯一标识符。

**`GroupKeySet` 字段**

包含 epoch 密钥列表的组密钥集（Group Key Set）结构体。

> **译注**：原文此处存在字段名与类型说明不一致的问题：上方表格中 ID 为 `1` 的字段名为 `GroupKeySetID`（类型为 `uint16`），而下方字段说明标题写作 `GroupKeySet Field`，描述却写为“包含 epoch 密钥列表的组密钥集结构体”。

**`StatusEntry` 字段**

指示此列表中的条目是 pending、committed、delete-pending 还是 commit-failed。

#### 11.24.5.4. `DatastoreAccessControlEntryPrivilegeEnum` 类型（DatastoreAccessControlEntryPrivilegeEnum Type）

此数据类型派生自 `enum8`。

| Value | Name | Summary | Conformance |
| --- | --- | --- | --- |
| 1 | `View` | 可以读取和观察所有内容（访问控制集群除外） | `M` |
| 3 | `Operate` | 具有 `View` 权限，并可以执行此节点的主要功能（访问控制集群除外） | `M` |
| 4 | `Manage` | 具有 `Operate` 权限，并可以修改此节点的持久化配置（访问控制集群除外） | `M` |
| 5 | `Administer` | 具有 `Manage` 权限，并可以观察和修改访问控制集群 | `M` |

#### 11.24.5.5. `DatastoreGroupInformationEntryStruct` 类型（DatastoreGroupInformationEntryStruct Type）

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `GroupID` | `uint64` | `all` | | | `RV` | `M` |
| 1 | `FriendlyName` | `string` | `max 32` | | | `RV` | `M` |
| 2 | `GroupKeySetID` | `uint16` | `1 to 65534` | `X` | | `RV` | `M` |
| 3 | `GroupCAT` | `uint16` | `desc` | `X` | | `RV` | `M` |
| 4 | `GroupCATVersion` | `uint16` | `1 to 65534` | `X` | | `RV` | `M` |
| 5 | `GroupPermission` | `DatastoreAccessControlEntryPrivilegeEnum` | `all` | | | `RV` | `M` |

**`GroupID` 字段**

组的唯一标识符。

> **译注**：此处 `GroupID` 的数据类型在原文表格中为 `uint64`，而本集群其他结构体（如 `DatastoreBindingTargetStruct`、`DatastoreEndpointGroupIDEntryStruct`）中使用的是 `group-id`（`uint16`）。

**`FriendlyName` 字段**

组的友好名称。

**`GroupKeySetID` 字段**

组密钥集的唯一标识符。

当该组不使用多播（multicast）通信时，此值**可以**（MAY）为 `null`。当 `GroupPermission` 为 `Admin` 或 `Manage` 时，此值**必须**（SHALL）为 `null`。

不允许使用值 `0`，因为该值保留给 `IPK`，且该值对应的组条目不由 Datastore 管理。

> **译注**：原文此处写作 `Admin`，而在 `DatastoreAccessControlEntryPrivilegeEnum`（第 11.24.5.4 节）中值 `5` 的正式枚举成员名为 `Administer`。

**`GroupCAT` 字段**

此组的 `CAT` 值。它用于控制组中的单个成员（非广播命令）。

允许的值包括 `0x0000` 至 `0xEFFF` 范围，以及 Administrator `CAT` 和 Anchor `CAT` 值。

当该组不使用单播（unicast）通信时，此值**可以**（MAY）为 `null`。

**`GroupCATVersion` 字段**

此 `CAT` 的当前版本号。

当 `GroupCAT` 值为 `null` 时，此值**必须**（SHALL）为 `null`。

**`GroupPermission` 字段**

与此组的 ACL 条目关联的权限级别。每个 Fabric 宜仅有一个 Administrator 组，每个生态（Vendor 条目）最多有一个 Manage 组。

> **译注**：本句中的“宜”对应原文小写非规范性用语 `should`，而非全大写 RFC 2119 关键词 `SHOULD`。

#### 11.24.5.6. `DatastoreBindingTargetStruct` 类型（DatastoreBindingTargetStruct Type）

`DatastoreBindingTargetStruct` 表示特定节点（由 `DatastoreEndpointBindingEntryStruct` 标识）上由 Datastore 管理的绑定（Binding）。仅特定节点上以 Joint Fabric 为作用域（fabric-scoped）的绑定由 Datastore 管理。因此，对节点和组的引用均特定于 Joint Fabric。

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `Node` | `node-id` | `all` | | | | `Endpoint` |
| 2 | `Group` | `group-id` | `min 1` | | | | `!Endpoint` |
| 3 | `Endpoint` | `endpoint-no` | `all` | | | | `!Group` |
| 4 | `Cluster` | `cluster-id` | `all` | | | | `O` |

**`Node` 字段**

此字段是绑定的远程目标节点 ID。如果存在 `Endpoint` 字段，则此字段**必须**（SHALL）存在。

**`Group` 字段**

此字段是绑定中代表远程端点的目标组 ID。如果存在 `Endpoint` 字段，则此字段**不得**（SHALL NOT）存在。

**`Endpoint` 字段**

此字段是本地端点所绑定到的远程端点。如果存在 `Group` 字段，则此字段**不得**（SHALL NOT）存在。

**`Cluster` 字段**

此字段是本地和目标端点上的绑定集群 ID（客户端与服务端）。如果存在此字段，则客户端集群**必须**（SHALL）也存在于此端点（含此 Binding 集群）上。如果存在此字段，则目标**必须**（SHALL）是目标端点上的此集群。

#### 11.24.5.7. `DatastoreEndpointBindingEntryStruct` 类型（DatastoreEndpointBindingEntryStruct Type）

| ID | Name | Type | Constraint | Quality | Default | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `NodeID` | `node-id` | `all` | | | `RV` | `M` |
| 1 | `EndpointID` | `endpoint-no` | `all` | | | `RV` | `M` |
| 2 | `ListID` | `uint16` | `all` | | | `RV` | `M` |
| 3 | `Binding` | `DatastoreBindingTargetStruct` | | | | `RV` | `M` |
| 4 | `StatusEntry` | `DatastoreStatusEntryStruct` | | | | `RV` | `M` |

**`NodeID` 字段**

节点的唯一标识符。

**`EndpointID` 字段**

端点的唯一标识符。

**`ListID` 字段**

Datastore 的 `EndpointBindingList` 属性中条目的唯一标识符，该属性是 `DatastoreEndpointBindingEntryStruct` 的列表。

此字段用于在删除时（`RemoveBindingFromEndpointForNode` 命令）唯一标识 `EndpointBindingList` 属性中的条目。

**`Binding` 字段**

绑定目标结构体。

**`StatusEntry` 字段**

指示此列表中的条目是 pending、committed、delete-pending 还是 commit-failed。

#### 11.24.5.8. `DatastoreEndpointGroupIDEntryStruct` 类型（DatastoreEndpointGroupIDEntryStruct Type）

| ID | Name | Type | Constraint | Quality | Default | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `NodeID` | `node-id` | `all` | | | `RV` | `M` |
| 1 | `EndpointID` | `endpoint-no` | `all` | | | `RV` | `M` |
| 2 | `GroupID` | `group-id` | `all` | | | `RV` | `M` |
| 3 | `StatusEntry` | `DatastoreStatusEntryStruct` | | | | `RV` | `M` |

**`NodeID` 字段**

节点的唯一标识符。

**`EndpointID` 字段**

端点的唯一标识符。

**`GroupID` 字段**

组的唯一标识符。

**`StatusEntry` 字段**

指示此列表中的条目是 pending、committed、delete-pending 还是 commit-failed。

#### 11.24.5.9. `DatastoreEndpointEntryStruct` 类型（DatastoreEndpointEntryStruct Type）

`DatastoreEndpointEntryStruct` 表示特定节点上由 Datastore 管理的端点（Endpoint）。仅 Joint Fabric 上的节点由 Datastore 管理。因此，对 `NodeID` 的引用均特定于 Joint Fabric。

| ID | Name | Type | Constraint | Quality | Default | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `EndpointID` | `endpoint-no` | `all` | | | `RV` | `M` |
| 1 | `NodeID` | `node-id` | `all` | | | `RV` | `M` |
| 2 | `FriendlyName` | `string` | `max 32` | | | `RV` | `M` |

**`EndpointID` 字段**

端点的唯一标识符。

**`NodeID` 字段**

节点的唯一标识符。

**`FriendlyName` 字段**

此字段**必须**（SHALL）指示用户为此端点分配的标签，该标签由 Joint Fabric 管理员的用户界面捕获。通过在 Joint Fabric Datastore 中维护此值，所有 Joint Fabric 管理员都可以保持这些值同步。这对于复杂的多应用端点设备（如家用电器）以及通过网桥（Bridge）暴露的端点尤为有用，因为这些设备的各个端点可能会由用户分配自定义名称。对于基础设备，可能仅使用节点级的 `FriendlyName`。

管理员**可以**（MAY）将此字段与 Basic Information 或 Bridged Basic Information 集群中的 `NodeLabel` 字段保持同步。

#### 11.24.5.10. `DatastoreAccessControlEntryAuthModeEnum` 类型（DatastoreAccessControlEntryAuthModeEnum Type）

此数据类型派生自 `enum8`。

| Value | Name | Summary | Conformance |
| --- | --- | --- | --- |
| 1 | `PASE` | 配网口令认证会话（Passcode authenticated session） | `M` |
| 2 | `CASE` | 证书认证会话（Certificate authenticated session） | `M` |
| 3 | `Group` | 组认证会话（Group authenticated session） | `M` |

#### 11.24.5.11. `DatastoreAccessControlTargetStruct` 类型（DatastoreAccessControlTargetStruct Type）

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `Cluster` | `cluster-id` | `all` | `X` | | | `M` |
| 1 | `Endpoint` | `endpoint-no` | `all` | `X` | | | `M` |
| 2 | `DeviceType` | `devtype-id` | `all` | `X` | | | `M` |

#### 11.24.5.12. `DatastoreAccessControlEntryStruct` 类型（DatastoreAccessControlEntryStruct Type）

`DatastoreAccessControlEntryStruct` 表示特定节点（由 `DatastoreACLEntryStruct` 标识）上由 Datastore 管理的 ACL。仅特定节点上以 Joint Fabric 为作用域（fabric-scoped）的 ACL 由 Datastore 管理。因此，对节点和组的引用均特定于 Joint Fabric。

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `Privilege` | `DatastoreAccessControlEntryPrivilegeEnum` | `all` | | | | `M` |
| 2 | `AuthMode` | `DatastoreAccessControlEntryAuthModeEnum` | `all` | | | | `M` |
| 3 | `Subjects` | `list[subject-id]` | `max SubjectsPerAccessControlEntry` | `X` | | | `M` |
| 4 | `Targets` | `list[DatastoreAccessControlTargetStruct]` | `max TargetsPerAccessControlEntry` | `X` | | | `M` |

#### 11.24.5.13. `DatastoreACLEntryStruct` 类型（DatastoreACLEntryStruct Type）

`DatastoreACLEntryStruct` 是特定节点上由 Datastore 管理的 ACL（`DatastoreAccessControlEntryStruct`）的容器。仅特定节点上以 Joint Fabric 为作用域（fabric-scoped）的 ACL 由 Datastore 管理。因此，对节点和组的引用均特定于 Joint Fabric。

| ID | Name | Type | Constraint | Quality | Default | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `NodeID` | `node-id` | `all` | | | `RV` | `M` |
| 1 | `ListID` | `uint16` | `all` | | | `RV` | `M` |
| 2 | `ACLEntry` | `DatastoreAccessControlEntryStruct` | | | | `RV` | `M` |
| 3 | `StatusEntry` | `DatastoreStatusEntryStruct` | | | | `RV` | `M` |

**`NodeID` 字段**

节点的唯一标识符。

**`ListID` 字段**

Datastore 的 `DatastoreACLEntry` 列表中该 ACL 条目的唯一标识符。

> **译注**：原文此处写作 `DatastoreACLEntry`（省略了 `Struct` 后缀，完整类型名为 `DatastoreACLEntryStruct`）。

**`ACLEntry` 字段**

访问控制条目（Access Control Entry）结构体。

**`StatusEntry` 字段**

指示此列表中的条目是 pending、committed、delete-pending 还是 commit-failed。

#### 11.24.5.14. `DatastoreNodeInformationEntryStruct` 类型（DatastoreNodeInformationEntryStruct Type）

| ID | Name | Type | Constraint | Quality | Default | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `NodeID` | `node-id` | `all` | | | `RV` | `M` |
| 1 | `FriendlyName` | `string` | `max 32` | | | `RV` | `M` |
| 2 | `CommissioningStatusEntry` | `DatastoreStatusEntryStruct` | | | | `RV` | `M` |

**`NodeID` 字段**

节点的唯一标识符。

**`FriendlyName` 字段**

此字段**必须**（SHALL）包含用户为此节点分配的标签，该标签由 Joint Fabric 管理员的用户界面捕获。通过在 Joint Fabric Datastore 中维护此值，所有 Joint Fabric 管理员都可以保持这些值同步。此值不会传播至节点本身。

管理员**可以**（MAY）将此字段与 Basic Information 或 Bridged Basic Information 集群中的 `NodeLabel` 字段保持同步。

**`CommissioningStatusEntry` 字段**

在配网完成前设置为 `Pending`；配网成功完成后设置为 `Committed`；如果配网失败，则设置为 `CommitFailed`，并将 `FailureCode` 字段设置为对应错误。

#### 11.24.5.15. `DatastoreAdministratorInformationEntryStruct` 类型（DatastoreAdministratorInformationEntryStruct Type）

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `NodeID` | `node-id` | `all` | | | | `M` |
| 1 | `FriendlyName` | `string` | `max 32` | | | | `M` |
| 2 | `VendorID` | `vendor-id` | `all` | | | | `M` |
| 3 | `ICAC` | `octstr` | `max 400` | | | | `M` |

**`NodeID` 字段**

节点的唯一标识符。

**`FriendlyName` 字段**

此节点的友好名称，不会传播至节点。

**`VendorID` 字段**

节点的厂商 ID（Vendor ID）。

**`ICAC` 字段**

用于签发 `NOC` 的 `ICAC`。

#### 11.24.5.16. `DatastoreGroupKeySecurityPolicyEnum` 类型（DatastoreGroupKeySecurityPolicyEnum Type）

此数据类型派生自 `enum8`。

| Value | Name | Summary | Conformance |
| --- | --- | --- | --- |
| 0 | `TrustFirst` | 使用 trust-first 进行消息计数器同步 | `M` |

#### 11.24.5.17. `DatastoreGroupKeyMulticastPolicyEnum` 类型（DatastoreGroupKeyMulticastPolicyEnum Type）

此数据类型派生自 `enum8`。

| Value | Name | Summary | Conformance |
| --- | --- | --- | --- |
| 0 | `PerGroupID` | 指示对特定 Group ID 过滤多播消息 | `M` |
| 1 | `AllNodes` | 指示不对多播消息进行过滤 | `M` |

#### 11.24.5.18. `DatastoreGroupKeySetStruct` 类型（DatastoreGroupKeySetStruct Type）

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `GroupKeySetID` | `uint16` | `all` | | | | `M` |
| 1 | `GroupKeySecurityPolicy` | `DatastoreGroupKeySecurityPolicyEnum` | `all` | | | | `M` |
| 2 | `EpochKey0` | `octstr` | `16` | `X` | | | `M` |
| 3 | `EpochStartTime0` | `epoch-us` | `all` | `X` | | | `M` |
| 4 | `EpochKey1` | `octstr` | `16` | `X` | | | `M` |
| 5 | `EpochStartTime1` | `epoch-us` | `all` | `X` | | | `M` |
| 6 | `EpochKey2` | `octstr` | `16` | `X` | | | `M` |
| 7 | `EpochStartTime2` | `epoch-us` | `all` | `X` | | | `M` |
| 8 | `GroupKeyMulticastPolicy` | `DatastoreGroupKeyMulticastPolicyEnum` | `all` | | | | `D` |

### 11.24.6. 属性（Attributes）

| ID | Name | Type | Constraint | Quality | Default | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `0x00` | `AnchorRootCA` | `octstr` | `max 400` | `N` | | `AR` | `M` |
| `0x01` | `AnchorNodeID` | `node-id` | `all` | `N` | | `AR` | `M` |
| `0x02` | `AnchorVendorID` | `vendor-id` | `all` | `N` | | `AR` | `M` |
| `0x03` | `FriendlyName` | `string` | `max 32` | `N` | | `AR` | `M` |
| `0x04` | `GroupKeySetList` | `list[DatastoreGroupKeySetStruct]` | `1 to 254` | `N` | | `AR` | `M` |
| `0x05` | `GroupList` | `list[DatastoreGroupInformationEntryStruct]` | `1 to 254` | `N` | | `AR` | `M` |
| `0x06` | `NodeList` | `list[DatastoreNodeInformationEntryStruct]` | `max 1024` | `N` | | `AR` | `M` |
| `0x07` | `AdminList` | `list[DatastoreAdministratorInformationEntryStruct]` | `1 to 32` | `N` | | `AR` | `M` |
| `0x08` | `Status` | `DatastoreStatusEntryStruct` | `all` | `N` | | `AR` | `M` |
| `0x09` | `EndpointGroupIDList` | `list[DatastoreEndpointGroupIDEntryStruct]` | `max 8192` | `N` | | `AR` | `M` |
| `0x0A` | `EndpointBindingList` | `list[DatastoreEndpointBindingEntryStruct]` | `max 8192` | `N` | | `AR` | `M` |
| `0x0B` | `NodeKeySetList` | `list[DatastoreNodeKeySetEntryStruct]` | `max 8192` | `N` | | `AR` | `M` |
| `0x0C` | `NodeACLList` | `list[DatastoreACLEntryStruct]` | `max 8192` | `N` | | `AR` | `M` |
| `0x0D` | `NodeEndpointList` | `list[DatastoreEndpointEntryStruct]` | `max 8192` | `N` | | `AR` | `M` |

> **译注**：本表 `Access` 列在原文中排版为 `AR`（与常见 `R A` 顺序相反，表示需 `Administer` 权限的只读访问）；本译本按原文保留。

#### 11.24.6.1. `AnchorRootCA` 属性（AnchorRootCA Attribute）

此属性**必须**（SHALL）指示用于为正在访问的 `Fabric` 签发 Joint Fabric 中所有 `NOC` 签发方（NOC Issuers）的 Anchor Root CA。`null` 值表示 Joint Fabric 尚未组建。

> **译注**：原文属性表中 `AnchorRootCA` 的 `Quality` 标记为 `N`（非可空，缺少 `X` 标记），但本节正文规定 `null` 值表示 Joint Fabric 尚未组建。

#### 11.24.6.2. `AnchorNodeID` 属性（AnchorNodeID Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 的 Joint Fabric Anchor Root CA 的节点标识符。

#### 11.24.6.3. `AnchorVendorID` 属性（AnchorVendorID Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 的 Joint Fabric Anchor Root CA 的厂商标识符。

#### 11.24.6.4. `FriendlyName` 属性（FriendlyName Attribute）

正在访问的 `Fabric` 的友好名称。

#### 11.24.6.5. `GroupKeySetList` 属性（GroupKeySetList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 的 Joint Fabric 中所使用的 `DatastoreGroupKeySetStruct` 列表。

此属性**必须**（SHALL）至少包含一个条目，即 `IPK`，其 `GroupKeySetID` 为 `0`。

#### 11.24.6.6. `GroupList` 属性（GroupList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 的 Joint Fabric 中的组列表。

此列表**必须**（SHALL）至少包含一个 `GroupCAT` 值设置为 Administrator `CAT` 的组，以及一个 `GroupCAT` 值设置为 Anchor `CAT` 的组。

#### 11.24.6.7. `NodeList` 属性（NodeList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 的 Joint Fabric 中的节点列表。

#### 11.24.6.8. `AdminList` 属性（AdminList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 的 Joint Fabric 中的管理员列表。

仅允许一个管理员充当 Anchor Root CA 和 Anchor Fabric Administrator，并且**必须**（SHALL）具有索引值 `0`。所有其他 Joint Fabric 管理员**必须**（SHALL）在索引 `1` 或更大处引用。

空列表表示 Joint Fabric 尚未组建。

> **译注**：本节第一句“仅允许”对应原文小写 `may`（`Only one Administrator may serve as...`）；另外，属性表中 `AdminList` 的约束为 `1 to 32`，但本节正文规定空列表表示 Joint Fabric 尚未组建。

#### 11.24.6.9. `Status` 属性（Status Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 的 Joint Fabric Datastore 集群的当前状态。

该值**必须**（SHALL）为以下状态之一：

- `Committed` - 表示 DataStore 已就绪可供使用。
- `Pending` - 表示 DataStore 尚未就绪可供使用。
- `DeletePending` - 表示 DataStore 正在被转移至另一个 Joint Fabric 锚点管理员。

> **译注**：原文此处项目符号说明中将 `Datastore` 拼写为 `DataStore`（大写 `S`）；本译本按原文保留。

#### 11.24.6.10. `EndpointGroupIDList` 属性（EndpointGroupIDList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 中各端点的组成员关系。

#### 11.24.6.11. `EndpointBindingList` 属性（EndpointBindingList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 中各端点的绑定列表。

#### 11.24.6.12. `NodeKeySetList` 属性（NodeKeySetList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 中各节点的 KeySet 条目。

#### 11.24.6.13. `NodeACLList` 属性（NodeACLList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 中各节点的 ACL 条目。

#### 11.24.6.14. `NodeEndpointList` 属性（NodeEndpointList Attribute）

此属性**必须**（SHALL）指示正在访问的 `Fabric` 中各节点的端点（Endpoint）条目。
