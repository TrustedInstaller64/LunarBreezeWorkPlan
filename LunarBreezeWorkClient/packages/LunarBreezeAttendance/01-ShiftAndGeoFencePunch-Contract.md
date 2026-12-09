# `01-ShiftAndGeoFencePunch` · 多班次与电子围栏打卡契约

## 对应未来源码文件（`Sources/LunarBreezeAttendance/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/AttendanceModule.swift` — 实现 `FeatureModuleContract`（`.attendance`）
- `Stores/AttendancePunchStore.swift`、`Stores/ShiftRuleStore.swift`
- `Views/AttendancePunchView.swift`、`Views/ShiftManagementSheet.swift`、`Components/FenceDistanceCard.swift`

## Swift 6 公开接口契约
```swift
public protocol LocationCoordinateProviding: Sendable {
    func requestCurrentCoordinate() async throws -> (latitude: Double, longitude: Double, horizontalAccuracyM: Double)
}

@MainActor
public protocol AttendancePunchOperating {
    func fetchTodayStatus() async throws -> AttendanceTodayDTO
    /// 严格模式 (strict_geo) 下若非白名单 IP 且超出围栏半径（1...50_000m），服务端拒绝打卡。
    func punch(type: String, coordinate: (Double, Double)?) async throws -> AttRecordDTO
    func saveShift(_ shift: AttShiftDTO) async throws -> AttShiftDTO
    func updateFenceRule(officeLat: Double, officeLng: Double, radiusM: Int, ipPrefixes: String) async throws
}
```
