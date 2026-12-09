# `01-OpticalTokensAndModuleShell` · 光学令牌与统一模块路由契约

## 对应未来源码文件（`Sources/LunarBreezeDesignSystem/Tokens/` & `Materials/`）
- `OpticalColorTokens.swift` — 6 套精选光学强调色与深浅双模暗阶令牌（兼容企业换标主色）
- `TypographyScale.swift`、`SpacingMetrics.swift`
- `LiquidGlassSurface.swift` — macOS 27 / iOS 27 原生 `.glassEffect()` 跨端封装
- `AdaptiveSplitShell.swift` — macOS/iPadOS 三栏 `NavigationSplitView` + iOS 底部 `TabView` 骨架
- `FeatureModuleContract.swift` — 全部 12 个 L3 独立业务 Package 必须实现的唯一对外入口协议

## Swift 6 公开接口契约
```swift
public enum OpticalAccentPreset: String, CaseIterable, Sendable, Codable {
    case skyAzure = "0071E3", cyanGlass, pineEmerald, warmAmber, twilightViolet, sakuraCrimson
}

/// 全部 12 个 L3 独立业务包通过本协议注册到薄壳主工程，彼此严禁互相 import。
@MainActor
public protocol FeatureModuleContract: Sendable {
    associatedtype RootView: View
    var category: AppRoute.Category { get }
    var displayTitle: String { get }
    var symbolName: String { get } // SF Symbols 名称
    func makeRootView(
        for route: AppRoute,
        onNavigate: @escaping @MainActor (AppRoute) -> Void
    ) -> RootView
}
```
