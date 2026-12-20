# `01-BrandingAuditAndSnapshot` · 换标读写、`SecureKeyedBufferBatch` 插槽、审计分页、密文域流式冷备与生产净库硬锁契约

## 对应未来源码文件（`Sources/ServerSettings/`）
- `BrandAndIntegrationService.swift` — 公共换标读取与更新、基于 `SecureKeyedBufferBatch<String>` 的外部密钥 `"******"` 掩码读写、SMTP 连通性测试及独立临时聊天强量纲 `DurationSeconds` 全局策略服务
- `AuditLogQueryService.swift` — 第 04 表 `sys_audit_log` 按 `RBAC DataScope` SQL 先行过滤分页查询与 L4 `detail` 按需解密器
- `InternalDesensitizedMetricsExporter.swift` — 强校验来源 IP 属于 `127.0.0.1 / ::1 / 172.29.0.0/24` 的零 PII Prometheus `/metrics` 聚合输出器
- `EncryptedColdBackupStreamService.swift` — **密文域外层 `zstd --ultra` 流式离线冷备导出（含 `vault_keyring.envelope`，硬排除 `IM_EPHEMERAL_ATTACHMENT`，内存 `0` 明文字典）与灾难恢复流式导入服务**
- `DemoResetProductionGuardService.swift` — **`--env prod` 双层硬锁恒抛 `.forbiddenInProduction`（HTTP `403`）**的评估环境演示数据重置守卫
- `SettingsController.swift` — `/api/brand/public`、`/api/settings/*`、`/api/audit-logs` 与内网 `/metrics` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerSettingsError: Error, Sendable, Equatable {
    case permissionDenied
    case metricsExternalAccessForbidden(requesterIP: String)
    case smtpConnectivityTestFailed(OutboundSecurityError)
    case invalidColdBackupArchiveOrAuthenticationFailed
    case coldBackupKeyringMismatch
    case invalidResetConfirmationToken
    /// --env prod 生产环境双层硬锁（路由层 + 服务层）：无论谁携带何种口令调用净库均 100% 拒绝（HTTP 403 LB-RBAC-403）。
    case forbiddenInProduction
    case vaultSealed
    case persistence(PersistenceError)
}

// 跨网临时聊天策略与冷备导入回执 DTO（TemporaryChatEnterprisePolicy / ColdBackupImportReceipt）已统一归口至 L0 LunarBreezeModels。

public struct AuditLogQueryFilter: Sendable, Equatable {
    public let userID: Int64?
    public let action: String?
    public let targetType: String?
    public let fromEpochMs: Int64?
    public let toEpochMs: Int64?
    public let page: Int
    public let pageSize: Int

    public init(
        userID: Int64? = nil,
        action: String? = nil,
        targetType: String? = nil,
        fromEpochMs: Int64? = nil,
        toEpochMs: Int64? = nil,
        page: Int = 1,
        pageSize: Int = 50
    )
}

// ColdBackupImportReceipt 见 L0 LunarBreezeModels。

public protocol EnterpriseSettingsManaging: Sendable {
    // MARK: - 企业品牌换标读取与更新（brand:manage）
    func getPublicBrandSettings() async throws(ServerSettingsError) -> BrandSettingsDTO
    func updateBrandSettings(
        actorUserID: Int64,
        settings: BrandSettingsDTO
    ) async throws(ServerSettingsError) -> BrandSettingsDTO

    // MARK: - 外部系统脱敏插槽、临时聊天策略与受控 SMTP 测试
    func getMaskedIntegrationSlots(actorUserID: Int64) async throws(ServerSettingsError) -> IntegrationSlotsDTO
    func getTemporaryChatPolicy() async throws(ServerSettingsError) -> TemporaryChatEnterprisePolicy

    /// 使用 L0 标准非拷贝键值批容器 SecureKeyedBufferBatch<String> 更新外部密钥与系统设置（严禁使用非法的 [String: SecureBuffer]）；
    /// 当某密钥槽位传入字面量 "******" 时保持库内既有 L4 密文原样不覆盖。
    func updateIntegrationSettings(
        actorUserID: Int64,
        updates: borrowing SecureKeyedBufferBatch<String>
    ) async throws(ServerSettingsError)

    func testSMTPConnectivity(
        actorUserID: Int64,
        recipientAddress: borrowing SecureBuffer
    ) async throws(ServerSettingsError)

    // MARK: - 安全审计日志按 DataScope 分页查询
    func queryAuditLogs(
        callerUserID: Int64,
        callerDeptID: Int64,
        callerScope: DataScope,
        filter: AuditLogQueryFilter
    ) async throws(ServerSettingsError) -> PageSlice<AuditLogDTO>

    // MARK: - 密文域外层 zstd --ultra 冷备流式导出与灾备流式导入
    /// 在线一致性密文冷备流式导出（仅限 ADMIN）：
    /// 1) 严格遵循「先建立本地 POSIX .lbvault 硬链快照屏障（置 st_nlink >= 2），再开启 PG REPEATABLE READ（或 SQLite 快照）43 表密文转储流 + vault_keyring.envelope」顺序，100% 封死先开库快照后删块擦头导致硬链落空或首块归零竞态；
    /// 2) 硬性排除 space_type == .imEphemeralAttachment 的一切物理文件，并在 SQL 转储流中强制过滤排除 im_conversation WHERE type IN ('TEMPORARY_DIRECT', 'TEMPORARY_GROUP') 及其在表 09/15/16 的全部关联记录；
    /// 3) 全程在密文域处理：对数据库密文快照与索引流执行外层 zstd --ultra 压缩，对高熵 .lbvault 密文块零解压直通校验写入（内存 0 明文字典驻留，零百兆 mlock 开销），最外层以 archivePassphrase (Argon2id + AES-256-GCM) 分块认证流式输出。
    func exportEncryptedColdBackupStream(
        actorUserID: Int64,
        archivePassphrase: borrowing SecureBuffer
    ) async throws(ServerSettingsError) -> AsyncThrowingStream<ByteBuffer, any Error>

    /// 灾难恢复冷备流式导入（仅限 ADMIN，支持同机恢复或异机 authorizeHardwareReanchor 双高管换锚后导入）：
    /// 流式验签解开外层 Argon2id + AES-256-GCM 归档与 zstd --ultra 快照流，核验恢复 vault_keyring.envelope 与当前 K_root 匹配后原子回放密文表与 .lbvault 文件块。
    func importEncryptedColdBackupStream(
        actorUserID: Int64,
        archiveStream: some AsyncSequence<ByteBuffer, any Error>,
        archivePassphrase: borrowing SecureBuffer
    ) async throws(ServerSettingsError) -> ColdBackupImportReceipt

    // MARK: - 内网脱敏监控与评估环境重置（生产双层硬禁）
    func renderInternalDesensitizedPrometheusMetrics(requesterIP: String) async throws(ServerSettingsError) -> String

    /// 评估/演示环境重置（CONFIRM_RESET）：在 --env prod 生产环境下由路由挂载守卫与服务首行双重硬锁，100% 恒抛 .forbiddenInProduction（403）！
    func resetDemoData(
        actorUserID: Int64,
        confirmationToken: String
    ) async throws(ServerSettingsError)
}
```

## 前置条件与安全不变量
- **密钥零回显与内网监控门禁不变量**：凡 `sys_setting` 键名匹配 `*_secret / *_password / *_token` 且非空，`getMaskedIntegrationSlots` 恒输出 `"******"`；非 `127.0.0.1 / ::1 / 172.29.0.0/24` 来源请求 `/metrics` 必抛 `.metricsExternalAccessForbidden`（`403`），且指标 Label 严禁包含 `user_id / username / ip / conversation_id`。
- **密文域冷备 `0` 明文字典、先硬链后库快照顺序与临时会话四表零入备不变量**：`exportEncryptedColdBackupStream` 严禁在导出期解密任何 L3/L4 数据或将明文送入 `zstd --ultra` 大窗口字典；必须先完成 `.lbvault` 硬链快照屏障建立再开启数据库一致性读事务（导出完成后释放硬链目录并触发 `drainDeferredPostBackupWipeQueue`）；`IM_EPHEMERAL_ATTACHMENT` 物理块与 `TEMPORARY_*` 临时会话在表 `09 / 14 / 15 / 16` 的数据库行 100% 排除在冷备流之外，确保独立临时无痕会话绝无法从企业历史备份磁带中复原。
- **`--env prod` 净库物理死锁不变量**：`resetDemoData` 在 `ServerEnvironment == .production` 下无任何开关或特权可绕过，恒抛 `.forbiddenInProduction`（映射 HTTP `403`），彻底消灭超管会话被劫持或误敲命令导致生产一键删库的风险。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`updates`（`SecureKeyedBufferBatch<String>`）经 L4 加密写库后、`archivePassphrase` 派生完外层归档密钥后以及 `recipientAddress` 测试发信结束后的 `defer` 块内立即清零。
- **测试注入边界**：单测验证 ① 提交含 `"******"` 与新 `smtp_host` 的 `SecureKeyedBufferBatch<String>` 时原 `smtp_password` L4 密文毫发无损；② 导出含临时会话附件与普通云盘文件的库再经 `importEncryptedColdBackupStream` 恢复至空库，普通数据与 `vault_keyring.envelope` 100% 完整还原且临时附件条数为 `0`；③ `--env prod` 下 `ADMIN` 传入正确 `"CONFIRM_RESET"` 依然 100% 抛 `.forbiddenInProduction`。
