# `ServerCryptoGateway` · Package 清单与边界规范

- **层级**：`S1 · 服务端安全网关与持久化底座层`（全量 `nonisolated` / 独立 `actor`）
- **单一职责**：Linux/macOS 服务端进程反转储硬化（`PR_SET_DUMPABLE=0`）、基于 **`Hummingbird 2`** `RouterMiddleware` 与原生 `AsyncSequence<ByteBuffer>` 的 L2 三轨后量子流式网关、L4 `LB_SERVER_MASTER_KEY` **生产强制「本机 TPM 2.0 四层 PCR 半片 ⊕ 机房独立内网盲哨兵半片」双机硬件锚点启动器 + Shamir `2-of-3` 0-RTT 熔断兜底 + 结构化大 JSON 列透明锁页 `zstd` 压缩与行列 AAD 加解密器**、Docker 专网 `RealIPGuard` 与防爆破 `RateLimiter`。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：同源共享包 `LunarBreezeCrypto`、`LunarBreezeModels`；外部依赖 `hummingbird-project/hummingbird`、`swift-server/swift-service-lifecycle`、Linux `libtss2-esys`（BSD-2-Clause）。
- **硬性红线**：严禁包含业务表 SQL 查询或领域状态机；严禁在日志中输出明文载荷、主密钥指纹以外的任何密钥材料。

## 本包内分模块契约文件
1. `01-L2ThreeTrackGateway-Contract.md` — L2 三轨后量子加密网关与进程硬化契约
2. `02-L4ColumnEnvelopeCipher-Contract.md` — L4 服务端主密钥多版本行列 AAD 加解密契约
3. `03-RealIPAndRateLimiter-Contract.md` — Docker 专网真实 IP 收敛与滑动窗口限流契约
