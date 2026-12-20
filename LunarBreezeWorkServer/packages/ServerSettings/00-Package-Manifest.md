# `ServerSettings` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：企业品牌换标读取与保存（`brand:manage`）、基于 `SecureKeyedBufferBatch<String>` 的外部系统插槽脱敏配置（Webhook / SMTP 测试发信 / 考勤围栏模式 / 独立临时无痕聊天强量纲 `DurationSeconds` 企业全局开关；*原 OnlyOffice 插槽标为 `[Reserved Option · 保留备选方案不执行]`*，所有密钥读取恒脱敏为 `******`）、全系统 L4 加密安全审计日志分页检索、仅监听 `127.0.0.1 / 172.29.0.0/24` 的零 PII 脱敏 Prometheus `/metrics` 导出器、**密文域外层 `zstd --ultra` 冷备流式导出（含 `vault_keyring.envelope`，硬性排除 `IM_EPHEMERAL_ATTACHMENT`，内存 `0` 明文字典）与灾备导入恢复**、以及 **`--env prod` 双层硬锁恒返 `403` 的 `resetDemoData`**。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`、`ServerOutboundGuard`。
- **硬性红线**：任何 GET 接口严禁回传 `sys_setting` 中已存的真实密钥明文（恒返回 `"******"`；提交 `"******"` 保持原密文不覆盖）；`--env prod` 严禁开放任何净库捷径；`ServerSettingsError` 必须内嵌 `.vaultSealed` 与 `.persistence(PersistenceError)`。

## 本包内分模块契约文件
1. `01-BrandingAuditAndSnapshot-Contract.md` — 换标读写、`SecureKeyedBufferBatch` 脱敏插槽、审计分页、密文域流式冷备导出导入与生产净库硬锁契约
