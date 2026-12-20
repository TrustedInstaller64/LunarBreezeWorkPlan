# `04-VaultLifecycleZeroizer` · 保险箱生命周期与抢占式 `< 5ms` 同步零化总线契约

## 对应未来源码文件（`Sources/LunarBreezeVault/Lifecycle/`）
- `VaultLifecycleControlling.swift` — 生命周期总控协议、`VaultZeroizeReason` 枚举与泛型 Typed Throws 错误封装
- `PreemptiveShieldControlBlock.swift` — 基于 `Synchronization.Mutex` 托管 `16KB PrekeyShieldPage`、原子世代号 `currentGenerationToken` 与同步零化钩子表的 `nonisolated` 控制块
- `VaultLifecycleController.swift` — 协调异步解锁状态与 `nonisolated` 抢占式同步零化总线的核心控制器
- `SleepAndLockObserver.swift` — 跨平台监听 macOS `willSleepNotification`/屏幕锁定、iOS `willResignActive`/`protectedDataWillBecomeUnavailable`、Linux `systemd-logind PrepareForSleep` 与窗口失焦超时

## Swift 6 公开接口契约
```swift
public enum VaultZeroizeReason: String, Sendable, CaseIterable {
    case systemWillSleep
    case screenLocked
    case willResignActive
    case protectedDataWillBecomeUnavailable
    case windowIdleTimeout
    case userLogout
    case deviceRevoked
    case appTerminating
}

public typealias ZeroizationReason = VaultZeroizeReason

public enum VaultLockState: Sendable, Equatable {
    case blockedByDMA(StartupSecurityBlockError)
    case locked
    case unlocked(tenantHash: String, userID: Int64)
}

/// 承载保险箱锁态错误与调用方泛型 Typed Throws 闭包错误 E 的零擦除联合错误。
public enum VaultScopedError<E: Error>: Error, Sendable {
    case vault(VaultError)
    case operation(E)
}

public protocol VaultLifecycleControlling: Sendable {
    /// 原子单调递增的零化世代号（每次触发抢占式清零立即 +1；供 .part 流式导出等后台任务在原子提交前 O(1) 同步复核）。
    nonisolated var currentGenerationToken: UInt64 { get }

    var currentState: VaultLockState { get async }
    var zeroizationEvents: AsyncStream<VaultZeroizeReason> { get }

    /// 注册同步抢占零化回调（如 ProtectedMemorySearchIndex 内存词典与 SecureCoreTextSurfaceView 排版页）：
    /// 回调内严禁等待异步 Actor 或执行磁盘/网络阻塞 I/O，仅允许执行微秒级原地内存抹零。
    nonisolated func registerSynchronousZeroizeHook(
        _ hook: @escaping @Sendable (_ reason: VaultZeroizeReason, _ newGenerationToken: UInt64) -> Void
    ) -> UUID

    nonisolated func unregisterSynchronousZeroizeHook(_ hookID: UUID)

    /// 前置条件：必须已通过 DMAAndFullDiskEncryptionChecking.verifyHardwareDMAAndFullDiskEncryption()。
    func unlockVault(tenantHash: String, userID: Int64) async throws(VaultError)

    /// 瞬时解封借用主密钥（泛型作用域错误通道）：闭包显式约束 @Sendable 与泛型 Typed Throws throws(E)，借用结束同一栈帧立即抹零临时明文缓冲。
    /// 注：与扩展便捷方法 withUnshieldedVaultKey 显式语义分名，彻底消除 Swift 6.4 CSRanking 协议主要求对同名扩展重载的静态遮蔽！
    func withScopedUnshieldedVaultKey<R: Sendable, E: Error>(
        _ body: @Sendable (borrowing SecureBuffer) throws(E) -> R
    ) async throws(VaultScopedError<E>) -> R

    /// 抢占式同步零化硬 SLA（< 5ms）：
    /// 绕过 Actor 串行邮箱队列，直接锁定 Mutex 控制块原地执行 PrekeyShieldPage.zeroizeInPlaceSynchronously()、
    /// 同步触发全部已注册抢占式钩子并原子递增返回最新 currentGenerationToken！
    @discardableResult
    nonisolated func emergencyZeroizeSynchronously(reason: VaultZeroizeReason) -> UInt64
}

extension VaultLifecycleControlling {
    /// 当闭包本身抛出 VaultError（或不抛错）时的折叠便捷入口：显式委托 withScopedUnshieldedVaultKey 并穷尽折叠为 throws(VaultError)，零死重载、零递归。
    public func withUnshieldedVaultKey<R: Sendable>(
        _ body: @Sendable (borrowing SecureBuffer) throws(VaultError) -> R
    ) async throws(VaultError) -> R {
        do throws(VaultScopedError<VaultError>) {
            return try await self.withScopedUnshieldedVaultKey(body)
        } catch {
            switch error {
            case .vault(let err), .operation(let err):
                throw err
            }
        }
    }
}
```

## 前置条件与安全不变量
- **绕过 Actor 邮箱抢占式 `< 5ms` 零化不变量**：`PrekeyShieldPage` 绝不锁死在繁忙后台 `actor` 串行队列之后；当系统发出 `willSleepNotification`、`willResignActive` 或 `protectedDataWillBecomeUnavailable` 时，系统通知线程直接同步调用 `emergencyZeroizeSynchronously(reason:)`，即使后台 `actor` 正在处理重型批量同步，护盾页与全部已注册内存索引词典仍保证在 `< 5ms` 内 100% 物理归零。
- **世代号单调不可逆不变量**：`currentGenerationToken` 初始非零，每次 `emergencyZeroizeSynchronously` 严格原子 `+1` 且永不回绕复用；在 `withUnshieldedVaultKey` 借用期间若检测到世代号突变或锁态切换，输出立即失效。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`withUnshieldedVaultKey` 从 `PrekeyShieldPage.unshield` 取出的瞬时 `SecureBuffer` 在 `body` 返回或抛错后的 `defer` 内立即 `zeroizeNow()`；`emergencyZeroizeSynchronously` 原地擦除 `16KB` 护盾页与所有会话密钥槽。
- **离线单元测试注入边界**：`VaultLifecyclePreemptionTests` 必测在后台人为塞入耗时 `500ms` 的慢任务占满工作队列时，并发从外部线程调用 `emergencyZeroizeSynchronously(reason: .protectedDataWillBecomeUnavailable)`，高精度计时器断言返回耗时 `< 5ms`、`currentGenerationToken` 立即递增 `+1` 且后续 `unshield` 100% 失败。
