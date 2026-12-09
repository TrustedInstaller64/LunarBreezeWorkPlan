# `01-PinningAndRESTClient` · SPKI 双钥固定与加密 REST 契约

## 对应未来源码文件（`Sources/LunarBreezeNetworking/Security/` & `HTTP/`）
- `NetworkError.swift` — 统一网络与信封错误枚举
- `SPKIPinningDelegate.swift` — 主用 + 离线冷备双 SPKI SHA-256 校验代理（禁明文 HTTP）
- `ReplaySequenceTracker.swift` — 64 位单调发送/接收序号跟踪器
- `APIEndpoint.swift` — 强类型路由描述符（标明 `.anonymousPQ0RTT` 或 `.authenticatedSession`）
- `EncryptedAPIClient.swift` — 实现 `EncryptedTransporting` 的独立 `actor`

## Swift 6 公开接口契约
```swift
public enum NetworkError: Error, Sendable, Equatable {
    case insecureSchemeRejected
    case spkiPinningMismatch
    case serverError(code: DomainErrorCode, message: String)
    case optimisticLockConflict(latestVersion: Int64, updatedBy: String)
    case deviceRevoked
    case transportFailure(String)
}

public struct SPKIPinConfiguration: Sendable, Equatable {
    public let primarySHA256: Data
    public let backupSHA256: [Data] // 至少 1 把离线冷备或中间 CA 公钥哈希
}

public enum L2AuthMode: Sendable {
    case anonymousPQ0RTT
    case authenticatedSession
}

public struct APIEndpoint<Request: Encodable & Sendable, Response: Decodable & Sendable>: Sendable {
    public let method: String
    public let path: String
    public let authMode: L2AuthMode
}

public protocol EncryptedTransporting: Sendable {
    func send<Req: Encodable & Sendable, Res: Decodable & Sendable>(
        _ endpoint: APIEndpoint<Req, Res>,
        body: Req
    ) async throws(NetworkError) -> Res
}
```

## 测试契约
- 对标 `MathAtlas` `AITransport`：全部上层 Store 只依赖 `EncryptedTransporting`，单元测试通过注入可控 Mock 传输拦截 URL、请求体、认证模式与模拟迟到回调，**零真实网络访问**。
