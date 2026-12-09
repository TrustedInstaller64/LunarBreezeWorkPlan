# `LunarBreezeCrypto` · Package 清单与边界规范

- **层级**：`L0 · 跨平台零 UI 核心层`（Apple 四端 + macOS `lbw` + Linux Server + Linux `lbw` 100% 同源共享）
- **单一职责**：后量子混合密钥封装（`X25519 + ML-KEM-1024 + HKDF-SHA384`）、安全物理内存页（`~Copyable SecureBuffer` / `16KB PrekeyShieldPage`）、一次性子密钥硬件 AEAD、L2/L3 信封编解码、`.lbvault` 流式容器、抗元数据侧信道与前向保密棘轮原语，以及分层安全无损压缩管线（锁页 `zstd` 实时/透明压缩与离线冷备 `LZMA2 / zstd --ultra` 重压缩）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Shared/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **平台与依赖**：`platforms: [.macOS(.v27), .iOS(.v27), .visionOS(.v27)]`（不影响 Linux 编译）；Apple 端零外部依赖直调 `CryptoKit`；Linux 条件依赖 `apple/swift-crypto`（含 `CCryptoBoringSSL`）。
- **硬性红线**：严禁调用 GPU / NPU / ANE 或软件查表法执行任何加解密，100% 走专用密码硅片常数时间电路；严禁 `import SwiftUI` / `SwiftData` / `UIKit` / `AppKit`。

## 本包内分模块契约文件
1. `01-MemorySafety-Contract.md` — 安全内存页、密钥护盾与进程反转储
2. `02-PostQuantumKEM-Contract.md` — `X25519 + ML-KEM-1024` 混合 KEM 与 Linux 桥接
3. `03-SymmetricAEADAndEnvelope-Contract.md` — 一次性子密钥 AEAD 与 L2/L3 加密信封
4. `04-LBVaultContainer-Contract.md` — `.lbvault` (`LBVE`) 分块流式容器读写器
5. `05-MetadataPrivacyAndRatchet-Contract.md` — 分桶填充、`2B` 密钥指示符/4 槽位洗牌、`Argon2id` SAS、对称链棘轮、`1 - u^N` 掩蔽轮换与盲化签名头
6. `06-SecureCompressionPipeline-Contract.md` — 锁页 `zstd` 实时/流式透明压缩、解压炸弹防护与全库冷备 `LZMA2 / zstd --ultra` 重压缩
