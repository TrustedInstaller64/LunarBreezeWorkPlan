# `LunarBreezeDrive` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，与 `LunarBreezeWiki` 彻底独立解耦）
- **单一职责**：`SHARED`（共享盘）/ `DEPT`（部门盘）/ `PERSONAL`（真 E2EE 个人盘）三层隔离存储浏览、目录防环移动、级联回收站还原/物理清理、全窗口拖拽 `4MB` `.lbvault` 断点续传（最高 `2GB / 4096` 片）、同名自动多版本沉淀、`#fileKey` 零知识内部分享、纯内存预览、显式确认导出 `~/Downloads` 与 `DEPT/SHARED` OnlyOffice 协同入口。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-SpaceTreeAndChunkUpload-Contract.md` — 三层空间浏览、防环移动与 `.lbvault` 续传
2. `02-VersioningShareAndPreview-Contract.md` — 多版本、零知识分享、预览与 OnlyOffice 边界
