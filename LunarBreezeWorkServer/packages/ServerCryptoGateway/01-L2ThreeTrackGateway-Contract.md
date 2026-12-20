# `01-L2ThreeTrackGateway` · L2 三轨后量子网关、`2048` 滑窗与 `X-LB-Capability` 流票据契约

## 对应未来源码文件（`Sources/ServerCryptoGateway/L2Gateway/`）
- `ServerProcessHardener.swift` — 启动首步执行 `ProcessDumpGuard.hardenCurrentProcess`（Linux `prctl(PR_SET_DUMPABLE, 0)`、`RLIMIT_CORE = 0`）与宿主机 SEV-SNP/TDX 状态探测
- `L2ZeroRTTWhitelistAndCodec.swift` — TLS 1.3 双 SPKI Pinning 免 L2 请求封装三路由白名单（含 `GET /api/admin/vault/unseal/attestation`）、完整 0-RTT 路由白名单匹配器与未登录首包解封/客户端临时双公钥回包封装器（`SEALED` 态 `/unseal/share` 与 `/reanchor` 统一路由至锁页一次性 `EphemeralUnsealPQKeyPair`）
- `L2SessionSlidingWindowVerifier.swift` — 按 `(sid, connEpochNonce, streamKind: L2StreamKind, seq)` 隔离的 **`2048` 位滑动窗口**与 `v1|sid|connEpochNonce|streamKind|Method|Path|seq|ts` AAD 核验器（WebSocket 帧 `method = "WS"`）
- `StreamCapabilityTokenCodec.swift` — 轨道三短期 `X-LB-Capability` Header 能力票据签发/核验与根密钥稳定域 `K_im_obj_proof` 持久 `objectProofHMAC` 计算核验器（**彻底废除 `X-LB-Blind-*` 伪盲签**）
- `L2VaultStreamHeaderFilter.swift` — `Hummingbird 2` 原生 `some AsyncSequence<ByteBuffer, any Error>` 零缓冲 `"LBVE"` `39B` 魔数头 + `4B metaLen` 帧长前缀、数据块 `4B frameLen` 与 `X-LB-Chunk-SHA384` 流式回压校验器
- `L2PQCryptoMiddleware.swift` — 统一 `Hummingbird.RouterMiddleware`（泛型 `Context: LBGatewayRequestContext & Sendable`）三轨流量分发入口

## Swift 6 公开接口契约
```swift
public enum GatewaySecurityError: Error, Sendable, Equatable {
    case unencryptedTrafficRejected
    case routeNotAllowedForZeroRTT(path: String)
    case timestampSkewExceeded(deltaMs: Int64)
    case replayDetected(identifier: String)
    case invalidConnectionEpochNonceLength(actual: Int)
    case invalidVaultMagicOrChunkSHA384
    case invalidOrExpiredStreamCapability
    case capabilityForbiddenInURLQuery
    case legacyBlindHeadersDeprecatedAndRejected
    case invalidIMObjectProofHMAC
    case sessionRevokedOrTokenMismatch
    case serverVaultSealed
}

public struct AuthenticatedGatewayContext: Sendable, Equatable {
    public let sessionID: String
    public let userID: Int64
    public let deviceID: Int64
    public let deviceUUID: UUID
    public let tokenVersion: Int32
    public init(sessionID: String, userID: Int64, deviceID: Int64, deviceUUID: UUID, tokenVersion: Int32)
}

/// 轨道一匿名 0-RTT 后量子首包与 TLS 1.3 双 SPKI Pinning 免 L2 封装自举完整路由白名单（非白名单路由缺失有效会话或流能力票据一律 403 阻断）。
public enum L2ZeroRTTRouteWhitelist: Sendable {
    /// 仅限 TLS 1.3 主备双 SPKI Pinning 下无需 L2 请求信封的只读探针与 SEALED 态远程证明自举端点（破除 SEALED/异机空库无静态 L2 公钥的死锁）。
    public static let tlsPinnedUnwrappedExactPaths: Set<String> = [
        "/api/health",
        "/metrics",
        "/api/admin/vault/unseal/attestation"
    ]

    /// 轨道一匿名 0-RTT 首包精确路径（注：/api/auth/pairing/ack 已移归轨道二会话鉴权防匿名抢发 ACK 毁包；SEALED 态下 /unseal/share 与 /reanchor 统一由内存一次性 EphemeralUnsealPQKeyPair 解封）。
    public static let exactPaths: Set<String> = [
        "/api/brand/public",
        "/api/auth/pairing/init",
        "/api/auth/pairing/consume",
        "/api/admin/vault/unseal/share",
        "/api/admin/vault/reanchor"
    ]

    public static let allowedPrefixes: [String] = [
        "/api/auth/invite/",
        "/api/auth/passkey/assertion/",
        "/api/auth/recovery/",
        "/api/push/blind-slots/",
        "/api/bitables/public/"
    ]

    public static func isPermittedZeroRTTPath(_ normalizedPath: String) -> Bool
}

/// 轨道三短期流能力票据范围约束（绑定精确分片序号或下载字节范围）。
public enum StreamCapabilityRangeConstraint: Codable, Sendable, Equatable {
    case uploadChunk(uploadSessionID: UUID, chunkIndex: Int, expectedByteCount: Int)
    case downloadFullOrRange(maxAllowedBytes: UInt64)
}

/// 轨道三 `X-LB-Capability` Header 认证声明（exp <= 300s，严禁拼入 URL Query）。
public struct StreamCapabilityClaims: Codable, Sendable, Equatable {
    public static let maxTTLSeconds: Int64 = 300
    public let jti: UUID
    public let storageBlobUUID: UUID
    public let spaceType: DriveSpaceType
    public let allowedMethod: String // "PUT" | "GET"
    public let chunkOrByteRange: StreamCapabilityRangeConstraint
    public let issuedAtEpochMs: Int64
    public let expiresAtEpochMs: Int64
}

public protocol ReplayWindowChecking: Sendable {
    static var slidingWindowBitWidth: Int { get } // 2048

    /// 在与主会话内存物理/配额隔离的独立 0-RTT 去重池（lb:pq0rtt:replay:{reqId}）原子标记首包 reqID（TTL 120s）。
    func markZeroRTTRequestIfFresh(reqID: String, ttlSeconds: Int) async throws(GatewaySecurityError) -> Bool

    /// 按 (sessionID, connEpochNonce 16B, streamKind: .rest | .wsClientToServer | .wsServerToClient) 推进独立 2048 位滑动窗口。
    func advanceSessionSlidingWindow(
        sessionID: String,
        connEpochNonce: Data,
        streamKind: L2StreamKind,
        sequence: UInt64
    ) async throws(GatewaySecurityError) -> AuthenticatedGatewayContext?
}

/// 轨道三全数据面短期流能力令牌与 IM 附件根密钥稳定域 objectProofHMAC 协议（彻底取代 X-LB-Blind-*）。
public protocol StreamCapabilityTokenAuthorizing: Sendable {
    /// 签发绑定 storageBlobUUID + allowedMethod + chunkOrByteRange + jti 的短期网关 HMAC 票据（强制校验 expiresAt - issuedAt <= 300_000ms）。
    func issueStreamCapabilityToken(
        claims: StreamCapabilityClaims
    ) async throws(GatewaySecurityError) -> String

    /// 校验 X-LB-Capability Header 签名、有效期、HTTP Method 与分片/Range 边界；若检测到 URL Query 含票据立即抛 .capabilityForbiddenInURLQuery。
    func verifyStreamCapabilityToken(
        _ headerToken: String,
        rawQuery: String?,
        expectedMethod: String,
        requestedChunkIndex: Int?,
        requestedByteRange: ClosedRange<UInt64>?
    ) async throws(GatewaySecurityError) -> StreamCapabilityClaims

    /// 由根密钥 K_root HKDF-SHA384 派生的稳定域密钥 K_im_obj_proof 计算 IM 附件持久零归属证明：HMAC-SHA384(K_im_obj_proof, storageBlobUUID || spaceType)。
    func computeIMAttachmentObjectProofHMAC(
        storageBlobUUID: UUID,
        spaceType: DriveSpaceType
    ) async throws(GatewaySecurityError) -> Data

    /// 接收端凭 E2EE 消息内嵌 AttachmentCapabilityEmbed.objectProofHMAC 零查归属表换取 300s 下载流票据时做常数时间核验。
    func verifyIMAttachmentObjectProofHMAC(
        _ proofHMAC: Data,
        storageBlobUUID: UUID,
        spaceType: DriveSpaceType
    ) async throws(GatewaySecurityError) -> Bool
}

public protocol VaultStreamFiltering: Sendable {
    func validateChunkStream(
        _ incomingStream: some AsyncSequence<ByteBuffer, any Error>,
        isInitialHeaderChunk: Bool,
        expectedChunkSHA384Hex: String
    ) -> AsyncThrowingStream<ByteBuffer, any Error>
}

public actor ServerStaticPQKeyRing {
    public init(activeKeyVersion: String, activeKeyPair: consuming HybridKEMKeyPair)
    public func decapsulateZeroRTT(keyVersion: String, ciphertext: HybridKEMCiphertext) throws(GatewaySecurityError) -> SecureBuffer
    public func rotateActiveKey(newVersion: String, keyPair: consuming HybridKEMKeyPair)
}
```

## 前置条件与安全不变量
- **零明文旁路与废止伪盲签不变量**：除 `L2ZeroRTTRouteWhitelist.tlsPinnedUnwrappedExactPaths`（容器存活探针 `GET /api/health`、内网专属 `GET /metrics` 与 `SEALED` 态只读硬件远程证明自举 `GET /api/admin/vault/unseal/attestation`）外，任何缺失合法 `X-LB-Env` 或轨道三缺失 `X-LB-Capability` Header 的请求立即以 `403 unencryptedTrafficRejected` 拒绝；携带废弃 `X-LB-Blind-*` 头或将能力票据拼入 URL Query 一律拒绝（防止反向代理 Access Log 泄露票据）。
- **轨道一白名单与独立去重池不变量**：`mode=pq0rtt` 仅放行 `L2ZeroRTTRouteWhitelist` 显式列出的 10 类路由（5 条 `exactPaths` + 5 条 `allowedPrefixes`），强制校验 `|nowMs - tsMs| <= 60_000` 且落入独立隔离 0-RTT 去重池（TTL `120s`），杜绝匿名首包洪泛挤占已登录 `lb:session:*` 内存。
- **轨道二 `2048` 位多流滑窗不变量**：`connEpochNonce.count == 16`；慢速并发 REST（`.rest`）与高频 WebSocket 双向帧（`.wsClientToServer` / `.wsServerToClient`，`L2EnvelopeMetadata.method` 恒为 `"WS"`）各自独享 `2048` 位滑动窗口，新连接或 `lbw` CLI `< 300ms` 双活接管生成新 `connEpochNonce` 即开启新窗口，彻底根除流间争抢与进程崩溃回退 `403` 死锁。
- **轨道三零缓冲与零归属日志不变量**：`.lbvault` 流校验仅在回压流上逐帧检查首片前 `39B` `"LBVE"` 头、`4B frameLen` 与 `X-LB-Chunk-SHA384`，严禁整包聚合 `2GiB` 文件进堆内存；`PERSONAL / IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT` 数据面访问日志 **0 `user_id` 落盘**。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：每次请求解封出的瞬时明文 `SecureBuffer`、响应明文缓冲及签发/核验票据时借用的 HMAC 派生子密钥，均在当前请求栈帧 `defer` 内立即 `zeroizeNow()`。
- **测试注入边界**：注入内存版 `ReplayWindowChecking` 与虚拟时钟 `() -> Int64`，单测覆盖 ① 非白名单路由走 0-RTT 100% 抛 `.routeNotAllowedForZeroRTT`；② `2048` 窗口内跨 `REST` 与 `"WS"` 并发乱序 2,000 包 0 误杀、滑出窗口或重放 100% 抛 `.replayDetected`；③ URL Query 夹带票据、过期 `> 300s` 票据与跨 `storageBlobUUID` 篡改 `objectProofHMAC` 100% 拦截。
