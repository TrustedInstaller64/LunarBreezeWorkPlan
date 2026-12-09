# `02-AuditSnapshotAndReset` · 安全审计、快照备份与净库契约

## 对应未来源码文件（`Sources/LunarBreezeSettings/Stores/`、`Views/`）
- `Stores/AuditLogStore.swift`、`Views/AuditLogView.swift`
- `Stores/SystemMaintenanceStore.swift`、`Views/SnapshotAndCleanResetView.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol SystemAuditingAndMaintenance {
    func fetchAuditLogs(actionFilter: String?, page: Int, pageSize: Int) async throws -> PageSlice<AuditLogDTO>
    /// 导出脱敏密码哈希且经服务端加密封装的快照包（需经 ControlledFileExporting 落盘）。
    func exportEncryptedSnapshot(consent: UserExportConsentToken) async throws -> URL
    /// 硬性门禁：confirmPhrase 必须严格等于 "CONFIRM_RESET"，仅超管可调用，同时清空本地运行态缓存。
    func resetDemoData(confirmPhrase: String) async throws
}
```
