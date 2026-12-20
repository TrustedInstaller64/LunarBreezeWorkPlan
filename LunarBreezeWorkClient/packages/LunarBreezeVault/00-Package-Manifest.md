# `LunarBreezeVault` · Package 清单与边界规范

- **层级**：`L1 · 客户端安全保险箱与无 UI 运行时层`（Apple GUI + macOS `lbw` + Linux `lbw` 共用）
- **单一职责**：启动第 0 步强制「硬件反外设 DMA + 免提权 OS 全盘加密（FDE）」双硬门禁（`LB-DMA-ERR-101..401`）、安全芯片主密钥封存（`SecureEnclave.MLKEM1024` / Linux TPM 2.0 & `keyctl`）、Data Protection Keychain 跨设备同步、`1-Pro` 非对称单向增量 24 词零知识冷备（日常仅驻留 `ColdBackupHybridPublicKey 1600B`）与扫码配对全域压缩密钥归档移交、以及 `nonisolated Mutex` 抢占式 `< 5ms` 紧急同步全清零总线。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（内部用独立 `actor` + `nonisolated Mutex` 抢占式护盾控制块）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **平台与 Linux 同核编译**：`platforms: [.macOS(.v27), .iOS(.v27)]`；通过 `#if canImport(Security)` / `#if canImport(Darwin)` 条件编译解耦 Apple 独占框架（Linux 在 `Package.swift` `#if os(Linux)` 分支显式挂载 `CTSS2` `libtss2-esys` 与 `CLinuxKeyring` `keyutils` SystemLibrary Targets，回退 TPM 2.0 / Linux Kernel Keyring `keyctl` 及 `/sys` 免 root 探针），原生支持 **Linux `lbw` CLI** 100% 同核编译。
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`

## 本包内分模块契约文件
1. `01-StartupDMAGuard-Contract.md` — 第 0 步硬件反外设 DMA + 免提权 OS 全盘加密（FDE）双硬门禁
2. `02-HardwareKeySealing-Contract.md` — 安全芯片主密钥封存与跨平台条件编译解封
3. `03-KeychainAndRecovery24-Contract.md` — 同步钥匙串、`1-Pro` 单向增量 24 词冷备与全域压缩密钥归档打包器
4. `04-VaultLifecycleZeroizer-Contract.md` — 保险箱生命周期与 `nonisolated Mutex` 抢占式 `< 5ms` 同步零化总线
