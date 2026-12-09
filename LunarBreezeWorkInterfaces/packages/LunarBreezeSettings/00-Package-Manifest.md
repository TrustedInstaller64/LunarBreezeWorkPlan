# `LunarBreezeSettings` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**）
- **单一职责**：企业一键换标（名称/Logo/主色调/强调色）、外部服务插槽脱敏配置（OnlyOffice / Webhook / SMTP 测试发信 / 考勤围栏模式）、macOS `lbw` 终端伴侣软链一键安装、全操作安全审计日志检索、全库加密 JSON 快照导出与 `CONFIRM_RESET` 生产净库初始化。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeModels`、`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-BrandingAndIntegrations-Contract.md` — 企业换标、外部插槽与 `lbw` CLI 安装
2. `02-AuditSnapshotAndReset-Contract.md` — 安全审计、快照导出与生产净库
