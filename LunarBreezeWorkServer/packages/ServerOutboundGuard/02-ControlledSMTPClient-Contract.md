# `02-ControlledSMTPClient` · 防 `\r\n\0` 头注入与已审 IP 直连的受控 TLS SMTP 客户端契约

## 对应未来源码文件（`Sources/ServerOutboundGuard/SMTP/`）
- `SMTPHeaderInjectionSanitizer.swift` — 常数时间扫描拦截 `\r` (`0x0D`)、`\n` (`0x0A`) 与 `\0` (`0x00`) 控制字节的 SMTP 命令/头部防注入守卫
- `SMTPConfiguration.swift` — 经 L4 解密的瞬时 SMTP 主机、端口、STARTTLS / Implicit TLS 与显式授权内网邮件网关白名单配置值类型
- `ControlledSMTPMailer.swift` — 复用 `SsrfEndpointPinning` 按已审 IP Socket 直连、显式绑定 `host` TLS SNI 并强制加密握手的异步邮件投递器

## Swift 6 公开接口契约
```swift
public struct SMTPTransportEndpointConfig: Sendable, Equatable {
    public let host: String
    public let port: Int
    public let senderAddress: String
    public let useImplicitTLS: Bool
    /// 仅当企业自建内网邮件网关由管理员在容器环境变量显式白名单授权特定 IP 时放行对应 IP。
    public let explicitAllowedInternalGatewayIPs: Set<String>

    public init(
        host: String,
        port: Int,
        senderAddress: String,
        useImplicitTLS: Bool,
        explicitAllowedInternalGatewayIPs: Set<String> = []
    )
}

public protocol ControlledSMTPMailing: Sendable {
    /// 常数时间强校验收件人、发件人、主机名与主题均不含 \r / \n / \0（防 SMTP 头与命令注入），
    /// 并经 SsrfEndpointPinning 解析核验后直接按已审 IP 建立 TCP 连接、绑定 host 作为 TLS SNI 完成 TLS 1.2/1.3 握手后再发送 AUTH 凭证与正文。
    func sendNotificationEmail(
        recipientEmail: borrowing SecureBuffer,
        subject: borrowing SecureBuffer,
        plainBody: borrowing SecureBuffer,
        smtpPassword: borrowing SecureBuffer,
        endpoint: SMTPTransportEndpointConfig
    ) async throws(OutboundSecurityError)
}
```

## 前置条件与安全不变量
- **强制阻断 `\r` / `\n` / `\0` 邮件头注入不变量**：在写入任何 SMTP 协议帧前，`SMTPHeaderInjectionSanitizer` 对 `recipientEmail`、`subject`、`endpoint.senderAddress` 与 `endpoint.host` 逐字节扫描；凡检出 `0x0D` (`\r`)、`0x0A` (`\n`) 或 `0x00` (`\0`) 任一字节，**立即拒绝建立会话并抛出 `OutboundSecurityError.smtpHeaderControlCharacterInjection`**，彻底封死通过自定义标题或收件人注入 `\r\nBCC: attacker@evil.com` 或伪造二段 `DATA` 指令的攻击路径。
- **已审 IP 直连与强制 TLS 通道不变量**：`endpoint.host` 必须经同包 `SsrfEndpointPinning` 审计通过并直接连接已审 `verifiedIPAddress`（`NIOSSL` 显式设置 `serverHostname = endpoint.host` 校验服务端证书）；严禁明文无 TLS 的 25 端口降级认证（未完成 Implicit TLS 465 或 `STARTTLS` 587 升级至 TLS 1.2/1.3 前，若服务端要求 `AUTH` 或不支持 `STARTTLS` 立即抛 `.insecurePlaintextSMTPRejected`，0 字节泄露 `smtpPassword`）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`smtpPassword`、`recipientEmail`、`subject` 与 `plainBody` 全程以 `borrowing SecureBuffer` 传递；BASE64 `AUTH PLAIN` 瞬时帧缓冲在写入 `NIOSSLHandler` 加密通道的同一栈帧 `defer` 内立即 `MemoryZeroizer.wipe` 清零。
- **测试注入边界**：单测通过本地 Loopback Mock SMTP 状态机验证 ① `recipientEmail` 或 `subject` 夹带 `\r\nBCC:`、单 `\n` 或 `\0` 均 100% 抛 `.smtpHeaderControlCharacterInjection` 且 0 网络发包；② DNS Rebinding 模拟下底层 TCP 直连已审 IP 且 SNI 绑定原域名；③ 未开启 `STARTTLS` 的明文响应下绝不吐出任何 `AUTH` 字节并抛 `.insecurePlaintextSMTPRejected`。
