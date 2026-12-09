# `04-VaultLifecycleZeroizer` · 保险箱生命周期与 `< 5ms` 零化契约

## 对应未来源码文件（`Sources/LunarBreezeVault/Lifecycle/`）
- `VaultLifecycleControlling.swift` — 生命周期总控协议与零化原因枚举
- `VaultLifecycleController.swift` — 持有 `PrekeyShieldPage` 与会话密钥槽的独立 `actor`
- `SleepAndLockObserver.swift` — 监听 macOS `willSleepNotification` / 屏幕锁定 / Linux `systemd-logind PrepareForSleep` / 窗口失焦超时

## Swift 6 公开接口契约
```swift
public enum ZeroizationReason: String, Sendable {
    case systemWillSleep, screenLocked, windowIdleTimeout, userLogout, deviceRevoked, appTerminating
}

public enum VaultLockState: Sendable, Equatable {
    case blockedByDMA(DMABlockError)
    case locked
    case unlocked(tenantHash: String, userID: Int64)
}

public protocol VaultLifecycleControlling: Sendable {
    var currentState: VaultLockState { get async }
    var zeroizationEvents: AsyncStream<ZeroizationReason> { get }
    /// 前置条件：必须先通过 DMAProtectionChecking.verifyHardwareDMAIsolation()。
    func unlockVault(tenantHash: String, userID: Int64) async throws(VaultError)
    func withUnshieldedVaultKey<R: Sendable>(_ body: (borrowing SecureBuffer) throws -> R) async throws(VaultError) -> R
    /// 硬性 SLA：必须在 < 5ms 内同步清零 16KB 护盾页、会话密钥槽并向 UI/Storage 广播零化事件。
    func emergencyZeroize(reason: ZeroizationReason) async
}
```
