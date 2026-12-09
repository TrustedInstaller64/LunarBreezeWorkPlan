# `01-L2ThreeTrackGateway` · L2 三轨后量子网关与进程反转储契约

## 对应未来源码文件（`Sources/ServerCryptoGateway/L2Gateway/`）
- `ServerProcessHardener.swift` — 启动首步执行 `prctl(PR_SET_DUMPABLE, 0)`、`RLIMIT_CORE = 0` 与宿主 SEV-SNP/TDX 状态探测
- `L2ZeroRTTCodec.swift` — 未登录 0-RTT 后量子首包解封与客户端临时双公钥回包封装器
- `L2SessionBitmapVerifier.swift` — 64 位滑动窗口序号防重放位图与 `v1|sid|Method|Path|Seq|Ts` AAD 核验器
- `L2VaultStreamHeaderFilter.swift` — `Hummingbird 2` 原生 `AsyncSequence<ByteBuffer>` 零缓冲 `"LBVE"` `39B` 魔数头与块长度流式回压过滤器
- `L2PQCryptoMiddleware.swift` — 统一 `Hummingbird.RouterMiddleware`（泛型 `Context: LBGatewayRequestContext & Sendable`）三轨流量分发入口

## Swift 6 公开接口契约
```swift
public enum GatewaySecurityError: Error, Sendable, Equatable {
    case unencryptedTrafficRejected
    case timestampSkewExceeded(deltaMs: Int64)
    case replayDetected(identifier: String)
    case invalidVaultMagicHeader
    case invalidBlindStorageSignature
    case sessionRevokedOrTokenMismatch
}

public struct AuthenticatedGatewayContext: Sendable, Equatable {
    public let sessionID: String
    public let userID: Int64
    public let deviceID: Int64
    public let deviceUUID: UUID
    public let tokenVersion: Int32
}

public protocol ReplayWindowChecking: Sendable {
    func markZeroRTTRequestIfFresh(reqID: String, ttlSeconds: Int) async throws -> Bool
    func advanceSessionSequence(sessionID: String, sequence: UInt64) async throws -> AuthenticatedGatewayContext?
}

public actor ServerStaticPQKeyRing {
    public init(activeKeyVersion: String, activeKeyPair: consuming HybridKEMKeyPair)
    public func decapsulateZeroRTT(keyVersion: String, ciphertext: HybridKEMCiphertext) throws(GatewaySecurityError) -> SecureBuffer
    public func rotateActiveKey(newVersion: String, keyPair: consuming HybridKEMKeyPair)
}
```

## 前置条件与安全不变量
- **零明文旁路不变量**：除容器存活探针 `GET /api/health` 外，任何缺失 `X-LB-Env` 或 `X-LB-Blind-*` 合法头的请求必须在解包前立即以 `403 unencryptedTrafficRejected` 拒绝。
- **0-RTT 时间与幂等不变量**：强制校验 `|nowMs - tsMs| <= 60_000` 且 `markZeroRTTRequestIfFresh` 返回 `true`（TTL `120s`），重放包 100% 拒绝。
- **流式内存上限不变量**：轨道三 `.lbvault` 校验仅检查首块前 `39B` 帧头，严禁聚合完整 `4MB~2GB` 请求体进堆内存。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：每次请求解封出的瞬时请求明文 `SecureBuffer` 与响应明文缓冲在出站 `ByteBuffer` 写完 AEAD 密文后于 `defer` 块内立即 `zeroizeNow()`。
- **测试注入边界**：通过注入内存版 `ReplayWindowChecking` Mock 与固定时钟闭包 `() -> Int64`，离线验证乱序窗口（64 位内合法乱序放行、重复序号与滑出窗口旧序号 100% 阻断）。
