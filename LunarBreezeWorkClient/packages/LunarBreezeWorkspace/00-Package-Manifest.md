# `LunarBreezeWorkspace` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 业务包 **0 横向 `import`**，**0 跨网 `Codable` 定义**）
- **单一职责**：个人工作台四合一指标态势、企业置顶公告（`IMPORTANT/INFO`）与服务端双模行锁原子去重已读回写、个人待办清单（`todo_item`）完整 CRUD、实时站内消息信箱（`sys_notification`）以及绑定 `RequestToken` 单调取消令牌的 **`⌘K` 双路联邦 Spotlight 全局搜索**（并发融合服务端锁页内存 `15min` 热投影 `/api/search` 5 类 L4 资产与端侧 `ProtectedMemorySearchIndex` 聊天/语音/全三层 `[L3 E2EE]` 云盘文件名索引）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（0 横向 L3 依赖；全部跨网 `Codable` DTO 100% 引用自 `nonisolated` L0 `LunarBreezeModels`）

## 本包内分模块契约文件
1. `01-DashboardAnnouncementAndTodo-Contract.md` — 工作台态势、行锁原子已读公告、个人待办 CRUD 与 `RequestToken`
2. `02-InboxAndFederatedSearch-Contract.md` — 站内通知信箱与绑定 `RequestToken` 对接服务端 `15min` 热投影的 `⌘K` 双路联邦搜索
