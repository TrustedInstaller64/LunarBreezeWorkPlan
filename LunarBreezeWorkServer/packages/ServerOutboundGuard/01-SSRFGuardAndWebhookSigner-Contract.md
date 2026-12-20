# `01-SSRFGuardAndWebhookSigner` · 已审 IP 直连绑定 TLS SNI/`Host` 防 DNS Rebinding 沙盒与 HMAC Webhook 契约

## 对应未来源码文件（`Sources/ServerOutboundGuard/SSRFAndWebhook/`）
- `BlockedIPRangeClassifier.swift` — IPv4/IPv6 全量私网、环回、CGNAT、云元数据与 IPv4-mapped IPv6 高危保留网段纯函数分类器
- `SsrfGuardEndpointResolver.swift` — 一次性受控 DNS 解析、全候选 IP 安全审计与 `ResolvedPinnedEndpoint` 构造器
- `PinnedIPHTTPExecutor.swift` — **直接按已审 `verifiedIPAddress` 建立底层 `NIOPosix` Socket 连接，并显式将 `NIOSSL` TLS SNI (`serverHostname`) 与 HTTP `Host` Header 绑定回原域名**的零二次解析 HTTP 执行器（硬禁 `30x` 重定向）
- `SignedWebhookDispatcher.swift` — `X-LB-Webhook-Signature` (`HMAC-SHA256`) 签名与指数退避重试投递器

## Swift 6 公开接口契约
```swift
public enum OutboundSecurityError: Error, Sendable, Equatable {
    case invalidSchemeOrHost
    case dnsResolutionFailed(host: String)
    case blockedPrivateOrMetadataIP(resolvedIP: String)
    case redirectNotAllowed(statusCode: Int)
    case smtpHeaderControlCharacterInjection
    case insecurePlaintextSMTPRejected
    case remoteTimeoutOrHTTPError(statusCode: Int?)
}

/// 经 SsrfGuard 一次性 DNS 解析审计通过并锁死的直连连接描述符（彻底消灭底层网络库二次 DNS 查询导致的 TTL=0 Rebinding 窗口）。
public struct ResolvedPinnedEndpoint: Sendable, Equatable {
    public let scheme: String
    public let originalHost: String
    public let verifiedIPAddress: String
    public let port: Int
    public let tlsServerNameIndication: String
    public let hostHeaderValue: String
}

public struct WebhookDeliveryReceipt: Sendable, Equatable {
    public let httpStatus: Int
    public let attemptCount: Int
    public let truncatedResponseSnippet: String
}

public protocol SsrfEndpointPinning: Sendable {
    /// 执行单次 DNS A/AAAA 解析并对返回的全部 IP 逐一过审 BlockedIPRangeClassifier（任一命中保留网段整批拒绝），返回锁死的已审 IP 直连描述符。
    func resolveAndPinPublicEndpoint(
        targetURLString: String,
        explicitAllowedInternalIPs: Set<String>
    ) async throws(OutboundSecurityError) -> ResolvedPinnedEndpoint
}

public protocol SafeWebhookDispatching: Sendable {
    /// 先经 SsrfEndpointPinning 解析钉死公网 IP，再直接向 verifiedIPAddress:port 发起 TCP 连接、以 tlsServerNameIndication 完成 TLS 1.2/1.3 证书域名核验并显式携带 Host: hostHeaderValue 投递 HMAC-SHA256 签名载荷。
    func dispatchSignedJSON(
        targetURLString: String,
        payloadJSON: borrowing SecureBuffer,
        signingSecret: borrowing SecureBuffer,
        eventID: UUID
    ) async throws(OutboundSecurityError) -> WebhookDeliveryReceipt
}
```

## 前置条件与安全不变量
- **100% 禁入网段不变量**：`BlockedIPRangeClassifier` 硬阻断 `127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`100.64.0.0/10`（CGNAT）、`169.254.0.0/16`（含云元数据 `169.254.169.254`）、`0.0.0.0/8`、多播段，以及 IPv6 `::1`、`fe80::/10`、`fc00::/7`（ULA）与 IPv4-mapped IPv6（`::ffff:...`）；遇 HTTP `301/302/303/307/308` 绝不自动跟随，直接抛 `.redirectNotAllowed`。
- **已审 IP Socket 直连 + TLS SNI / `Host` 显式绑定不变量**：`PinnedIPHTTPExecutor` 发起底层连接时，连接目标地址恒为已审 `verifiedIPAddress` 数字字面量（绝不把域名再次传给 `AsyncHTTPClient` 默认 DNS 解析器），同时显式配置 `TLSConfiguration` 的 SNI `serverHostname = originalHost` 校验远端 X.509 证书 SAN，并设置 HTTP 请求头 `Host: originalHost(:port)`，100% 免疫 `TTL=0` 二次解析 DNS Rebinding 攻击。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`signingSecret` 与 `payloadJSON` 在计算完 `HMAC-SHA256` 并写入 TLS 出站帧缓冲的同一栈帧 `defer` 内立即清零；远端响应片段截断至 `<= 512B` 并经 L4 加密落入第 22 表 `approval_webhook_log`。
- **测试注入边界**：注入有状态 Mock `DNSResolving`（第 1 次查询返回合法公网 IP `93.184.216.34`、第 2 次查询返回 `169.254.169.254`），断言 `PinnedIPHTTPExecutor` 全程仅触发 1 次 DNS 解析、Socket 实际连接对端恒为 `93.184.216.34` 且 TLS SNI 与 `Host` 头精确等于原域名；同时参数化验证全量保留网段与 `302 -> http://127.0.0.1` 重定向 100% 阻断。
