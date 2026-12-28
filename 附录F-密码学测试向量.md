# 附录 F：部分流程的密码学测试向量

> **原文标题**：Appendix F: Cryptographic test vectors for some procedures

> **译注**：本附录中的所有测试向量（包括 hex dump、Base64、PEM 证书与私钥、DER、TLV、签名、公钥/私钥、随机数、MAC、签到字节序列及 `VIDVerificationStatement` 等）均已严格按英文原文逐字符原样保留，跨页断开的字节块已合并为完整代码块以便查阅与校验；所有示例密钥材料仅用于说明与测试，不得在实际实现中复用。

---

## F.1. 认证声明 CMS 测试向量

> **原文标题**：F.1. Certification Declaration CMS test vector

本小节包含认证声明（Certification Declaration，CD）编码的完整示例；认证声明在设备认证流程（Device Attestation Procedure）期间通过 Attestation Information 载荷承载。

测试向量中提供的 Connectivity Standards Alliance CD 签名证书及其关联私钥仅用于示例目的，并非正式的 CD 签名材料。

### 示例一：不含 dac_origin_vendor_id 与 dac_origin_product_id，单 PID

第一个示例认证声明具有以下特征：

- `dac_origin_vendor_id` 与 `dac_origin_product_id` 均不存在
- `product_id_array` 包含单个 PID

第一个示例的内容如下所示：

#### 算法输入（Algorithm inputs）

- `format_version` = `1`
- `vendor_id` = `0xFFF1`
- `product_id_array` = `[ 0x8000 ]`
- `device_type_id` = `0x1234`
- `certificate_id` = `"ZIG20141ZB330001-24"`
- `security_level` = `0`
- `security_information` = `0`
- `version_number` = `0x2694`
- `certification_type` = `0`
- `dac_origin_vendor_id` 不存在（not present）
- `dac_origin_product_id` 不存在（not present）
- `authorized_paa_list` 不存在（not present）

示例 Connectivity Standards Alliance CD 签名证书（Sample Connectivity Standards Alliance CD Signing Certificate）：

```text
-----BEGIN CERTIFICATE-----
MIIBszCCAVqgAwIBAgIIRdrzneR6oI8wCgYIKoZIzj0EAwIwKzEpMCcGA1UEAwwg
TWF0dGVyIFRlc3QgQ0QgU2lnbmluZyBBdXRob3JpdHkwIBcNMjEwNjI4MTQyMzQz
WhgPOTk5OTEyMzEyMzU5NTlaMCsxKTAnBgNVBAMMIE1hdHRlciBUZXN0IENEIFNp
Z25pbmcgQXV0aG9yaXR5MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEPDmJIkUr
VcrzicJb0bykZWlSzLkOiGkkmthHRlMBTL+V1oeWXgNrUhxRA35rjO3vyh60QEZp
T6CIgu7WUZ3suqNmMGQwEgYDVR0TAQH/BAgwBgEB/wIBATAOBgNVHQ8BAf8EBAMC
AQYwHQYDVR0OBBYEFGL6gjNZrPqplj4c+hQK3fUE83FgMB8GA1UdIwQYMBaAFGL6
gjNZrPqplj4c+hQK3fUE83FgMAoGCCqGSM49BAMCA0cAMEQCICxUXOTkV9im8NnZ
u+vW7OHd/n+MbZps83UyH8b6xxOEAiBUB3jodDlyUn7t669YaGIgtUB48s1OYqdq
58u5L/VMiw==
-----END CERTIFICATE-----
```

示例 Connectivity Standards Alliance CD 签名私钥（Sample Connectivity Standards Alliance CD Signing Private Key）：

```text
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEIK7zSEEW6UgexXvgRy30G/SZBk5QJK2GnspeiJgC1IB1oAoGCCqGSM49
AwEHoUQDQgAEPDmJIkUrVcrzicJb0bykZWlSzLkOiGkkmthHRlMBTL+V1oeWXgNr
UhxRA35rjO3vyh60QEZpT6CIgu7WUZ3sug==
-----END EC PRIVATE KEY-----
```

#### 中间输出（Intermediate outputs）

示例认证声明的 TLV 编码（Encoded TLV of sample Certification Declaration，54 字节）：

```text
00000000     15 24 00 01 25 01 f1 ff         36 02 05 00 80 18 25 03 |.$..%...6.....%.|
00000010     34 12 2c 04 13 5a 49 47         32 30 31 34 31 5a 42 33 |4.,..ZIG20141ZB3|
00000020     33 30 30 30 31 2d 32 34         24 05 00 24 06 00 25 07 |30001-24$..$..%.|
00000030     94 26 24 08 00 18                                              |.&$...|
00000036
```

#### 算法输出（Algorithm outputs）

认证声明的 CMS SignedData 编码（Encoded CMS SignedData of Certification Declaration，235 字节）：

```text
00000000     30 81 e8 06 09 2a 86 48         86 f7 0d 01 07 02 a0 81 |0....*.H........|
00000010     da 30 81 d7 02 01 03 31         0d 30 0b 06 09 60 86 48 |.0.....1.0...`.H|
00000020     01 65 03 04 02 01 30 45         06 09 2a 86 48 86 f7 0d |.e....0E..*.H...|
00000030     01 07 01 a0 38 04 36 15         24 00 01 25 01 f1 ff 36 |....8.6.$..%...6|
00000040     02 05 00 80 18 25 03 34         12 2c 04 13 5a 49 47 32 |.....%.4.,..ZIG2|
00000050     30 31 34 31 5a 42 33 33         30 30 30 31 2d 32 34 24 |0141ZB330001-24$|
00000060     05 00 24 06 00 25 07 94         26 24 08 00 18 31 7c 30 |..$..%..&$...1|0|
00000070     7a 02 01 03 80 14 62 fa         82 33 59 ac fa a9 96 3e |z.....b..3Y....>|
00000080     1c fa 14 0a dd f5 04 f3         71 60 30 0b 06 09 60 86 |........q`0...`.|
00000090     48 01 65 03 04 02 01 30         0a 06 08 2a 86 48 ce 3d |H.e....0...*.H.=|
000000a0     04 03 02 04 46 30 44 02         20 43 a6 3f 2b 94 3d f3 |....F0D. C.?+.=.|
000000b0     3c 38 b3 e0 2f ca a7 5f         e3 53 2a eb bf 5e 63 f5 |<8../.._.S*..^c.|
000000c0     bb db c0 b1 f0 1d 3c 4f         60 02 20 4c 1a bf 5f 18 |......<O`. L.._.|
000000d0     07 b8 18 94 b1 57 6c 47         e4 72 4e 4d 96 6c 61 2e |.....WlG.rNM.la.|
000000e0     d3 fa 25 c1 18 c3 f2 b3         f9 03 69                       |..%.......i|
000000eb
```

### 示例二：包含 dac_origin_vendor_id、dac_origin_product_id、双 PID 与 authorized_paa_list

第二个示例认证声明具有以下特征：

- `dac_origin_vendor_id` 与 `dac_origin_product_id` 均存在
- `product_id_array` 包含两个 PID（`0x8001`、`0x8002`）
- 使用 `authorized_paa_list` 指示携带此认证声明的产品在其设备认证证书（DAC）证书链中所预期 PAA 的主体密钥标识符（Subject Key Identifier，SKI）扩展值

第二个示例的内容如下所示：

#### 算法输入（Algorithm inputs）

- `format_version` = `1`
- `vendor_id` = `0xFFF2`
- `product_id_array` = `[ 0x8001, 0x8002 ]`
- `device_type_id` = `0x1234`
- `certificate_id` = `"ZIG20142ZB330002-24"`
- `security_level` = `0`
- `security_information` = `0`
- `version_number` = `0x2694`
- `certification_type` = `0`
- `dac_origin_vendor_id` = `0xFFF1`
- `dac_origin_product_id` = `0x8000`
- `authorized_paa_list`:

```text
[ 78:5c:e7:05:b8:6b:8f:4e:6f:c7:93:aa:60:cb:43:ea:69:68:82:d5
]
```

示例 Connectivity Standards Alliance CD 签名证书（Sample Connectivity Standards Alliance CD Signing Certificate）：

```text
-----BEGIN CERTIFICATE-----
MIIBszCCAVqgAwIBAgIIRdrzneR6oI8wCgYIKoZIzj0EAwIwKzEpMCcGA1UEAwwg
TWF0dGVyIFRlc3QgQ0QgU2lnbmluZyBBdXRob3JpdHkwIBcNMjEwNjI4MTQyMzQz
WhgPOTk5OTEyMzEyMzU5NTlaMCsxKTAnBgNVBAMMIE1hdHRlciBUZXN0IENEIFNp
Z25pbmcgQXV0aG9yaXR5MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEPDmJIkUr
VcrzicJb0bykZWlSzLkOiGkkmthHRlMBTL+V1oeWXgNrUhxRA35rjO3vyh60QEZp
T6CIgu7WUZ3suqNmMGQwEgYDVR0TAQH/BAgwBgEB/wIBATAOBgNVHQ8BAf8EBAMC
AQYwHQYDVR0OBBYEFGL6gjNZrPqplj4c+hQK3fUE83FgMB8GA1UdIwQYMBaAFGL6
gjNZrPqplj4c+hQK3fUE83FgMAoGCCqGSM49BAMCA0cAMEQCICxUXOTkV9im8NnZ
u+vW7OHd/n+MbZps83UyH8b6xxOEAiBUB3jodDlyUn7t669YaGIgtUB48s1OYqdq
58u5L/VMiw==
-----END CERTIFICATE-----
```

示例 Connectivity Standards Alliance CD 签名私钥（Sample Connectivity Standards Alliance CD Signing Private Key）：

```text
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEIK7zSEEW6UgexXvgRy30G/SZBk5QJK2GnspeiJgC1IB1oAoGCCqGSM49
AwEHoUQDQgAEPDmJIkUrVcrzicJb0bykZWlSzLkOiGkkmthHRlMBTL+V1oeWXgNr
UhxRA35rjO3vyh60QEZpT6CIgu7WUZ3sug==
-----END EC PRIVATE KEY-----
```

#### 中间输出（Intermediate outputs）

示例认证声明的 TLV 编码（Encoded TLV of sample Certification Declaration，90 字节）：

```text
00000000     15 24 00 01 25 01 f2 ff         36 02 05 01 80 05 02 80 |.$..%...6.......|
00000010     18 25 03 34 12 2c 04 13         5a 49 47 32 30 31 34 32 |.%.4.,..ZIG20142|
00000020     5a 42 33 33 30 30 30 32         2d 32 34 24 05 00 24 06 |ZB330002-24$..$.|
00000030     00 25 07 94 26 24 08 00         25 09 f1 ff 25 0a 00 80 |.%..&$..%...%...|
00000040     36 0b 10 14 78 5c e7 05         b8 6b 8f 4e 6f c7 93 aa |6...x\...k.No...|
00000050     60 cb 43 ea 69 68 82 d5         18 18                          |`.C.ih....|
0000005a
```

#### 算法输出（Algorithm outputs）

认证声明的 CMS SignedData 编码（Encoded CMS SignedData of Certification Declaration，273 字节）：

```text
00000000     30 82 01 0d 06 09 2a 86         48 86 f7 0d 01 07 02 a0 |0.....*.H.......|
00000010     81 ff 30 81 fc 02 01 03         31 0d 30 0b 06 09 60 86 |..0.....1.0...`.|
00000020     48 01 65 03 04 02 01 30         69 06 09 2a 86 48 86 f7 |H.e....0i..*.H..|
00000030     0d 01 07 01 a0 5c 04 5a         15 24 00 01 25 01 f2 ff |.....\.Z.$..%...|
00000040     36 02 05 01 80 05 02 80         18 25 03 34 12 2c 04 13 |6........%.4.,..|
00000050     5a 49 47 32 30 31 34 32         5a 42 33 33 30 30 30 32 |ZIG20142ZB330002|
00000060     2d 32 34 24 05 00 24 06         00 25 07 94 26 24 08 00 |-24$..$..%..&$..|
00000070     25 09 f1 ff 25 0a 00 80         36 0b 10 14 78 5c e7 05 |%...%...6...x\..|
00000080     b8 6b 8f 4e 6f c7 93 aa         60 cb 43 ea 69 68 82 d5 |.k.No...`.C.ih..|
00000090     18 18 31 7d 30 7b 02 01         03 80 14 62 fa 82 33 59 |..1}0{.....b..3Y|
000000a0     ac fa a9 96 3e 1c fa 14         0a dd f5 04 f3 71 60 30 |....>........q`0|
000000b0     0b 06 09 60 86 48 01 65         03 04 02 01 30 0a 06 08 |...`.H.e....0...|
000000c0     2a 86 48 ce 3d 04 03 02         04 47 30 45 02 20 4a e9 |*.H.=....G0E. J.|
000000d0     c9 b7 f8 aa 68 61 0a dd         84 e4 12 91 fc 8f 4d c5 |....ha........M.|
000000e0     33 fc a2 9d c1 ff f2 25         3c 09 cd 32 f7 75 02 21 |3......%<..2.u.!|
000000f0     00 9c 0a 5f de f9 e0 08         d1 cc 8b b7 c3 95 9c db |..._............|
00000100     65 c4 61 25 cb 72 95 08         1e 47 b5 c1 31 e4 d1 f4 |e.a%.r...G..1...|
00000110     8c                                                             |.|
00000111
```

---

## F.2. 设备认证响应测试向量

> **原文标题**：F.2. Device Attestation Response test vector

本小节包含执行设备认证流程（Device Attestation Procedure）时，`AttestationResponse` 命令中应生成的 Attestation Information 的完整示例。

所示设备认证密钥对（Device Attestation key pair）仅为示例，不得在实际实现中复用。

> **说明（NOTE）**：本测试向量**不包含**可选的 Firmware Information 载荷，该载荷已省略。

### 算法输入（Algorithm inputs）

`AttestationNonce`（示例）：

```text
e0:42:1b:91:c6:fd:cd:b4:0e:2a:4d:2c:f3:1d:b2:b4:e1:8b:41:1b:1d:3a:d4:d1:2a:9d:90:aa:8e
:52:fa:e2
```

认证质询值（`Attestation challenge`，示例）：

```text
7a:49:53:05:d0:77:79:a4:94:dd:39:a0:85:1b:66:0d
```

设备认证私钥（`Device attestation private key`，示例）：

```text
38:f3:e0:a1:f1:45:ba:1b:f3:e4:4b:55:2d:ef:65:27:3d:1d:8e:27:6a:a3:14:ac:74:2e:b1:28:93
:3b:a6:4b
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEIDjz4KHxRbob8+RLVS3vZSc9HY4naqMUrHQusSiTO6ZLoAoGCCqGSM49
AwEHoUQDQgAEzlz477BdTu55DQpx1cARu3RyQNuiFFiEXTPjSwr2ZRYzBjqASy/4
XcqyAZoKtvVZV3X+jYX716B8joN9pNWouQ==
-----END EC PRIVATE KEY-----
```

设备认证公钥（`Device attestation public key`，示例）：

```text
04:ce:5c:f8:ef:b0:5d:4e:ee:79:0d:0a:71:d5:c0:11:bb:74:72:40:db:a2:14:58:84:5d:33:e3:4b
:0a:f6:65:16:33:06:3a:80:4b:2f:f8:5d:ca:b2:01:9a:0a:b6:f5:59:57:75:fe:8d:85:fb:d7:a0:7
c:8e:83:7d:a4:d5:a8:b9
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEzlz477BdTu55DQpx1cARu3RyQNui
FFiEXTPjSwr2ZRYzBjqASy/4XcqyAZoKtvVZV3X+jYX716B8joN9pNWouQ==
-----END PUBLIC KEY-----
```

期望时间戳（`Desired timestamp`）：`2021-06-15T20:15:57Z`

期望时间戳的 `epoch-s` 表示（`Desired timestamp in epoch-s`）：`677103357`

厂商自定义字段 `vendor specific [0xfff1:0x3e:0x1]`（`"sample_vendor_reserved1"`）：

```text
73:61:6d:70:6c:65:5f:76:65:6e:64:6f:72:5f:72:65:73:65:72:76:65:64:31
```

厂商自定义字段 `vendor specific [0xfff1:0x3e:0x3]`（`"vendor_reserved3_example"`）：

```text
76:65:6e:64:6f:72:5f:72:65:73:65:72:76:65:64:33:5f:65:78:61:6d:70:6c:65
```

### 中间输出（Intermediate outputs）

`attestation_elements_message`：

```text
00000000     15 31 01 11 01 30 82 01         0d 06 09 2a 86 48 86 f7 |.1...0.....*.H..|
00000010     0d 01 07 02 a0 81 ff 30         81 fc 02 01 03 31 0d 30 |.......0.....1.0|
00000020     0b 06 09 60 86 48 01 65         03 04 02 01 30 69 06 09 |...`.H.e....0i..|
00000030     2a 86 48 86 f7 0d 01 07         01 a0 5c 04 5a 15 24 00 |*.H.......\.Z.$.|
00000040     01 25 01 f2 ff 36 02 05         01 80 05 02 80 18 25 03 |.%...6........%.|
00000050     34 12 2c 04 13 5a 49 47         32 30 31 34 32 5a 42 33 |4.,..ZIG20142ZB3|
00000060     33 30 30 30 32 2d 32 34         24 05 00 24 06 00 25 07 |30002-24$..$..%.|
00000070     94 26 24 08 00 25 09 f1         ff 25 0a 00 80 36 0b 10 |.&$..%...%...6..|
00000080     14 78 5c e7 05 b8 6b 8f         4e 6f c7 93 aa 60 cb 43 |.x\...k.No...`.C|
00000090     ea 69 68 82 d5 18 18 31         7d 30 7b 02 01 03 80 14 |.ih....1}0{.....|
000000a0     62 fa 82 33 59 ac fa a9         96 3e 1c fa 14 0a dd f5 |b..3Y....>......|
000000b0     04 f3 71 60 30 0b 06 09         60 86 48 01 65 03 04 02 |..q`0...`.H.e...|
000000c0     01 30 0a 06 08 2a 86 48         ce 3d 04 03 02 04 47 30 |.0...*.H.=....G0|
000000d0     45 02 20 4a e9 c9 b7 f8         aa 68 61 0a dd 84 e4 12 |E. J.....ha.....|
000000e0     91 fc 8f 4d c5 33 fc a2         9d c1 ff f2 25 3c 09 cd |...M.3......%<..|
000000f0     32 f7 75 02 21 00 9c 0a         5f de f9 e0 08 d1 cc 8b |2.u.!..._.......|
00000100     b7 c3 95 9c db 65 c4 61         25 cb 72 95 08 1e 47 b5 |.....e.a%.r...G.|
00000110     c1 31 e4 d1 f4 8c 30 02         20 e0 42 1b 91 c6 fd cd |.1....0. .B.....|
00000120     b4 0e 2a 4d 2c f3 1d b2         b4 e1 8b 41 1b 1d 3a d4 |..*M,......A..:.|
00000130     d1 2a 9d 90 aa 8e 52 fa         e2 26 03 fd c6 5b 28 d0 |.*....R..&...[(.|
00000140     f1 ff 3e 00 01 00 17 73         61 6d 70 6c 65 5f 76 65 |..>....sample_ve|
00000150     6e 64 6f 72 5f 72 65 73         65 72 76 65 64 31 d0 f1 |ndor_reserved1..|
00000160     ff 3e 00 03 00 18 76 65         6e 64 6f 72 5f 72 65 73 |.>....vendor_res|
00000170     65 72 76 65 64 33 5f 65         78 61 6d 70 6c 65 18           |erved3_example.|
0000017f
```

`attestation_tbs := attestation_elements_message || attestation_challenge`

`attestation_tbs`（**不**经由网络发送）：

```text
00000000     15 31 01 11 01 30 82 01         0d 06 09 2a 86 48 86 f7 |.1...0.....*.H..|
00000010     0d 01 07 02 a0 81 ff 30         81 fc 02 01 03 31 0d 30 |.......0.....1.0|
00000020     0b 06 09 60 86 48 01 65         03 04 02 01 30 69 06 09 |...`.H.e....0i..|
00000030     2a 86 48 86 f7 0d 01 07         01 a0 5c 04 5a 15 24 00 |*.H.......\.Z.$.|
00000040     01 25 01 f2 ff 36 02 05         01 80 05 02 80 18 25 03 |.%...6........%.|
00000050     34 12 2c 04 13 5a 49 47         32 30 31 34 32 5a 42 33 |4.,..ZIG20142ZB3|
00000060     33 30 30 30 32 2d 32 34         24 05 00 24 06 00 25 07 |30002-24$..$..%.|
00000070     94 26 24 08 00 25 09 f1         ff 25 0a 00 80 36 0b 10 |.&$..%...%...6..|
00000080     14 78 5c e7 05 b8 6b 8f         4e 6f c7 93 aa 60 cb 43 |.x\...k.No...`.C|
00000090     ea 69 68 82 d5 18 18 31         7d 30 7b 02 01 03 80 14 |.ih....1}0{.....|
000000a0     62 fa 82 33 59 ac fa a9         96 3e 1c fa 14 0a dd f5 |b..3Y....>......|
000000b0     04 f3 71 60 30 0b 06 09         60 86 48 01 65 03 04 02 |..q`0...`.H.e...|
000000c0     01 30 0a 06 08 2a 86 48         ce 3d 04 03 02 04 47 30 |.0...*.H.=....G0|
000000d0     45 02 20 4a e9 c9 b7 f8         aa 68 61 0a dd 84 e4 12 |E. J.....ha.....|
000000e0     91 fc 8f 4d c5 33 fc a2         9d c1 ff f2 25 3c 09 cd |...M.3......%<..|
000000f0     32 f7 75 02 21 00 9c 0a         5f de f9 e0 08 d1 cc 8b |2.u.!..._.......|
00000100     b7 c3 95 9c db 65 c4 61         25 cb 72 95 08 1e 47 b5 |.....e.a%.r...G.|
00000110     c1 31 e4 d1 f4 8c 30 02         20 e0 42 1b 91 c6 fd cd |.1....0. .B.....|
00000120     b4 0e 2a 4d 2c f3 1d b2         b4 e1 8b 41 1b 1d 3a d4 |..*M,......A..:.|
00000130     d1 2a 9d 90 aa 8e 52 fa         e2 26 03 fd c6 5b 28 d0 |.*....R..&...[(.|
00000140     f1 ff 3e 00 01 00 17 73         61 6d 70 6c 65 5f 76 65 |..>....sample_ve|
00000150     6e 64 6f 72 5f 72 65 73         65 72 76 65 64 31 d0 f1 |ndor_reserved1..|
00000160     ff 3e 00 03 00 18 76 65         6e 64 6f 72 5f 72 65 73 |.>....vendor_res|
00000170     65 72 76 65 64 33 5f 65         78 61 6d 70 6c 65 18 7a |erved3_example.z|
00000180     49 53 05 d0 77 79 a4 94         dd 39 a0 85 1b 66 0d           |IS..wy...9...f.|
0000018f
```

用于签名的 `attestation_tbs` 的 SHA-256 摘要（**不**经由网络发送）：

```text
1d:f1:05:b1:30:84:c3:cc:13:19:9e:df:07:b8:76:9e:be:2e:26:0d:84:8f:27:a6:ca:b6:6d:d9:a5
:8c:ea:b1
```

用于 `attestation_tbs` 示例签名的固定随机数 `K`（Fixed K for sample signature of `attestation_tbs`）：

```text
c5:35:83:3f:47:86:4f:cb:d8:b5:e3:2e:fb:a8:84:35:c0:fb:0c:9f:db:0f:00:34:98:0a:41:84:cc
:f0:52:4d
```

认证签名（`Attestation signature`）：

```text
79:82:53:5d:24:cf:e1:4a:71:ab:04:24:cf:0b:ac:f1:e3:45:48:7e:d5:0f:1a:c0:bc:25:9e:cc:fb
:39:08:1e:d7:a7:52:18:8d:9f:76:f9:06:37:03:eb:24:0f:9c:d1:4b:0a:43:e7:41:fe:60:ef:2a:8
1:63:5a:ea:5b:48:4d
```

### 算法输出（Algorithm outputs）

`AttestationResponse` 的 `AttestationElements` 字段（长度 383 字节）：

```text
00000000     15 31 01 11 01 30 82 01         0d 06 09 2a 86 48 86 f7 |.1...0.....*.H..|
00000010     0d 01 07 02 a0 81 ff 30         81 fc 02 01 03 31 0d 30 |.......0.....1.0|
00000020     0b 06 09 60 86 48 01 65         03 04 02 01 30 69 06 09 |...`.H.e....0i..|
00000030     2a 86 48 86 f7 0d 01 07         01 a0 5c 04 5a 15 24 00 |*.H.......\.Z.$.|
00000040     01 25 01 f2 ff 36 02 05         01 80 05 02 80 18 25 03 |.%...6........%.|
00000050     34 12 2c 04 13 5a 49 47         32 30 31 34 32 5a 42 33 |4.,..ZIG20142ZB3|
00000060     33 30 30 30 32 2d 32 34         24 05 00 24 06 00 25 07 |30002-24$..$..%.|
00000070     94 26 24 08 00 25 09 f1         ff 25 0a 00 80 36 0b 10 |.&$..%...%...6..|
00000080     14 78 5c e7 05 b8 6b 8f         4e 6f c7 93 aa 60 cb 43 |.x\...k.No...`.C|
00000090     ea 69 68 82 d5 18 18 31         7d 30 7b 02 01 03 80 14 |.ih....1}0{.....|
000000a0     62 fa 82 33 59 ac fa a9         96 3e 1c fa 14 0a dd f5 |b..3Y....>......|
000000b0     04 f3 71 60 30 0b 06 09         60 86 48 01 65 03 04 02 |..q`0...`.H.e...|
000000c0     01 30 0a 06 08 2a 86 48         ce 3d 04 03 02 04 47 30 |.0...*.H.=....G0|
000000d0     45 02 20 4a e9 c9 b7 f8         aa 68 61 0a dd 84 e4 12 |E. J.....ha.....|
000000e0     91 fc 8f 4d c5 33 fc a2         9d c1 ff f2 25 3c 09 cd |...M.3......%<..|
000000f0     32 f7 75 02 21 00 9c 0a         5f de f9 e0 08 d1 cc 8b |2.u.!..._.......|
00000100     b7 c3 95 9c db 65 c4 61         25 cb 72 95 08 1e 47 b5 |.....e.a%.r...G.|
00000110     c1 31 e4 d1 f4 8c 30 02         20 e0 42 1b 91 c6 fd cd |.1....0. .B.....|
00000120     b4 0e 2a 4d 2c f3 1d b2         b4 e1 8b 41 1b 1d 3a d4 |..*M,......A..:.|
00000130     d1 2a 9d 90 aa 8e 52 fa         e2 26 03 fd c6 5b 28 d0 |.*....R..&...[(.|
00000140     f1 ff 3e 00 01 00 17 73         61 6d 70 6c 65 5f 76 65 |..>....sample_ve|
00000150     6e 64 6f 72 5f 72 65 73         65 72 76 65 64 31 d0 f1 |ndor_reserved1..|
00000160     ff 3e 00 03 00 18 76 65         6e 64 6f 72 5f 72 65 73 |.>....vendor_res|
00000170     65 72 76 65 64 33 5f 65         78 61 6d 70 6c 65 18           |erved3_example.|
0000017f
```

`AttestationResponse` 的 `AttestationSignature` 字段（长度 64 字节）：

```text
00000000     79 82 53 5d 24 cf e1 4a         71 ab 04 24 cf 0b ac f1 |y.S]$..Jq..$....|
00000010     e3 45 48 7e d5 0f 1a c0         bc 25 9e cc fb 39 08 1e |.EH~.....%...9..|
00000020     d7 a7 52 18 8d 9f 76 f9         06 37 03 eb 24 0f 9c d1 |..R...v..7..$...|
00000030     4b 0a 43 e7 41 fe 60 ef         2a 81 63 5a ea 5b 48 4d |K.C.A.`.*.cZ.[HM|
00000040
```

---

## F.3. 节点运行 CSR 响应测试向量

> **原文标题**：F.3. Node Operational CSR Response test vector

本小节包含执行节点运行 CSR 流程（Node Operational CSR Procedure）时，`CSRResponse` 命令中应生成的 NOCSR Information 的完整示例。

所示 CSR 对所提供的节点运行公钥（Node Operational public key）有效。

所示设备认证密钥对仅为示例，不得在实际实现中复用。

### 算法输入（Algorithm inputs）

`CSRNonce`：

```text
81:4a:4d:4c:1c:4a:8e:bb:ea:db:0a:e2:82:f9:91:eb:13:ac:5f:9f:ce:94:30:93:19:aa:94:09:6c
:8c:d4:b8
```

认证质询值（`Attestation challenge`，示例）：

```text
7a:49:53:05:d0:77:79:a4:94:dd:39:a0:85:1b:66:0d
```

设备认证私钥（`Device attestation private key`，示例）：

```text
38:f3:e0:a1:f1:45:ba:1b:f3:e4:4b:55:2d:ef:65:27:3d:1d:8e:27:6a:a3:14:ac:74:2e:b1:28:93
:3b:a6:4b
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEIDjz4KHxRbob8+RLVS3vZSc9HY4naqMUrHQusSiTO6ZLoAoGCCqGSM49
AwEHoUQDQgAEzlz477BdTu55DQpx1cARu3RyQNuiFFiEXTPjSwr2ZRYzBjqASy/4
XcqyAZoKtvVZV3X+jYX716B8joN9pNWouQ==
-----END EC PRIVATE KEY-----
```

设备认证公钥（`Device attestation public key`，示例）：

```text
04:ce:5c:f8:ef:b0:5d:4e:ee:79:0d:0a:71:d5:c0:11:bb:74:72:40:db:a2:14:58:84:5d:33:e3:4b
:0a:f6:65:16:33:06:3a:80:4b:2f:f8:5d:ca:b2:01:9a:0a:b6:f5:59:57:75:fe:8d:85:fb:d7:a0:7
c:8e:83:7d:a4:d5:a8:b9
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEzlz477BdTu55DQpx1cARu3RyQNui
FFiEXTPjSwr2ZRYzBjqASy/4XcqyAZoKtvVZV3X+jYX716B8joN9pNWouQ==
-----END PUBLIC KEY-----
```

### 中间输出（Intermediate outputs）

候选运行私钥（`Candidate Operational Private Key`）：

```text
1c:18:82:e8:7f:80:d8:1a:25:9a:62:b6:ea:02:db:08:17:e2:10:68:46:84:2b:eb:3a:ab:c2:53:86
:a9:1e:89
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEIBwYguh/gNgaJZpituoC2wgX4hBoRoQr6zqrwlOGqR6JoAoGCCqGSM49
AwEHoUQDQgAEXKJ542aCwtRs59TPiWeEZwi1ufhbnNr9jKiFJhLLDwx6cTFOyNyc
ljTd7v7p9j8Oi9faz8O2pFMqrdiallHNbg==
-----END EC PRIVATE KEY-----
```

候选运行公钥（`Candidate Operational Public Key`）：

```text
04:5c:a2:79:e3:66:82:c2:d4:6c:e7:d4:cf:89:67:84:67:08:b5:b9:f8:5b:9c:da:fd:8c:a8:85:26
:12:cb:0f:0c:7a:71:31:4e:c8:dc:9c:96:34:dd:ee:fe:e9:f6:3f:0e:8b:d7:da:cf:c3:b6:a4:53:2
a:ad:d8:9a:96:51:cd:6e
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEXKJ542aCwtRs59TPiWeEZwi1ufhb
nNr9jKiFJhLLDwx6cTFOyNycljTd7v7p9j8Oi9faz8O2pFMqrdiallHNbg==
-----END PUBLIC KEY-----
```

证书请求（`Certificate Request`）文本解析：

```text
Certificate Request:
     Data:
          Version: 1 (0x0)
          Subject: O = CSA
          Subject Public Key Info:
               Public Key Algorithm: id-ecPublicKey
                     Public-Key: (256 bit)
                     pub:
                            04:5c:a2:79:e3:66:82:c2:d4:6c:e7:d4:cf:89:67:
                            84:67:08:b5:b9:f8:5b:9c:da:fd:8c:a8:85:26:12:
                            cb:0f:0c:7a:71:31:4e:c8:dc:9c:96:34:dd:ee:fe:
                            e9:f6:3f:0e:8b:d7:da:cf:c3:b6:a4:53:2a:ad:d8:
                            9a:96:51:cd:6e
                     ASN1 OID: prime256v1
                     NIST CURVE: P-256
          Attributes:
          Requested Extensions:
     Signature Algorithm: ecdsa-with-SHA256
            30:45:02:20:0e:67:5e:e1:b3:bb:fe:15:2a:17:4a:f5:35:e2:
            2d:55:ce:10:c1:50:ca:c0:1b:31:18:de:05:e8:fd:9f:10:48:
            02:21:00:d8:8c:57:cc:6e:74:f0:e5:48:8a:26:16:7a:07:fd:
            6d:be:f1:aa:ad:72:1c:58:0b:6e:ae:21:be:5e:6d:0c:72
```

CSR DER 字节序列（`CSR bytes DER`）：

```text
00000000     30 81 da 30 81 81 02 01         00 30 0e 31 0c 30 0a 06 |0..0.....0.1.0..|
00000010     03 55 04 0a 0c 03 43 53         41 30 59 30 13 06 07 2a |.U....CSA0Y0...*|
00000020     86 48 ce 3d 02 01 06 08         2a 86 48 ce 3d 03 01 07 |.H.=....*.H.=...|
00000030     03 42 00 04 5c a2 79 e3         66 82 c2 d4 6c e7 d4 cf |.B..\.y.f...l...|
00000040     89 67 84 67 08 b5 b9 f8         5b 9c da fd 8c a8 85 26 |.g.g....[......&|
00000050     12 cb 0f 0c 7a 71 31 4e         c8 dc 9c 96 34 dd ee fe |....zq1N....4...|
00000060     e9 f6 3f 0e 8b d7 da cf         c3 b6 a4 53 2a ad d8 9a |..?........S*...|
00000070     96 51 cd 6e a0 11 30 0f         06 09 2a 86 48 86 f7 0d |.Q.n..0...*.H...|
00000080     01 09 0e 31 02 30 00 30         0a 06 08 2a 86 48 ce 3d |...1.0.0...*.H.=|
00000090     04 03 02 03 48 00 30 45         02 20 0e 67 5e e1 b3 bb |....H.0E. .g^...|
000000a0     fe 15 2a 17 4a f5 35 e2         2d 55 ce 10 c1 50 ca c0 |..*.J.5.-U...P..|
000000b0     1b 31 18 de 05 e8 fd 9f         10 48 02 21 00 d8 8c 57 |.1.......H.!...W|
000000c0     cc 6e 74 f0 e5 48 8a 26         16 7a 07 fd 6d be f1 aa |.nt..H.&.z..m...|
000000d0     ad 72 1c 58 0b 6e ae 21         be 5e 6d 0c 72                 |.r.X.n.!.^m.r|
000000dd
```

示例 `vendor_reserved1`：

```text
73:61:6d:70:6c:65:5f:76:65:6e:64:6f:72:5f:72:65:73:65:72:76:65:64:31
```

示例 `vendor_reserved3`：

```text
76:65:6e:64:6f:72:5f:72:65:73:65:72:76:65:64:33:5f:65:78:61:6d:70:6c:65
```

`nocsr_elements_message`：

```text
00000000     15 30 01 dd 30 81 da 30         81 81 02 01 00 30 0e 31 |.0..0..0.....0.1|
00000010     0c 30 0a 06 03 55 04 0a         0c 03 43 53 41 30 59 30 |.0...U....CSA0Y0|
00000020     13 06 07 2a 86 48 ce 3d         02 01 06 08 2a 86 48 ce |...*.H.=....*.H.|
00000030     3d 03 01 07 03 42 00 04         5c a2 79 e3 66 82 c2 d4 |=....B..\.y.f...|
00000040     6c e7 d4 cf 89 67 84 67         08 b5 b9 f8 5b 9c da fd |l....g.g....[...|
00000050     8c a8 85 26 12 cb 0f 0c         7a 71 31 4e c8 dc 9c 96 |...&....zq1N....|
00000060     34 dd ee fe e9 f6 3f 0e         8b d7 da cf c3 b6 a4 53 |4.....?........S|
00000070     2a ad d8 9a 96 51 cd 6e         a0 11 30 0f 06 09 2a 86 |*....Q.n..0...*.|
00000080     48 86 f7 0d 01 09 0e 31         02 30 00 30 0a 06 08 2a |H......1.0.0...*|
00000090     86 48 ce 3d 04 03 02 03         48 00 30 45 02 20 0e 67 |.H.=....H.0E. .g|
000000a0     5e e1 b3 bb fe 15 2a 17         4a f5 35 e2 2d 55 ce 10 |^.....*.J.5.-U..|
000000b0     c1 50 ca c0 1b 31 18 de         05 e8 fd 9f 10 48 02 21 |.P...1.......H.!|
000000c0     00 d8 8c 57 cc 6e 74 f0         e5 48 8a 26 16 7a 07 fd |...W.nt..H.&.z..|
000000d0     6d be f1 aa ad 72 1c 58         0b 6e ae 21 be 5e 6d 0c |m....r.X.n.!.^m.|
000000e0     72 30 02 20 81 4a 4d 4c         1c 4a 8e bb ea db 0a e2 |r0. .JML.J......|
000000f0     82 f9 91 eb 13 ac 5f 9f         ce 94 30 93 19 aa 94 09 |......_...0.....|
00000100     6c 8c d4 b8 30 03 17 73         61 6d 70 6c 65 5f 76 65 |l...0..sample_ve|
00000110     6e 64 6f 72 5f 72 65 73         65 72 76 65 64 31 30 05 |ndor_reserved10.|
00000120     18 76 65 6e 64 6f 72 5f         72 65 73 65 72 76 65 64 |.vendor_reserved|
00000130     33 5f 65 78 61 6d 70 6c         65 18                          |3_example.|
0000013a
```

`nocsr_tbs`（**不**经由网络发送）：

```text
00000000     15 30 01 dd 30 81 da 30         81 81 02 01 00 30 0e 31 |.0..0..0.....0.1|
00000010     0c 30 0a 06 03 55 04 0a         0c 03 43 53 41 30 59 30 |.0...U....CSA0Y0|
00000020     13 06 07 2a 86 48 ce 3d         02 01 06 08 2a 86 48 ce |...*.H.=....*.H.|
00000030     3d 03 01 07 03 42 00 04         5c a2 79 e3 66 82 c2 d4 |=....B..\.y.f...|
00000040     6c e7 d4 cf 89 67 84 67         08 b5 b9 f8 5b 9c da fd |l....g.g....[...|
00000050     8c a8 85 26 12 cb 0f 0c         7a 71 31 4e c8 dc 9c 96 |...&....zq1N....|
00000060     34 dd ee fe e9 f6 3f 0e         8b d7 da cf c3 b6 a4 53 |4.....?........S|
00000070     2a ad d8 9a 96 51 cd 6e         a0 11 30 0f 06 09 2a 86 |*....Q.n..0...*.|
00000080     48 86 f7 0d 01 09 0e 31         02 30 00 30 0a 06 08 2a |H......1.0.0...*|
00000090     86 48 ce 3d 04 03 02 03         48 00 30 45 02 20 0e 67 |.H.=....H.0E. .g|
000000a0     5e e1 b3 bb fe 15 2a 17         4a f5 35 e2 2d 55 ce 10 |^.....*.J.5.-U..|
000000b0     c1 50 ca c0 1b 31 18 de         05 e8 fd 9f 10 48 02 21 |.P...1.......H.!|
000000c0     00 d8 8c 57 cc 6e 74 f0         e5 48 8a 26 16 7a 07 fd |...W.nt..H.&.z..|
000000d0     6d be f1 aa ad 72 1c 58         0b 6e ae 21 be 5e 6d 0c |m....r.X.n.!.^m.|
000000e0     72 30 02 20 81 4a 4d 4c         1c 4a 8e bb ea db 0a e2 |r0. .JML.J......|
000000f0     82 f9 91 eb 13 ac 5f 9f         ce 94 30 93 19 aa 94 09 |......_...0.....|
00000100     6c 8c d4 b8 30 03 17 73         61 6d 70 6c 65 5f 76 65 |l...0..sample_ve|
00000110     6e 64 6f 72 5f 72 65 73         65 72 76 65 64 31 30 05 |ndor_reserved10.|
00000120     18 76 65 6e 64 6f 72 5f         72 65 73 65 72 76 65 64 |.vendor_reserved|
00000130     33 5f 65 78 61 6d 70 6c         65 18 7a 49 53 05 d0 77 |3_example.zIS..w|
00000140     79 a4 94 dd 39 a0 85 1b         66 0d                          |y...9...f.|
0000014a
```

用于签名的 `nocsr_tbs` 的 SHA-256 摘要（**不**经由网络发送）：

```text
e2:62:65:69:65:2b:49:e1:5b:6e:d5:b2:42:92:bf:28:e8:e0:e9:5d:e4:25:14:e1:03:a4:30:30:18
:16:cf:3f
```

用于 `nocsr_tbs` 示例签名的固定随机数 `K`（Fixed K for sample signature of `nocsr_tbs`）：

```text
a9:c0:d7:f2:b5:1f:51:e3:75:05:3d:c7:0e:53:f5:4e:b1:86:59:c7:d2:99:47:94:f6:8d:b5:08:bb
:53:05:5f
```

认证签名（`Attestation signature`）：

```text
87:8e:46:cf:fa:83:c8:32:96:eb:27:2e:bc:37:1c:1f:ef:ee:6d:69:54:f3:78:9f:d3:d2:27:e1:64
:13:d3:d4:75:a6:2f:d0:12:b9:19:d9:95:8b:c7:3d:7c:63:b3:cc:1e:f2:b6:2c:18:e0:cc:10:2e:d
1:ba:4d:ac:85:fe:ea
```

### 算法输出（Algorithm outputs）

`CSRResponse` 的 `NOCSRElements` 字段（长度 314 字节）：

```text
00000000     15 30 01 dd 30 81 da 30         81 81 02 01 00 30 0e 31 |.0..0..0.....0.1|
00000010     0c 30 0a 06 03 55 04 0a         0c 03 43 53 41 30 59 30 |.0...U....CSA0Y0|
00000020     13 06 07 2a 86 48 ce 3d         02 01 06 08 2a 86 48 ce |...*.H.=....*.H.|
00000030     3d 03 01 07 03 42 00 04         5c a2 79 e3 66 82 c2 d4 |=....B..\.y.f...|
00000040     6c e7 d4 cf 89 67 84 67         08 b5 b9 f8 5b 9c da fd |l....g.g....[...|
00000050     8c a8 85 26 12 cb 0f 0c         7a 71 31 4e c8 dc 9c 96 |...&....zq1N....|
00000060     34 dd ee fe e9 f6 3f 0e         8b d7 da cf c3 b6 a4 53 |4.....?........S|
00000070     2a ad d8 9a 96 51 cd 6e         a0 11 30 0f 06 09 2a 86 |*....Q.n..0...*.|
00000080     48 86 f7 0d 01 09 0e 31         02 30 00 30 0a 06 08 2a |H......1.0.0...*|
00000090     86 48 ce 3d 04 03 02 03         48 00 30 45 02 20 0e 67 |.H.=....H.0E. .g|
000000a0     5e e1 b3 bb fe 15 2a 17         4a f5 35 e2 2d 55 ce 10 |^.....*.J.5.-U..|
000000b0     c1 50 ca c0 1b 31 18 de         05 e8 fd 9f 10 48 02 21 |.P...1.......H.!|
000000c0     00 d8 8c 57 cc 6e 74 f0         e5 48 8a 26 16 7a 07 fd |...W.nt..H.&.z..|
000000d0     6d be f1 aa ad 72 1c 58         0b 6e ae 21 be 5e 6d 0c |m....r.X.n.!.^m.|
000000e0     72 30 02 20 81 4a 4d 4c         1c 4a 8e bb ea db 0a e2 |r0. .JML.J......|
000000f0     82 f9 91 eb 13 ac 5f 9f         ce 94 30 93 19 aa 94 09 |......_...0.....|
00000100     6c 8c d4 b8 30 03 17 73         61 6d 70 6c 65 5f 76 65 |l...0..sample_ve|
00000110     6e 64 6f 72 5f 72 65 73         65 72 76 65 64 31 30 05 |ndor_reserved10.|
00000120     18 76 65 6e 64 6f 72 5f         72 65 73 65 72 76 65 64 |.vendor_reserved|
00000130     33 5f 65 78 61 6d 70 6c         65 18                          |3_example.|
0000013a
```

`CSRResponse` 的 `AttestationSignature` 字段（长度 64 字节）：

```text
00000000     87 8e 46 cf fa 83 c8 32         96 eb 27 2e bc 37 1c 1f |..F....2..'..7..|
00000010     ef ee 6d 69 54 f3 78 9f         d3 d2 27 e1 64 13 d3 d4 |..miT.x...'.d...|
00000020     75 a6 2f d0 12 b9 19 d9         95 8b c7 3d 7c 63 b3 cc |u./........=|c..|
00000030     1e f2 b6 2c 18 e0 cc 10         2e d1 ba 4d ac 85 fe ea |...,.......M....|
00000040
```

---

## F.4. 签到协议测试向量

> **原文标题**：F.4. Check-In Protocol test vectors

本小节包含签到协议（Check-In Protocol）加密与解密的完整示例。

### 测试 1（Test 1）

#### 加密算法输入（Encryption algorithm inputs）

- 对称密钥（Symmetric Key）：

```text
d9:0e:13:18:0d:00:ba:ad:d2:0c:f5:ed:49:13:d3:ff
```

- 服务端计数器（Server counter）：

```text
0c:00:00:00
```

- 应用数据（Application data）：`''`

#### 中间输出（Intermediate outputs）

- 生成的随机数（generated Nonce）：

```text
45:80:d2:c6:f1:31:0d:c4:eb:64:f1:f8:e8
```

- 密文（Ciphertext）：

```text
bd:c2:1f:b5
```

- 认证标签（Tag）：

```text
19:5d:74:7d:d2:87:9b:2b:0d:43:ce:5b:1c:56:50:78
```

#### 加密算法输出（Encryption algorithm outputs）

- 签到消息载荷（Check-in message payload）：

```text
45:80:d2:c6:f1:31:0d:c4:eb:64:f1:f8:e8:bd:c2:1f:b5:19:5d:74:7d:d2:87:9b:2b:0d:43:ce:5b
:1c:56:50:78
```

#### 解密算法输入（Decryption algorithm inputs）

- 签到消息载荷（Check-in message payload）：

```text
45:80:d2:c6:f1:31:0d:c4:eb:64:f1:f8:e8:bd:c2:1f:b5:19:5d:74:7d:d2:87:9b:2b:0d:43:ce:5b
:1c:56:50:78
```

- 对称密钥（Symmetric Key）：

```text
d9:0e:13:18:0d:00:ba:ad:d2:0c:f5:ed:49:13:d3:ff
```

- 客户端计数器（Client counter）：

```text
0b:00:00:00
```

#### 解密算法输出（Decryption algorithm outputs）

- 接收到的计数器（Received counter）：

```text
0c:00:00:00
```

- 应用数据（Application data）：`''`
- 有效的签到消息（Valid Check-In message）

### 测试 2（Test 2）

#### 加密算法输入（Encryption algorithm inputs）

- 对称密钥（Symmetric Key）：

```text
18:fd:bc:ea:ef:01:95:5b:0e:c8:75:ed:a3:ae:6e:e8
```

- 服务端计数器（Server counter）：

```text
0f:00:00:00
```

- 应用数据（Application data）：`'This'`

#### 中间输出（Intermediate outputs）

- 生成的随机数（generated Nonce）：

```text
9b:02:ed:21:ee:0c:7b:49:19:85:50:2e:37
```

- 密文（Ciphertext）：

```text
2d:bd:7b:3f:8b:4f:8e:3c
```

- 认证标签（Tag）：

```text
5a:d9:94:19:38:9f:41:a8:d6:09:93:8c:67:a8:6d:65
```

#### 加密算法输出（Encryption algorithm outputs）

- 签到消息载荷（Check-in message payload）：

```text
9b:02:ed:21:ee:0c:7b:49:19:85:50:2e:37:2d:bd:7b:3f:8b:4f:8e:3c:5a:d9:94:19:38:9f:41:a8
:d6:09:93:8c:67:a8:6d:65
```

#### 解密算法输入（Decryption algorithm inputs）

- 签到消息载荷（Check-in message payload）：

```text
9b:02:ed:21:ee:0c:7b:49:19:85:50:2e:37:2d:bd:7b:3f:8b:4f:8e:3c:5a:d9:94:19:38:9f:41:a8
:d6:09:93:8c:67:a8:6d:65
```

- 对称密钥（Symmetric Key）：

```text
18:fd:bc:ea:ef:01:95:5b:0e:c8:75:ed:a3:ae:6e:e8
```

- 客户端计数器（Client counter）：

```text
0b:00:00:00
```

#### 解密算法输出（Decryption algorithm outputs）

- 接收到的计数器（Received counter）：

```text
0f:00:00:00
```

- 应用数据（Application data）：`'This'`
- 有效的签到消息（Valid Check-In message）

### 测试 3（Test 3）

#### 加密算法输入（Encryption algorithm inputs）

- 对称密钥（Symmetric Key）：

```text
d9:0e:13:18:0d:00:ba:ad:d2:0c:f5:ed:49:13:d3:ff
```

- 服务端计数器（Server counter）：

```text
0b:00:00:00
```

- 应用数据（Application data）：`'This is a'`

#### 中间输出（Intermediate outputs）

- 生成的随机数（generated Nonce）：

```text
aa:84:bc:60:88:6a:63:a8:47:5d:5d:be:b5
```

- 密文（Ciphertext）：

```text
6d:63:5f:a9:52:85:ae:33:62:66:13:c7:63
```

- 认证标签（Tag）：

```text
6c:e3:e3:b2:a8:b1:3a:8c:89:be:f7:68:91:e8:e2:96
```

#### 加密算法输出（Encryption algorithm outputs）

- 签到消息载荷（Check-in message payload）：

```text
aa:84:bc:60:88:6a:63:a8:47:5d:5d:be:b5:6d:63:5f:a9:52:85:ae:33:62:66:13:c7:63:6c:e3:e3
:b2:a8:b1:3a:8c:89:be:f7:68:91:e8:e2:96
```

#### 解密算法输入（Decryption algorithm inputs）

- 签到消息载荷（Check-in message payload）：

```text
aa:84:bc:60:88:6a:63:a8:47:5d:5d:be:b5:6d:63:5f:a9:52:85:ae:33:62:66:13:c7:63:6c:e3:e3
:b2:a8:b1:3a:8c:89:be:f7:68:91:e8:e2:96
```

- 对称密钥（Symmetric Key）：

```text
d9:0e:13:18:0d:00:ba:ad:d2:0c:f5:ed:49:13:d3:ff
```

- 客户端计数器（Client counter）：

```text
0b:00:00:00
```

#### 解密算法输出（Decryption algorithm outputs）

- 接收到的计数器（Received counter）：

```text
0b:00:00:00
```

- 应用数据（Application data）：`'This is a'`
- 无效的签到消息 - 接收到的计数器已被使用（Invalid Check-In message - Received counter has already been used）

### 测试 4（Test 4）

#### 加密算法输入（Encryption algorithm inputs）

- 对称密钥（Symmetric Key）：

```text
ca:67:d4:1f:f7:11:29:10:fd:d1:8a:1b:f9:9e:a9:74
```

- 服务端计数器（Server counter）：

```text
0b:00:00:00
```

- 应用数据（Application data）：`'This is a longer'`

#### 中间输出（Intermediate outputs）

- 生成的随机数（generated Nonce）：

```text
7a:97:72:24:3c:97:c8:7d:5f:3a:31:c4:e6
```

- 密文（Ciphertext）：

```text
db:bc:1a:a5:66:c4:43:c2:05:86:06:6b:42:7b:fc:aa:ad:78:da:4a
```

- 认证标签（Tag）：

```text
10:5a:13:42:ad:bf:3f:47:98:cd:81:b9:ef:97:bb:b7
```

#### 加密算法输出（Encryption algorithm outputs）

- 签到消息载荷（Check-in message payload）：

```text
7a:97:72:24:3c:97:c8:7d:5f:3a:31:c4:e6:db:bc:1a:a5:66:c4:43:c2:05:86:06:6b:42:7b:fc:aa
:ad:78:da:4a:10:5a:13:42:ad:bf:3f:47:98:cd:81:b9:ef:97:bb:b7
```

#### 解密算法输入（Decryption algorithm inputs）

- 签到消息载荷（Check-in message payload）：

```text
7a:97:72:24:3c:97:c8:7d:5f:3a:31:c4:e6:db:bc:1a:a5:66:c4:43:c2:05:86:06:6b:42:7b:fc:a
a:ad:78:da:4a:10:5a:13:42:ad:bf:3f:47:98:cd:81:b9:ef:97:bb:b7
```

- 对称密钥（Symmetric Key）：

```text
ca:67:d4:1f:f7:11:29:10:fd:d1:8a:1b:f9:9e:a9:74
```

- 客户端计数器（Client counter）：

```text
0f:00:00:00
```

#### 解密算法输出（Decryption algorithm outputs）

- 接收到的计数器（Received counter）：

```text
0b:00:00:00
```

- 应用数据（Application data）：`'This is a longer'`
- 无效的签到消息 - 接收到的计数器已被使用（Invalid Check-In message - Received counter has already been used）

### 测试 5（Test 5）

此测试仅包含解密处理，因为它测试的是仅适用于解密过程的随机数（Nonce）校验。

#### 解密算法输入（Decryption algorithm inputs）

- 签到消息载荷（Check-in message payload）：

```text
f9:34:67:6e:a6:e0:70:7b:7a:d7:81:4f:f8:2e:5b:18:d1:9a:23:b2:e4:fa:df:82:92:53:51:7f:f3
:c9:1d:8d:47:84:31:5a:1e:32:08:b8:ec:f6:11:8b:02:1a:5a:4c:d4:e9:d4:13:8d:ff:29:71
```

- 对称密钥（Symmetric Key）：

```text
ca:67:d4:1f:f7:11:29:10:fd:d1:8a:1b:f9:9e:a9:74
```

- 客户端计数器（Client counter）：

```text
0b:00:00:00
```

#### 解密算法输出（Decryption algorithm outputs）

- 解密签到消息失败（Failed to decrypt Check-In message.）

### 测试 6（Test 6）

此测试仅包含解密处理，因为它测试的是仅适用于解密过程的随机数（Nonce）校验。

#### 解密算法输入（Decryption algorithm inputs）

- 签到消息载荷（Check-in message payload）：

```text
06:34:67:6e:a6:e0:70:7b:7a:d7:81:4f:f8:29:5b:18:d1:9a:23:b2:e4:fa:df:82:92:53:51:7f:f3
:c9:1d:8d:47:84:2e:41:02:3c:03:ad:66:ac:4d:ca:72:47:e0:e4:c6:6b:d9:d3:99:13:e2:3d:82:3
2:b9:61:fa:92:26
```

- 对称密钥（Symmetric Key）：

```text
ca:67:d4:1f:f7:11:29:10:fd:d1:8a:1b:f9:9e:a9:74
```

- 客户端计数器（Client counter）：

```text
0f:00:00:00
```

#### 解密算法输出（Decryption algorithm outputs）

- 接收到的计数器（Received counter）：

```text
0b:00:00:00
```

- 应用数据（Application data）：`'This is a longer longer string'`
- 无效的签到消息 - 随机数与接收到的计数器不匹配（Invalid Check-In message - Nonce and received counter do not match.）

---

## F.5. Fabric 表 Vendor ID 验证流程测试向量

> **原文标题**：F.5. Fabric Table Vendor ID Verification Procedure Test Vector

本小节包含 Fabric 表 Vendor ID 验证流程（Fabric Table Vendor ID Verification Procedure）的完整示例。

所使用的所有密钥对均为示例，不得在实际实现中复用。

### 生成 VID 验证声明（Generation of VID verification statement）

#### 算法输入（Algorithm inputs）

Fabric 根公钥（SEC1 未压缩点形式，`Fabric Root Public Key (SEC1 uncompressed point form)`），`root_public_key_bytes`：

```text
00000000     04 d5 9f 3e b0 b9 c2 16         a4 6f 04 0a ff df d5 58 |...>.....o.....X|
00000010     17 ca 8a 3d c9 21 aa 62         4d a5 16 8b a9 07 66 d7 |...=.!.bM.....f.|
00000020     3b f0 8e 48 0c d0 f5 cc         94 65 3a 92 d7 77 19 d9 |;..H.....e:..w..|
00000030     b0 04 74 7d 5f 7d a3 9d         ed b6 7e c5 4f 7c bc 6a |..t}_}....~.O|.j|
00000040     de                                                             |.|
00000041
```

- Fabric ID：`(0x1122334455667788)`
- Vendor ID：`(0xFFF1)`

VID 验证签名者私钥（原始点，`VID Verifier Signer private key (raw point)`）：

```text
9f:5e:44:86:a0:7d:56:f3:8e:63:bb:27:6b:ef:91:aa:dd:d8:9d:ce:b1:56:98:26:bc:27:ba:47:f7
:97:19:ee
```

VID 验证签名者未压缩公钥（`VID Verifier Signer uncompressed public key`）：

```text
04:9e:c0:a3:6c:b9:3c:01:35:79:f2:9e:d3:60:4e:a9:8e:14:40:99:36:c5:59:7a:50:14:d9:6e:1d
:77:88:cb:55:19:f8:d8:80:6f:e8:96:40:f8:a8:75:9d:4d:35:9b:78:30:d4:4a:a2:44:e7:b8:71:d
c:71:3b:b5:59:12:16:7d
```

VID 验证签名者主体密钥 ID（`VID Verifier Signer subject key ID`）：

```text
fa:c0:e7:d0:08:94:73:f1:5c:2d:fe:fe:54:6f:ff:a0:b0:0a:8b:b2
```

#### 算法输出（Algorithm Outputs）

- Fabric ID（64 位大端字节序）：`11:22:33:44:55:66:77:88`
- Vendor ID（16 位大端字节序）：`ff:f1`

`vendor_fabric_binding_message := fabric_binding_version (0x01) || root_public_key || fabric_id || vendor_id`

`vendor_fabric_binding_message`（长度 76 字节）：

```text
00000000     01 04 d5 9f 3e b0 b9 c2         16 a4 6f 04 0a ff df d5 |....>.....o.....|
00000010     58 17 ca 8a 3d c9 21 aa         62 4d a5 16 8b a9 07 66 |X...=.!.bM.....f|
00000020     d7 3b f0 8e 48 0c d0 f5         cc 94 65 3a 92 d7 77 19 |.;..H.....e:..w.|
00000030     d9 b0 04 74 7d 5f 7d a3         9d ed b6 7e c5 4f 7c bc |...t}_}....~.O|.|
00000040     6a de 11 22 33 44 55 66         77 88 ff f1                    |j.."3DUfw...|
0000004c
```

`VID Verification Statement to-be-signed := version || vendor_fabric_binding_message || vid_signer_skid`

`vid_verification_statement_tbs`（长度 97 字节）：

```text
00000000     21 01 04 d5 9f 3e b0 b9         c2 16 a4 6f 04 0a ff df |!....>.....o....|
00000010     d5 58 17 ca 8a 3d c9 21         aa 62 4d a5 16 8b a9 07 |.X...=.!.bM.....|
00000020     66 d7 3b f0 8e 48 0c d0         f5 cc 94 65 3a 92 d7 77 |f.;..H.....e:..w|
00000030     19 d9 b0 04 74 7d 5f 7d         a3 9d ed b6 7e c5 4f 7c |....t}_}....~.O||
00000040     bc 6a de 11 22 33 44 55         66 77 88 ff f1 fa c0 e7 |.j.."3DUfw......|
00000050     d0 08 94 73 f1 5c 2d fe         fe 54 6f ff a0 b0 0a 8b |...s.\-..To.....|
00000060     b2                                                             |.|
00000061
```

`vid_verification_signer` 未压缩公钥（`vid_verification_signer uncompressed public key`）：

```text
00000000     04 9e c0 a3 6c b9 3c 01         35 79 f2 9e d3 60 4e a9 |....l.<.5y...`N.|
00000010     8e 14 40 99 36 c5 59 7a         50 14 d9 6e 1d 77 88 cb |..@.6.YzP..n.w..|
00000020     55 19 f8 d8 80 6f e8 96         40 f8 a8 75 9d 4d 35 9b |U....o..@..u.M5.|
00000030     78 30 d4 4a a2 44 e7 b8         71 dc 71 3b b5 59 12 16 |x0.J.D..q.q;.Y..|
00000040     7d                                                             |}|
00000041
```

`vid_verification_signer` 私钥（`vid_verification_signer private key`）：

```text
9f:5e:44:86:a0:7d:56:f3:8e:63:bb:27:6b:ef:91:aa:dd:d8:9d:ce:b1:56:98:26:bc:27:ba:47:f7
:97:19:ee
```

签名（`Signature`）：

```text
00000000     32 32 84 af 77 38 f9 b3         21 d0 0b bf 2b ff 94 2c |22..w8..!...+..,|
00000010     82 15 c4 98 df dd b1 b6         6b 34 fb d7 db 31 8a d7 |........k4...1..|
00000020     54 82 9c d5 ca 1d 9c f5         3b eb 2c 93 57 1a f3 52 |T.......;.,.W..R|
00000030     57 ee ad 67 14 f6 8e 91         0f 7b b7 ac 9a 90 9a 72 |W..g.....{.....r|
00000040
```

`VID Verification Statement := statement_version || vid_verification_signer_skid || signature`

`vid_verification_statement`（长度 85 字节）：

```text
00000000     21 fa c0 e7 d0 08 94 73         f1 5c 2d fe fe 54 6f ff |!......s.\-..To.|
00000010     a0 b0 0a 8b b2 32 32 84         af 77 38 f9 b3 21 d0 0b |.....22..w8..!..|
00000020     bf 2b ff 94 2c 82 15 c4         98 df dd b1 b6 6b 34 fb |.+..,........k4.|
00000030     d7 db 31 8a d7 54 82 9c         d5 ca 1d 9c f5 3b eb 2c |..1..T.......;.,|
00000040     93 57 1a f3 52 57 ee ad         67 14 f6 8e 91 0f 7b b7 |.W..RW..g.....{.|
00000050     ac 9a 90 9a 72                                                 |....r|
00000055
```

### 全局根证书情况（Global roots case）

- 由于 RCAC 是全局根证书，隐含了 VID 验证声明（VID verification statement implied by RCAC being a global root）
- 在不含 VID 验证声明的情况下处理 `SignVendorIdVerificationRequest`

#### 处理 `SignVendorIdVerificationRequest`（与设备交互）

##### 算法输入（Algorithm inputs）

- `SignVendorIdVerificationRequest` 的 `FabricIndex` 字段：`0x05`
- `SignVendorIdVerificationRequest` 的 `NonceChallenge` 字段：

```text
a1:a2:a3:a4:a5:a6:a7:a8:a9:aa:ab:ac:ad:ae:af:b0:b1:b2:b3:b4:b5:b6:b7:b8:b9:ba:bb:bc:bd
:be:bf:c0
```

- 来自安全会话的 `AttestationChallenge`：

```text
90:4b:82:e6:6e:98:57:85:b4:a3:ff:18:c2:59:47:f3
```

- NOC 私钥（原始点，`NOC private key (raw point)`）：

```text
65:65:6f:be:57:31:c2:0c:c6:80:7a:86:c1:b8:ba:f4:2f:ab:a8:89:53:d2:f6:6a:44:b0:8a:67:0a
:65:4e:3f
```

- Fabric 根公钥（SEC1 未压缩点形式），`root_public_key_bytes`：

```text
00000000     04 d5 9f 3e b0 b9 c2 16         a4 6f 04 0a ff df d5 58 |...>.....o.....X|
00000010     17 ca 8a 3d c9 21 aa 62         4d a5 16 8b a9 07 66 d7 |...=.!.bM.....f.|
00000020     3b f0 8e 48 0c d0 f5 cc         94 65 3a 92 d7 77 19 d9 |;..H.....e:..w..|
00000030     b0 04 74 7d 5f 7d a3 9d         ed b6 7e c5 4f 7c bc 6a |..t}_}....~.O|.j|
00000040     de                                                             |.|
00000041
```

- 来自 Fabric 表的 Fabric ID：`(0x1122334455667788)`
- 来自 Fabric 表的 Vendor ID：`(0xFFF1)`
- `VIDVerificationStatement`：`<不存在 / absent>`

##### 算法输出（Algorithm Outputs）

- 在本地生成 `vendor_fabric_binding_message`
  - Fabric ID（64 位大端字节序）：`11:22:33:44:55:66:77:88`
  - Vendor ID（16 位大端字节序）：`ff:f1`

`vendor_fabric_binding_message := fabric_binding_version (0x01) || root_public_key || fabric_id || vendor_id`

`vendor_fabric_binding_message`（长度 76 字节）：

```text
00000000     01 04 d5 9f 3e b0 b9 c2         16 a4 6f 04 0a ff df d5 |....>.....o.....|
00000010     58 17 ca 8a 3d c9 21 aa         62 4d a5 16 8b a9 07 66 |X...=.!.bM.....f|
00000020     d7 3b f0 8e 48 0c d0 f5         cc 94 65 3a 92 d7 77 19 |.;..H.....e:..w.|
00000030     d9 b0 04 74 7d 5f 7d a3         9d ed b6 7e c5 4f 7c bc |...t}_}....~.O|.|
00000040     6a de 11 22 33 44 55 66         77 88 ff f1                    |j.."3DUfw...|
0000004c
```

- 生成 `vendor_id_verification_tbs`：

`vendor_id_verification_tbs := fabric_binding_version || client_challenge || attestation_challenge || fabric_index || vendor_fabric_binding_message || <vid_verification_statement?>`

`vendor_id_verification_tbs`（长度 126 字节）：

```text
00000000     01 a1 a2 a3 a4 a5 a6 a7         a8 a9 aa ab ac ad ae af |................|
00000010     b0 b1 b2 b3 b4 b5 b6 b7         b8 b9 ba bb bc bd be bf |................|
00000020     c0 90 4b 82 e6 6e 98 57         85 b4 a3 ff 18 c2 59 47 |..K..n.W......YG|
00000030     f3 05 01 04 d5 9f 3e b0         b9 c2 16 a4 6f 04 0a ff |......>.....o...|
00000040     df d5 58 17 ca 8a 3d c9         21 aa 62 4d a5 16 8b a9 |..X...=.!.bM....|
00000050     07 66 d7 3b f0 8e 48 0c         d0 f5 cc 94 65 3a 92 d7 |.f.;..H.....e:..|
00000060     77 19 d9 b0 04 74 7d 5f         7d a3 9d ed b6 7e c5 4f |w....t}_}....~.O|
00000070     7c bc 6a de 11 22 33 44         55 66 77 88 ff f1              ||.j.."3DUfw...|
0000007e
```

- 使用 NOC 私钥对 `vendor_id_verification_tbs` 签名

签名（`signature`）：

```text
00000000     e2 af 89 2d 77 28 4b 86         c4 f0 ec 50 22 83 69 74 |...-w(K....P".it|
00000010     89 1e d4 a6 3b ad a3 48         10 9a 85 ad b6 a5 c2 28 |....;..H.......(|
00000020     03 ec 97 e4 86 83 59 24         b3 21 a8 25 f8 a0 86 84 |......Y$.!.%....|
00000030     3f 4c 9a ee c7 ff 05 5d         ad e5 52 16 57 e4 59 9a |?L.....]..R.W.Y.|
00000040
```

输出 `SignVendorIdVerificationResponse`：

- `FabricIndex`：`0x05`
- `FabricBindingVersion`：`0x01`
- `Signature`：

```text
00000000     e2 af 89 2d 77 28 4b 86         c4 f0 ec 50 22 83 69 74 |...-w(K....P".it|
00000010     89 1e d4 a6 3b ad a3 48         10 9a 85 ad b6 a5 c2 28 |....;..H.......(|
00000020     03 ec 97 e4 86 83 59 24         b3 21 a8 25 f8 a0 86 84 |......Y$.!.%....|
00000030     3f 4c 9a ee c7 ff 05 5d         ad e5 52 16 57 e4 59 9a |?L.....]..R.W.Y.|
00000040
```

- （备选步骤）：验证质询签名、NOC 证书链和全局受信任的 RCAC（Verify challenge signature, NOC chain and globally trusted RCAC）

#### 处理 `SignVendorIdVerificationResponse`（与设备交互）

##### 算法输入（Algorithm inputs）

- 来自安全会话的 `AttestationChallenge`：

```text
90:4b:82:e6:6e:98:57:85:b4:a3:ff:18:c2:59:47:f3
```

- 先前在请求中发送的随机数质询（`Previously-sent nonce challenge in request`）：

```text
a1:a2:a3:a4:a5:a6:a7:a8:a9:aa:ab:ac:ad:ae:af:b0:b1:b2:b3:b4:b5:b6:b7:b8:b9:ba:bb:bc:bd
:be:bf:c0
```

- `SignVendorIdVerificationResponse` 的 `FabricIndex` 字段：`0x05`
- `SignVendorIdVerificationResponse` 的 Signature Version 字段：`0x01`
- `SignVendorIdVerificationResponse` 的 `Signature` 字段：

```text
00000000     e2 af 89 2d 77 28 4b 86         c4 f0 ec 50 22 83 69 74 |...-w(K....P".it|
00000010     89 1e d4 a6 3b ad a3 48         10 9a 85 ad b6 a5 c2 28 |....;..H.......(|
00000020     03 ec 97 e4 86 83 59 24         b3 21 a8 25 f8 a0 86 84 |......Y$.!.%....|
00000030     3f 4c 9a ee c7 ff 05 5d         ad e5 52 16 57 e4 59 9a |?L.....]..R.W.Y.|
00000040
```

NOC 证书（`NOC cert`）：

```text
-----BEGIN CERTIFICATE-----
MIIB2DCCAX+gAwIBAgIBATAKBggqhkjOPQQDAjAiMSAwHgYKKwYBBAGConwBAwwQ
MDAwMDAwMDAwMDAwMDAwMjAeFw0yMTAxMDEwMDAwMDBaFw0zMDEyMzAwMDAwMDBa
MEQxIDAeBgorBgEEAYKifAEFDBAwMDAwMDAwMDAwMDAwMDAxMSAwHgYKKwYBBAGC
onwBAQwQMDAwMDAwMDAxMjM0NDMyMTBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IA
BA57wmb5bT+IcT0mAhIV8KTAaiFJxdiAmQbaGQgKbYMECC4PxM2oJ0DrlI7VIi66
2UtMcu8lU/pUyX/YSzt25LWjgYMwgYAwDAYDVR0TAQH/BAIwADAOBgNVHQ8BAf8E
BAMCB4AwIAYDVR0lAQH/BBYwFAYIKwYBBQUHAwIGCCsGAQUFBwMBMB0GA1UdDgQW
BBTUxT25i0KFMXNdC2izZ9XyUn92QTAfBgNVHSMEGDAWgBS3DcaCNnwgPhP01E+T
dAIyFPsi2TAKBggqhkjOPQQDAgNHADBEAiB8FazXDfKZesqUvL0RAr5qIJfB6F/R
Qgpwblq3785IVgIgeEnxza8qMpNtGhzgfhWcpsDi/DStQapeQ1ISQRDiOT4=
-----END CERTIFICATE-----
```

ICAC 证书（`ICAC cert`）：

```text
-----BEGIN CERTIFICATE-----
MIIBlTCCATygAwIBAgIBATAKBggqhkjOPQQDAjAiMSAwHgYKKwYBBAGConwBBAwQ
MDAwMDAwMDAwMDAwMDAwMTAeFw0yMTAxMDEwMDAwMDBaFw0zMDEyMzAwMDAwMDBa
MCIxIDAeBgorBgEEAYKifAEDDBAwMDAwMDAwMDAwMDAwMDAyMFkwEwYHKoZIzj0C
AQYIKoZIzj0DAQcDQgAEAQkkmAiPq0p7LlkgYMUSDzfWgjIcphuyDuqpETefdMAm
XJJbzRc5iplD5fSQegPAKJdRKyn9oVeu71vYorDP16NjMGEwDwYDVR0TAQH/BAUw
AwEB/zAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFLcNxoI2fCA+E/TUT5N0AjIU
+yLZMB8GA1UdIwQYMBaAFBkNojfgeCqcWP7LvV3UifbQAMrRMAoGCCqGSM49BAMC
A0cAMEQCIH5Wh/Ne8O4aaFs8wR+QT4L508z0E8vm0DwqOS9YQzfgAiBN/iku1zBR
GmBmUtOzWm/whEgIzCd8tXOkTaeZk463dg==
-----END CERTIFICATE-----
```

RCAC 证书（`RCAC cert`）：

```text
-----BEGIN CERTIFICATE-----
MIIBlzCCATygAwIBAgIBATAKBggqhkjOPQQDAjAiMSAwHgYKKwYBBAGConwBBAwQ
MDAwMDAwMDAwMDAwMDAwMTAeFw0yMTAxMDEwMDAwMDBaFw0zMDEyMzAwMDAwMDBa
MCIxIDAeBgorBgEEAYKifAEEDBAwMDAwMDAwMDAwMDAwMDAxMFkwEwYHKoZIzj0C
AQYIKoZIzj0DAQcDQgAE1Z8+sLnCFqRvBAr/39VYF8qKPckhqmJNpRaLqQdm1zvw
jkgM0PXMlGU6ktd3GdmwBHR9X32jne22fsVPfLxq3qNjMGEwDwYDVR0TAQH/BAUw
AwEB/zAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFBkNojfgeCqcWP7LvV3UifbQ
AMrRMB8GA1UdIwQYMBaAFBkNojfgeCqcWP7LvV3UifbQAMrRMAoGCCqGSM49BAMC
A0kAMEYCIQDDOq80q3nQa9/iT4hK7tBp4QUtlLvHGCDnSwDW7s0aWQIhANwRcs4M
BcDq92J61vDDxosEg8m4lZkknpk+pirVnH79
-----END CERTIFICATE-----
```

来自 RCAC 的 Fabric 根公钥（SEC1 未压缩点形式），`root_public_key_bytes`：

```text
00000000     04 d5 9f 3e b0 b9 c2 16         a4 6f 04 0a ff df d5 58 |...>.....o.....X|
00000010     17 ca 8a 3d c9 21 aa 62         4d a5 16 8b a9 07 66 d7 |...=.!.bM.....f.|
00000020     3b f0 8e 48 0c d0 f5 cc         94 65 3a 92 d7 77 19 d9 |;..H.....e:..w..|
00000030     b0 04 74 7d 5f 7d a3 9d         ed b6 7e c5 4f 7c bc 6a |..t}_}....~.O|.j|
00000040     de                                                             |.|
00000041
```

- 来自 Fabric 表的 Fabric ID：`(0x1122334455667788)`
- 来自 Fabric 表的 Vendor ID：`(0xFFF1)`
- `VIDVerificationStatement`：`<不存在 / absent>`

##### 算法输出（Algorithm Outputs）

- 校验 NOC 证书链认证路径（Validate NOC chain certification path）
  - 通过（Passed）
- 校验响应中的签名版本和 Fabric 索引符合预期（Validate response's signature version and fabric index match expectations）
  - 通过：签名版本 `0x01` 与预期值 `0x01` 匹配
  - 通过：响应 Fabric 索引 `0x05` 与预期值 `0x05` 匹配
- 在本地生成 `vendor_fabric_binding_message`
  - Fabric ID（64 位大端字节序）：`11:22:33:44:55:66:77:88`
  - Vendor ID（16 位大端字节序）：`ff:f1`

`vendor_fabric_binding_message := fabric_binding_version (0x01) || root_public_key || fabric_id || vendor_id`

`vendor_fabric_binding_message`（长度 76 字节）：

```text
00000000     01 04 d5 9f 3e b0 b9 c2         16 a4 6f 04 0a ff df d5 |....>.....o.....|
00000010     58 17 ca 8a 3d c9 21 aa         62 4d a5 16 8b a9 07 66 |X...=.!.bM.....f|
00000020     d7 3b f0 8e 48 0c d0 f5         cc 94 65 3a 92 d7 77 19 |.;..H.....e:..w.|
00000030     d9 b0 04 74 7d 5f 7d a3         9d ed b6 7e c5 4f 7c bc |...t}_}....~.O|.|
00000040     6a de 11 22 33 44 55 66         77 88 ff f1                    |j.."3DUfw...|
0000004c
```

- 生成 `vendor_id_verification_tbs`：

`vendor_id_verification_tbs := fabric_binding_version || client_challenge || attestation_challenge || fabric_index || vendor_fabric_binding_message || <vid_verification_statement?>`

`vendor_id_verification_tbs`（长度 126 字节）：

```text
00000000     01 a1 a2 a3 a4 a5 a6 a7         a8 a9 aa ab ac ad ae af |................|
00000010     b0 b1 b2 b3 b4 b5 b6 b7         b8 b9 ba bb bc bd be bf |................|
00000020     c0 90 4b 82 e6 6e 98 57         85 b4 a3 ff 18 c2 59 47 |..K..n.W......YG|
00000030     f3 05 01 04 d5 9f 3e b0         b9 c2 16 a4 6f 04 0a ff |......>.....o...|
00000040     df d5 58 17 ca 8a 3d c9         21 aa 62 4d a5 16 8b a9 |..X...=.!.bM....|
00000050     07 66 d7 3b f0 8e 48 0c         d0 f5 cc 94 65 3a 92 d7 |.f.;..H.....e:..|
00000060     77 19 d9 b0 04 74 7d 5f         7d a3 9d ed b6 7e c5 4f |w....t}_}....~.O|
00000070     7c bc 6a de 11 22 33 44         55 66 77 88 ff f1              ||.j.."3DUfw...|
0000007e
```

- 使用 `SignVendorIdVerificationResponse.signature` 对 `vendor_id_verification_tbs` 验证 NOC 签名
  - 通过：签名与本地重新生成的 `vendor_id_verification_tbs` 匹配
- VID 验证声明不存在：跳转至在 DCL 信任库中查找 RCAC
- 在 DCL 信任库中查找 RCAC
  - 从 RCAC 中提取主体密钥 ID（Subject Key ID）
  - RCAC 主体密钥 ID：

```text
19:0d:a2:37:e0:78:2a:9c:58:fe:cb:bd:5d:d4:89:f6:d0:00:ca:d1
```

  - 根据主体密钥 ID 在信任库中找到匹配的 RCAC：

```text
-----BEGIN CERTIFICATE-----
MIIBlzCCATygAwIBAgIBATAKBggqhkjOPQQDAjAiMSAwHgYKKwYBBAGConwBBAwQ
MDAwMDAwMDAwMDAwMDAwMTAeFw0yMTAxMDEwMDAwMDBaFw0zMDEyMzAwMDAwMDBa
MCIxIDAeBgorBgEEAYKifAEEDBAwMDAwMDAwMDAwMDAwMDAxMFkwEwYHKoZIzj0C
AQYIKoZIzj0DAQcDQgAE1Z8+sLnCFqRvBAr/39VYF8qKPckhqmJNpRaLqQdm1zvw
jkgM0PXMlGU6ktd3GdmwBHR9X32jne22fsVPfLxq3qNjMGEwDwYDVR0TAQH/BAUw
AwEB/zAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFBkNojfgeCqcWP7LvV3UifbQ
AMrRMB8GA1UdIwQYMBaAFBkNojfgeCqcWP7LvV3UifbQAMrRMAoGCCqGSM49BAMC
A0kAMEYCIQDDOq80q3nQa9/iT4hK7tBp4QUtlLvHGCDnSwDW7s0aWQIhANwRcs4M
BcDq92J61vDDxosEg8m4lZkknpk+pirVnH79
-----END CERTIFICATE-----
```

- 将 RCAC 替换为在 DCL 中找到的证书后重新校验 NOC 证书链
  - 针对已知根证书校验 NOC 成功！

**全部步骤完成**：在根公钥

```text
04:d5:9f:3e:b0:b9:c2:16:a4:6f:04:0a:ff:df:d5:58:17:ca:8a:3d:c9:21:aa:62:4d:a5:16:8b:a9
:07:66:d7:3b:f0:8e:48:0c:d0:f5:cc:94:65:3a:92:d7:77:19:d9:b0:04:74:7d:5f:7d:a3:9d:ed:b
6:7e:c5:4f:7c:bc:6a:de
```

下的 Fabric `0x1122334455667788` 与 Vendor ID `0xFFF1` 相关联！

在无 VID 验证声明的情况下成功验证 VID。

### VID 验证声明情况（VID verification statement case）

- （备选步骤）：在包含 VID 验证声明的情况下处理 `SignVendorIdVerificationRequest`

#### 处理 `SignVendorIdVerificationRequest`（与设备交互）

##### 算法输入（Algorithm inputs）

- `SignVendorIdVerificationRequest` 的 `FabricIndex` 字段：`0x05`
- `SignVendorIdVerificationRequest` 的 `NonceChallenge` 字段：

```text
c1:c2:c3:c4:c5:c6:c7:c8:c9:ca:cb:cc:cd:ce:cf:d0:d1:d2:d3:d4:d5:d6:d7:d8:d9:da:db:dc:dd
:de:df:e0
```

- 来自安全会话的 `AttestationChallenge`：

```text
14:5f:2e:f3:9e:3e:4f:fc:f5:64:9c:09:09:cb:c8:e4
```

- NOC 私钥（原始点，`NOC private key (raw point)`）：

```text
65:65:6f:be:57:31:c2:0c:c6:80:7a:86:c1:b8:ba:f4:2f:ab:a8:89:53:d2:f6:6a:44:b0:8a:67:0a
:65:4e:3f
```

- Fabric 根公钥（SEC1 未压缩点形式），`root_public_key_bytes`：

```text
00000000     04 d5 9f 3e b0 b9 c2 16         a4 6f 04 0a ff df d5 58 |...>.....o.....X|
00000010     17 ca 8a 3d c9 21 aa 62         4d a5 16 8b a9 07 66 d7 |...=.!.bM.....f.|
00000020     3b f0 8e 48 0c d0 f5 cc         94 65 3a 92 d7 77 19 d9 |;..H.....e:..w..|
00000030     b0 04 74 7d 5f 7d a3 9d         ed b6 7e c5 4f 7c bc 6a |..t}_}....~.O|.j|
00000040     de                                                             |.|
00000041
```

- 来自 Fabric 表的 Fabric ID：`(0x1122334455667788)`
- 来自 Fabric 表的 Vendor ID：`(0xFFF1)`
- `VIDVerificationStatement`：

```text
00000000     21 fa c0 e7 d0 08 94 73         f1 5c 2d fe fe 54 6f ff |!......s.\-..To.|
00000010     a0 b0 0a 8b b2 32 32 84         af 77 38 f9 b3 21 d0 0b |.....22..w8..!..|
00000020     bf 2b ff 94 2c 82 15 c4         98 df dd b1 b6 6b 34 fb |.+..,........k4.|
00000030     d7 db 31 8a d7 54 82 9c         d5 ca 1d 9c f5 3b eb 2c |..1..T.......;.,|
00000040     93 57 1a f3 52 57 ee ad         67 14 f6 8e 91 0f 7b b7 |.W..RW..g.....{.|
00000050     ac 9a 90 9a 72                                                 |....r|
00000055
```

##### 算法输出（Algorithm Outputs）

- 在本地生成 `vendor_fabric_binding_message`
  - Fabric ID（64 位大端字节序）：`11:22:33:44:55:66:77:88`
  - Vendor ID（16 位大端字节序）：`ff:f1`

`vendor_fabric_binding_message := fabric_binding_version (0x01) || root_public_key || fabric_id || vendor_id`

`vendor_fabric_binding_message`（长度 76 字节）：

```text
00000000     01 04 d5 9f 3e b0 b9 c2         16 a4 6f 04 0a ff df d5 |....>.....o.....|
00000010     58 17 ca 8a 3d c9 21 aa         62 4d a5 16 8b a9 07 66 |X...=.!.bM.....f|
00000020     d7 3b f0 8e 48 0c d0 f5         cc 94 65 3a 92 d7 77 19 |.;..H.....e:..w.|
00000030     d9 b0 04 74 7d 5f 7d a3         9d ed b6 7e c5 4f 7c bc |...t}_}....~.O|.|
00000040     6a de 11 22 33 44 55 66         77 88 ff f1                    |j.."3DUfw...|
0000004c
```

- 生成 `vendor_id_verification_tbs`：

`vendor_id_verification_tbs := fabric_binding_version || client_challenge || attestation_challenge || fabric_index || vendor_fabric_binding_message || <vid_verification_statement?>`

`vendor_id_verification_tbs`（长度 211 字节）：

```text
00000000     01 c1 c2 c3 c4 c5 c6 c7         c8 c9 ca cb cc cd ce cf |................|
00000010     d0 d1 d2 d3 d4 d5 d6 d7         d8 d9 da db dc dd de df |................|
00000020     e0 14 5f 2e f3 9e 3e 4f         fc f5 64 9c 09 09 cb c8 |.._...>O..d.....|
00000030     e4 05 01 04 d5 9f 3e b0         b9 c2 16 a4 6f 04 0a ff |......>.....o...|
00000040     df d5 58 17 ca 8a 3d c9         21 aa 62 4d a5 16 8b a9 |..X...=.!.bM....|
00000050     07 66 d7 3b f0 8e 48 0c         d0 f5 cc 94 65 3a 92 d7 |.f.;..H.....e:..|
00000060     77 19 d9 b0 04 74 7d 5f         7d a3 9d ed b6 7e c5 4f |w....t}_}....~.O|
00000070     7c bc 6a de 11 22 33 44         55 66 77 88 ff f1 21 fa ||.j.."3DUfw...!.|
00000080     c0 e7 d0 08 94 73 f1 5c         2d fe fe 54 6f ff a0 b0 |.....s.\-..To...|
00000090     0a 8b b2 32 32 84 af 77         38 f9 b3 21 d0 0b bf 2b |...22..w8..!...+|
000000a0     ff 94 2c 82 15 c4 98 df         dd b1 b6 6b 34 fb d7 db |..,........k4...|
000000b0     31 8a d7 54 82 9c d5 ca         1d 9c f5 3b eb 2c 93 57 |1..T.......;.,.W|
000000c0     1a f3 52 57 ee ad 67 14         f6 8e 91 0f 7b b7 ac 9a |..RW..g.....{...|
000000d0     90 9a 72                                                       |..r|
000000d3
```

- 使用 NOC 私钥对 `vendor_id_verification_tbs` 签名

签名（`signature`）：

```text
00000000     e2 af 89 2d 77 28 4b 86         c4 f0 ec 50 22 83 69 74 |...-w(K....P".it|
00000010     89 1e d4 a6 3b ad a3 48         10 9a 85 ad b6 a5 c2 28 |....;..H.......(|
00000020     ab fb b9 d1 a8 35 eb dc         7f 51 0b 8c d7 53 2c 8f |.....5...Q...S,.|
00000030     35 b3 c1 92 73 75 19 fc         14 f3 8e b4 42 68 d1 ea |5...su......Bh..|
00000040
```

> **译注**：英文原文在此处给出的 64 字节签名中，前 32 字节（`r` 分量）与上一个“全局根证书情况”的签名相同，而后 32 字节（`s` 分量）不同；本译文严格按原文逐字节保留。

输出 `SignVendorIdVerificationResponse`：

- `FabricIndex`：`0x05`
- `FabricBindingVersion`：`0x01`
- `Signature`：

```text
00000000     e2 af 89 2d 77 28 4b 86         c4 f0 ec 50 22 83 69 74 |...-w(K....P".it|
00000010     89 1e d4 a6 3b ad a3 48         10 9a 85 ad b6 a5 c2 28 |....;..H.......(|
00000020     ab fb b9 d1 a8 35 eb dc         7f 51 0b 8c d7 53 2c 8f |.....5...Q...S,.|
00000030     35 b3 c1 92 73 75 19 fc         14 f3 8e b4 42 68 d1 ea |5...su......Bh..|
00000040
```

- （备选步骤）：验证质询签名、NOC 证书链和 VID 验证声明（Verify challenge signature, NOC chain and VID verification statement）

#### 处理 `SignVendorIdVerificationResponse`（与设备交互）

##### 算法输入（Algorithm inputs）

- 来自安全会话的 `AttestationChallenge`：

```text
14:5f:2e:f3:9e:3e:4f:fc:f5:64:9c:09:09:cb:c8:e4
```

- 先前在请求中发送的随机数质询（`Previously-sent nonce challenge in request`）：

```text
c1:c2:c3:c4:c5:c6:c7:c8:c9:ca:cb:cc:cd:ce:cf:d0:d1:d2:d3:d4:d5:d6:d7:d8:d9:da:db:dc:dd
:de:df:e0
```

- `SignVendorIdVerificationResponse` 的 `FabricIndex` 字段：`0x05`
- `SignVendorIdVerificationResponse` 的 Signature Version 字段：`0x01`
- `SignVendorIdVerificationResponse` 的 `Signature` 字段：

```text
00000000     e2 af 89 2d 77 28 4b 86         c4 f0 ec 50 22 83 69 74 |...-w(K....P".it|
00000010     89 1e d4 a6 3b ad a3 48         10 9a 85 ad b6 a5 c2 28 |....;..H.......(|
00000020     ab fb b9 d1 a8 35 eb dc         7f 51 0b 8c d7 53 2c 8f |.....5...Q...S,.|
00000030     35 b3 c1 92 73 75 19 fc         14 f3 8e b4 42 68 d1 ea |5...su......Bh..|
00000040
```

NOC 证书（`NOC cert`）：

```text
-----BEGIN CERTIFICATE-----
MIIB2DCCAX+gAwIBAgIBATAKBggqhkjOPQQDAjAiMSAwHgYKKwYBBAGConwBAwwQ
MDAwMDAwMDAwMDAwMDAwMjAeFw0yMTAxMDEwMDAwMDBaFw0zMDEyMzAwMDAwMDBa
MEQxIDAeBgorBgEEAYKifAEFDBAwMDAwMDAwMDAwMDAwMDAxMSAwHgYKKwYBBAGC
onwBAQwQMDAwMDAwMDAxMjM0NDMyMTBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IA
BA57wmb5bT+IcT0mAhIV8KTAaiFJxdiAmQbaGQgKbYMECC4PxM2oJ0DrlI7VIi66
2UtMcu8lU/pUyX/YSzt25LWjgYMwgYAwDAYDVR0TAQH/BAIwADAOBgNVHQ8BAf8E
BAMCB4AwIAYDVR0lAQH/BBYwFAYIKwYBBQUHAwIGCCsGAQUFBwMBMB0GA1UdDgQW
BBTUxT25i0KFMXNdC2izZ9XyUn92QTAfBgNVHSMEGDAWgBS3DcaCNnwgPhP01E+T
dAIyFPsi2TAKBggqhkjOPQQDAgNHADBEAiB8FazXDfKZesqUvL0RAr5qIJfB6F/R
Qgpwblq3785IVgIgeEnxza8qMpNtGhzgfhWcpsDi/DStQapeQ1ISQRDiOT4=
-----END CERTIFICATE-----
```

ICAC 证书（`ICAC cert`）：

```text
-----BEGIN CERTIFICATE-----
MIIBlTCCATygAwIBAgIBATAKBggqhkjOPQQDAjAiMSAwHgYKKwYBBAGConwBBAwQ
MDAwMDAwMDAwMDAwMDAwMTAeFw0yMTAxMDEwMDAwMDBaFw0zMDEyMzAwMDAwMDBa
MCIxIDAeBgorBgEEAYKifAEDDBAwMDAwMDAwMDAwMDAwMDAyMFkwEwYHKoZIzj0C
AQYIKoZIzj0DAQcDQgAEAQkkmAiPq0p7LlkgYMUSDzfWgjIcphuyDuqpETefdMAm
XJJbzRc5iplD5fSQegPAKJdRKyn9oVeu71vYorDP16NjMGEwDwYDVR0TAQH/BAUw
AwEB/zAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFLcNxoI2fCA+E/TUT5N0AjIU
+yLZMB8GA1UdIwQYMBaAFBkNojfgeCqcWP7LvV3UifbQAMrRMAoGCCqGSM49BAMC
A0cAMEQCIH5Wh/Ne8O4aaFs8wR+QT4L508z0E8vm0DwqOS9YQzfgAiBN/iku1zBR
GmBmUtOzWm/whEgIzCd8tXOkTaeZk463dg==
-----END CERTIFICATE-----
```

RCAC 证书（`RCAC cert`）：

```text
-----BEGIN CERTIFICATE-----
MIIBlzCCATygAwIBAgIBATAKBggqhkjOPQQDAjAiMSAwHgYKKwYBBAGConwBBAwQ
MDAwMDAwMDAwMDAwMDAwMTAeFw0yMTAxMDEwMDAwMDBaFw0zMDEyMzAwMDAwMDBa
MCIxIDAeBgorBgEEAYKifAEEDBAwMDAwMDAwMDAwMDAwMDAxMFkwEwYHKoZIzj0C
AQYIKoZIzj0DAQcDQgAE1Z8+sLnCFqRvBAr/39VYF8qKPckhqmJNpRaLqQdm1zvw
jkgM0PXMlGU6ktd3GdmwBHR9X32jne22fsVPfLxq3qNjMGEwDwYDVR0TAQH/BAUw
AwEB/zAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFBkNojfgeCqcWP7LvV3UifbQ
AMrRMB8GA1UdIwQYMBaAFBkNojfgeCqcWP7LvV3UifbQAMrRMAoGCCqGSM49BAMC
A0kAMEYCIQDDOq80q3nQa9/iT4hK7tBp4QUtlLvHGCDnSwDW7s0aWQIhANwRcs4M
BcDq92J61vDDxosEg8m4lZkknpk+pirVnH79
-----END CERTIFICATE-----
```

来自 RCAC 的 Fabric 根公钥（SEC1 未压缩点形式），`root_public_key_bytes`：

```text
00000000     04 d5 9f 3e b0 b9 c2 16         a4 6f 04 0a ff df d5 58 |...>.....o.....X|
00000010     17 ca 8a 3d c9 21 aa 62         4d a5 16 8b a9 07 66 d7 |...=.!.bM.....f.|
00000020     3b f0 8e 48 0c d0 f5 cc         94 65 3a 92 d7 77 19 d9 |;..H.....e:..w..|
00000030     b0 04 74 7d 5f 7d a3 9d         ed b6 7e c5 4f 7c bc 6a |..t}_}....~.O|.j|
00000040     de                                                             |.|
00000041
```

- 来自 Fabric 表的 Fabric ID：`(0x1122334455667788)`
- 来自 Fabric 表的 Vendor ID：`(0xFFF1)`
- `VIDVerificationStatement`：

```text
00000000     21 fa c0 e7 d0 08 94 73         f1 5c 2d fe fe 54 6f ff |!......s.\-..To.|
00000010     a0 b0 0a 8b b2 32 32 84         af 77 38 f9 b3 21 d0 0b |.....22..w8..!..|
00000020     bf 2b ff 94 2c 82 15 c4         98 df dd b1 b6 6b 34 fb |.+..,........k4.|
00000030     d7 db 31 8a d7 54 82 9c         d5 ca 1d 9c f5 3b eb 2c |..1..T.......;.,|
00000040     93 57 1a f3 52 57 ee ad         67 14 f6 8e 91 0f 7b b7 |.W..RW..g.....{.|
00000050     ac 9a 90 9a 72                                                 |....r|
00000055
```

##### 算法输出（Algorithm Outputs）

- 校验 NOC 证书链认证路径（Validate NOC chain certification path）
  - 通过（Passed）
- 校验响应中的签名版本和 Fabric 索引符合预期（Validate response's signature version and fabric index match expectations）
  - 通过：签名版本 `0x01` 与预期值 `0x01` 匹配
  - 通过：响应 Fabric 索引 `0x05` 与预期值 `0x05` 匹配
- 在本地生成 `vendor_fabric_binding_message`
  - Fabric ID（64 位大端字节序）：`11:22:33:44:55:66:77:88`
  - Vendor ID（16 位大端字节序）：`ff:f1`

`vendor_fabric_binding_message := fabric_binding_version (0x01) || root_public_key || fabric_id || vendor_id`

`vendor_fabric_binding_message`（长度 76 字节）：

```text
00000000     01 04 d5 9f 3e b0 b9 c2         16 a4 6f 04 0a ff df d5 |....>.....o.....|
00000010     58 17 ca 8a 3d c9 21 aa         62 4d a5 16 8b a9 07 66 |X...=.!.bM.....f|
00000020     d7 3b f0 8e 48 0c d0 f5         cc 94 65 3a 92 d7 77 19 |.;..H.....e:..w.|
00000030     d9 b0 04 74 7d 5f 7d a3         9d ed b6 7e c5 4f 7c bc |...t}_}....~.O|.|
00000040     6a de 11 22 33 44 55 66         77 88 ff f1                    |j.."3DUfw...|
0000004c
```

- 生成 `vendor_id_verification_tbs`：

`vendor_id_verification_tbs := fabric_binding_version || client_challenge || attestation_challenge || fabric_index || vendor_fabric_binding_message || <vid_verification_statement?>`

`vendor_id_verification_tbs`（长度 211 字节）：

```text
00000000     01 c1 c2 c3 c4 c5 c6 c7         c8 c9 ca cb cc cd ce cf |................|
00000010     d0 d1 d2 d3 d4 d5 d6 d7         d8 d9 da db dc dd de df |................|
00000020     e0 14 5f 2e f3 9e 3e 4f         fc f5 64 9c 09 09 cb c8 |.._...>O..d.....|
00000030     e4 05 01 04 d5 9f 3e b0         b9 c2 16 a4 6f 04 0a ff |......>.....o...|
00000040     df d5 58 17 ca 8a 3d c9         21 aa 62 4d a5 16 8b a9 |..X...=.!.bM....|
00000050     07 66 d7 3b f0 8e 48 0c         d0 f5 cc 94 65 3a 92 d7 |.f.;..H.....e:..|
00000060     77 19 d9 b0 04 74 7d 5f         7d a3 9d ed b6 7e c5 4f |w....t}_}....~.O|
00000070     7c bc 6a de 11 22 33 44         55 66 77 88 ff f1 21 fa ||.j.."3DUfw...!.|
00000080     c0 e7 d0 08 94 73 f1 5c         2d fe fe 54 6f ff a0 b0 |.....s.\-..To...|
00000090     0a 8b b2 32 32 84 af 77         38 f9 b3 21 d0 0b bf 2b |...22..w8..!...+|
000000a0     ff 94 2c 82 15 c4 98 df         dd b1 b6 6b 34 fb d7 db |..,........k4...|
000000b0     31 8a d7 54 82 9c d5 ca         1d 9c f5 3b eb 2c 93 57 |1..T.......;.,.W|
000000c0     1a f3 52 57 ee ad 67 14         f6 8e 91 0f 7b b7 ac 9a |..RW..g.....{...|
000000d0     90 9a 72                                                       |..r|
000000d3
```

- 使用 `SignVendorIdVerificationResponse.signature` 对 `vendor_id_verification_tbs` 验证 NOC 签名
  - 通过：签名与本地重新生成的 `vendor_id_verification_tbs` 匹配
- VID 验证声明存在：查找 VID 验证签名者证书
  - 从 `vid_verification_statement` 中提取主体密钥 ID
  - Fabric 绑定版本 `0x01` 与预期版本 `0x01` 匹配
  - 声明版本 `0x21` 与预期声明版本 `0x21` 匹配
  - VID 验证签名者主体密钥 ID（`VID Verification Signer Subject Key ID`）：

```text
fa:c0:e7:d0:08:94:73:f1:5c:2d:fe:fe:54:6f:ff:a0:b0:0a:8b:b2
```

  - 找到的 VID 验证签名者证书（`Found VID Verification Signer cert`）：

```text
-----BEGIN CERTIFICATE-----
MIICGjCCAcCgAwIBAgIUbvVpiZNHsn7VZ1Jh/3TXFzVTSpMwCgYIKoZIzj0EAwIw
YTERMA8GA1UECgwIQWNtZSBMTEMxKjAoBgNVBAMMIVZJRCBGRkYxIFZlbmRvciB2
ZXJpZmljYXRpb24gcm9vdDEgMB4GCisGAQQBgqJ8AQQMEDExMjIzMzQ0QUFCQkND
REQwHhcNMjUwNTMwMTkzMDUxWhcNMzUwNTI4MTkzMDUxWjBlMREwDwYDVQQKDAhB
Y21lIExMQzEuMCwGA1UEAwwlVklEIEZGRjEgVmVuZG9yIHZlcmlmaWNhdGlvbiBz
aWduZXIgMTEgMB4GCisGAQQBgqJ8AQcMEEJCRUVEREVFMDAxMTIyMzMwWTATBgcq
hkjOPQIBBggqhkjOPQMBBwNCAASewKNsuTwBNXnyntNgTqmOFECZNsVZelAU2W4d
d4jLVRn42IBv6JZA+Kh1nU01m3gw1EqiROe4cdxxO7VZEhZ9o1IwUDAOBgNVHQ8B
Af8EBAMCB4AwHQYDVR0OBBYEFPrA59AIlHPxXC3+/lRv/6CwCouyMB8GA1UdIwQY
MBaAFBBSqdgvXtuXpsRezyXJkYujUFABMAoGCCqGSM49BAMCA0gAMEUCIH416CEz
dF1DQJnQKjtWqHplYZ5jIvqFIBqHcnVbKssWAiEAqoNk7pNjg0AsW5E+T0Dqx9aS
YWY4sBvl3cod7wE7/D4=
-----END CERTIFICATE-----
```

  - 已通过基于 DCL 的信任库成功校验 VID 验证签名者证书路径。
- 从上一步的 `vendor_fabric_binding_message` 在本地重新生成 `vendor_id_verification_tbs`（**译注**：英文原文此处步骤说明误写为 `vendor_id_verification_tbs`，依下文公式与数据实际生成的是 `vid_verification_statement_tbs`）

`VID Verification Statement to-be-signed := version || vendor_fabric_binding_message || vid_signer_skid`

`vid_verification_statement_tbs`（长度 97 字节）：

```text
00000000     21 01 04 d5 9f 3e b0 b9         c2 16 a4 6f 04 0a ff df |!....>.....o....|
00000010     d5 58 17 ca 8a 3d c9 21         aa 62 4d a5 16 8b a9 07 |.X...=.!.bM.....|
00000020     66 d7 3b f0 8e 48 0c d0         f5 cc 94 65 3a 92 d7 77 |f.;..H.....e:..w|
00000030     19 d9 b0 04 74 7d 5f 7d         a3 9d ed b6 7e c5 4f 7c |....t}_}....~.O||
00000040     bc 6a de 11 22 33 44 55         66 77 88 ff f1 fa c0 e7 |.j.."3DUfw......|
00000050     d0 08 94 73 f1 5c 2d fe         fe 54 6f ff a0 b0 0a 8b |...s.\-..To.....|
00000060     b2                                                             |.|
00000061
```

- 校验 `vid_verification_statement` 签名

`vid_verification_signer_public_key_bytes`：

```text
00000000     04 9e c0 a3 6c b9 3c 01         35 79 f2 9e d3 60 4e a9 |....l.<.5y...`N.|
00000010     8e 14 40 99 36 c5 59 7a         50 14 d9 6e 1d 77 88 cb |..@.6.YzP..n.w..|
00000020     55 19 f8 d8 80 6f e8 96         40 f8 a8 75 9d 4d 35 9b |U....o..@..u.M5.|
00000030     78 30 d4 4a a2 44 e7 b8         71 dc 71 3b b5 59 12 16 |x0.J.D..q.q;.Y..|
00000040     7d                                                             |}|
00000041
```

  - `vid_verification_statement` 签名校验通过！

**全部步骤完成**：在根公钥

```text
04:d5:9f:3e:b0:b9:c2:16:a4:6f:04:0a:ff:df:d5:58:17:ca:8a:3d:c9:21:aa:62:4d:a5:16:8b:a9
:07:66:d7:3b:f0:8e:48:0c:d0:f5:cc:94:65:3a:92:d7:77:19:d9:b0:04:74:7d:5f:7d:a3:9d:ed:b
6:7e:c5:4f:7c:bc:6a:de
```

下的 Fabric `0x1122334455667788` 与 Vendor ID `0xFFF1` 相关联！

在包含 VID 验证声明的情况下成功验证 VID。

---
