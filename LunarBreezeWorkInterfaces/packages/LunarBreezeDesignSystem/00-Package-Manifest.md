# `LunarBreezeDesignSystem` · Package 清单与边界规范

- **层级**：`L2 · Apple 原生视觉与安全渲染组件层`
- **单一职责**：Liquid Glass 液态光学材质、消费 L0 `LunarBreezeModels.OpticalAccentPreset` 的 6 套光学强调色令牌（L2 零跨网 `Codable` 定义）、统一 L3 业务模块接入协议 `FeatureModuleContract`、**分层防明文文本渲染视图（独立临时无痕会话与高敏凭据卡片 100% 强制 `< 0.5ms` `RasterizeAndZeroizeTextView` 光栅化即焚；普通持久办公会话采用无 `String` 堆驻留的 `SecureCoreTextSurfaceView` + `30s` 自动清空剪贴板 + 锁屏 `< 5ms` 同步抹零）**、系统级防截屏/防回读合成表面修饰器，以及基于 `CGDataProvider` 直绑 `SecureBuffer`（硬禁 `PDFDocument(data:)` CoW 堆拷贝）的纯内存密文媒体预览组件。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeMediaVoice`（严禁依赖任何 L3 业务包，严禁在本包定义任何跨网 `Codable` DTO）
- **视觉红线**：严禁工科监控后台风、死灰 `1px` 牢笼网格与廉价 Emoji 充当功能图标（统一用 SF Symbols）。

## 本包内分模块契约文件
1. `01-OpticalTokensAndModuleShell-Contract.md` — 光学色令牌（引用 L0 `OpticalAccentPreset`）、Liquid Glass 容器与 `FeatureModuleContract`
2. `02-RasterizeAndZeroize-Contract.md` — 分层安全渲染（临时会话 `< 0.5ms` 光栅化即焚 + 持久会话无 `String` 堆 `SecureCoreTextSurfaceView`）与 `30s` 自动清空剪贴板
3. `03-ScreenCaptureAndPrivacy-Contract.md` — 防回读窗口表面、失焦毛玻璃锁屏与按住显影
4. `04-EncryptedMediaViews-Contract.md` — 纯内存密文图片、`lbvault://` 音视频与 `CGDataProvider` 直绑 `SecureBuffer` 的 PDF 预览组件
