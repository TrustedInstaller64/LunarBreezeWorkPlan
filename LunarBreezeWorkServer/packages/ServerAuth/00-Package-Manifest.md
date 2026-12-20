# `ServerAuth` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：单事务原子邀请码激活 `activateAccountAtomically`（同事务绑定 `username`、Passkey、`master_signing_pub`、`cold_backup_kem_pub` 与初始冷备块）、`swift-server/webauthn-swift` Passkey 登录验签（`sign_count` 防克隆）与凭证列表/删除、基于 `ColdBackupHybridPublicKey` 的 `key_backup_version` 乐观锁 CAS 增量冷备追加、全丢机**「管理员 `15min` 一次性恢复码 + 24 词主钥挑战签名」双因子重绑 Passkey** 及无 24 词递增 `identity_generation` 强制重置、`300s` 两阶段 `ACK` 扫码配对状态机（强验同用户活跃设备 `<= 8` 即 `K_max = 2`）、第 2 盲槽 `system_blind_slot_envelope` L4 绑定、以及单设备秒级吊销同事务置位第 14/42 表 `rotation_required = TRUE` 脏纪元写屏障。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`；外部依赖 `swift-server/webauthn-swift`。
- **硬性红线**：严禁开放任何无邀请码的自助公开注册路由；严禁在两阶段 `ACK` 完成或过期的 `auth_device_pairing` 行中残留 `pq_key_bundle_ciphertext`；`ServerAuthError` 必须内嵌 `.vaultSealed` 与 `.persistence(PersistenceError)`。

## 本包内分模块契约文件
1. `01-InviteAndPasskeyAuth-Contract.md` — 单事务原子激活、Passkey 验签管理、冷备 CAS 追加与双因子重绑契约
2. `02-QRPairingSASAndRevocation-Contract.md` — `300s` 两阶段 ACK SAS 扫码配对、`<=8` 设备配额、第 2 盲槽绑定与脏纪元吊销契约
