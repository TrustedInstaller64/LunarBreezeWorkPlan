# `LunarBreezeWiki` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，与 `LunarBreezeDrive` 彻底独立解耦）
- **单一职责**：三级知识空间与成员 ACL、无限层级父子文档树、原生结构化 `WikiBlock` 块级编辑器、`/` 斜杠指令浮窗、实时 TOC 大纲、协同心跳编辑锁、乐观锁 `409 Conflict` 双栏冲突合并、历史版本快照回滚、`WIKI_MEDIA` 私有加密图片上传渲染及 Markdown 双向导入导出。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-SpaceACLAndTree-Contract.md` — 空间可见性、成员 ACL 与无限文档树
2. `02-BlockEditorAndConflict-Contract.md` — 块编辑器、协同锁、乐观锁冲突与版本回滚
