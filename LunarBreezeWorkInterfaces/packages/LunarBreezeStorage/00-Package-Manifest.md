# `LunarBreezeStorage` · Package 清单与边界规范

- **层级**：`L1 · 客户端安全保险箱与无 UI 运行时层`（Apple GUI + macOS `lbw` + Linux `lbw` 共用）
- **单一职责**：全字段密文双独立持久化存储（Apple `SwiftData` 双容器 / Linux 对称加密 `SQLite3`）、iOS NSE 免 `SwiftData` 轻量 `NSEPendingCiphertextQueue`、注册至抢占式零化总线的 `mlock` 受保护内存全文倒排索引、`< 300ms` 接管自动轮换 `16B connEpochNonce` 的 App Group / `$XDG_RUNTIME_DIR` 双活协调器、复核零化世代号的 `~/Downloads` 四道护栏受控导出器、以及**桌面端 `3B` 受管热集（`<= 2GiB` 配额、`30min` 自动收拢、`O_NOFOLLOW + fstatfs` 同加密物理卷校验、退登/`401` 毫秒级 `unlink` + Windows 启动第 0 步补删队列）与无 UI 云盘 CAS 三路合并引擎 `HeadlessDriveCASSyncing`**。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（Apple 端内部使用 `@ModelActor`，Linux 端使用串行 `SQLiteActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **平台与 Linux 同核编译**：`platforms: [.macOS(.v27), .iOS(.v27)]`；通过 `#if canImport(SwiftData)` / `#if canImport(Security)` / `#if canImport(Darwin)` 解耦 Apple 独占框架（Linux 在 `Package.swift` `#if os(Linux)` 分支显式挂载 `CSQLite3` SystemLibrary Target，回退对称加密 `SQLite3` + `PRAGMA secure_delete = ON`），原生支持 **Linux `lbw` CLI** 100% 同核编译。
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeVault`
- **硬性红线**：全部 SwiftData `@Model` 集中封装在本包 `#if canImport(SwiftData)` 块内，**严禁跨包建立 `@Relationship`，严禁对外暴露裸 `ModelContext`，严禁在 iOS `NotificationServiceExtension`（NSE）中挂载任何 `SwiftData` 容器**，严禁在数据库落盘任何明文业务 `String`。

## 本包内分模块契约文件
1. `01-DualEncryptedStore-Contract.md` — 互斥双容器/Linux 加密 SQLite 持久化与 iOS NSE 轻量密文暂存队列
2. `02-ProtectedMemoryIndex-Contract.md` — 绑定抢占式 `< 5ms` 同步零化总线的受保护内存全文搜索索引
3. `03-RuntimeDualActiveIPC-Contract.md` — GUI + `lbw` CLI 双活零锁冲突 IPC 与 `< 300ms` 接管 `connEpochNonce` 轮换
4. `04-ControlledDownloadExporter-Contract.md` — 强制复核 `currentGenerationToken` 的 `~/Downloads` 四道护栏受控导出
5. `05-SelectiveSyncTreeAndArchiveMerge-Contract.md` — `3B` `<= 2GiB/30min` 同加密卷受管同步热集、无 UI `HeadlessDriveCASSyncing` 与启动第 0 步补删契约
