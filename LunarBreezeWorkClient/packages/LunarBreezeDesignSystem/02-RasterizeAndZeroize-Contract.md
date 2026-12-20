# `02-RasterizeAndZeroize` · 分层防明文文本渲染（`< 0.5ms` 光栅化即焚 & 无 `String` 堆 `CoreText` 表面）与 `30s` 受控剪贴板契约

## 对应未来源码文件（`Sources/LunarBreezeDesignSystem/SecurityRendering/`）
- `CoreTextBubbleRasterizer.swift` — 锁页 UTF-16 解码 + `CFStringCreateWithCharactersNoCopy(secureZeroizingCFAllocator, ..., kCFAllocatorNull)` 真正零普通堆拷贝（根除 Darwin `CFStringCreateWithBytesNoCopy` 遇非 ASCII 中文静默退化普通 `malloc` 堆缺陷）`< 0.5ms` 位图光栅化器
- `RasterizeAndZeroizeTextView.swift` — 专用于**独立临时无痕会话与高敏凭据卡片**的 `< 0.5ms` 光栅化即焚气泡视图（永不留存 UTF-8 字节、禁划词复制）
- `SecureCoreTextSurfaceView.swift` — 专用于**普通持久办公会话**的无 Swift `String` / `NSString` 堆驻留 `CoreText` 防截屏直接借用排版视图（支持流畅划词、复制强制走 `30s` 自动清空剪贴板、锁屏 `< 5ms` 同步抹零）
- `AutoExpiringClipboard.swift` — 受控瞬时剪贴板控制器（仅本地不跨设备接力 + `30s` 定时校验哈希自动抹除）

## Swift 6 公开接口契约
```swift
public struct RasterizationStyle: Sendable, Equatable {
    public let fontSizePt: CGFloat
    public let maxWidthPt: CGFloat
    public let displayScale: CGFloat
    public let isDarkAppearance: Bool
    public init(fontSizePt: CGFloat, maxWidthPt: CGFloat, displayScale: CGFloat, isDarkAppearance: Bool)
}

public typealias SynchronousZeroizeHookRegistrar = @Sendable (
    _ hook: @escaping @Sendable () -> Void
) -> UUID

/// 【分层渲染档位 A · 独立临时无痕会话与高敏凭据卡片强制专用】
/// 接收瞬时解密回调：在 < 0.5ms 内绘制为单气泡 CGImage 后立即 zeroizeNow() 销毁 SecureBuffer，内存 0 UTF-8 字节驻留且硬禁划词复制。
@MainActor
public struct RasterizeAndZeroizeTextView: View {
    public init(
        sliceID: UUID,
        style: RasterizationStyle,
        zeroizeGenerationToken: UInt64,
        decryptIntoBuffer: @escaping @Sendable () throws(CryptoError) -> SecureBuffer
    )
    public var body: some View { get }
}

/// 【分层渲染档位 B · 普通持久办公会话专用】
/// 直接借用锁页 SecureBuffer 经 CoreText 无拷贝排版渲染（全程 0 Swift String / NSString 进入 ARC 普通堆），
/// 内置防截屏表面保护，支持流畅鼠标/触控划词选区；触发复制时严禁直写系统裸剪贴板，100% 强制路由至 30s AutoExpiringClipboardControlling，并在锁屏 < 5ms 同步抹零！
@MainActor
public struct SecureCoreTextSurfaceView: View {
    public init(
        sliceID: UUID,
        style: RasterizationStyle,
        zeroizeGenerationToken: UInt64,
        clipboard: any AutoExpiringClipboardControlling,
        registerZeroizeHook: SynchronousZeroizeHookRegistrar,
        unregisterZeroizeHook: @escaping @Sendable (UUID) -> Void,
        decryptIntoBuffer: @escaping @Sendable () throws(CryptoError) -> SecureBuffer
    )
    public var body: some View { get }
}

@MainActor
public protocol AutoExpiringClipboardControlling: Sendable {
    /// 将借用的 SecureBuffer（或划词子区间）写入系统剪贴板：
    /// 强制附加 localOnly / org.nspasteboard.TransientType（阻断 Universal Clipboard 跨端泄露与剪贴板历史软件抓取），并在默认 30s 后比对 changeCount 自动清空。
    func copyTransiently(_ secret: borrowing SecureBuffer, expireAfter seconds: TimeInterval)
    func purgeImmediately()
}
```

## 前置条件与安全不变量
- **分层渲染边界与零 `String` 堆铁律**：
  1. 凡 `isTemporarySession == true`（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）消息、24 词恢复码及一次性恢复口令卡片，**100% 强制使用 `RasterizeAndZeroizeTextView`**，光栅化总耗时 `< 0.5ms`，严禁降级为可划词文本视图；
  2. 普通持久会话（`DIRECT / GROUP`）使用 `SecureCoreTextSurfaceView`，其内部由 `Synchronization.Mutex<SecureBuffer?>` 串行化主线程 `CTFrameDraw` 瞬时借用与跨线程抢占零化钩子，在锁页 `SecureBuffer` 内瞬时解码 UTF-16 调用 `CFStringCreateWithCharactersNoCopy(secureZeroizingCFAllocator, ..., kCFAllocatorNull)` 构造 `CTFramesetter`（**严禁以默认分配器 + UTF-8 直调 `CFStringCreateWithBytesNoCopy` 或 `String(decoding:as:)`，彻底杜绝中文/Emoji 在普通 `malloc` 堆残留明文**）。
- **受控 `30s` 剪贴板防外泄不变量**：`SecureCoreTextSurfaceView` 拦截 `⌘C` 与上下文复制菜单，仅将选区对应的 UTF-8 切片拷入瞬时 `SecureBuffer` 交由 `copyTransiently(..., expireAfter: 30)` 处理；锁屏、退登或进程退出（`.appTerminating`）触发时同步调用 `purgeImmediately()` 立即清空系统剪贴板。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`RasterizeAndZeroizeTextView` 在 `CGContext.makeImage()` 返回的同一栈帧 `defer` 内立即对 `SecureBuffer` 执行 `zeroizeNow()`，并在滚出可视区或 `zeroizeGenerationToken` 跳变时立即释放 `CGImage` 位图纹理；`SecureCoreTextSurfaceView` 通过 `registerZeroizeHook` 挂载至抢占式同步零化总线，锁屏 `< 5ms` 内原地抹零其持有的 `SecureBuffer` 并卸载 `CTFrame` 排版页。
- **离线单元测试注入边界**：`SecurityRenderingTests` 注入虚拟时钟剪贴板桩与抢占式零化触发器：① 断言 `RasterizeAndZeroizeTextView` 渲染完后 `SecureBuffer` 已归零且耗时 `< 0.5ms`；② 断言 `SecureCoreTextSurfaceView` 划词复制后满 `30s`（或锁屏信号到达瞬间）剪贴板 100% 自动清空，且锁屏钩子触发 `< 5ms` 内存页全归零。
