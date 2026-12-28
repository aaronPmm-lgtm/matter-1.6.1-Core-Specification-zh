# 附录 G：最低资源要求（Minimal Resource Requirements）

> 原文标题：*Appendix G: Minimal Resource Requirements*
> 文档来源：`Matter Specification R1.6.1`, Connectivity Standards Alliance Document `23-27349`（September 16, 2026）

以下列出节点（Node）实现所需的各类资源，以及各类资源最低要求定义所在位置的引用。

| 资源（Resource） | 最低要求定义（Minimal requirement definition） |
|---|---|
| Fabric | 第 11.18.5 节，“Attributes”（`Section 11.18.5, “Attributes”`） |
| 运行凭证（Operational Certificate） | 第 11.18.5 节，“Attributes”（`Section 11.18.5, “Attributes”`） |
| ACL 条目（ACL Entry） | `ACL` |
| ACL 条目主体（ACL Entry subject） | `AccessControlEntryStruct` |
| ACL 条目目标（ACL Entry target） | `AccessControlEntryStruct` |
| 场景（Scene） | 集群库（Cluster Library）中 Scenes Management 集群的“Maximum Number of Scenes”（`"Maximum Number of Scenes" in Scenes Management cluster in the Cluster Library`） |
| 绑定（Binding） | 第 9.6.1 节，“Binding Mutation”（`Section 9.6.1, “Binding Mutation”`） |
| 组（Group） | 第 2.11.1.2 节，“Group Limits”（`Section 2.11.1.2, “Group Limits”`） |
| 组密钥（Group key） | 第 2.11.1.2 节，“Group Limits”（`Section 2.11.1.2, “Group Limits”`） |
| 组对端状态条目（Group peer state entries） | 第 4.18.2 节，“Group Peer State”（`Section 4.18.2, “Group Peer State”`） |
| 读取路径（Read path） | 第 2.11.2.1 节，“Read Interaction Limits”（`Section 2.11.2.1, “Read Interaction Limits”`） |
| 订阅（Subscription） | 第 2.11.2.2 节，“Subscribe Interaction Limits”（`Section 2.11.2.2, “Subscribe Interaction Limits”`） |
| 订阅路径（Subscription path） | 第 2.11.2.2 节，“Subscribe Interaction Limits”（`Section 2.11.2.2, “Subscribe Interaction Limits”`） |
| IPv6 多播组（IPv6 multicast group） | 第 2.11.1.2 节，“Group Limits”（`Section 2.11.1.2, “Group Limits”`） |
| IPv6 前缀（IPv6 Prefix） | 第 4.2.2 节，“Matter Node Behavior”（`Section 4.2.2, “Matter Node Behavior”`） |
| IPv6 路由（IPv6 route） | 第 4.2.2 节，“Matter Node Behavior”（`Section 4.2.2, “Matter Node Behavior”`） |
| IPv6 邻居缓存条目（IPv6 neighbor cache entry） | 第 4.2.2 节，“Matter Node Behavior”（`Section 4.2.2, “Matter Node Behavior”`） |
| CASE 会话（CASE session） | 第 4.14.2.8 节，“Minimal Number of CASE Sessions”（`Section 4.14.2.8, “Minimal Number of CASE Sessions”`） |
| ICD Check-In 已注册客户端（ICD Check-In registered clients） | `ClientsSupportedPerFabric` |
| TLS | 第 14.3.3 节，“TLS Minimum Requirements”（`Section 14.3.3, “TLS Minimum Requirements”`） |

> **译注**：本附录英文标题原文为 *Minimal Resource Requirements*（与术语表 *Minimum Resource Requirements* 含义相同，统一译为“最低资源要求”）；原表中 `Management` 与 `Sessions` 处的 PDF 软连字符（`U+00AD`）已清除。
