# `ServerWiki` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：协同知识库三级可见性空间（`PUBLIC_EDIT / PUBLIC_READ / PRIVATE`）与 `wiki_space_acl`（`READ / EDIT / ADMIN`）精细鉴权、调用共享 L0 `LunarBreezeEngines.WikiDocumentConverting` 实现 `blocks_json` + XSS 白名单净化 HTML 双轨 L4 密文落盘、Redis/内存 `45s` 心跳协同编辑锁、`expectedVersion` 乐观锁并发冲突精准返回 `409`、历史版本快照回滚、以及 `WIKI_MEDIA` 私有配图空间穿透鉴权。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：保存 HTML 前必须剔除 `<script>`、`<iframe>`、`on*` 事件属性与 `javascript:` / `vbscript:` 伪协议；`WIKI_MEDIA` 附件下载前必须回查所属 `wiki_space_id` 的当前用户读权限。

## 本包内分模块契约文件
1. `01-SpaceACLHeartbeatAndOptimisticDoc-Contract.md` — 空间 ACL、`45s` 心跳锁、乐观锁 `409` 保存与快照回滚契约
