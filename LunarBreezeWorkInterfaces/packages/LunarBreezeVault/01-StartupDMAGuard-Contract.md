# `01-StartupDMAGuard` · 第 0 步硬件反外设 DMA + 免提权 OS 全盘加密（FDE）双硬门禁契约

## 对应未来源码文件（`Sources/LunarBreezeVault/DMAGuard/`）
- `StartupSecurityBlockError.swift` — 覆盖全 7 端 8 类反 DMA + 全盘加密阻断错误枚举、错误码映射与修复指引文案
- `DMAAndFullDiskEncryptionChecking.swift` — 启动第 0 步双硬门禁自检协议（含向后兼容别名 `DMAProtectionChecking`）
- `AppleDARTAndFileVaultChecker.swift` — `#if os(macOS)` DART/VT-d & 免 root APFS FileVault 检测 / `#elseif os(iOS) || os(visionOS)` 真机 ARM64 SoC DART 静态硬件保证 + Data Protection 检测 / `#if targetEnvironment(simulator)` 测试宏三级隔离
- `LinuxIOMMUAndLUKSChecker.swift` — `#if !canImport(Darwin)` `/sys/class/iommu/`、`/proc/cmdline` 旁路检测与免 root `/sys/block/*/dm/uuid` `CRYPT-LUKS*` 挂载卷回溯
- `StartupSecurityGate.swift` — 启动第 0 步统一双硬门禁编排入口（单文件 `<= 300` 行）

## Swift 6 公开接口契约
```swift
public enum StartupSecurityBlockError: Error, Sendable, Equatable {
    /// [LB-DMA-ERR-101] macOS/Apple 硬件防 DMA 内存重映射隔离不可用（缺 Apple Silicon DART 或 Intel VT-d + SIP）
    case appleIsolationUnavailable(diagnostic: String)
    /// [LB-DMA-ERR-102] macOS 当前数据卷未启用 APFS FileVault 全盘加密（免提权卷属性校验）
    case macOSFileVaultDisabled(volumePath: String)
    /// [LB-DMA-ERR-201] Windows 11 未开启 BIOS VT-d/AMD-Vi 或 Kernel DMA Protection
    case windowsKernelDMADisabled(diagnostic: String)
    /// [LB-DMA-ERR-202] Windows 系统/用户目录所在磁盘未启用 BitLocker 保护（免提权 PKEY_Volume_BitLockerProtection）
    case windowsBitLockerDisabled(volumePath: String)
    /// [LB-DMA-ERR-301] Linux /sys/class/iommu/ 为空，未检测到激活的硬件 IOMMU 单元
    case linuxIOMMUMissing(diagnostic: String)
    /// [LB-DMA-ERR-302] Linux /proc/cmdline 命中 iommu=pt / iommu=off / iommu.passthrough=1 直通旁路
    case linuxIOMMUPassthrough(flag: String)
    /// [LB-DMA-ERR-303] Linux 数据挂载卷底层设备映射非 /sys/block/*/dm/uuid CRYPT-LUKS*（免 root 回溯）
    case linuxLUKSDisabled(mountPoint: String)
    /// [LB-DMA-ERR-401] Android VerifiedBoot / SELinux Enforcing / FBE / StrongBox & SMMU 完整性校验失败
    case androidIntegrityFailed(diagnostic: String)

    public var errorCode: DomainErrorCode { get }
    public var title: String { get }
    public var guidanceMessage: String { get }
}

public typealias DMABlockError = StartupSecurityBlockError

public protocol DMAAndFullDiskEncryptionChecking: Sendable {
    /// 启动第 0 步强制调用（早于解封 LocalVaultMasterKey、挂载本地密文数据库、检出云盘热集与建立网络连接）；
    /// 任一硬件反 DMA 或 OS 全盘加密条件未满足时零降级抛错阻断。
    func verifyHardwareDMAAndFullDiskEncryption() throws(StartupSecurityBlockError)
}

public typealias DMAProtectionChecking = DMAAndFullDiskEncryptionChecking

extension DMAAndFullDiskEncryptionChecking {
    /// 向后兼容入口：内部 100% 转发执行双硬门禁完整自检，严禁跳过全盘加密校验。
    public func verifyHardwareDMAIsolation() throws(StartupSecurityBlockError) {
        try verifyHardwareDMAAndFullDiskEncryption()
    }
}
```

## 前置条件与安全不变量
- **第 0 步时序与零降级阻断不变量**：本门禁必须在 `ProcessDumpGuard.hardenCurrentProcess` 之后、任何密钥解封与网络/磁盘业务 I/O 之前执行；严禁提供“忽略警告继续启动”开关；8 个枚举分支必须与 `DomainErrorCode` 的 `LB-DMA-ERR-101..401` 一一双射。
- **Apple 平台三级条件编译与零违规 SPI 不变量**：
  1. `#if os(macOS)`：同时核验 Apple Silicon DART（或 Intel VT-d + SIP）与当前用户数据卷 APFS FileVault 开启态（未开抛 `.macOSFileVaultDisabled`）；
  2. `#elseif os(iOS) || os(visionOS)` 真机：依托 ARM64 SoC DART 静态硬件架构保证并免私有 API 核验系统 Data Protection（Keybag 硬件级加密保护）可用性，**代码级硬禁 `import` 或 `dlsym` 调用 `<sys/ptrace.h>` 及任何私有 `IOKit` SPI**，确保 App Store 审核与 Vision Pro 真机运行 100% 合规；
  3. `#if targetEnvironment(simulator)`：仅当测试 Target 显式注入编译宏 `LB_ALLOW_SIMULATOR_TESTS` 时放行单元测试，生产 Release 构建在模拟器环境默认抛出 `.appleIsolationUnavailable`。
- **跨平台免提权 FDE 校验不变量**：Linux 探针无需 `root` / `sudo`，通过解析 `/proc/self/mountinfo` 定位数据目录块设备并核对 `/sys/block/*/dm/uuid` 前缀是否为 `CRYPT-LUKS*`；Windows 宿主侧对应免管理员读取 `PKEY_Volume_BitLockerProtection`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：本门禁在任何主密钥、助记词或会话密钥进入内存前执行，阻断失败路径上进程内存密钥驻留恒为 `0` 字节；`volumePath` / `mountPoint` 仅保留卷挂载根路径，不拼接用户私有子目录文件名。
- **离线单元测试注入边界**：`StartupSecurityGate` 通过纯函数值结构体注入探针闭包（`readProcCmdline`、`listIOMMUEntries`、`resolveMountDMUUID`、`queryMacOSFileVaultEnabled`、`queryIOSDataProtectionReady`），在 `StartupDMAGuardTests` 中零 root 权限 100% 模拟并断言全部 8 类 `[LB-DMA-ERR-101..401]` 阻断分支与修复指引文案。
