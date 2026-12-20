# `LunarBreezeWiki` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，与 `LunarBreezeDrive` 彻底独立解耦，**0 跨网 `Codable` 定义**）
- **单一职责**：三级知识空间与成员 ACL、无限层级父子文档树、原生结构化 `WikiBlock` 块级编辑器、`/` 斜杠指令浮窗、实时 TOC 大纲、`45s` 协同心跳锁获取与退出显式释放（`releaseEditHeartbeat`）、**全栈统一 `Int64` 乐观锁版本号（硬禁无锁强覆）**、收到 `409`（`WikiConflictPayloadDTO`）或断网 `> 45s` 重连时基于 `WikiBlock.id` 的 L0 `mergeBlocksThreeWay` 块级三路自动合并与双栏同块冲突手动裁决、历史版本快照回滚、**`WIKI_MEDIA` 私有加密配图上传（返回完整 `DriveFileDTO`）与实时 `wiki_space_acl` 校验换取短期 `X-LB-Capability` 流票据解入 `SecureBuffer` 渲染**及 Markdown 双向导入导出。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`、`LunarBreezeDesignSystem`（严禁依赖 `LunarBreezeDrive` 或任何其他 L3 业务包）
- **硬性红线**：严禁在本包定义任何跨网 `Codable` DTO；所有乐观锁版本号统一锁定 `Int64`，严禁提供跳过版本校验的强制覆盖入口；`WIKI_MEDIA` 图片明文仅驻留于 `SecureBuffer` 并直转 `CGImage`，磁盘零明文落盘。

## 本包内分模块契约文件
1. `01-SpaceACLAndTree-Contract.md` — 空间可见性、成员 ACL、防环无限文档树与 `Int64` 版本元数据契约
2. `02-BlockEditorAndConflict-Contract.md` — 块级编辑器、心跳锁显式释放、`Int64` 乐观锁 `WikiBlock.id` 三路合并与 `WIKI_MEDIA` `X-LB-Capability` 安全配图契约
