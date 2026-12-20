# `ServerOutboundGuard` · Package 清单与边界规范

- **层级**：`S1 · 服务端安全网关与持久化底座层`（`nonisolated` / `actor`）
- **单一职责**：收敛全服务端唯一合法的外部网络出站出口——包含 DNS 解析核验后**直接按已审 IP Socket 连接并显式绑定 TLS SNI / `Host`**（100% 免疫二次解析 DNS Rebinding）的 `SsrfGuard`、审批出站 Webhook `HMAC-SHA256` 签名投递器、以及强制拦截 `\r` / `\n` / `\0` 邮件头注入并按已审 IP 直连 TLS 握手的受控 SMTP 邮件发送客户端。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`；外部依赖 `swift-server/async-http-client`、`NIOPosix`、`NIOSSL`（**Linux 严禁引入 `URLSession` / `FoundationNetworking`**）。
- **硬性红线**：S3 所有业务包**严禁直接实例化裸 `URLSession` 或未受控 `HTTPClient` 访问外部 URL**；一切外部 Webhook / SMTP 出站（*原 OnlyOffice 回调核验标为 `Reserved Option` 不执行*）必须经本包执行已审 IP 直连钉死与头部控制字符消毒。

## 本包内分模块契约文件
1. `01-SSRFGuardAndWebhookSigner-Contract.md` — 已审 IP 直连绑定 TLS SNI/`Host` 防 DNS Rebinding 沙盒与签名 Webhook 客户端契约
2. `02-ControlledSMTPClient-Contract.md` — 强拒 `\r\n\0` 头注入与按已审 IP 直连的受控 TLS SMTP 邮件通知契约
