# `LunarBreezeModels` · Package 清单与边界规范

- **层级**：`L0 · 跨平台零 UI 核心层`（Apple 四端 + macOS `lbw` + Linux Server + Linux `lbw` 共享）
- **单一职责**：作为**全栈 100% 跨网 `Codable & Sendable & Equatable` 纯值 DTO 的唯一 `nonisolated` 归口中心**（彻底消除 L2/L3 开启 `.defaultIsolation(MainActor.self)` 后的 SE-0466 `Codable` 合成隔离编译冲突），完整定义全系统 **43 张持久化表**、强量纲 `DurationSeconds`、跨模块零耦合 `AppRoute` 路由枚举、RBAC 10 项权限与 4 级 `DataScope` 纯函数判定器、以及全量细分 `DomainErrorCode`（含 `LB-DMA-ERR-101..401`、双 `409` 与 `503`）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Shared/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：仅依赖本地包 `LunarBreezeCrypto`。
- **硬性红线**：严禁包含网络请求、数据库 `@Model`、文件 I/O 或任何 SwiftUI 视图代码；所有跨网载荷结构体禁止在 L2/L3 业务包私自定义。

## 本包内分模块契约文件
1. `01-RoutingAndError-Contract.md` — 全局路由、响应信封与错误码
2. `02-IdentityOrgRBAC-Contract.md` — 身份、设备、组织架构与 RBAC 纯函数
3. `03-MessagingApprovalBitable-Contract.md` — IM、语音、审批与多维表 DTO
4. `04-WikiDriveAttendanceCRM-Contract.md` — Wiki、云盘、考勤、日程、CRM 与设置 DTO
