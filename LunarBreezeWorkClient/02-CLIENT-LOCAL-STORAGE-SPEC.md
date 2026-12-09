# 02 · 客户端全密文双库隔离与本地存储专册

> **范围**：纯客户端侧（Apple 四端 + macOS `lbw` + Windows/Linux `DesktopShell` + Linux `lbw` + Android）本地持久化架构、受保护内存搜索索引与端侧 E2EE 跨模块协同契约。  
> *(注：服务端 41 张 PostgreSQL/SQLite 物理表全景与 L4 落盘规范已分离至 `../LunarBreezeWorkServer/02-SERVER-DATABASE-SCHEMA-SPEC.md`。)*

---

## 1. Apple 端 `SwiftData` 互斥双独立容器 + 全字段密文化（App-Bound Vault）

全部客户端持久化 `@Model` 集中封装在独立包 **`LunarBreezeStorage`** 内（严禁跨包建立 `@Relationship`、严禁向 UI 层泄漏裸 `ModelContext`），拆分为**两个独立的 `ModelContainer`**，并置于共享 App Group 容器 `group.<ORG_IDENTIFIER>.LunarBreezeWork/` 下供 GUI 与 `lbw` CLI 通过 `EngineRuntimeCoordinator` 零锁冲突协同：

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
- **零化契约**：仅在通过启动第 0 步反 DMA 门禁并解锁保险箱后构建；收到合盖、锁屏、窗口失焦超时、退登或退出信号时，在 **`< 5ms` 内强制 Zeroize 清空全部词典与倒排表**。

---

## 3. Linux / Windows / Android 客户端本地全密文存储对称设计

- **物理路径与权限**：
  - **Linux（GUI & `lbw` CLI）**：`~/.local/share/lunarbreeze/vault/<tenantHash>_<userId>/vault.db` + 缓存块 `blobs/<uuid>.lbvault`（目录权限 `0o700`）；双活协调套接字位于 `$XDG_RUNTIME_DIR/lunarbreeze/engine.sock`（`tmpfs` 纯内存盘，权限 `0o600`）；
  - **Windows 11 GUI**：`%LOCALAPPDATA%\LunarBreezeWork\vault\<tenantHash>_<userId>\`；
  - **Android**：应用私有沙盒 `filesDir/vault/`。
- **全密文对称性与安全删除**：SQLite 连接启动强制执行 `PRAGMA secure_delete = ON`；表结构不存任何明文业务字段，全部序列化后经 `LocalVaultMasterKey`（TPM 2.0 / `libsecret` + `keyctl` / Android `StrongBox` 封存）以 `HKDF-SHA384 + AES-256-GCM` 密文落盘。

---

## 4. E2EE 下的端侧四项跨模块协同与独立临时会话隔离契约

1. **双路联邦 `⌘K` / `/search` 全局搜索**：用户输入检索词后，客户端并发执行 ① 请求服务端 `/api/search`（组织、审批、多维表、Wiki、公共/部门盘、CRM）；② 检索本地 `ProtectedMemorySearchIndex`（普通持久会话 E2EE 聊天正文、语音 `transcript`、个人盘真实文件名；**独立临时聊天硬禁入索引**），端侧按相关性融合排序并绑定 `RequestToken` 防旧结果覆盖。
2. **`PERSONAL` 云盘纯内存预览 vs 协同转存**：`PERSONAL` 盘文件仅在端侧做 `lbvault://` 纯内存流式解密预览（不送入服务端 OnlyOffice），并采用 `/share/{token}#{base64url(FileKey)}` URL Fragment 实现零知识分享；若需多人在线协同编辑，UI 提供显式「解密转存至部门/共享盘并用 OnlyOffice 打开」确认流。
3. **IM 端侧摘要、锁页 `zstd` 合并转发、独立临时会话隔离与档位 A 盲槽推送 NSE 30s 自愈**：
   - 普通持久会话合并转发先经锁页 `SecureZstd`（`<= 128KB` 窗口、`<= 2MB` 解压上限）压缩并 `1KB/4KB` 粗桶填充后重新加密；**独立临时会话（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）硬禁写入 CloudKit `PersonalChatBackup`、硬禁合并转发/置顶/转待办/导出下载**，点击「结束临时聊天」或连续闲置 `24h` 即触发 6 点连根无痕物理抹除；
   - 客户端按档位 A 注册双盲槽（聊天点对点纪元盲票槽 + 系统助手专用槽，预留长远 B+A 接口）；iOS `UNNotificationServiceExtension` 在 30s 窗口内解密或拉取 4 槽位信封自愈（其中**独立临时会话通知横幅恒显示脱敏提醒 `"🔥 收到一条临时会话消息"` 不写明文 body，且在临时会话销毁时立即调用 `removeDeliveredNotifications` 撤下**）。
4. **免登录公开收集表单端侧加密**：外部填报页（`/form/:id`）通过浏览器 `Wasm SIMD ML-KEM-1024` + `WebCrypto AES-256-GCM` 执行 L2 0-RTT 首包加密提交，零落盘会话态。
