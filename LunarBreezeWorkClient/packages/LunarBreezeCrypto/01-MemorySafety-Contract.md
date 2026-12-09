# `01-MemorySafety` · 安全内存页与密钥护盾接口契约

## 对应未来源码文件（`Sources/LunarBreezeCrypto/MemorySafety/`）
- `CryptoError.swift` — 密码学与安全内存统一错误枚举
- `MemoryZeroizer.swift` — 不可被编译器优化消除的 `memset_s` / `explicit_bzero` 封装
- `SecureBuffer.swift` — `~Copyable` 安全匿名页缓冲（`mmap` + 前后 `PROT_NONE` 哨兵页 + `mlock`）
- `PrekeyShieldPage.swift` — OpenSSH 式 `16KB` 高熵内存密钥护盾页
- `ProcessDumpGuard.swift` — 反调试与反 CoreDump 初始化（`PT_DENY_ATTACH` / `PR_SET_DUMPABLE=0` / `MADV_DONTDUMP`）

## Swift 6 公开接口契约
```swift
public enum CryptoError: Error, Sendable, Equatable {
    case memoryAllocationFailed(errno: Int32)
    case memoryLockFailed(errno: Int32)
    case invalidKeyLength(expected: Int, actual: Int)
    case invalidCiphertextFormat
    case authenticationTagMismatch
    case unsupportedCipherSuite(UInt8)
    case kemEncapsulationFailed
    case kemDecapsulationFailed
    case replayDetected(sequence: UInt64)
    case timestampOutOfWindow
}

public enum MemoryZeroizer {
    /// 强制以 volatile / memset_s / explicit_bzero 抹除指定内存段。
    public static func wipe(_ buffer: UnsafeMutableRawBufferPointer)
}

/// 不可隐式拷贝的安全物理内存页，杜绝 Swift String / Data CoW 堆残影。
public struct SecureBuffer: ~Copyable, @unchecked Sendable {
    public let count: Int
    public init(byteCount: Int) throws(CryptoError)
    public init(copyingAndWiping source: inout [UInt8]) throws(CryptoError)
    public func withUnsafeReadableBytes<R, E: Error>(
        _ body: (UnsafeRawBufferPointer) throws(E) -> R
    ) throws(E) -> R
    public mutating func withUnsafeMutableBytes<R, E: Error>(
        _ body: (UnsafeMutableRawBufferPointer) throws(E) -> R
    ) throws(E) -> R
    public consuming func zeroizeNow()
}

/// OpenSSH 式 16KB 高熵护盾页：平时以密文槽封装活跃会话密钥，用时微秒级解封。
public struct PrekeyShieldPage: ~Copyable, @unchecked Sendable {
    public init() throws(CryptoError)
    public func shield(secret: borrowing SecureBuffer) throws(CryptoError) -> Data
    public func unshield(slot: Data) throws(CryptoError) -> SecureBuffer
    public consuming func destroyShield()
}

public enum ProcessDumpGuard {
    /// 进程启动第 0 步调用：Release 启用 PT_DENY_ATTACH，Linux 设 PR_SET_DUMPABLE=0。
    public static func hardenCurrentProcess(isDebugBuild: Bool)
}
```

## 前置条件、不变量与测试契约
- **前置条件**：`byteCount > 0`；未初始化 `ProcessDumpGuard` 前不得解封会话密钥。
- **不变量**：闲置期 `SecureBuffer` 内核页表权限始终为 `PROT_NONE`；`deinit` 必先执行 `MemoryZeroizer.wipe` 再 `munlock` 与 `munmap`。
- **可测试性**：`SecureBufferTests` 校验写入 -> 保护 -> 只读解封 -> 显式 `zeroizeNow()` 后零残影；`PrekeyShieldPageTests` 验证销毁护盾后旧密文槽不可解。
