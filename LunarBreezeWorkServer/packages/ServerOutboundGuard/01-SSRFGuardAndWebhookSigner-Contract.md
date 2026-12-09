# `01-SSRFGuardAndWebhookSigner` · SSRF 防重绑定沙盒与 HMAC Webhook 契约

## 对应未来源码文件（`Sources/ServerOutboundGuard/SSRFAndWebhook/`）
- `BlockedIPRangeClassifier.swift` — IPv4/IPv6 全量高危保留网段纯函数分类器
- `PinnedIPHTTPExecutor.swift` — DNS 解析后校验并**直接将 TCP/TLS 连接钉死在已审 IP**（彻底阻断二次解析 DNS Rebinding 与 30x 跨网重定向）
- `SignedWebhookDispatcher.swift` — `X-LB-Webhook-Signature` (`HMAC-SHA256`) 签名与指数退避重试投递器

## Swift 6 公开接口契约
```swift
public enum OutboundSecurityError: Error, Sendable, Equatable {
    case invalidSchemeOrHost
    case blockedPrivateOrMetadataIP(resolvedIP: String)
    case redirectNotAllowed
    case remoteTimeoutOrHTTPError(statusCode: Int?)
}

public struct WebhookDeliveryReceipt: Sendable, Equatable {
    public let httpStatus: Int
    public let attemptCount: Int
    public let truncatedResponseSnippet: String
}

public protocol SafeWebhookDispatching: Sendable {
    func dispatchSignedJSON(
        targetURLString: String,
        payloadJSON: borrowing SecureBuffer,
        signingSecret: borrowing SecureBuffer,
        eventID: UUID
    ) async throws(OutboundSecurityError) -> WebhookDeliveryReceipt
}
```

## 前置条件与安全不变量
- **100% 禁入网段不变量**：`BlockedIPRangeClassifier` 必须硬阻断 `127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`100.64.0.0/10`（CGNAT）、`169.254.0.0/16`（含云元数据 `169.254.169.254`）、`0.0.0.0/8`、多播段，以及 IPv6 `::1`、`fe80::/10`、`fc00::/7`（ULA）与 IPv4-mapped IPv6（`::ffff:...`）；禁用 HTTP `301/302/307/308` 自动跟随。
- **防 DNS Rebinding 不变量**：解析获得的公网 IP 校验通过后，底层 Socket 直连该 IP（TLS SNI 保留原域名），绝不让底层网络库发起第二次独立 DNS 查询。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`signingSecret` 与 `payloadJSON` 在计算完 HMAC 并写入 TLS 发送缓冲后立即清零；响应片段截断至 `<= 512B` 并经 L4 加密落入 `approval_webhook_log`。
- **测试注入边界**：注入自定义 `DNSResolving` 闭包，参数化测试全部私网/CGNAT/云元数据/IPv4-mapped IPv6 及“首次返回公网 IP、二次返回 `169.254.169.254`”的 DNS Rebinding 攻击探针 100% 阻断。
