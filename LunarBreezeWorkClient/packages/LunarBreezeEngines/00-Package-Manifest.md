# `LunarBreezeEngines` · Package 清单与边界规范

- **层级**：`L0 · 跨平台零 UI 核心层`（Apple 客户端、Linux Server 与 Linux `lbw` 共享）
- **单一职责**：承载无副作用、纯计算型的三大领域解析/编解码引擎——22 函数多维表 AST 公式引擎、`WikiBlock` 双向无损文档转换器、以及零重依赖纯 Swift OOXML `.xlsx` / `.csv` 读写器。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Shared/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：仅依赖本地包 `LunarBreezeModels`。
- **硬性红线**：所有计算引擎必须为确定性纯函数（时区通过参数显式注入，默认 `Asia/Shanghai`），严禁隐式访问文件系统或网络。

## 本包内分模块契约文件
1. `01-FormulaEngine-Contract.md` — 22 函数 AST 公式求值器
2. `02-WikiBlockConverter-Contract.md` — `WikiBlock` ↔ Markdown / HTML 转换器
3. `03-MiniXLSXCodec-Contract.md` — 纯 Swift 流式 OOXML 二维表编解码器
