# `LunarBreezeDrive` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，与 `LunarBreezeWiki`、`LunarBreezeMessaging` 彻底独立解耦，**0 跨网 `Codable` 定义**）
- **单一职责**：**全三层真端到端加密（`[L3 E2EE]`）企业云盘**（`SHARED` 公共盘 / `DEPT` 部门盘 / `PERSONAL` 个人盘统一零服务端明文；写前检测 `rotationRequired` 脏纪元门禁，先 `409` CAS 旋转 `SpaceEpochKey` 并用 `ColdBackupHybridPublicKey` 调 `append-cas` 静默追加冷备帧；文件每次升版必换全新随机 `32B FileKey` 与新 `storageBlobUUID`）、基于短期 **`X-LB-Capability` Header + `X-LB-Chunk-SHA384` 与 `uploadSessionID` 租约**的 `4MB` `.lbvault` 断点续传、桌面端 `3B` 受管热集同步盘（`~/LunarBreezeDrive/` · `<= 2GiB` 活跃上限、关闭同步 `30min` 自动收拢回密文、`O_NOFOLLOW + statfs` 同加密卷校验、退登/`401` 毫秒级 `unlink`）、**全程 `borrowing SecureBuffer` 消费 L0 `ThreeWayMergeOutcome: ~Copyable` 的四类办公文档与 `.zip/.tar.gz` 零损坏三路合并（`.7z` `<= 4 MiB` 流式读头判冲转整版 PR）**、**并发冲突转管理人员 PR（经 L1 `EncryptedCardDispatching` 发 `DRIVE_PR_CARD`、`PERSONAL` 盘硬限本人裁决、移动端/异机经 `downloadHistoricalVersionStream` & `downloadPRCandidateStream` 流拉取三模裁决）**、绑定静态 `(boundVersionNo, boundSpaceEpoch)` 的 `#fileKey` 分享与 `revokeShareLink`、PDF `CGDataProvider` 直绑 `SecureBuffer` 纯内存预览及 `~/Downloads` 四道护栏导出。（*注：原 OnlyOffice 在线协同入口标记为 `[Reserved Option · 保留备选方案，不参与实际项目执行]`。*）
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`、`LunarBreezeDesignSystem`（严禁依赖任何其他 L3 业务包）
- **硬性红线**：严禁在本包定义任何跨网 `Codable` DTO；全数据面流请求严禁拼入 URL Query 票据，统一走 `X-LB-Capability` Header；三层云盘文件名检索 100% 走本地锁页 `ProtectedMemorySearchIndex`。

## 本包内分模块契约文件
1. `01-SpaceTreeAndChunkUpload-Contract.md` — 全 `[L3 E2EE]` 三层空间、脏纪元旋转冷备追加、防环移动与 `X-LB-Capability` 租约续传契约
2. `02-VersioningShareAndPreview-Contract.md` — 升版换钥、静态版本 `#fileKey` 分享吊销、`CGDataProvider` `SecureBuffer` PDF 预览与 OnlyOffice 保留备选契约
3. `03-LocalSyncMergeAndPRReview-Contract.md` — `3B` `<= 2GiB/30min` 同卷热集同步、`borrowing SecureBuffer` 文档与压缩包三路合并及冲突 PR 三模裁决契约
