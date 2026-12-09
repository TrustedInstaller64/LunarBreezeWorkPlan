# `LunarBreezeModels` · Package 清单与边界规范

- **层级**：`L0 · 跨平台零 UI 核心层`（Apple 四端 + macOS `lbw` + Linux Server + Linux `lbw` 共享）
- **单一职责**：定义全系统 41 张持久化表（36 张业务表 + 5 张后量子、配对与零外键盲槽推送底座表）对应的 `Codable & Sendable & Equatable` 纯值 DTO、跨模块零耦合 `AppRoute` 路由枚举、RBAC 10 项权限与 4 级 `DataScope` 纯函数判定器、以及全局统一错误码（含 `LB-DMA-ERR-*`）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Shared/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：仅依赖本地包 `LunarBreezeCrypto`。
- **硬性红线**：严禁包含网络请求、数据库 `@Model`、文件 I/O 或任何 SwiftUI 视图代码。

## 本包内分模块契约文件
1. `01-RoutingAndError-Contract.md` — 全局路由、响应信封与错误码
2. `02-IdentityOrgRBAC-Contract.md` — 身份、设备、组织架构与 RBAC 纯函数
3. `03-MessagingApprovalBitable-Contract.md` — IM、语音、审批与多维表 DTO
4. `04-WikiDriveAttendanceCRM-Contract.md` — Wiki、云盘、考勤、日程、CRM 与设置 DTO
