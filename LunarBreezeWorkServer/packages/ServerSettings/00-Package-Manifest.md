# `ServerSettings` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：企业品牌换标（`brand:manage`）、外部系统插槽配置（OnlyOffice / Webhook / SMTP 测试发信 / 考勤围栏模式 / **独立临时无痕聊天企业全局开关**，所有密钥读取恒脱敏为 `******`）、全系统 L4 加密审计日志检索、**仅监听 `127.0.0.1 / 172.29.0.0/24` 的零 PII 脱敏 Prometheus `/metrics` 导出器**、**`PG 一致性快照 + 本地 POSIX .lbvault 硬链增量 -> zstd --ultra / LZMA2 (7z) 极限重压缩`单文件离线加密冷备份包导出**、以及 `CONFIRM_RESET` 生产净库。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`、`ServerOutboundGuard`。
- **硬性红线**：任何 GET 接口严禁回传 `sys_setting` 中已存的 SMTP/Webhook/OnlyOffice 真实密钥明文（恒返回 `"******"`；提交 `"******"` 时保持原密文不覆盖）。

## 本包内分模块契约文件
1. `01-BrandingAuditAndSnapshot-Contract.md` — 换标、脱敏插槽、合规开关、加密审计与快照净库契约
