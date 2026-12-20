# `04-EncryptedMediaViews` · 纯内存密文媒体预览与 `CGDataProvider` 零拷贝 PDF 渲染契约

## 对应未来源码文件（`Sources/LunarBreezeDesignSystem/MediaPreview/` & `Feedback/`）
- `EncryptedImageView.swift` — 内存 `.lbvault` 解密直转 `CGImage`（源字节即刻清零），离屏与零化信号立即释放位图
- `EncryptedVideoPlayerView.swift` — 绑定 `LunarBreezeMediaVoice` `lbvault://` `AVAssetResourceLoaderDelegate` 的纯内存流式音视频播放器
- `SecureBufferCGDataProvider.swift` — 基于 `CGDataProviderDirectCallbacks`（硬性置 `getBytePointer = nil`、仅开放受锁保护的 `getBytesAtPosition` 按页偏移拷贝，物理页释放延后至 `releaseInfo`）喂给 `CGPDFDocument` 的零 CoW 桥接器（**代码级明令禁止 `PDFDocument(data:)` CoW 堆拷贝**）
- `EncryptedPDFMemoryView.swift` — 驱动 `CGPDFDocument` + `SecureBufferCGDataProvider` 按当前可视页按需光栅化渲染的零落盘 PDF 阅读器
- `EmptyStateCard.swift`、`ErrorBannerView.swift`、`ShimmerSkeletonView.swift` — 统一光学反馈与骨架屏组件

## Swift 6 公开接口契约
```swift
@MainActor
public struct EncryptedImageView: View {
    public init(
        storageBlobUUID: UUID,
        zeroizeGenerationToken: UInt64,
        loader: @escaping @Sendable () async throws -> CGImage
    )
    public var body: some View { get }
}

@MainActor
public struct EncryptedVideoPlayerView: View {
    /// vaultStreamURL.scheme 必须恒等于 "lbvault"，严禁传入 file:// 明文临时路径。
    public init(vaultStreamURL: URL, zeroizeGenerationToken: UInt64)
    public var body: some View { get }
}

/// 纯内存零 CoW 堆拷贝 PDF 预览视图：
/// 明令禁止构造 Foundation Data 并调用 PDFKit PDFDocument(data:)（防 ARC 堆残留不可控 CoW 明文副本），
/// 100% 强制通过 CGDataProviderDirectCallbacks 直绑锁页 SecureBuffer 只读字节回调喂给 CGPDFDocument 渲染！
@MainActor
public struct EncryptedPDFMemoryView: View {
    public init(
        storageBlobUUID: UUID,
        zeroizeGenerationToken: UInt64,
        registerZeroizeHook: SynchronousZeroizeHookRegistrar,
        unregisterZeroizeHook: @escaping @Sendable (UUID) -> Void,
        loadIntoSecureBuffer: @escaping @Sendable () async throws -> SecureBuffer
    )
    public var body: some View { get }
}
```

## 前置条件与安全不变量
- **PDF 严禁 `PDFDocument(data:)` CoW 堆拷贝与防 `SIGSEGV` 页生命周期铁律**：`PDFKit.PDFDocument(data:)` 会在普通堆制造无法主动 `memset_s` 的 `NSData` CoW 副本；因此 `EncryptedPDFMemoryView` **硬禁 `PDFDocument(data:)` 路径**，必须使用 `CGDataProvider(directInfo:size:callbacks:)` 且强制设置 **`getBytePointer = nil`、仅提供 `getBytesAtPosition` 在互斥锁保护下按偏移拷贝当前可视页字节**——触发 `< 5ms` 抢占零化钩子时在锁内原地抹零底层 `SecureBuffer` 并置已零化标志（后续 `getBytesAtPosition` 安全返回 `0` 字节而非 `PROT_NONE` 裸指针），底层虚拟页解绑释放严格延后至 CoreGraphics `releaseInfo` 终结回调执行，彻底杜绝后台光栅化线程并发读引发 `SIGSEGV` / `EXC_BAD_ACCESS`。
- **`lbvault://` 纯自定义协议不变量**：`EncryptedVideoPlayerView` 初始化时强校验 `vaultStreamURL.scheme == "lbvault"`，任何 `file://` 或 `http://` URL 立即拒绝渲染并显示安全阻断占位。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`EncryptedPDFMemoryView` 关闭、`onDisappear` 或触发抢占式零化钩子（`< 5ms`）时，立即在 `SecureBufferCGDataProvider` 的 `Mutex` 锁内同步调用 `SecureBuffer.zeroizeNow()` 原地擦除明文字节并置 `isZeroized = true`、清空当前页位图纹理并释放视图侧 `CGPDFDocument` 句柄（底层已清零的虚拟页空壳延后至 CoreGraphics `releaseInfo` 终结回调安全解绑）；`EncryptedImageView` 与 `EncryptedVideoPlayerView` 在 `zeroizeGenerationToken` 变更时立即销毁 `CGImage` 并停止 `AVPlayer` 撤销流会话。
- **离线单元测试注入边界**：`EncryptedMediaViewsTests` 在内存中生成含特定 ASCII 水印特征串的测试 PDF 字节装入 `SecureBuffer` 交由 `SecureBufferCGDataProvider` 打开渲染第 1 页，随后触发锁屏零化回调，扫描测试缓冲物理页断言特征串 100% 归零且全程 `0` `NSData` 堆拷贝、非 `lbvault://` 视频 URL 100% 拦截。
