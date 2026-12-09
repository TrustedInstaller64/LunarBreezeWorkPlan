# `02-RasterizeAndZeroize` · `< 0.5ms` 光栅化即焚与受控剪贴板契约

## 对应未来源码文件（`Sources/LunarBreezeDesignSystem/SecurityRendering/`）
- `CoreTextBubbleRasterizer.swift` — `CFStringCreateWithBytesNoCopy(..., kCFAllocatorNull)` 零拷贝光栅化器
- `RasterizeAndZeroizeTextView.swift` — 永不在属性中持有明文 `String` 的高安全文本气泡视图
- `AutoExpiringClipboard.swift` — 受控复制按钮工具（写入系统剪贴板后 `30s` 自动校验并清空）

## Swift 6 公开接口契约
```swift
public struct RasterizationStyle: Sendable, Equatable {
    public let fontSizePt: CGFloat
    public let maxWidthPt: CGFloat
    public let displayScale: CGFloat
    public let isDarkAppearance: Bool
}

/// 接收瞬时解密回调：在 < 0.5ms 内绘制为 CGImage 后立即 wipe SecureBuffer，堆中 0 UTF-8 明文。
@MainActor
public struct RasterizeAndZeroizeTextView: View {
    public init(
        sliceID: UUID,
        style: RasterizationStyle,
        zeroizeTrigger: Int,
        decryptIntoBuffer: @escaping () throws -> SecureBuffer
    )
}

@MainActor
public protocol AutoExpiringClipboardControlling {
    /// 复制并标记 NSPasteboard/UIPasteboard 仅本地 + 30 秒后自动抹除。
    func copyTransiently(_ secret: borrowing SecureBuffer, expireAfter seconds: TimeInterval)
    func purgeImmediately()
}
```
