# `03-ScreenCaptureAndPrivacy` · 防截屏合成表面与隐私遮罩契约

## 对应未来源码文件（`Sources/LunarBreezeDesignSystem/SecurityRendering/`）
- `ScreenCaptureShield.swift` — macOS `NSWindow.sharingType = .none` / iOS 安全图层修饰器
- `PrivacyBlurLockOverlay.swift` — 合盖/锁屏/失焦 `< 5ms` 销毁纹理后显示的 Liquid Glass 锁屏层
- `SpotlightRevealContainer.swift` — 绝密会话可选「鼠标悬停 / 手指按住单条显影」容器

## Swift 6 公开接口契约
```swift
@MainActor
public extension View {
    /// 启用系统合成器级防截屏、防录屏与防后台多任务快照回读保护。
    func screenCaptureProtected(_ enabled: Bool = true) -> some View
    /// 当 VaultLifecycleController 广播零化事件时立即覆写毛玻璃遮罩并卸载子树纹理。
    func privacyLockedOverlay(isLocked: Bool, onRequestUnlock: @escaping () -> Void) -> some View
}

@MainActor
public struct SpotlightRevealContainer<Content: View>: View {
    public init(isEnabled: Bool, @ViewBuilder content: @escaping (_ isRevealed: Bool) -> Content)
}
```
