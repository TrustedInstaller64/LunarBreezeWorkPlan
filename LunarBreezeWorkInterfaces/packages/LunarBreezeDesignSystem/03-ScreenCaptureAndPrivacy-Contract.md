# `03-ScreenCaptureAndPrivacy` · 防截屏合成表面与 `< 5ms` 隐私遮罩契约

## 对应未来源码文件（`Sources/LunarBreezeDesignSystem/SecurityRendering/`）
- `ScreenCaptureShield.swift` — `#if os(macOS)` `NSWindow.sharingType = .none` / `#elseif os(iOS) || os(visionOS)` 安全防回读合成图层宿主修饰器
- `PrivacyBlurLockOverlay.swift` — 合盖/锁屏/`willResignActive`/`protectedDataWillBecomeUnavailable` `< 5ms` 销毁子树纹理后覆盖的 Liquid Glass 隐私锁屏遮罩
- `SpotlightRevealContainer.swift` — 高敏会话与凭据卡片可选「鼠标悬停 / 手指按住单条显影、松手即隐」容器

## Swift 6 公开接口契约
```swift
@MainActor
public extension View {
    /// 启用操作系统窗口合成器级防截屏、防录屏、防屏幕共享与防后台 App Switcher 多任务快照回读保护。
    func screenCaptureProtected(_ enabled: Bool = true) -> some View

    /// 绑定保险箱锁态与抢占式零化世代号：一旦进入锁态，立即以不透明底层 + Liquid Glass 遮罩替换原内容子树（强制触发原敏感子视图卸载与纹理回收）。
    func privacyLockedOverlay(
        isLocked: Bool,
        zeroizeGenerationToken: UInt64,
        onRequestUnlock: @escaping @MainActor () -> Void
    ) -> some View
}

@MainActor
public struct SpotlightRevealContainer<Content: View>: View {
    public init(
        isEnabled: Bool,
        @ViewBuilder content: @escaping @MainActor (_ isRevealed: Bool) -> Content
    )
    public var body: some View { get }
}
```

## 前置条件与安全不变量
- **子树物理卸载而非透明隐藏不变量**：`privacyLockedOverlay` 在 `isLocked == true` 时**严禁仅在原视图上方叠加半透明 `ZStack` 毛玻璃**（否则底层视图层级与 GPU 纹理仍驻留显存）；必须从 SwiftUI View Tree 中条件移除原敏感子树并替换为纯静态锁屏占位层，确保底层 `RasterizeAndZeroizeTextView`、`SecureCoreTextSurfaceView` 与媒体位图纹理被立即析构回收。
- **全场景防快照回读不变量**：`screenCaptureProtected(true)` 默认在主窗口与所有独立弹窗挂载首帧即激活，配合 iOS `willResignActive` 瞬时遮罩，确保系统后台任务切换器（App Switcher）截获的缩略图 100% 不含任何聊天或文档画面。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`zeroizeGenerationToken` 递增或 `isLocked` 翻转为 `true` 的同一主线程渲染帧内卸载全部受保护子视图；`SpotlightRevealContainer` 在指针移出或手指抬起（`onEnded` / `onChanged(false)`）瞬间立即将 `isRevealed` 置回 `false` 触发内部光栅化纹理释放。
- **离线单元测试注入边界**：`ScreenCaptureAndPrivacyTests` 在内存宿主视图中验证 ① `isLocked` 切换为 `true` 时被包裹敏感子视图的 `onDisappear` / `deinit` 计数器 100% 立即触发（证明子树物理卸载而非视觉遮挡）；② `SpotlightRevealContainer` 手势取消或窗口失焦时立即回退隐藏态。
