# `ServerCryptoGateway` · Package 清单与边界规范

- **层级**：`S1 · 服务端安全网关与持久化底座层`（全量 `nonisolated` / 独立 `actor`）
- **单一职责**：Linux/macOS 服务端进程反转储硬化（`PR_SET_DUMPABLE=0`）、基于 **`Hummingbird 2`** `RouterMiddleware` 与原生流式 `ByteBuffer` 的 L2 三轨后量子网关（完整 0-RTT 路由白名单、轨道二 `(sid, connEpochNonce, streamKind, seq)` **`2048` 位滑动窗口**、轨道三废除 `X-LB-Blind-*` 统一收敛至短期 **`X-LB-Capability`** 流能力票据与根密钥域 `K_im_obj_proof` 持久 `objectProofHMAC`）、L4 `LB_SERVER_MASTER_KEY` **`4-Pro` 生产双机硬件锚点（本机 TPM 2.0 `PCR 15` `TPM2_PolicyAuthorize` 半片 ⊕ 钉死 JWK 指纹机房内网盲哨兵半片 + `vault_keyring.envelope` + `SEALED` 态锁页内存一次性临时 PQ 公钥 & `TPM2_Quote` 双高管分步签名 Shamir `2-of-3` 解锁 + 异机双高管交叉签认 `EK -> AK` 换锚）+ 结构化大 JSON 列 `CompressedSecurePayload`（锁页 `zstd` -> `256B/1024B` 填充 -> `DBSchema` AAD 加密）**、以及 Docker 专网 `RealIPGuard` 与解密前粗粒度 IP 漏斗 `CoarseIPRateLimiting` / 解密后细粒度 `(RealIP, targetKey)` `FineTargetRateLimiting` 双级防爆破限流器。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：同源共享包 `LunarBreezeCrypto`、`LunarBreezeModels`；外部依赖 `hummingbird-project/hummingbird`、`swift-server/swift-service-lifecycle`、**`swift-server/async-http-client`**（访问机房独立内网盲哨兵 Tang 节点，Linux 严禁引入 `URLSession` / `FoundationNetworking`）；`Package.swift` 在 `#if os(Linux)` 分支显式挂载 `CTSS2` SystemLibrary Target（`libtss2-esys`，BSD-2-Clause）。
- **硬性红线**：严禁包含业务表 SQL 查询或领域状态机；严禁将 `~Copyable SecureBuffer` 放入标准库 `Array` / `Dictionary` / `Tuple`；严禁在日志中输出明文载荷、主密钥指纹以外的任何密钥材料。

## 本包内分模块契约文件
1. `01-L2ThreeTrackGateway-Contract.md` — L2 三轨后量子网关（完整 0-RTT 白名单、`2048` 滑窗与 `X-LB-Capability` 流票据）及进程硬化契约
2. `02-L4ColumnEnvelopeCipher-Contract.md` — L4 `4-Pro` 双机锚点、`TPM2_Quote` 分步 Shamir 解锁、异机换锚与 `zstd+填充+AAD` 列加密契约
3. `03-RealIPAndRateLimiter-Contract.md` — Docker 专网真实 IP 收敛与解密前后双级限流（`CoarseIPRateLimiting` & `FineTargetRateLimiting`）契约
