# `01-StartupDMAGuard` · 硬件反外设 DMA 强制启动门禁契约

## 对应未来源码文件（`Sources/LunarBreezeVault/DMAGuard/`）
- `DMABlockError.swift` — 全平台阻断错误枚举与标准报错/修复指引文案
- `DMAProtectionChecking.swift` — 公开自检协议
- `AppleDARTChecker.swift` — Apple Silicon DART / Intel VT-d & SIP 完整性检测
- `LinuxIOMMUChecker.swift` — `/sys/class/iommu/`、`/sys/kernel/iommu_groups/` 与 `/proc/cmdline` 旁路检测
- `StartupDMAGate.swift` — 启动第 0 步统一门禁入口

## Swift 6 公开接口契约
```swift
public enum DMABlockError: Error, Sendable, Equatable {
    case appleIsolationUnavailable(diagnostic: String)   // [LB-DMA-ERR-101]
    case windowsKernelDMADisabled(diagnostic: String)    // [LB-DMA-ERR-201]
    case linuxIOMMUMissing(diagnostic: String)           // [LB-DMA-ERR-301]
    case linuxIOMMUPassthrough(flag: String)             // [LB-DMA-ERR-302]
    case androidIntegrityFailed(diagnostic: String)      // [LB-DMA-ERR-401]

    public var errorCode: DomainErrorCode { get }
    public var title: String { get }
    public var guidanceMessage: String { get }
}

public protocol DMAProtectionChecking: Sendable {
    /// 启动第 0 步调用（早于解封密钥、挂载数据库与建立网络）；不支持或旁路时零妥协抛错阻断。
    func verifyHardwareDMAIsolation() throws(DMABlockError)
}
```

## 前置条件与测试契约
- **硬性阻断**：严禁提供任何“忽略警告继续使用”的降级开关；Linux 检测 `iommu=pt` / `iommu=off` / `iommu.passthrough=1` 必抛 `.linuxIOMMUPassthrough`。
- **可测试性**：通过闭包注入文件系统读取器（`readProcCmdline` / `listIOMMUEntries`）与系统属性探针，在单元测试中 100% 模拟 5 类阻断场景。
