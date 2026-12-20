# `LunarBreezeEngines` · Package 清单与边界规范

- **层级**：`L0 · 跨平台零 UI 核心层`（Apple 客户端、Linux Server 与 Linux `lbw` 共享）
- **单一职责**：承载无副作用、纯内存确定性的四大领域解析/编解码/合并引擎——`18` 位 `HALF_UP` 定点十进制 + 表时区 + DAG 判环的 22 函数多维表 AST 公式引擎、支持 `WikiBlock.id` 块级三路合并的 `WikiBlock` 双向转换器、基于 `SecureBuffer` 的纯 Swift OOXML `.xlsx` / `.csv` 读写器、以及**全程 `borrowing SecureBuffer`（按 OOXML 变更 Part 流式增量合并）的云盘四类文档（`.md`/纯文本、`.xlsx`、`.docx`、`.pptx`）零损坏结构化三路自动合并与冲突提取核**。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Shared/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：依赖本地包 `LunarBreezeCrypto` 与 `LunarBreezeModels`；压缩解压底层在 Apple 端使用系统标准 `zlib`，在 `#if os(Linux)` 条件挂载 SystemLibrary Target `CZlib`（零 Apple `Compression` 私有框架依赖）。
- **硬性红线**：所有计算引擎必须为确定性纯函数（时区通过 `timeZoneIdentifier` 显式注入，默认 `Asia/Shanghai`），敏感文档流一律使用 `SecureBuffer` 杜绝 CoW `Data` 堆残留，严禁隐式访问文件系统或网络。

## 本包内分模块契约文件
1. `01-FormulaEngine-Contract.md` — 22 函数 AST 公式求值器
2. `02-WikiBlockConverter-Contract.md` — `WikiBlock` ↔ Markdown / HTML 转换器
3. `03-MiniXLSXCodec-Contract.md` — 纯 Swift 流式 OOXML 二维表编解码器
4. `04-StructuredThreeWayMerge-Contract.md` — `.md / .xlsx / .docx / .pptx` 纯内存零损坏三路合并与冲突清单提取器
