# `03-RealIPAndRateLimiter` · Docker 专网真实 IP 收敛与防爆破限流契约

## 对应未来源码文件（`Sources/ServerCryptoGateway/Perimeter/`）
- `TrustedProxyCIDRSet.swift` — 受信任反向代理网段判定器（默认锁定 `127.0.0.1/32`、`::1/128` 与 `172.29.0.0/24`）
- `RealIPGuardMiddleware.swift` — 防伪造 `X-Forwarded-For` / `X-Real-IP` 剥离收敛中间件
- `SlidingWindowRateLimiter.swift` — `300s` 窗口连续 `5` 次失败锁定 `180s` 限流器

## Swift 6 公开接口契约
```swift
public enum RateLimitScope: String, Sendable {
    case inviteVerify = "invite_verify"
    case passkeyAuth = "passkey_auth"
    case pairingPoll = "pairing_poll"
    case driveShareCode = "drive_share_code"
}

public protocol PerimeterRateLimiting: Sendable {
    func checkAllowed(scope: RateLimitScope, clientIP: String, targetKey: String) async throws -> Bool
    func recordFailure(scope: RateLimitScope, clientIP: String, targetKey: String) async throws
    func clearFailuresOnSuccess(scope: RateLimitScope, clientIP: String, targetKey: String) async throws
}
```

## 前置条件与安全不变量
- **防伪造 IP 不变量**：当 TCP 直连对端 IP 不属于 `TrustedProxyCIDRSet` 时，强制忽略一切 `X-Forwarded-*` 请求头并直接采用 socket 对端 IP，防止外部伪造内网 IP 绕过考勤白名单或限流桶。
- **双模一致性不变量**：生产模式基于 Redis Lua 原子计数，单机模式基于固定上限 `4096` 桶 LRU Actor（防恶意随机 IP 撑爆内存）。

## 零明文清零责任与可测试注入点
- **脱敏要求**：限流键对 `targetKey`（账号名或分享口令）统一做 `HMAC-SHA384` 截断哈希，不在 Redis 或内存中留存明文口令试错记录。
- **测试注入边界**：注入伪造 `X-Forwarded-For: 10.0.0.1` 的非信任来源请求，验证解析出的 `clientIP` 100% 保持外部直连 IP 且第 6 次失败精准返回 `429 Too Many Requests`。
