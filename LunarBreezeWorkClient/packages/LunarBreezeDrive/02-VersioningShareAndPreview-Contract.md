# `02-VersioningShareAndPreview` · 多版本、零知识分享与 OnlyOffice 契约

## 对应未来源码文件（`Sources/LunarBreezeDrive/Stores/`、`Views/`）
- `Stores/DriveShareAndVersionStore.swift`
- `Views/DriveVersionHistorySheet.swift`、`Views/DriveShareLinkSheet.swift`、`Views/OnlyOfficeWebSheet.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol DriveShareAndVersioning {
    func listVersions(fileID: Int64) async throws -> [DriveFileVersionDTO]
    func restoreVersion(fileID: Int64, versionID: Int64) async throws -> DriveFileDTO
    /// PERSONAL 空间返回带 URL Fragment `#base64url(fileKey)` 的零知识链接（# 后绝不发往服务端）。
    func createShareLink(fileID: Int64, accessCode: String?, expireHours: Int) async throws -> URL
    func exportFileAfterConsent(fileID: Int64, consent: UserExportConsentToken) async throws -> URL
    /// 前置条件：仅允许 .dept 与 .shared 空间；.personal E2EE 文件禁止送入服务端 OnlyOffice。
    func requestOnlyOfficeSessionURL(fileID: Int64) async throws -> URL
}
```
