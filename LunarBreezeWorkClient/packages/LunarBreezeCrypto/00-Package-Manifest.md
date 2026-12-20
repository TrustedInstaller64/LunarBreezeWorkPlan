# `LunarBreezeCrypto` · Package 清单与边界规范

- **层级**：`L0 · 跨平台零 UI 核心层`（Apple 四端 + macOS `lbw` + Linux Server + Linux `lbw` 100% 同源共享）
- **单一职责**：后量子混合密钥封装（`X25519 + ML-KEM-1024 + HKDF-SHA384`）、安全物理内存页（`~Copyable SecureBuffer` Slab 锁页池 + `Atomic` 读者计数、`16KB PrekeyShieldPage`、线性非拷贝容器 `SecureKeyedBufferBatch` 与 `CompressedSecurePayload`）、一次性子密钥硬件 AEAD、L2 `2048` 滑窗与 L3 纪元信封编解码、`.lbvault` 流式容器（`29B` 物理块 AAD 解耦版本号 + `32KB` 偏移表）、抗元数据侧信道与 1v1 设备自生单向发送链原语，以及分层安全无损压缩管线（锁页 `zstd` 实时/透明压缩与密文域外层 `zstd --ultra` 冷备归档）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Shared/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **平台与依赖**：`platforms: [.macOS(.v27), .iOS(.v27)]`（不影响 Linux 编译）；Apple 端直调原生 `CryptoKit`，Linux 条件依赖 `apple/swift-crypto`（含 `CCryptoBoringSSL`）；包内预登记核准免 GPL 的 BSD-3-Clause C Target `Czstd`（专供 `ZSTD_customMem` 绑定 `SecureBuffer` 锁页内存分配器，禁用 Apple `Compression` 框架）。
- **硬性红线**：严禁调用 GPU / NPU / ANE 或软件查表法执行任何加解密，100% 走专用密码硅片常数时间电路；严禁将 `~Copyable` 类型放入标准库 Tuple / Array / Dictionary；严禁 `import SwiftUI` / `SwiftData` / `UIKit` / `AppKit`。

## 本包内分模块契约文件
1. `01-MemorySafety-Contract.md` — 安全内存页（Slab Arena + `Atomic` 读者计数）、`SecureKeyedBufferBatch`、密钥护盾与进程反转储
2. `02-PostQuantumKEM-Contract.md` — `X25519 + ML-KEM-1024` 混合 KEM 与 Linux 桥接
3. `03-SymmetricAEADAndEnvelope-Contract.md` — 一次性子密钥 AEAD、L2 `(connEpochNonce, streamKind, seq)` 信封与 L3 会话/空间纪元信封
4. `04-LBVaultContainer-Contract.md` — `.lbvault` (`LBVE`) `29B` 物理块 AAD + `32KB` 偏移表分块流式读写器
5. `05-MetadataPrivacyAndRatchet-Contract.md` — `256B/1KB` 分桶填充、`2B` 密钥指示符/4 或 8 槽位洗牌（`K_max = 2`，`<= 8` 台设备）、`Argon2id` SAS、1v1 单向发送子链（`computeBlindedChainID` + NSE `peek`）与 `1 - u^N` 掩蔽轮换
6. `06-SecureCompressionPipeline-Contract.md` — `CompressedSecurePayload`、锁页 `zstd` 实时/分块压缩、解压炸弹防护与密文域外层 `zstd --ultra` 冷备归档
