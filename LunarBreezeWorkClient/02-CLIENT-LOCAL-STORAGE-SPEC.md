# 02 · 客户端全密文双库隔离与本地存储专册

> **范围**：纯客户端侧（Apple 四端 + macOS `lbw` + Windows/Linux `DesktopShell` + Linux `lbw` + Android）本地持久化架构、受保护内存搜索索引与端侧 E2EE 跨模块协同契约。  
> *(注：服务端 43 张 PostgreSQL/SQLite 物理表全景与 L4 落盘规范已分离至 `../LunarBreezeWorkServer/02-SERVER-DATABASE-SCHEMA-SPEC.md`。)*

---

## 1. Apple 端 `SwiftData` 互斥双独立容器 + 全字段密文化（App-Bound Vault）

全部客户端持久化 `@Model` 集中封装在独立包 **`LunarBreezeStorage`** 内（以 `#if canImport(SwiftData)` 条件编译隔离，使 Linux `lbw` 走对称加密 `SQLite3` 路径零阻碍编译；严禁跨包建立 `@Relationship`、严禁向 UI 层泄漏裸 `ModelContext`），拆分为**两个独立的 `ModelContainer`**，置于共享 App Group 容器 `group.<ORG_IDENTIFIER>.LunarBreezeWork/` 下供 GUI 与 `lbw` CLI 通过 `EngineRuntimeCoordinator` 零锁冲突协同（**硬红线：iOS `NotificationServiceExtension` 严禁挂载任何 `SwiftData` 容器，防止后台挂起 `0xdead10cc` 崩溃与 `24MiB` OOM，仅允许只读 `peek` 解密并将原始密文追加至 App Group 轻量队列**）：

| 维度 | 容器 A：`PersonalChatBackup`（个人聊天 CloudKit 库） | 容器 B：`CompanyRuntimeCache`（企业运行态缓存库） |
| :--- | :--- | :--- |
| **CloudKit 同步** | `cloudKitDatabase: .private("iCloud.<ORG_IDENTIFIER>.LunarBreezeWork")` | `cloudKitDatabase: .none`（纯本地非同步） |
| **物理存储位置** | App Group 内托管 CloudKit Store | `AppGroup/Cache/<tenantHash>_<userId>.store` |
| **字段全密文铁律** | **严禁明文 `String` 业务列！** 仅留 `recordUUID: String = ""`、`tenantHash: String = ""`、`ownerUserId: Int64 = 0`、`sortBucket: Int64 = 0`（混淆时间桶）与 **`encryptedPayload: Data = Data()`**（端侧 `BackupKey` 加密：内含消息正文、语音转写 `transcript`、引用、附件 `.lbvault` 描述符） | **严禁明文 `String` 业务列！** 仅留 `@Attribute(.unique) var cacheKey: String`、`entityKind: Int`、`schemaVersion: Int`、`updatedAtBucket: Int64` 与 **`encryptedPayload: Data`**（由硬件安全芯片保护的 `LocalVaultMasterKey` 加密） |
| **唯一约束与生命周期** | **禁用 `@Attribute(.unique)`**，采用 `#Index` + 写入前按 `(tenantHash, ownerUserId, clientMsgUUID)` 查重幂等合并；全字段默认值、全关系 `Optional`、零跨库关系 | **自由使用 `@Attribute(.unique)`** 高速 `upsert`；切号、退登或收到 `401` 设备吊销指令时，立即卸载容器并物理抹除 `.store` / `-wal` / `-shm` |

---

## 2. 受保护内存全文倒排索引（零明文磁盘 FTS）

- 由于本地 SQLite 列 100% 为密文，严禁建立磁盘级 SQLite `FTS5` 明文分词表；
- 活跃租户的轻量倒排搜索索引（覆盖解密后的聊天正文、语音转写 `transcript`、个人云盘真实文件名）由 `LunarBreezeStorage.ProtectedMemorySearchIndex`（`@ModelActor` / 独立 `actor`）通过 `LunarBreezeCrypto.SecureBuffer` **仅构建在 `mlock` 锁定的受保护内存页中**；
- **零化契约**：仅在通过启动第 0 步「反 DMA + 全盘加密」双门禁并解锁保险箱后构建；底层词典页注册至 `nonisolated Mutex` 抢占式零化总线，收到合盖、锁屏、挂起、失焦超时、退登或退出信号时，**绕过 Actor 排队在 `< 5ms` 内强制同步 Zeroize 清空全部词典与倒排表**。

---

## 3. Linux / Windows / Android 客户端本地全密文存储对称设计

- **物理路径与权限**：
  - **Linux（GUI & `lbw` CLI）**：`~/.local/share/lunarbreeze/vault/<tenantHash>_<userId>/vault.db` + 缓存块 `blobs/<uuid>.lbvault`（目录权限 `0o700`）；双活协调套接字位于 `$XDG_RUNTIME_DIR/lunarbreeze/engine.sock`（`tmpfs` 纯内存盘，权限 `0o600`）；
  - **Windows 11 GUI**：`%LOCALAPPDATA%\LunarBreezeWork\vault\<tenantHash>_<userId>\`；
  - **Android**：应用私有沙盒 `filesDir/vault/`。
- **全密文对称性与安全删除**：SQLite 连接启动强制执行 `PRAGMA secure_delete = ON`；表结构不存任何明文业务字段，全部序列化后经 `LocalVaultMasterKey`（TPM 2.0 / `libsecret` + `keyctl` / Android `StrongBox` 封存）以 `HKDF-SHA384 + AES-256-GCM` 密文落盘。

---

## 4. E2EE 下的端侧四项跨模块协同与独立临时会话隔离契约

1. **双路联邦 `⌘K` / `/search` 全局搜索**：用户输入检索词后，客户端并发执行 ① 请求服务端 `/api/search`（组织、审批、多维表、Wiki、CRM 共 5 类非云盘 L4 资产）；② 检索本地 `ProtectedMemorySearchIndex`（普通持久会话 E2EE 聊天正文、语音 `transcript`、以及**全三层 `[L3 E2EE]` 云盘 `PERSONAL / DEPT / SHARED` 已同步目录树真实文件名**；独立临时聊天硬禁入索引），端侧按相关性融合排序并绑定 `RequestToken` 防旧结果覆盖。
2. **全云盘 `[L3 E2EE]` 桌面 `<= 2GiB/30min` 受管热集、无感三路合并与冲突 PR（OnlyOffice 保留备选不执行）**：
   - `PERSONAL / DEPT / SHARED` 全三层云盘统一为服务端零明文 `[L3 E2EE]`，内部分享强绑静态 `(bound_version_no, bound_space_epoch)` 且文件升版必换全新随机 `32B FileKey`（原服务端 OnlyOffice 归档为 `[Reserved Option · 不参与实际项目执行]`）；
   - **桌面端（`3B` 企业直发受管热集）**：在第 0 步确认 FileVault / BitLocker / LUKS 全盘加密启用后，仅将当前活跃编辑热集（**上限 `<= 2GiB`，外部编辑软件关闭且同步完成后 `30min` 自动收拢销毁明文回退为纯 `.lbvault` 密文**）经 **`O_NOFOLLOW + fstatfs` 同加密物理卷校验（严防外置 U 盘软链逃逸）**检出至 `~/LunarBreezeDrive/<tenantShortID>/<space>/`（写 `.metadata_never_index`、滤 `~$*`/`.~lock.*`，退登或 `401` 吊销毫秒级 `unlink` + Windows 句柄锁启动第 0 步补删队列）；点「同步」时端侧全程基于 `borrowing SecureBuffer`（0 临时明文 `URL` 落盘）对 `md/xlsx/docx/pptx` 及 `zip/tar.gz` 执行三路合并，`.7z` 仅流式读头判冲转冲突 PR（`PERSONAL` 盘硬限本人裁决）；**移动端**禁建常驻明文盘，凭历史 Base 与 PR 候选块（含第 43 表 `pr_encrypted_meta_blob`）`X-LB-Capability` 流票据纯内存秒批。
3. **IM 端侧摘要、锁页 `zstd` 合并转发、独立临时会话隔离与档位 A 盲槽推送 NSE 只读 `peek`**：
   - 普通持久会话合并转发先经锁页 `SecureZstd`（`<= 128KB` 窗口、`<= 2MB` 解压上限）压缩并 `1KB/4KB` 粗桶填充后重新加密；**独立临时会话（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）硬禁写入 CloudKit `PersonalChatBackup`、硬禁合并转发/置顶/转待办/导出下载**，点击「结束临时聊天」或连续闲置 `24h`（强量纲 `DurationSeconds(86400)`）即触发 6 点连根无痕物理抹除；
   - 客户端注册档位 A 双盲槽并将第 2 盲槽凭证经轨道二 L4 绑定至 `auth_user_device.system_blind_slot_envelope`；iOS NSE 在 `30s` 窗口内基于 Slab 锁页池只读 `peek` 解密预览（**硬禁推进持久化棘轮状态与挂载 SwiftData**；临时会话恒显示脱敏提醒 `"🔥 收到一条临时会话消息"`，销毁时调 `removeDeliveredNotifications` 撤下）。
4. **免登录公开收集表单端侧加密与 `63-bit HLC` 精度安全**：外部填报页（`/form/:id`）通过 `Wasm SIMD ML-KEM-1024` + `WebCrypto AES-256-GCM` 执行 L2 0-RTT 加密提交，且 JSON 解析强制启用 `BigInt` / 十进制字符串处理 `63-bit HLC Int64` ID。
