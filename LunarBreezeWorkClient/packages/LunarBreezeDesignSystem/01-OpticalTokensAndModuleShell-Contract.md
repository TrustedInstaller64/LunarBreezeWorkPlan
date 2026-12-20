# `01-OpticalTokensAndModuleShell` · 光学令牌与统一模块路由契约

## 对应未来源码文件（`Sources/LunarBreezeDesignSystem/Tokens/` & `Materials/`）
- `OpticalColorTokens.swift` — 消费 L0 `LunarBreezeModels.OpticalAccentPreset` 映射 6 套精选光学强调色与深浅双模暗阶 SwiftUI `Color` 令牌（L2 零跨网 `Codable` 重复定义）
- `TypographyScale.swift`、`SpacingMetrics.swift` — Apple Human Interface Guidelines 动态字阶与 `4pt/8pt` 呼吸栅格度量
- `LiquidGlassSurface.swift` — macOS 27 / iOS 27 原生 `.glassEffect()` 液态光学材质跨端修饰器
- `AdaptiveSplitShell.swift` — macOS / iPadOS 三栏 `NavigationSplitView` + iOS 底部浮动胶囊 `TabView` 自适应骨架
- `FeatureModuleContract.swift` — 全部 12 个 L3 独立业务 Package 必须实现的唯一对外入口协议

## Swift 6 公开接口契约
```swift
// 注：OpticalAccentPreset 枚举已下沉并唯一归口于 L0 LunarBreezeModels（04-WikiDriveAttendanceCRM-Contract.md），
// 本包直接 import LunarBreezeModels 消费该类型，确保 L2 100% 零跨网 Codable 类型定义！

@MainActor
public struct OpticalThemePalette: Sendable, Equatable {
    public let preset: OpticalAccentPreset
    public let primaryAccent: Color
    public let glassSpecularHighlight: Color
    public let subtleSurfaceTint: Color
    public init(preset: OpticalAccentPreset)
}

/// 全部 12 个 L3 独立业务包通过本协议注册到薄壳主工程，彼此严禁互相 import。
@MainActor
public protocol FeatureModuleContract: Sendable {
    associatedtype RootView: View
    var category: AppRoute.Category { get }
    var displayTitle: String { get }
    var symbolName: String { get } // SF Symbols 官方图标名（硬禁使用 Emoji 替代功能图标）
    func makeRootView(
        for route: AppRoute,
        onNavigate: @escaping @MainActor (AppRoute) -> Void
    ) -> RootView
}
```

## 前置条件与安全不变量
- **L2 零跨网 `Codable` 与 L3 零横向依赖不变量**：`LunarBreezeDesignSystem` 严禁定义任何 `Codable` DTO，企业换标强调色统一读取 `LunarBreezeModels.OpticalAccentPreset`；全部 L3 模块跨业务跳转（包括点击聊天 `DRIVE_PR_CARD` 跳转 `AppRoute.drivePullRequest(prID:)`）统一通过 `onNavigate` 冒泡给薄壳主工程路由，严禁 L3 包间横向 `import`。
- **光学无障碍对比度与去粗框不变量**：`OpticalThemePalette` 在浅色与深色外观下正文对比度恒满足 WCAG AA（`>= 4.5:1`），开启系统「降低透明度（Reduce Transparency）」时 `.glassEffect()` 自动平滑降级为高对比微磨砂实底色，严禁绘制死灰 `1px` 封闭表格牢笼。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`AdaptiveSplitShell` 与各模块 `RootView` 仅持有 `AppRoute` 枚举（仅含 `Int64` ID 或脱敏路由键，严禁在 `AppRoute` 关联值中夹带解密后的聊天明文或密钥片段）；收到全局锁屏零化世代变更时立即卸载当前详情子视图树。
- **离线单元测试注入边界**：`OpticalTokensAndShellTests` 遍历 L0 `OpticalAccentPreset.allCases` 验证 6 套色板明暗双模映射非空且 `symbolName` 非空 ASCII SF Symbol 标识符，并通过 Mock `FeatureModuleContract` 验证 12 类 `AppRoute.Category` 路由分发零耦合闭环。
