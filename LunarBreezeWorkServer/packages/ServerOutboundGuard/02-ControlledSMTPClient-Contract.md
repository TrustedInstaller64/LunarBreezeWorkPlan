# `02-ControlledSMTPClient` · 受控 TLS SMTP 发信客户端契约

## 对应未来源码文件（`Sources/ServerOutboundGuard/SMTP/`）
- `SMTPConfiguration.swift` — 经 L4 解密的瞬时 SMTP 主机、端口、STARTTLS/Implicit TLS 配置值类型
- `ControlledSMTPMailer.swift` — 强制 TLS 握手与 SSRF 主机校验的异步邮件投递器

## Swift 6 公开接口契约
```swift
public protocol ControlledSMTPMailing: Sendable {
    func sendNotificationEmail(
        recipientEmail: borrowing SecureBuffer,
        subject: borrowing SecureBuffer,
        plainBody: borrowing SecureBuffer,
        smtpPassword: borrowing SecureBuffer,
        host: String,
        port: Int,
        senderAddress: String
    ) async throws(OutboundSecurityError)
}
```

## 前置条件与安全不变量
- **强制加密传输不变量**：拒绝明文无 TLS 的 25 端口降级认证（`AUTH PLAIN/LOGIN` 必须在 TLS 1.2/1.3 通道建立后才允许发送凭证），且 `host` 解析出的 IP 同样须通过 `BlockedIPRangeClassifier` 校验（除非管理员在容器环境变量显式白名单授权特定内网邮件网关 IP）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`smtpPassword`、`recipientEmail` 与邮件正文均以 `borrowing SecureBuffer` 传入，SMTP 会话 `QUIT` 后瞬时帧缓冲立即清零。
- **测试注入边界**：通过本地 Loopback Mock TLS Stream 验证非加密连接下绝不吐出 `AUTH` 凭证字节。
