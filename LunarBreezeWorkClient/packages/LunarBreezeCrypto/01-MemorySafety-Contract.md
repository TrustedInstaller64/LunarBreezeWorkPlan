# `01-MemorySafety` · 安全内存页与密钥护盾接口契约

## 对应未来源码文件（`Sources/LunarBreezeCrypto/MemorySafety/`）
- `CryptoError.swift` — 密码学、安全内存、解压配额与棘轮窗口统一错误枚举
- `MemoryZeroizer.swift` — 不可被编译器优化消除的 `memset_s` / `explicit_bzero` 封装
- `LockedSlabArena.swift` — `<= 256B` 小密钥共享锁页 Slab 分配池（`16KB` 物理页切分 `64B` Canary 掩码槽位，消除 512 倍页放大）
- `SecureBuffer.swift` — `~Copyable` 安全内存缓冲（大块 `mmap + mlock` + 前后 `PROT_NONE` 哨兵页 + `Atomic<Int>` 活跃读者计数配合 `Synchronization.Mutex` 串行化 `0<->1` `mprotect` 边界防并发 `SIGSEGV`）
- `SecureKeyedBufferBatch.swift` — 标准线性键值非拷贝批容器（替代非法的 `[Key: SecureBuffer]` / `[SecureBuffer]`）
- `PrekeyShieldPage.swift` — OpenSSH 式 `16KB` 高熵内存密钥护盾页（支持 `nonisolated Mutex` 托管 `< 5ms` 抢占清零）
- `ProcessDumpGuard.swift` — 反调试与反 CoreDump 初始化（Darwin `PT_DENY_ATTACH` / `#if os(Linux)` `PR_SET_DUMPABLE=0` & `MADV_DONTDUMP`）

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
    case decompressionLimitExceeded(limitBytes: Int)
    case ratchetWindowExceeded(limit: Int)
    case generationTokenInvalidated
}

public enum MemoryZeroizer: Sendable {
    /// 强制以 volatile / Darwin memset_s / Linux explicit_bzero 抹除指定内存段。
    public static func wipe(_ buffer: UnsafeMutableRawBufferPointer)
}

/// 不可隐式拷贝的安全物理内存缓冲：<=256B 走 LockedSlabArena，>256B 走独立匿名锁页 + Atomic<Int> 读者计数。
public struct SecureBuffer: ~Copyable, @unchecked Sendable {
    public let count: Int
    public init(byteCount: Int) throws(CryptoError)
    public init(copyingAndWiping source: inout [UInt8]) throws(CryptoError)
    public init(copyingFrom rawBytes: UnsafeRawBufferPointer) throws(CryptoError)
    /// 并发安全只读借用：由轻量 Synchronization.Mutex 仅串行化 0->1（完成 mprotect(..., PROT_READ) 后放行所有并发读者）与 1->0（锁内复核计数仍为 0 才执行 mprotect(..., PROT_NONE)）边界转换，锁外多读者零阻塞并发，彻底根除系统调用窗口期并发借用 SIGSEGV。
    public func withUnsafeReadableBytes<R, E: Error>(
        _ body: (UnsafeRawBufferPointer) throws(E) -> R
    ) throws(E) -> R
    public mutating func withUnsafeMutableBytes<R, E: Error>(
        _ body: (UnsafeMutableRawBufferPointer) throws(E) -> R
    ) throws(E) -> R
    public consuming func zeroizeNow()
}

/// L0 标准线性键值非拷贝批容器：供多维表批量行解密、设置插槽密钥与批量列封装合法承载多个 ~Copyable SecureBuffer。
public struct SecureKeyedBufferBatch<Key: Hashable & Sendable>: ~Copyable, Sendable {
    public var count: Int { get }
    public init(capacity: Int = 16)
    public mutating func append(key: Key, value: consuming SecureBuffer)
    public func forEachBorrowing<E: Error>(
        _ body: (Key, borrowing SecureBuffer) throws(E) -> Void
    ) throws(E)
    public consuming func zeroizeAll()
}

/// OpenSSH 式 16KB 高熵护盾页：平时以密文槽封装活跃会话密钥，支持交由 nonisolated Mutex 控制块同步 <5ms 抢占抹零。
public struct PrekeyShieldPage: ~Copyable, @unchecked Sendable {
    public init() throws(CryptoError)
    public func shield(secret: borrowing SecureBuffer) throws(CryptoError) -> Data
    public func unshield(slot: Data) throws(CryptoError) -> SecureBuffer
    public mutating func zeroizeInPlaceSynchronously()
    public consuming func destroyShield()
}

public enum ProcessDumpGuard: Sendable {
    /// 进程启动第 0 步调用：Release 启用 PT_DENY_ATTACH，#if os(Linux) 设 PR_SET_DUMPABLE=0 & RLIMIT_CORE=0。
    public static func hardenCurrentProcess(isDebugBuild: Bool)
}
```

## 前置条件与安全不变量
- **前置条件**：`byteCount >= 0`（`0B` 空载荷采用零页句柄免系统调用）；未调用 `ProcessDumpGuard.hardenCurrentProcess` 前不得解封任何主密钥或会话密钥；`MADV_DONTDUMP` 必须置于 `#if os(Linux)` 条件编译块内确保 Darwin/Linux 双端零警告编译。
- **并发页保护与 Slab 配额不变量**：多个并发 Task 同时调用同一 `SecureBuffer.withUnsafeReadableBytes` 时，必须通过 `Synchronization.Mutex` 护航 `0 -> 1`（`mprotect(PROT_READ)` 系统调用返回后才允许后续 `1 -> 2` 读者触碰内存指针）与 `1 -> 0`（锁内复核 `activeReaderCount == 0` 时才执行 `mprotect(PROT_NONE)`，绝不在尚有活跃读者或新读者刚进入时降回 `PROT_NONE`）；`<= 256B` 小密钥分配于 `LockedSlabArena`（1000 把跳号棘轮键物理 wired 内存 `<= 64 KiB`，保障 iOS NSE `24 MiB` 与 Linux 容器配额）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`SecureBuffer` 的 `deinit` / `zeroizeNow()` 与 `SecureKeyedBufferBatch.deinit` / `zeroizeAll()` 必先执行 `MemoryZeroizer.wipe` 再归还 Slab 槽位或 `munlock + munmap`；`PrekeyShieldPage.zeroizeInPlaceSynchronously()` 耗时恒 `< 0.2ms`。
- **离线单元测试注入边界**：`SecureBufferConcurrencyTests` 必测 32 并发 Task 对同一 `SecureBuffer` 高频执行 10,000 次 `withUnsafeReadableBytes` **0 次 `SIGSEGV`**；`LockedSlabArenaTests` 必测连续分配 1,000 个 `32B` 密钥物理驻留增量 `< 128 KiB` 且释放后 Canary 完好、内存零残影。
