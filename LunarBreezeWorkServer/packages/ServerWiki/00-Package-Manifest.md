# `ServerWiki` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：协同知识库三级可见性空间（`PUBLIC_EDIT / PUBLIC_READ / PRIVATE`）与 `wiki_space_acl`（`READ / EDIT / ADMIN`）全量 CRUD、文档树新建/防环移动/级联删除、评论 `wiki_comment` CRUD、调用同源 L0 `LunarBreezeEngines.WikiDocumentConverting` 实现 `blocks_json` + XSS 白名单净化 `content_html` 双轨锁页 `zstd + 256B/1024B` 填充 L4 密文落盘、Redis/内存 `45s` 心跳协同编辑锁获取与显式释放 `releaseHeartbeatLock`、**全栈统一 `Int64` 乐观锁版本号并发保存（彻底废除 `forceOverwrite`，冲突抛出含 `WikiConflictPayloadDTO` 的 `.versionConflict` 驱动端侧 `WikiBlock.id` 块级三路合并）**、历史版本快照列表与回滚、以及供宿主桥接至 `ServerDrive` 闭合 `WIKI_MEDIA` 鉴权的实时空间读权限校验 `canUserReadWikiSpace`。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：全栈文档与快照版本号统一锁死 `Int64`（严禁混用 `Int32`），严禁提供任何静默丢失他人修改的 `forceOverwrite` 参数；保存 HTML 前必须剥离 `<script>`、`<iframe>`、`on*` 事件与 `javascript:` / `vbscript:` / `data:text/html` URI；`WIKI_MEDIA` 媒体上传与下载必须实时通过 `canUserReadWikiSpace` 核验当前空间读/写权限。

## 本包内分模块契约文件
1. `01-SpaceACLHeartbeatAndOptimisticDoc-Contract.md` — 空间与 ACL 全量 CRUD、文档树增删移、`45s` 心跳锁获取/释放、`Int64` 乐观锁 `409` 块冲突回包、快照回滚、评论 CRUD 与 `canUserReadWikiSpace` 桥接契约
