# `03-RealIPAndRateLimiter` · Docker 专网真实 IP 收敛与解密前后双级防爆破限流契约

## 对应未来源码文件（`Sources/ServerCryptoGateway/Perimeter/`）
- `TrustedProxyCIDRSet.swift` — 受信任反向代理网段判定器（默认锁定 `127.0.0.1/32`、`::1/128` 与 Docker 专网 `172.29.0.0/24`）
- `RealIPGuardMiddleware.swift` — 防伪造 `X-Forwarded-For` / `X-Real-IP` 剥离收敛中间件（位于中间件管线第 1 道）
- `CoarseIPRateLimitMiddleware.swift` — **L2 解密前粗粒度源 IP 速率漏斗**（位于管线第 2 道，防匿名 `ML-KEM-1024` 解封装算力洪泛 DoS，高容量阈值绝不因单人输错码误封企业共享 NAT）
- `FineTargetRateLimiter.swift` — **L2 解密后细粒度 `(RealIP, targetKey)` 限流器**（位于管线第 4 道：口令/凭证类 `300s/5次失败锁180s` + 公开表单与 CRM 盲索引查重 `20 req/min` 速率桶）

## Swift 6 公开接口契约
```swift
/// 第一级（L2 解密前）：按网络协议轨道划分的粗粒度源 IP 算力保护漏斗分类。
public enum CoarseTrafficBucket: String, Sendable, CaseIterable {
    case zeroRTTPQHandshake = "coarse_pq0rtt_ip"     // 保护 ML-KEM-1024 + X25519 解封装 CPU 预算
    case sessionControlPlane = "coarse_session_ip"   // 保护会话 AEAD 网关带宽
    case vaultStreamDataPlane = "coarse_stream_ip"   // 保护轨道三流式连接并发漏斗
}

/// 第二级（L2 解密后）：拿到真实业务目标键（username / inviteHash / pairingCode / shareToken / tableID）后的细粒度限流策略域。
public enum FineRateLimitScope: String, Sendable, CaseIterable {
    // 认证与提取码防爆破组：300s 滑动窗口连续 5 次失败锁定该 (RealIP, targetKey) 180s
    case inviteActivation = "fine_invite_activate"
    case passkeyAuth = "fine_passkey_auth"
    case coldRecoveryRebind = "fine_cold_recovery"
    case pairingConsume = "fine_pairing_consume"
    case driveShareAccessCode = "fine_drive_share_code"

    // 高频枚举防刷组：固定 20 req/min 滑动速率桶（无需等待失败即按请求频次硬限流）
    case publicBitableFormSubmit = "fine_public_form_20rpm"
    case crmDuplicateCheck = "fine_crm_dup_check_20rpm"

    public var isFixedTwentyPerMinuteQuota: Bool {
        self == .publicBitableFormSubmit || self == .crmDuplicateCheck
    }
}

/// 解密前粗粒度源 IP 速率漏斗协议（挂载于 L2PQCryptoMiddleware 之前）。
public protocol CoarseIPRateLimiting: Sendable {
    func allowIncomingPacket(
        bucket: CoarseTrafficBucket,
        clientIP: String
    ) async throws -> Bool
}

/// 解密后细粒度 `(RealIP, targetKey)` 防爆破与业务防刷限流协议（挂载于 L2PQCryptoMiddleware 解封之后）。
public protocol FineTargetRateLimiting: Sendable {
    static var failureWindowSeconds: Int { get }       // 300
    static var maxConsecutiveFailures: Int { get }     // 5
    static var lockoutDurationSeconds: Int { get }     // 180
    static var quotaRequestsPerMinute: Int { get }     // 20

    /// 检查 `(scope, clientIP, HMAC(targetKey))` 当前是否放行；对 publicBitableFormSubmit 与 crmDuplicateCheck 直接原子扣减 20 req/min 配额。
    func checkAllowed(
        scope: FineRateLimitScope,
        clientIP: String,
        targetKey: String
    ) async throws -> Bool

    /// 认证/邀请码/恢复码/配对码/分享提取码核验失败时递增 `(clientIP, HMAC(targetKey))` 失败计数，满 5 次置位 180s 锁定键。
    func recordFailure(
        scope: FineRateLimitScope,
        clientIP: String,
        targetKey: String
    ) async throws

    /// 认证成功后立即清除该 `(clientIP, HMAC(targetKey))` 累积失败计数。
    func clearFailuresOnSuccess(
        scope: FineRateLimitScope,
        clientIP: String,
        targetKey: String
    ) async throws
}
```

## 前置条件与安全不变量
- **防伪造 IP 收敛不变量**：当 TCP 直连对端 IP 不属于 `TrustedProxyCIDRSet` 时，`RealIPGuardMiddleware` 强制剥离并忽略一切外部传入的 `X-Forwarded-*` / `X-Real-IP` 头，直接采用 Socket 对端真实 IP，阻断伪造内网 IP 绕过限流、`/metrics` 门禁或考勤 IP 白名单。
- **企业共享 NAT 零连坐不变量**：`CoarseIPRateLimiting` 仅拦截百倍级算力洪泛（如单出口每秒数百次匿名 PQ 握手），而 `300s / 5 次失败锁 180s` 严格下沉至 L2 解密后的 `FineTargetRateLimiting (RealIP, HMAC(targetKey))`，确保整栋办公大楼共用同一企业 NAT 公网 IP 时，1 名员工输错邀请码或分享提取码 **0% 影响同楼其余同事正常登录办公**。
- **公开表单与 CRM 防枚举硬限额不变量**：`publicBitableFormSubmit`（按 `(RealIP, tableID)`）与 `crmDuplicateCheck`（按 `(RealIP, callerUserID)`）严格执行 `20 req/min` 速率桶，超限统一返回 HTTP `429`（`DomainErrorCode.rateLimited`），封死借助盲索引批量撞库枚举全公司客户手机号的侧信道。
- **双模存储上限不变量**：生产模式走 Redis Lua 原子脚本（`lb:ratelimit:{tier}:{scope}:{key}`）；`--env standalone` 单机模式走固定容量上限 `8192` 桶的 LRU Actor，杜绝随机源 IP 内存耗尽。

## 零明文清零责任与可测试注入点
- **脱敏要求**：`FineTargetRateLimiting` 对传入的 `targetKey`（用户名、邀请码哈希前缀、分享 token 等）统一使用进程随机种子做 `HMAC-SHA384` 截断摘要后再拼装 Redis/内存键，绝不在缓存或日志中留存明文口令试错痕迹。
- **测试注入边界**：注入虚拟时钟闭包，单测验证 ① 同一企业 NAT IP 下用户 A 连续 5 次输错码被锁 `180s`（第 6 次返 `429`），同一时刻同 IP 用户 B 首次激活 100% 正常通过；② CRM 脱敏查重连续调用第 21 次在同一分钟内精准触发 `false`（`429`）；③ 非信任网段伪造 `X-Forwarded-For: 127.0.0.1` 100% 失效。
