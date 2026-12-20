# `ServerDrive` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：**全三层真端到端加密（`[L3 E2EE]`）企业云盘（服务端 100% 零文档解析）**、`SHARED / DEPT / PERSONAL / WIKI_MEDIA / IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT` 六大空间物理隔离、**仅本地加密 POSIX 挂载卷（`LocalPOSIXBlobBackend`，`st_nlink > 1` 禁原地写零保护活跃硬链热备）**、**彻底废除 `X-LB-Blind-*` 伪盲签并统一采用控制面签发的短期 `X-LB-Capability` Header 流票据（`PERSONAL` 与 `IM_*` 访问日志 0 `user_id`）**、第 35 表 `drive_chunk_upload` 租约状态机与 **`OrphanBlobLeaseReaperActor`** 孤儿块回收、历史版本/PR 候选/IM `objectProofHMAC` 下载票据签发、宿主注入 `WikiMediaAccessAuthorizing` 闭合 `WIKI_MEDIA` 实时鉴权、**第 42 表 `drive_space_key_envelope` `rotation_required` 脏空间纪元门禁与禁合并 CAS**、**`commitSyncCAS` 与 `createConflictPullRequest` 强制事务内 `rowWriteLockClause` 认领消费 `uploadSessionID` 租约（防跨空间块嫁接漏洞）**、**第 43 表 `drive_pull_request` 列表与裁决（`PERSONAL` 盘硬锁仅 `author_user_id` 本人裁决，排除 `ADMIN` 越权）**、**第 34 表 `drive_share_link` 绑定静态 `(bound_version_no, bound_space_epoch)` 与吊销/回收站即时拦截**、以及目录防环移动、级联回收站与历史版本回滚。（*注：OnlyOffice 标为 `[Reserved Option · 保留备选方案，不参与实际项目执行]`。*）
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：服务端**严禁解密或解析任何 `md / xlsx / docx / pptx / 7z / zip` 文件正文**；严禁恢复已废除的 `X-LB-Blind-*` 头或将 `X-LB-Capability` 拼入 URL Query；`fstat` 检出 `st_nlink > 1` 时严禁原地写零首块污染硬链热备；`PERSONAL` 盘 PR 硬禁 `ADMIN` 介入枚举或裁决；所有流下载强制附加 `X-Content-Type-Options: nosniff` 与 `Content-Disposition: attachment`。

## 本包内分模块契约文件
1. `01-LBVaultStreamAndBlindHeaderAuth-Contract.md` — 本地加密 POSIX 卷（`st_nlink > 1` 热备保护）、统一 `X-LB-Capability` 流票据（废止伪盲签）、第 35 表分片租约、`OrphanBlobLeaseReaperActor` 与 `WikiMediaAccessAuthorizing` 契约
2. `02-SpaceEpochCASAndPullRequest-Contract.md` — 空间纪元 `rotation_required` 门禁、`uploadSessionID` 事务消费 `commitSyncCAS` / PR、`PERSONAL` 本人裁决硬锁、静态版本 `drive_share_link` 与防环回收站契约
