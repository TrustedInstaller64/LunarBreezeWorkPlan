# `LunarBreezeWorkspace` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**）
- **单一职责**：个人工作台四合一指标态势、企业置顶公告（`IMPORTANT/INFO`）与已读追踪、个人待办清单（`todo_item`）、实时站内消息信箱（`sys_notification`）以及 **`⌘K` 双路联邦 Spotlight 全局搜索**（并发融合服务端 5 类与端侧受保护内存索引）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-DashboardAnnouncementAndTodo-Contract.md` — 工作台态势、企业公告与个人待办
2. `02-InboxAndFederatedSearch-Contract.md` — 通知信箱与 `⌘K` 双路联邦搜索
