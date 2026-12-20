# `01-PinningAndRESTClient` · SPKI 双钥固定、轨道二 `2048` 滑窗与加密 REST 契约

## 对应未来源码文件（`Sources/LunarBreezeNetworking/Security/` & `HTTP/`）
- `NetworkError.swift` — 统一网络、双 `409` 分流（脏纪元 vs 云盘 CAS）、`503` 保险库封存与信封错误枚举
- `SPKIPinningVerifier.swift` — `#if canImport(Security)` `URLSession` `SecTrust` SPKI SHA-256 校验与 `#else` Linux `AsyncHTTPClient` + `NIOSSLCustomVerificationCallback` SPKI 公钥哈希固定（硬禁明文 `http://`）
- `ConnectionEpochSlidingWindow.swift` — 轨道二 `16B connEpochNonce` 生命周期、按 `L2StreamKind` 隔离的单调发送序号与本地 `2048` 位防重放接收滑窗位图
- `APIEndpoint.swift` — 强类型路由描述符（标明 `.anonymousPQ0RTT` 或 `.authenticatedSession`）
- `EncryptedAPIClient.swift` — 跨 Apple `URLSession` / Linux `AsyncHTTPClient` 实现 `EncryptedTransporting` 的独立 `actor`

## Swift 6 公开接口契约
```swift
public enum NetworkError: Error, Sendable, Equatable {
    case insecureSchemeRejected
    case spkiPinningMismatch
    case capabilityInQueryForbidden
    case chunkDigestMismatch(chunkIndex: Int)
    case serverError(code: DomainErrorCode, message: String)
    case optimisticLockConflict(latestVersion: Int64, updatedBy: String, wikiConflict: WikiConflictPayloadDTO?)
    case epochRotationRequired(scopeID: Int64, latestEpoch: UInt32)
    case driveBaseVersionConflict(fileID: Int64, latestVersion: Int)
    case serverVaultSealed
    case replayOrOutOfWindowRejected
    case deviceRevoked
    case transportFailure(String)
}

public struct SPKIPinConfiguration: Sendable, Equatable {
    public let primarySHA256: Data
    public let backupSHA256: [Data] // 至少 1 把离线冷备或受控灾备公钥 SHA-256 哈希
    public init(primarySHA256: Data, backupSHA256: [Data])
}

public enum L2AuthMode: Sendable, Equatable {
    /// 仅限 TLS 1.3 主备双 SPKI Pinning 下无需 L2 请求信封的自举探针（如 GET /api/health 与 SEALED 态 GET /api/admin/vault/unseal/attestation）。
    case tlsPinnedUnwrapped
    case anonymousPQ0RTT
    case authenticatedSession
}

public struct APIEndpoint<Request: Encodable & Sendable, Response: Decodable & Sendable>: Sendable {
    public let method: String
    public let path: String
    public let authMode: L2AuthMode
    public init(method: String, path: String, authMode: L2AuthMode = .authenticatedSession)
}

public protocol EncryptedTransporting: Sendable {
    /// 当前活跃连接纪元的 16B 随机 Nonce（绑定至 L2EnvelopeMetadata.connEpochNonce）。
    var currentConnectionEpochNonce: Data { get async }

    /// 在首次建立会话、网络重连或 EngineRuntimeCoordinator < 300ms 接管模式 A 时调用：
    /// 生成全新 CSPRNG 16B connEpochNonce 并重置各 L2StreamKind 序号为 1，配合服务端 2048 位滑窗彻底根除并发慢请求与接管回退 403 死锁。
    @discardableResult
    func rotateConnectionEpochNonce() async -> Data

    /// 将认证成功回包解封出的 IssuedSessionBootstrapDTO（sessionID + 32B c2sKey + 32B s2cKey）原子注入锁页会话密钥槽并轮换全新 16B connEpochNonce（调用方随后立即清零 DTO 解码缓冲）。
    func configureAuthenticatedSession(
        _ bootstrap: IssuedSessionBootstrapDTO
    ) async throws(NetworkError)

    /// 发送加密 REST 请求：已登录态强制封装 L2EnvelopeMetadata(streamKind: .rest) 并校验响应信封 AEAD Tag。
    func send<Req: Encodable & Sendable, Res: Decodable & Sendable>(
        _ endpoint: APIEndpoint<Req, Res>,
        body: Req
    ) async throws(NetworkError) -> Res
}
```

## 前置条件与安全不变量
- **主备双 SPKI Pinning 跨端一致不变量**：所有出站连接强制 TLS 1.3 且 URL Scheme 必须为 `https` / `wss`；无论 Apple `SecTrust` 还是 Linux `AsyncHTTPClient`（`NIOSSL`），均提取服务端叶子或指定证书原始 SubjectPublicKeyInfo（SPKI）DER 字节计算 SHA-256，与 `primarySHA256` 或 `backupSHA256` 常量时间比对失配即抛 `.spkiPinningMismatch` 并中断握手。
- **轨道二 `(connEpochNonce, streamKind: .rest, seq)` 滑窗隔离不变量**：REST 请求恒使用 `L2StreamKind.rest` 独立递增 `UInt64` 序号，与并发高频 `/ws/im` 帧互不抢占 `2048` 滑窗窗口；`connEpochNonce` 长度恒为 `16` 字节；收到 `LB-EPOCH-DIRTY-409` 与 `LB-DRIVE-CAS-409` 时精准映射为独立强类型 `NetworkError` 分支。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`send` 将 `Req` 编码进瞬时 `SecureBuffer` 交由 `SubkeyAEADSealing.seal` 加密后立即 `zeroizeNow()`；响应体 `open` 解密并完成 JSON `Decodable` 解析后的同一栈帧 `defer` 内清零明文缓冲；收到 `401 / LB-DEV-410` 单设备吊销时立即触发 `VaultLifecycleControlling.emergencyZeroizeSynchronously(reason: .deviceRevoked)`。
- **离线单元测试注入边界**：对标 `MathAtlas` 无副作用传输隔离，全部上层 Store 仅依赖 `EncryptedTransporting`；`PinningAndRESTClientTests` 注入内存回环传输桩，验证 ① `http://` 请求 100% 抛 `.insecureSchemeRejected`；② 乱序到达的 64 个并发慢 REST 请求在 `2048` 位滑窗内 100% 通过且重放同一 `seq` 必抛 `.replayOrOutOfWindowRejected`；③ 调用 `rotateConnectionEpochNonce()` 后序号安全重置为 `1`。
