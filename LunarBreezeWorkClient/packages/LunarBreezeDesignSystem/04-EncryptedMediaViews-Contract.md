# `04-EncryptedMediaViews` · 纯内存密文媒体预览与反馈组件契约

## 对应未来源码文件（`Sources/LunarBreezeDesignSystem/MediaPreview/` & `Feedback/`）
- `EncryptedImageView.swift` — 内存 `.lbvault` 解密直转 `CGImage`，离屏与零化信号立即释放
- `EncryptedVideoPlayerView.swift` — 绑定 `lbvault://` `AVAssetResourceLoaderDelegate` 的流式播放器
- `EncryptedPDFMemoryView.swift` — 基于内存字节流 `PDFDocument(data:)` 的零落盘阅读器
- `EmptyStateCard.swift`、`ErrorBannerView.swift`、`ShimmerSkeletonView.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public struct EncryptedImageView: View {
    public init(fileUUID: UUID, zeroizeEpoch: Int, loader: @escaping @Sendable () async throws -> CGImage)
}

@MainActor
public struct EncryptedVideoPlayerView: View {
    public init(vaultStreamURL: URL, zeroizeEpoch: Int) // scheme 必须为 "lbvault"
}

@MainActor
public struct EncryptedPDFMemoryView: View {
    public init(fileUUID: UUID, zeroizeEpoch: Int, loadBytes: @escaping @Sendable () async throws -> SecureBuffer)
}
```
