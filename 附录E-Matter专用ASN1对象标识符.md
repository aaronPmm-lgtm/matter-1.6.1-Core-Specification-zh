# 附录 E：Matter 专用 ASN.1 对象标识符（OID）

> 原文标题：*Appendix E: Matter-Specific ASN.1 Object Identifiers (OIDs)*
> 文档来源：`Matter Specification R1.6.1`, Connectivity Standards Alliance Document `23-27349`（September 16, 2026）

Matter 定义了自定义的 ASN.1 OID 值，列于下表中 `1.3.6.1.4.1.37244` 私有弧（private arc）之下。这些 OID 值由 Connectivity Standards Alliance 分配，供 Matter 使用。

**表 130：ASN.1 Matter 专用对象标识符**（*Table 130. ASN.1 Matter-Specific Object Identifiers*）

| 点分表示法（Dot Notation） | ASN.1 表示法（ASN.1 Notation） | 描述（Description） |
|---|---|---|
| `1.3.6.1.4.1.37244.1.1` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-op-cert(1) node-id(1)` | 用于节点标识符的 Matter 运行凭证 DN 属性 |
| `1.3.6.1.4.1.37244.1.2` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-op-cert(1) firmware-signing-id(2)` | 用于固件签名标识符的 Matter 运行凭证 DN 属性 |
| `1.3.6.1.4.1.37244.1.3` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-op-cert(1) ica-id(3)` | 用于中间 CA（ICA）标识符的 Matter 运行凭证 DN 属性 |
| `1.3.6.1.4.1.37244.1.4` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-op-cert(1) root-ca-id(4)` | 用于根证书颁发机构（Root CA）标识符的 Matter 运行凭证 DN 属性 |
| `1.3.6.1.4.1.37244.1.5` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-op-cert(1) fabric-id(5)` | 用于 Fabric 标识符的 Matter 运行凭证 DN 属性 |
| `1.3.6.1.4.1.37244.1.6` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-op-cert(1) case-authenticated-tag(6)` | 用于 CASE Authenticated Tag 的 Matter 运行凭证 DN 属性 |
| `1.3.6.1.4.1.37244.1.7` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-op-cert(1) vendor-verification-signer-id(7)` | 用于厂商验证签名者标识符（vendor verification signer identifier）的 Matter 运行凭证 DN 属性 |
| `1.3.6.1.4.1.37244.2.1` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-att-cert(2) vid(1)` | 用于 Vendor ID（VID）的 Matter 设备认证证书（DAC）DN 属性 |
| `1.3.6.1.4.1.37244.2.2` | `iso(1) org(3) dod(6) internet(1) private(4) enterprise(1) zigbee(37244) matter-att-cert(2) pid(2)` | 用于 Product ID（PID）的 Matter 设备认证证书（DAC）DN 属性 |

> **译注**：
> 1. 表中 `ASN.1 Notation` 列按原意保留企业弧名称 `zigbee(37244)`（即原 Zigbee Alliance、现 Connectivity Standards Alliance 的企业编号），并清除了 PDF 提取产生的软连字符（`U+00AD`）及换行断词（如 `pri-vate`、`firmware-signing-id`、`case-authenticated-tag`、`vendor-verification-signer-id`）。
