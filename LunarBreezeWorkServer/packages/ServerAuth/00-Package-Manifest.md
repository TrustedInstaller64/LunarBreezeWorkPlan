# `ServerAuth` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：受控一次性邀请码核验与激活、`swift-server/webauthn-swift` Passkey 注册与登录验签（含 `sign_count` 防克隆）、`120s` 二合一扫码配对状态机（含 `Argon2id` 7-Emoji SAS 转录哈希锁定与消费即焚）、24 词冷备块存取、以及单设备吊销与全账号秒级踢下线。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`；外部依赖 `swift-server/webauthn-swift`。
- **硬性红线**：严禁开放任何无邀请码的自助公开注册路由；严禁在消费或过期的 `auth_device_pairing` 行中残留 `pq_key_bundle_ciphertext`。

## 本包内分模块契约文件
1. `01-InviteAndPasskeyAuth-Contract.md` — 受控邀请码激活、Passkey 注册验签与冷备块托管契约
2. `02-QRPairingSASAndRevocation-Contract.md` — `120s` SAS 锁定扫码配对与秒级设备吊销契约
