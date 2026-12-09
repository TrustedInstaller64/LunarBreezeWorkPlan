# `01-BrandingAuditAndSnapshot` · 企业设置、插槽脱敏、审计与加密快照契约

## 对应未来源码文件（`Sources/ServerSettings/`）
- `BrandAndIntegrationService.swift` — 公共换标信息、外部密钥 `"******"` 掩码读写与独立临时聊天全局策略（`temporaryChatAllowed`, `temporaryChatIdleTimeoutHours`）服务
- `AuditLogQueryService.swift` — `sys_audit_log` 按权限范围检索与 L4 `detail` 按需内存解密器
- `InternalDesensitizedMetricsExporter.swift` — 强校验来源 IP 属于 `127.0.0.1 / ::1 / 172.29.0.0/24` 的零 PII Prometheus `/metrics` 聚合输出器
- `ColdBackupHeavyArchiveService.swift` — 执行 `PostgreSQL REPEATABLE READ 一致性导出 + 本地 POSIX .lbvault 硬链增量快照 -> LunarBreezeCrypto.ColdArchiveHeavyCompressor (LZMA2 / zstd --ultra 重压缩) -> 单文件加密 .lbvault 冷备包`
- `SettingsController.swift` — `/api/brand/public`、`/api/settings/*`、`/api/audit-logs` 与内网 `/metrics` 路由装配

## Swift 6 公开接口契约
```swift
public protocol EnterpriseSettingsManaging: Sendable {
    func getPublicBrandConfig() async throws -> Data
    func isTemporaryChatGloballyAllowed() async throws -> (allowed: Bool, idleTimeoutSeconds: Int)
    func updateIntegrationSettings(actorUserID: Int64, updates: [String: SecureBuffer]) async throws
    func testSMTPConnectivity(actorUserID: Int64, recipientAddress: borrowing SecureBuffer) async throws
    /// 在线一致性热备导出：PG 快照 + 本地 POSIX 卷硬链增量 -> LZMA2 (7z) 或 zstd --ultra (level 22) 极限重压缩 -> 管理员口令 Argon2id + AES-256-GCM 封装。
    func exportHeavyCompressedColdBackup(actorUserID: Int64, exportPassphrase: borrowing SecureBuffer, useLZMA2: Bool) async throws -> URL
    func renderInternalDesensitizedPrometheusMetrics(requesterIP: String) async throws -> String
    func resetProductionDemoData(actorUserID: Int64, confirmationToken: String) async throws
}
```

## 前置条件与安全不变量
- **密钥零回显与内网监控门禁不变量**：凡键名匹配 `*_secret / *_password / *_token` 且非空，读取恒序列化为 `"******"`；非内网 IP 请求 `/metrics` 必 100% 拒绝返回 `403`，且指标禁止包含 `user_id`、`username`、`ip`、`conversation_id` 等任何高基数或个人标识 Label。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`updates` 中的外部密钥与 `exportPassphrase` 加密落盘后立即清零。
- **测试注入边界**：测试更新设置传入 `"******"` 不会冲掉既有真实密钥密文，且非 `ADMIN` 调用净库 100% 返回 `403`。
