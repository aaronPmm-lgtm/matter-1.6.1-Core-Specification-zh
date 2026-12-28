### 11.24.7. 命令（Commands）

| ID | Name | Direction | Response | Access | Conformance |
|---|---|---|---|---|---|
| `0x00` | `AddKeySet` | Client ⇒ Server | Y | A | M |
| `0x01` | `UpdateKeySet` | Client ⇒ Server | Y | A | M |
| `0x02` | `RemoveKeySet` | Client ⇒ Server | Y | A | M |
| `0x03` | `AddGroup` | Client ⇒ Server | Y | A | M |
| `0x04` | `UpdateGroup` | Client ⇒ Server | Y | A | M |
| `0x05` | `RemoveGroup` | Client ⇒ Server | Y | A | M |
| `0x06` | `AddAdmin` | Client ⇒ Server | Y | A | M |
| `0x07` | `UpdateAdmin` | Client ⇒ Server | Y | A | M |
| `0x08` | `RemoveAdmin` | Client ⇒ Server | Y | A | M |
| `0x09` | `AddPendingNode` | Client ⇒ Server | Y | A | M |
| `0x0A` | `RefreshNode` | Client ⇒ Server | Y | A | M |
| `0x0B` | `UpdateNode` | Client ⇒ Server | Y | A | M |
| `0x0C` | `RemoveNode` | Client ⇒ Server | Y | A | M |
| `0x0D` | `UpdateEndpointForNode` | Client ⇒ Server | Y | A | M |
| `0x0E` | `AddGroupIDToEndpointForNode` | Client ⇒ Server | Y | A | M |
| `0x0F` | `RemoveGroupIDFromEndpointForNode` | Client ⇒ Server | Y | A | M |
| `0x10` | `AddBindingToEndpointForNode` | Client ⇒ Server | Y | A | M |
| `0x11` | `RemoveBindingFromEndpointForNode` | Client ⇒ Server | Y | A | M |
| `0x12` | `AddACLToNode` | Client ⇒ Server | Y | A | M |
| `0x13` | `RemoveACLFromNode` | Client ⇒ Server | Y | A | M |

#### 11.24.7.1. `AddKeySet` 命令

接收到该命令后，**必须**向正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 添加一个 KeySet。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `GroupKeySet` | `DatastoreGroupKeySetStruct` | | | | M |

**`GroupKeySet` 字段**

该字段**必须**指示要添加到 Joint Fabric Datastore Cluster 的 KeySet。

Datastore **必须**：

1. 确保 `KeySetList` 属性中不存在具有给定 `GroupKeySetID` 的 KeySet。
2. 如果找到匹配项，则本命令**必须**以 `CONSTRAINT_ERROR` 状态码失败。
3. 将该 KeySet 的 Epoch Key 条目添加到 `KeySetList` 属性。

> **译注**：本命令与 `UpdateKeySet`（第 11.24.7.2 节）正文引用的是 `KeySetList` 属性，而 `RemoveKeySet`（第 11.24.7.3 节）第 3 步引用的是 `GroupKeySetList` 属性，此处均按原文保留。

#### 11.24.7.2. `UpdateKeySet` 命令

接收到该命令后，**必须**更新正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中的一个 KeySet。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `GroupKeySet` | `DatastoreGroupKeySetStruct` | | | | M |

**`GroupKeySet` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的 KeySet。

Datastore **必须**：

1. 在 `KeySetList` 属性中查找具有给定 `GroupKeySetID` 的 KeySet 对应的 Epoch Key 条目，并更新任何发生变更的字段。
2. 如果未找到该条目，则本命令**必须**以 `NOT_FOUND` 状态码失败。
3. 如果本命令导致任何字段发生变更：
   a. 遍历每一个 `DatastoreNodeInformationEntryStruct`：
      i. 如果 `NodeKeySetList` 包含具有给定 `GroupKeySetID` 的条目：
         A. 将给定 `DatastoreNodeKeySetEntryStruct` 上的 `Status` 更新为 `Pending`。
         B. 使用新值更新给定节点上的 `GroupKeySet`。
            I. 如果成功，则将该 `DatastoreNodeKeySetEntryStruct` 上的 `Status` 更新为 `Committed`。
            II. 如果不成功，则将该 `DatastoreNodeKeySetEntryStruct` 上 `StatusEntry` 的 `State` 字段更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该待处理变更**必须**在后续的节点刷新（Node Refresh）中应用。

> **译注**：原文第 3.a.i.A 步存在排版笔误 “`tp Pending`”（应为 `to Pending`）；第 3.a.i.B.II 步存在重复词 “`FailureCode code`”。另原文在同一小节内混用了 `Status` 与 `StatusEntry` 的 `State` 字段的表述，此处均如实反映。

#### 11.24.7.3. `RemoveKeySet` 命令

接收到该命令后，**必须**从正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中移除一个 KeySet。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `GroupKeySetID` | `uint16` | all | | | M |

**`GroupKeySetID` 字段**

该字段**必须**指示要从 Joint Fabric Datastore Cluster 中移除的 KeySet 的唯一标识符。

尝试移除 `GroupKeySetID` 为 0 的 IPK **必须**失败，并返回响应 `CONSTRAINT_ERROR`。

Datastore **必须**：

1. 如果未找到该条目，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 确保没有节点正在使用该 KeySet。为此：
   a. 遍历每一个 `DatastoreNodeInformationEntryStruct`：
      i. 如果 `NodeKeySetList` 列表包含具有给定 `GroupKeySetID` 的条目，且该条目的 `Status` 不为 `DeletePending`，则本命令**必须**以 `CONSTRAINT_ERROR` 状态码失败。
3. 从 `GroupKeySetList` 属性中移除给定 `GroupKeySetID` 对应的 `DatastoreGroupKeySetStruct`。

#### 11.24.7.4. `AddGroup` 命令

接收到该命令后，**必须**向正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 添加一个组。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `GroupID` | `group-id` | all | | | M |
| 1 | `FriendlyName` | `string` | max 32 | | | M |
| 2 | `GroupKeySetID` | `uint16` | 1 to 65534 | X | | M |
| 3 | `GroupCAT` | `uint16` | desc | X | | M |
| 4 | `GroupCATVersion` | `uint16` | 1 to 65534 | X | | M |
| 5 | `GroupPermission` | `DatastoreAccessControlEntryPrivilegeEnum` | | | | M |

**`GroupID` 字段**

该字段**必须**指示要添加到 Joint Fabric Datastore Cluster 的组的唯一标识符。

**`FriendlyName` 字段**

该字段**必须**指示该组的友好名称（friendly name）。

**`GroupKeySetID` 字段**

该字段**必须**指示组密钥集的唯一标识符。

**`GroupCAT` 字段**

该字段**必须**指示该组的 `CAT` 值。

`GroupCAT` 值**必须**落在范围 1 到 65534 内。尝试添加 `GroupCAT` 值为 Administrator CAT 或 Anchor CAT 的组**必须**以 `CONSTRAINT_ERROR` 失败。

**`GroupCATVersion` 字段**

该字段**必须**指示该 `CAT` 的当前版本号。

**`GroupPermission` 字段**

该字段**必须**指示与该组的 `ACL` 条目关联的权限级别。

Datastore **必须**：

1. 确保 `GroupList` 属性中不存在具有给定 `GroupID` 的组。如果找到匹配项，则本命令**必须**以 `CONSTRAINT_ERROR` 状态码失败。
2. 将具有给定 `GroupID` 的组对应的 `DatastoreGroupInformationEntryStruct` 添加到 `GroupList` 属性。

#### 11.24.7.5. `UpdateGroup` 命令

接收到该命令后，**必须**更新正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中的一个组。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `GroupID` | `group-id` | all | | | M |
| 1 | `FriendlyName` | `string` | max 32 | X | | M |
| 2 | `GroupKeySetID` | `uint16` | 1 to 65535 | X | | M |
| 3 | `GroupCAT` | `uint16` | desc | X | | M |
| 4 | `GroupCATVersion` | `uint16` | 1 to 65535 | X | | M |
| 5 | `GroupPermission` | `DatastoreAccessControlEntryPrivilegeEnum` | | X | | M |

> **译注**：本命令参数表中 `GroupKeySetID` 和 `GroupCATVersion` 的约束为 `1 to 65535`，而 `AddGroup`（第 11.24.7.4 节）参数表中对应字段的约束为 `1 to 65534`，按原文分别保留。

**`GroupID` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的组。

**`FriendlyName` 字段**

该字段**必须**指示该组的友好名称。`NULL` 值将被忽略（不予更新）。

**`GroupKeySetID` 字段**

该字段**必须**指示组密钥集的唯一标识符。`NULL` 值将被忽略（不予更新）。

**`GroupCAT` 字段**

该字段**必须**指示该组的 `CAT` 值。`NULL` 值将被忽略（不予更新）。

`GroupCAT` 值**必须**落在范围 1 到 65534 内。尝试更新其现有 `GroupCAT` 值为 Administrator CAT 或 Anchor CAT 的组的 `GroupCAT` **必须**以 `CONSTRAINT_ERROR` 失败。

尝试将 `GroupCAT` 设置为 Administrator CAT 或 Anchor CAT **必须**以 `CONSTRAINT_ERROR` 失败。

**`GroupCATVersion` 字段**

该字段**必须**指示该 `CAT` 的当前版本号。`NULL` 值将被忽略（不予更新）。

**`GroupPermission` 字段**

该字段**必须**指示与该组的 `ACL` 条目关联的权限级别。`NULL` 值将被忽略（不予更新）。

Datastore **必须**：

1. 如果未找到该条目，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 更新具有给定 `GroupID` 的组对应的 `DatastoreGroupInformationEntryStruct`，以匹配传入的非 `NULL` 字段。
3. 如果本命令导致任何字段发生变更：
   a. 遍历每一个 `DatastoreNodeInformationEntryStruct`：
      i. 如果 `GroupKeySetID` 发生变更：
         I. 添加一个包含新 `GroupKeySetID` 且 `Status` 设为 `Pending` 的 `DatastoreNodeKeySetEntryStruct`。
         II. 将该 KeySet 添加到节点。
            1. 如果成功，则在 `NodeKeySetList` 中将该条目的 `Status` 设为 `Committed`。
            2. 如果不成功，则将 `Status` 设为 `CommitFailed`，并将 `FailureCode` 设为返回的错误。该待处理变更**必须**在后续的节点刷新（Node Refresh）中应用。
               A. 如果 `NodeKeySetList` 列表包含具有先前 `GroupKeySetID` 的条目：
         III. 将 `Status` 设为 `DeletePending`。
         IV. 从节点移除该 KeySet。
            1. 如果成功，则从 `NodeKeySetList` 中移除该条目。
            2. 如果不成功，则该待处理变更**必须**在后续的节点刷新（Node Refresh）中应用。
      ii. 如果 `GroupCAT`、`GroupCATVersion` 或 `GroupPermission` 发生变更：
         A. 如果 `ACLList` 包含该组的条目，则使用新值和状态 `Pending` 更新 Datastore 中的 ACL 列表条目，并使用新值更新给定节点上的 `ACL` 属性。如果更新成功，则将 Datastore 中 `ACLList` 条目的 `Status` 设为 `Committed`。
      iii. 如果 `FriendlyName` 发生变更：
         A. 遍历 `EndpointGroupIDList` 属性中的每一个 `DatastoreEndpointGroupIDEntryStruct`：
            I. 如果 `DatastoreEndpointGroupIDEntryStruct` 包含具有给定 `GroupID` 的条目：
               1. 使用新值和状态 `Pending` 更新 Datastore 中的 `DatastoreEndpointGroupIDEntryStruct` 条目。
               2. 使用新值更新给定节点上的 `Groups`。
                  1. 如果更新成功，则将 Datastore 中 `GroupIDList` 条目的 `Status` 设为 `Committed`。
                  2. 如果不成功，则该待处理变更**必须**在后续的节点刷新（Node Refresh）中应用。

> **译注**：原文第 3.a.i 步存在两处排版/文字异常：(1) `A. If the NodeKeySetList list contains an entry with the given GroupKeySetID:`（其中 “given” 疑似指先前的 `GroupKeySetID`）缩进在 `II.2.` 下，而其后的 `III.` 和 `IV.` 与 `I.`/`II.` 同级；(2) `III.` 原文为重复词 “`Set the Status set to DeletePending.`”。此外，第 3.a.iii.A.I.2.1 步使用 `GroupIDList` 指代前文的 `EndpointGroupIDList` 条目。以上均保留原文层级与标识符。

#### 11.24.7.6. `RemoveGroup` 命令

接收到该命令后，**必须**从正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中移除一个组。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `GroupID` | `group-id` | all | | | M |

**`GroupID` 字段**

该字段**必须**指示要从 Joint Fabric Datastore Cluster 中移除的组的唯一标识符。

尝试移除 `GroupCAT` 值设置为 Administrator CAT 或 Anchor CAT 的组**必须**以 `CONSTRAINT_ERROR` 失败。

Datastore **必须**：

1. 如果未找到该条目，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 确保该组中没有任何节点。为此：
   a. 遍历每一个 `DatastoreNodeInformationEntryStruct`：
      i. 如果 `GroupIDList` 包含具有给定 `GroupID` 的条目，且该条目的 `Status` 不为 `DeletePending`，则本命令**必须**以 `CONSTRAINT_ERROR` 状态码失败。
3. 从 `GroupList` 属性中移除具有给定 `GroupID` 的组对应的 `DatastoreGroupInformationEntryStruct`。

#### 11.24.7.7. `AddAdmin` 命令

接收到该命令后，**必须**向正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 添加一个管理员（admin）。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |
| 1 | `FriendlyName` | `string` | max 32 | | | M |
| 2 | `VendorID` | `vendor-id` | all | | | M |
| 3 | `ICAC` | `octstr` | max 400 | | | M |

**`NodeID` 字段**

该字段**必须**指示管理员节点的唯一标识符。

**`FriendlyName` 字段**

该字段**必须**指示管理员节点的友好名称。

**`VendorID` 字段**

该字段**必须**指示管理员节点的 Vendor ID。

**`ICAC` 字段**

该字段**必须**指示用于签发 `NOC` 的 `ICAC`。

Datastore **必须**：

1. 确保 `AdminList` 属性中不存在具有给定 `NodeID` 的管理员。如果找到匹配项，则本命令**必须**以 `CONSTRAINT_ERROR` 状态码失败。
2. 将具有给定 `NodeID` 的管理员对应的 `DatastoreAdministratorInformationEntryStruct` 添加到 `AdminList` 属性。

#### 11.24.7.8. `UpdateAdmin` 命令

接收到该命令后，**必须**更新 `AdminList` 属性中的管理员条目。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |
| 1 | `FriendlyName` | `string` | max 32 | | | O |
| 2 | `ICAC` | `octstr` | max 400 | | | O |

**`NodeID` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的管理员。

**`FriendlyName` 字段**

该字段**必须**指示管理员节点的友好名称。

**`ICAC` 字段**

该字段**必须**指示用于签发 `NOC` 的 `ICAC`。

Datastore **必须**：

1. 在 `AdminList` 属性中查找具有给定 `NodeID` 的条目，并更新任何发生变更的字段。
2. 如果未找到该条目，则本命令**必须**以 `NOT_FOUND` 状态码失败。

#### 11.24.7.9. `RemoveAdmin` 命令

接收到该命令后，**必须**从正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中移除一个管理员。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |

**`NodeID` 字段**

该字段**必须**指示要从 Joint Fabric Datastore Cluster 中移除的管理员的唯一标识符。

Datastore **必须**：

1. 如果在 `AdminList` 属性中未找到具有给定 `NodeID` 的条目，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 从 `AdminList` 属性中移除具有给定 `NodeID` 的管理员对应的 `DatastoreAdministratorInformationEntryStruct`。

#### 11.24.7.10. `AddPendingNode` 命令

接收到该命令后，**必须**向正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 添加一个节点。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |
| 1 | `FriendlyName` | `string` | max 32 | | | M |

**`NodeID` 字段**

该字段**必须**指示要添加到 Joint Fabric Datastore Cluster 的节点。

**`FriendlyName` 字段**

该字段**必须**指示该节点的友好名称。

如果针对给定 `NodeID` 已存在 `DatastoreNodeInformationEntryStruct`，则本命令**必须**以 `INVALID_CONSTRAINT` 状态码失败。

> **译注**：此处原文状态码写作 `INVALID_CONSTRAINT`（不同于本章其他命令及交互模型标准状态码 `CONSTRAINT_ERROR`），按原文保留。

Datastore **必须**：

1. 将给定 `NodeID` 的条目添加到 `NodeList` 属性，并将该 `DatastoreNodeInformationEntryStruct` 的状态设为 `Pending`。

#### 11.24.7.11. `RefreshNode` 命令

接收到该命令后，**必须**请求刷新与正在访问的 `Fabric` 的某个节点相关的 Datastore 信息。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |

**`NodeID` 字段**

该字段**必须**指示应当刷新其 Datastore 信息的节点。

Datastore **必须**：

1. 确认 `NodeList` 属性中存在给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct`；如果不存在，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 将该 `DatastoreNodeInformationEntryStruct` 的 `CommissioningStatusEntry` 更新为 `Pending`。
3. 确保具有给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct` 的端点列表与给定节点上的端点列表一致。这包含以下步骤：
   a. 从节点读取 Descriptor 集群的 `PartsList`。
   b. 对于 `NodeEndpointList` 属性中具有给定 `NodeID` 且不与 `PartsList` 中任何端点 ID 匹配的每一个 `DatastoreEndpointEntryStruct`，移除该 `DatastoreEndpointEntryStruct`。
   c. 对于 `NodeEndpointList` 属性中具有给定 `NodeID` 且与 `PartsList` 中某个端点 ID 匹配的每一个 `DatastoreEndpointEntryStruct`：
      i. 检查节点的 Group List 中的每个条目是否都出现在 `EndpointGroupIDList` 属性中。
         A. 将任何缺失的条目添加到 `EndpointGroupIDList`。
         B. 对于 `EndpointGroupIDList` 属性中具有给定 `NodeId` 和 `EndpointId` 且 `Status` 为 `Pending` 的任何条目：
            I. 将相应的变更添加到节点的 Group List。
               1. 如果成功，则将 `Status` 标记为 `Committed`。
               2. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。
         C. 对于 `EndpointGroupIDList` 属性中具有给定 `NodeID` 和 `EndpointID` 且 `Status` 为 `DeletePending` 的任何条目：
            1. 如果成功，则从节点的 Group List 中移除相应的条目。
            2. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。
         D. 对于 `EndpointGroupIDList` 属性中具有给定 `NodeID` 和 `EndpointID` 且 `Status` 为 `CommitFailure` 的任何条目：
            I. 带有不可恢复 `FailureCode` 的 `CommitFailure` **必须**通过从 `GroupIDList` 中移除该条目来处理。
            II. 带有可恢复 `FailureCode`（即 `TIMEOUT`、`BUSY`）的 `CommitFailure` **必须**在后续的节点刷新（Node Refresh）中处理。
      ii. 检查节点的 Binding List 中的每个条目是否都出现在具有给定 `NodeId` 和 `EndpointId` 的 `EndpointBindingList` 属性中。
         A. 将任何缺失的条目添加到 `EndpointBindingList` 属性。
         B. 对于 `EndpointBindingList` 属性中具有给定 `NodeID` 和 `EndpointID` 且 `Status` 为 `Pending` 的任何条目：
            I. 将相应的变更添加到节点的 Binding List。
               1. 如果成功，则将 `Status` 标记为 `Committed`。
               2. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。
         C. 对于 `EndpointBindingList` 属性中具有给定 `NodeID` 和 `EndpointID` 且 `Status` 为 `DeletePending` 的任何条目：
            1. 如果成功，则从节点的 `BindingList` 中移除相应的条目。
            2. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。
         D. 对于 `EndpointBindingList` 属性中具有给定 `NodeID` 和 `EndpointID` 且 `Status` 为 `CommitFailure` 的任何条目：
            I. 带有不可恢复 `FailureCode` 的 `CommitFailure` **必须**通过从 `BindingList` 中移除该条目来处理。
            II. 带有可恢复 `FailureCode`（即 `TIMEOUT`、`BUSY`）的 `CommitFailure` **必须**在后续的节点刷新（Node Refresh）中处理。
4. 确保具有给定 `NodeID` 的 `GroupKeySetList` 条目与给定节点上的 Group Keys 一致。这包含以下步骤：
   a. 从节点读取 Group Keys。
   b. 对于 `GroupKeySetList` 属性中针对给定 `NodeID` 且 `Status` 为 `Pending` 的每一个 `DatastoreGroupKeySetStruct`：
      i. 将相应的 `DatastoreGroupKeySetStruct` 添加到节点的 Group Key 列表。
         A. 如果成功，则将 `Status` 标记为 `Committed`。
         B. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。
   c. 对于 `GroupKeySetList` 属性中针对给定 `NodeID` 且 `Status` 为 `CommitFailure` 的每一个 `DatastoreGroupKeySetStruct`：
      i. 带有不可恢复 `FailureCode` 的 `CommitFailure` **必须**通过从 `GroupKeySetList` 中移除该条目来处理。
      ii. 带有可恢复 `FailureCode`（即 `TIMEOUT`、`BUSY`）的 `CommitFailure` **必须**在后续的节点刷新（Node Refresh）中处理。
   d. `GroupKeySetList` 属性中针对给定 `NodeId` 的所有其余条目应当由节点上的其余条目替换。
5. 确保给定 `NodeID` 的 `NodeACLList` 属性与给定节点上的 `ACL` 属性一致。这包含以下步骤：
   a. 读取节点上的 `ACL` 属性。
   b. 对于 `ACLList` 属性中具有给定 `NodeID` 且 `Status` 为 `Pending` 的每一个 `DatastoreACLEntryStruct`：
      i. 将相应的 `DatastoreACLEntryStruct` 添加到节点的 `ACL` 属性。
         A. 如果成功，则将 `Status` 标记为 `Committed`。
         B. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。
   c. 对于 `ACLList` 属性中具有给定 `NodeID` 且 `Status` 为 `CommitFailure` 的每一个 `DatastoreACLEntryStruct`：
      i. 带有不可恢复 `FailureCode`（即 `RESOURCE_EXHAUSTED`、`CONSTRAINT_ERROR`）的 `CommitFailure` **必须**通过从 `ACLList` 中移除该条目来处理。
      ii. 带有可恢复 `FailureCode`（即 `TIMEOUT`、`BUSY`）的 `CommitFailure` **必须**在后续的节点刷新（Node Refresh）中处理。
   d. `ACLList` 中的所有其余条目应当由节点上的其余条目替换。
6. 将该 `DatastoreNodeInformationEntryStruct` 的 `CommissioningStatusEntry` 更新为 `Committed`。

> **译注**：`RefreshNode` 原文存在多处不一致与笔误，均按原文保留：(1) 大小写混用 `NodeId`/`EndpointId` 与 `NodeID`/`EndpointID`；(2) 状态值混用 `CommitFailure` 与 `CommitFailed`；(3) 第 3.c.i.D.II、3.c.ii.D.II、4.c.ii 和 5.c.ii 步原文均写作 “`SHALL be handle`”（缺失 `d`）；(4) 第 3.c.i.C 与 3.c.ii.C 步（`DeletePending`）直接给出 `1. If successful, remove the corresponding entry from the Node’s Group List.` / `BindingList.`，未如 `B` 步那样先写出向节点发起删除操作及成功后同步更新/移除 Datastore 条目的步骤；(5) 第 4.d、5.d 步及 `NodeID` 字段说明中使用小写非规范性 `should`，此处译为“应当”以区别于全大写 `SHOULD`（“宜/建议”）；(6) 第 5 步中混用 `NodeACLList` 与 `ACLList`，第 3 步中混用 `EndpointGroupIDList`/`GroupIDList` 与 `EndpointBindingList`/`BindingList`。

#### 11.24.7.12. `UpdateNode` 命令

接收到该命令后，**必须**更新正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中某个节点的友好名称。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |
| 1 | `FriendlyName` | `string` | max 32 | | | M |

**`NodeID` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的节点。

**`FriendlyName` 字段**

该字段**必须**指示该节点的友好名称。

Datastore **必须**：

1. 如果 `NodeList` 属性中不存在给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct`，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 更新具有给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct` 的 `FriendlyName` 字段。

#### 11.24.7.13. `RemoveNode` 命令

接收到该命令后，**必须**从正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中移除一个节点。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |

**`NodeID` 字段**

该字段**必须**指示要从 Joint Fabric Datastore Cluster 中移除的节点的唯一标识符。

Datastore **必须**：

1. 如果 `NodeList` 属性中不存在给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct`，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 从 `NodeList` 属性中移除具有给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct`。

#### 11.24.7.14. `UpdateEndpointForNode` 命令

接收到该命令后，**必须**更新正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中某节点的一个端点的状态。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `EndpointID` | `endpoint-no` | all | | | M |
| 1 | `NodeID` | `node-id` | all | | | M |
| 2 | `FriendlyName` | `string` | max 32 | | | M |

**`EndpointID` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的端点的唯一标识符。

**`NodeID` 字段**

该字段**必须**指示该端点所属节点的唯一标识符。

**`FriendlyName` 字段**

该字段**必须**指示该端点的友好名称。

Datastore **必须**：

1. 如果 `NodeEndpointList` 属性中不存在给定 `NodeID` 和 `EndpointID` 的 `DatastoreNodeInformationEntryStruct`，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 更新具有给定 `NodeID` 和 `EndpointID` 的 `DatastoreNodeInformationEntryStruct` 的 `FriendlyName` 字段。

> **译注**：原文第 1 步存在冠词笔误 “`an DatastoreNodeInformationEntryStruct`”；此外，本命令及第 11.24.7.15–11.24.7.17 节第 1 步均在 `NodeEndpointList` 属性中引用了 `DatastoreNodeInformationEntryStruct`（而第 11.24.7.11 节对应条目类型为 `DatastoreEndpointEntryStruct`），按原文保留。

#### 11.24.7.15. `AddGroupIDToEndpointForNode` 命令

接收到该命令后，**必须**在正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中，将 Group ID 添加到某节点的一个端点。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |
| 1 | `EndpointID` | `endpoint-no` | all | | | M |
| 2 | `GroupID` | `group-id` | all | | | M |

**`NodeID` 字段**

该字段**必须**指示该端点所属节点的唯一标识符。

**`EndpointID` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的端点的唯一标识符。

**`GroupID` 字段**

该字段**必须**指示要添加到该端点的组的唯一标识符。

Datastore **必须**：

1. 确认 `NodeEndpointList` 属性中存在给定 `NodeID` 和 `EndpointID` 的 `DatastoreNodeInformationEntryStruct`；如果不存在，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 确保具有给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct` 的 Group Key List 包含给定 Group ID 对应的 KeySet。如果不包含：
   a. 将给定 Group ID 的 KeySet 条目添加到该节点的 Group Key List。新条目的状态**必须**设为 `Pending`。
   b. 将该 KeySet 的 Group Key 条目添加到给定 Node ID。
      i. 如果此操作成功，则将 Datastore 中的新 KeySet 条目更新为 `Committed`。
      ii. 如果不成功，则该待处理变更**必须**在后续的节点刷新（Node Refresh）中应用。
3. 确保具有给定 `NodeID` 和 `EndpointID` 的 `DatastoreNodeInformationEntryStruct` 的 Group List 包含给定组的条目。如果不包含：
   a. 将给定 Group ID 的组条目添加到该端点和节点的 Group List。新条目的状态**必须**设为 `Pending`。
   b. 将该组条目添加到给定 Node ID 上的给定 Endpoint ID。
      i. 如果此操作成功，则将 Datastore 中的新组条目更新为 `Committed`。
      ii. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。

> **译注**：原文第 1 步同样写作 “`an DatastoreNodeInformationEntryStruct`”（见第 11.24.7.14 节译注）。

#### 11.24.7.16. `RemoveGroupIDFromEndpointForNode` 命令

接收到该命令后，**必须**在正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中，从某节点的一个端点移除 Group ID。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |
| 1 | `EndpointID` | `endpoint-no` | all | | | M |
| 2 | `GroupID` | `group-id` | all | | | M |

**`NodeID` 字段**

该字段**必须**指示该端点所属节点的唯一标识符。

**`EndpointID` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的端点的唯一标识符。

**`GroupID` 字段**

该字段**必须**指示要从该端点移除的组的唯一标识符。

Datastore **必须**：

1. 确认 `NodeEndpointList` 属性中存在给定 `NodeID` 和 `EndpointID` 的 `DatastoreNodeInformationEntryStruct`；如果不存在，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 确保具有给定 `NodeID` 和 `EndpointID` 的 `EndpointGroupIDList` 条目不包含给定组的条目。如果包含：
   a. 将 Group List 中给定 Group ID 对应的组条目的状态更新为 `DeletePending`。
   b. 从给定 Node ID 上的给定 Endpoint ID 移除该组条目。
      i. 如果此操作成功，则在 Datastore 中从该 `NodeID` 和 `EndpointID` 的 Group List 中移除给定 Group ID 对应的组条目。
      ii. 如果不成功，则该待处理变更**必须**在后续的节点刷新（Node Refresh）中应用。
3. 确保具有给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct` 的 Group Key List 不包含给定 Group ID 对应的 KeySet。如果包含：
   a. 将 Node Group Key List 中给定 Group ID 的 KeySet 条目的状态更新为 `DeletePending`。
   b. 从给定 Node ID 移除该 KeySet 对应的 Group Key 条目。
      i. 如果此操作成功，则移除给定 Node ID 的该 KeySet 条目。
      ii. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。

> **译注**：原文第 1 步同样写作 “`an DatastoreNodeInformationEntryStruct`”（见第 11.24.7.14 节译注）。

#### 11.24.7.17. `AddBindingToEndpointForNode` 命令

接收到该命令后，**必须**在正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中，将绑定（binding）添加到某节点的一个端点。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |
| 1 | `EndpointID` | `endpoint-no` | all | | | M |
| 2 | `Binding` | `DatastoreBindingTargetStruct` | | | | M |

**`NodeID` 字段**

该字段**必须**指示该端点所属节点的唯一标识符。

**`EndpointID` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的端点的唯一标识符。

**`Binding` 字段**

该字段**必须**指示要添加到该端点的绑定。

Datastore **必须**：

1. 确认 `NodeEndpointList` 属性中存在给定 `NodeID` 和 `EndpointID` 的 `DatastoreNodeInformationEntryStruct`；如果不存在，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 确保具有给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct` 的 Binding List 包含给定的 `Binding`。如果不包含：
   a. 为给定 `NodeID` 和 `EndpointID` 将 `DatastoreEndpointBindingEntryStruct` 条目添加到 `EndpointBindingList` 属性。新条目的状态**必须**设为 `Pending`。
   b. 将该 `Binding` 添加到给定 Node ID。
      i. 如果此操作成功，则将 Datastore 中的新 `Binding` 更新为 `Committed`。
      ii. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。

> **译注**：原文第 1 步同样写作 “`an DatastoreNodeInformationEntryStruct`”（见第 11.24.7.14 节译注）。

#### 11.24.7.18. `RemoveBindingFromEndpointForNode` 命令

接收到该命令后，**必须**在正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中，从某节点的一个端点移除绑定（binding）。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `ListID` | `uint16` | all | | | M |
| 1 | `EndpointID` | `endpoint-no` | all | | | M |
| 2 | `NodeID` | `node-id` | all | | | M |

> **译注**：本命令参数顺序为 `ListID`、`EndpointID`、`NodeID`（与 `AddBindingToEndpointForNode` 相反），按原文保留。

**`ListID` 字段**

该字段**必须**指示 Datastore 的 `EndpointBindingList` 属性中要从端点移除的绑定条目的唯一标识符。

**`EndpointID` 字段**

该字段**必须**指示要在 Joint Fabric Datastore Cluster 中更新的端点的唯一标识符。

**`NodeID` 字段**

该字段**必须**指示该端点所属节点的唯一标识符。

Datastore **必须**：

1. 确认 `EndpointBindingList` 属性中存在给定 `NodeID` 和 `EndpointID` 的 `DatastoreNodeInformationEntryStruct`；如果不存在，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 确保具有给定 `NodeID` 的 `EndpointBindingList` 条目不包含具有给定 `ListID` 的条目。如果包含：
   a. 将 Binding List 中给定 `Binding` 的状态更新为 `DeletePending`。
   b. 从给定 Node ID 移除该 `Binding`。
      i. 如果此操作成功，则从 Binding List 中移除给定的 `Binding`。
      ii. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。

> **译注**：原文第 1 步同样写作 “`an DatastoreNodeInformationEntryStruct`”，且在 `EndpointBindingList` 属性中查找该结构（此处按原文保留）。

#### 11.24.7.19. `AddACLToNode` 命令

接收到该命令后，**必须**在正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中，将 `ACL` 添加到一个节点。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `NodeID` | `node-id` | all | | | M |
| 1 | `ACLEntry` | `DatastoreAccessControlEntryStruct` | | | | M |

**`NodeID` 字段**

该字段**必须**指示要向其添加 `ACL` 的节点的唯一标识符。

**`ACLEntry` 字段**

该字段**必须**指示要添加到 Joint Fabric Datastore Cluster 的 `ACL`。

Datastore **必须**：

1. 确认 `NodeList` 属性中存在给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct`；如果不存在，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 确保给定 `NodeID` 的 ACL List 包含给定的 `ACLEntry`。如果不包含：
   a. 将 `ACLEntry` 添加到给定 `NodeID` 的 ACL List。新条目的状态**必须**设为 `Pending`。
   b. 将该 `ACLEntry` 添加到给定 Node ID。
      i. 如果此操作成功，则将 Datastore 中的新 `ACLEntry` 更新为 `Committed`。
      ii. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。

#### 11.24.7.20. `RemoveACLFromNode` 命令

接收到该命令后，**必须**在正在访问的 `Fabric` 的 Joint Fabric Datastore Cluster 中，从一个节点移除 `ACL`。

该命令的数据如下：

| ID | Name | Type | Constraint | Quality | Fallback | Conformance |
|---|---|---|---|---|---|---|
| 0 | `ListID` | `uint16` | all | | | M |
| 1 | `NodeID` | `node-id` | all | | | M |

**`ListID` 字段**

该字段**必须**指示要从 Datastore 的 `DatastoreACLEntry` 列表中移除的 `DatastoreACLEntryStruct` 的唯一标识符。

> **译注**：本字段原文使用 `DatastoreACLEntryStruct` / `DatastoreACLEntry`（而 `AddACLToNode` 中参数类型为 `DatastoreAccessControlEntryStruct`），按原文保留。

**`NodeID` 字段**

该字段**必须**指示要从中移除 `ACL` 的节点的唯一标识符。

Datastore **必须**：

1. 确认 `NodeList` 属性中存在给定 `NodeID` 的 `DatastoreNodeInformationEntryStruct`；如果不存在，则本命令**必须**以 `NOT_FOUND` 状态码失败。
2. 确保给定 `NodeID` 的 ACL List 不包含给定的 `ACLEntry`。如果包含：
   a. 将 ACL List 中给定 `ACLEntry` 的状态更新为 `DeletePending`。
   b. 从给定 Node ID 移除该 `ACLEntry`。
      i. 如果此操作成功，则从 Node ACL List 中移除给定的 `ACLEntry`。
      ii. 如果不成功，则将 `Status` 更新为 `CommitFailed`，并将 `FailureCode` 更新为返回的错误。该错误**必须**在后续的节点刷新（Node Refresh）中处理。
