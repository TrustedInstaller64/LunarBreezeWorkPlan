# `ServerOutboundGuard` · Package 清单与边界规范

- **层级**：`S1 · 服务端安全网关与持久化底座层`（`nonisolated` / `actor`）
- **单一职责**：收敛全服务端唯一合法的外部网络出站出口——包含防 DNS Rebinding 的 `SsrfGuard`、审批出站 Webhook `HMAC-SHA256` 签名投递器、以及受控 SMTP 邮件发送客户端。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`；外部依赖 `swift-server/async-http-client`、`NIOPosix`。
- **硬性红线**：S3 所有业务包**严禁直接实例化裸 `URLSession` 或 `HTTPClient` 访问外部 URL**，一切用户可配置 URL 出站（Webhook / OnlyOffice 回调核验 / SMTP）必须经本包执行连接期 IP 钉死校验。

## 本包内分模块契约文件
1. `01-SSRFGuardAndWebhookSigner-Contract.md` — 防 DNS Rebinding 的 SSRF 拦截器与签名 Webhook 客户端契约
2. `02-ControlledSMTPClient-Contract.md` — 受控 TLS SMTP 邮件通知与连接测试契约
