# `ServerBitable` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：多维表格应用与数据表 CRUD、14 种字段类型与 6 大视图（`DASHBOARD` 兼容解码 `STATS`）L4 密文持久化、调用共享 L0 `LunarBreezeEngines.FormulaEvaluator` 执行 22 函数（最大递归深度 `32`）与跨表 `LINK / LOOKUP / ROLLUP` 服务端权威复算、自动化触发规则、调用 L0 `MiniXLSX` 安全导入导出、以及 0-RTT 免登录受控公开收集表单接收。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`ServerCryptoGateway`、`ServerPersistence`、`ServerOutboundGuard`、`ServerBlindPush`。
- **硬性红线**：`.xlsx` / `.csv` 导出必须转义以 `=`, `+`, `-`, `@`, `\t`, `\r` 开头的危险文本单元格防 CSV/Excel 公式注入；导入必须限制解压比与总字节防 Zip Bomb。

## 本包内分模块契约文件
1. `01-FormulaRecalcAndPublicForm-Contract.md` — 服务端 22 函数复算、跨表关联、自动化与 0-RTT 公开表单契约
