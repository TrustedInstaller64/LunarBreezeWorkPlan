# `LunarBreezeDesignSystem` · Package 清单与边界规范

- **层级**：`L2 · Apple 原生视觉与安全渲染组件层`
- **单一职责**：Liquid Glass 液态光学材质、6 套光学强调色令牌、统一 L3 业务模块接入协议 `FeatureModuleContract`、**`CoreText` `< 0.5ms` 光栅化即焚视图**、系统级防截屏/防回读合成表面修饰器与纯内存密文媒体预览组件。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeMediaVoice`（严禁依赖任何 L3 业务包）
- **视觉红线**：严禁工科监控后台风、死灰 `1px` 牢笼网格与廉价 Emoji 充当功能图标（统一用 SF Symbols）。

## 本包内分模块契约文件
1. `01-OpticalTokensAndModuleShell-Contract.md` — 光学色令牌、Liquid Glass 容器与 `FeatureModuleContract`
2. `02-RasterizeAndZeroize-Contract.md` — `CoreText` 光栅化即焚视图与 30s 自动清空剪贴板
3. `03-ScreenCaptureAndPrivacy-Contract.md` — 防回读窗口表面、失焦毛玻璃锁屏与按住显影
4. `04-EncryptedMediaViews-Contract.md` — 纯内存密文图片、音视频与 PDF 预览组件
