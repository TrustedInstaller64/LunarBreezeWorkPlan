# `LunarBreezeStorage` · Package 清单与边界规范

- **层级**：`L1 · 客户端安全保险箱与无 UI 运行时层`（Apple GUI + macOS `lbw` + Linux `lbw` 共用）
- **单一职责**：全字段密文双独立 `ModelContainer`（`PersonalChatBackup` CloudKit 私有库 + `CompanyRuntimeCache` 本地 `.none` 库）、`mlock` 受保护内存全文倒排索引、App Group / `$XDG_RUNTIME_DIR` GUI+CLI 双活协调器、以及 `~/Downloads` 四道护栏受控导出器。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（使用 `@ModelActor`）** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`
- **硬性红线**：全部 SwiftData `@Model` 集中封装在本包内，**严禁跨包建立 `@Relationship`，严禁对外暴露裸 `ModelContext`**，严禁在数据库落盘任何明文业务 `String`。

## 本包内分模块契约文件
1. `01-DualEncryptedStore-Contract.md` — 互斥双容器全密文持久化
2. `02-ProtectedMemoryIndex-Contract.md` — 受保护内存全文搜索索引
3. `03-RuntimeDualActiveIPC-Contract.md` — GUI + `lbw` CLI 双活零锁冲突 IPC
4. `04-ControlledDownloadExporter-Contract.md` — `~/Downloads` 四道护栏受控导出
