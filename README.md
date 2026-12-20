# Lenovo Legion R720 / Y520 Hackintosh OpenCore EFI

[English](README_EN.md) | **中文**

适用于 **联想拯救者 R720-15IKBN / Y520-15IKBN** 的精简、干净且经过实机验证的 OpenCore 黑苹果 EFI 引导配置。

| 项目 | 信息 |
| --- | --- |
| 机型 | Lenovo Legion R720-15IKBN / Y520-15IKBN |
| 引导器 | OpenCore `1.0.8` (Release, `REL-108-2026-09-27`) |
| 测试系统 | macOS Ventura `13.7.8` (`22H730`) |
| SMBIOS | `MacBookPro14,3` |
| 启动参数 (`boot-args`) | `keepsyms=1 -wegnoegpu unfairgva=7 igfxhpdafix=1 igfxcdclkfix=1 igfxrpsc=1` |

---

## 硬件配置

| 部件 | 规格 / 芯片 | 说明 |
| --- | --- | --- |
| CPU | Intel Core i7-7700HQ (Kaby Lake, 4C/8T, 2.8 GHz) | 原生变频（`SSDT-PLUG.aml`） |
| 核显 | Intel HD Graphics 630 (`0x591b`) | 2048 MB 动态显存，支持 Metal 3，Type-C / DP 外接 4K@60Hz |
| 独显 | NVIDIA GeForce GTX 1050 / 1050 Ti / 1060 | 已通过 `SSDT-dGPU-Off.aml` + `-wegnoegpu` 屏蔽省电 |
| 芯片组 | Intel HM175 (100 Series) | 配套 `SATA-100-series-unsupported.kext` |
| 声卡 | Realtek ALC235 (`0x10EC0235`) | AppleALC `layout-id = 14`（内置扬声器、麦克风、DP/HDMI 音频正常） |
| 有线网卡 | Realtek RTL8111/8168 (`0x10ec:0x8168`) | `RealtekRTL8111.kext` v2.5.0 |
| 无线网卡 / 蓝牙 | 已更换 Broadcom BCM94360 系列 (`0x14e4:0x43a0` / `BCM20702B0`) | Ventura 下原生免驱，AirDrop / 接力 / 通用控制 / 自动解锁可用 |
| 读卡器 | O2 Micro SD Card Reader (`0x1217:0x8621`) | `BigSurSDXC.kext` v1.9.0 + `SSDT-SDXC.aml` + 屏蔽原生 `AppleSDXC` |
| 硬盘 | SATA SSD（已屏蔽不兼容的 Intel 600p NVMe `0x8086:0xf1a5`） | 如使用兼容 NVMe 硬盘请参见下方说明 |
| 显示器 | 15.6" FHD IPS (`LG Display LP156WF6-SPK6`) | 注入 EDID Override，支持外接 4K@60Hz（Type-C / DisplayPort） |
| 键盘 / 触控板 | PS/2 键盘与触控板 | `VoodooPS2Controller.kext` v2.3.7 + `SSDT-PS2K.aml` + `BrightnessKeys` + `YogaSMC` |

---

## 功能状态

### 正常工作
- [x] CPU 原生睿频与电源管理
- [x] Intel HD Graphics 630 硬件加速（Metal 3、2048 MB VRAM）
- [x] 内屏亮度调节与快捷键（`SSDT-PNLF.aml` + `BrightnessKeys.kext`）
- [x] USB-C / DisplayPort 外接 4K@60Hz 输出与音频输出
- [x] 内置扬声器、麦克风、蓝牙音频输出
- [x] 有线网络（Realtek RTL8111/8168）
- [x] Broadcom Wi-Fi / 蓝牙（AirDrop、Handoff、通用控制、Apple Watch 解锁）
- [x] 电池电量显示与充放电状态（`ECEnabler` + `SMCBatteryManager`）
- [x] 键盘、触控板多指手势与联想快捷键（`YogaSMC`）
- [x] O2 Micro SD 读卡器
- [x] USB 定制映射（`USBMap.kext`，匹配 `MacBookPro14,3`）
- [x] 睡眠与唤醒（配合下方 `pmset` 参数）
- [x] DRM / 硬件解码（`unfairgva=7`）

### 不工作 / 已禁用
- [ ] NVIDIA 独立显卡（macOS 无驱动，已通过 `SSDT-dGPU-Off.aml` 与 `-wegnoegpu` 屏蔽以降低功耗与发热）

---

## 使用前必读

1. **必须重新生成三码（SMBIOS）**
   仓库中的 `EFI/OC/config.plist` 已脱敏，填入的是占位符。使用前请务必使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成 `MacBookPro14,3` 的有效三码，并替换 `PlatformInfo -> Generic` 下的：
   - `MLB`
   - `SystemSerialNumber`
   - `SystemUUID`
   - `ROM`（可使用本机有线网卡 MAC 地址或随机 6 字节十六进制值）

2. **M.2 NVMe 插槽屏蔽（Intel 600p）**
   `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x1D,0x0)/Pci(0x0,0x0)` 中的 `class-code = <FF FF FF 00>` 用于屏蔽不兼容 macOS 的 Intel 600p (`0x8086:0xf1a5`)。如果你使用的是兼容 macOS 的 NVMe 固态硬盘（如西数 SN750 / 铠侠等），请**删除**该条 `DeviceProperties` 项。

3. **内屏 EDID Override（LG LP156WF6-SPK6）**
   `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x2,0x0)` 中的 `AAPL00,override-no-connect` 为 `LG Display LP156WF6-SPK6` 专用。如果你的屏幕型号不同且出现黑屏/花屏/色彩异常，请删除或替换为自己屏幕的 EDID。

4. **无线网卡 / 蓝牙差异**
   - 本 EFI 默认针对已更换 **Broadcom BCM94360** 免驱卡的配置，在 **macOS Ventura 13** 下开箱即用。
   - 如使用原装 **Intel 无线网卡**，请自行添加 `AirportItlwm.kext`（或 `itlwm.kext`）、`IntelBluetoothFirmware.kext`、`BlueToolFixup.kext`（按需加入 `IntelBTPatcher.kext`）并更新 `config.plist`。
   - 如在 **macOS Sonoma 14 及以上** 使用 Broadcom 网卡，需额外配置 `IOSkywalkFamily` 降级与 OCLP Root Patch。

5. **自定义 `WhateverGreen.kext`（R720-mod v1.7.2）**
   本 EFI 内置修改版 `WhateverGreen.kext`（标识 `R720-mod Ventura 13.7.8 CDCLK fix`），配合启动参数 `igfxhpdafix=1 igfxcdclkfix=1 igfxrpsc=1` 修复 Kaby Lake 在 Ventura 13.7.8 下的 CDCLK 与热插拔显示问题。**请勿盲目用官方原版 `WhateverGreen.kext` 直接覆盖**，否则可能引发显示异常。

6. **SIP 设置说明**
   当前 `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> csr-active-config` 为 `EF0F0000`（Base64: `7w8AAA==`，即禁用 SIP）。如需重新开启 SIP，可将其改为 `00000000`（Base64: `AAAAAA==`）。

---

## BIOS 建议设置

- **Secure Boot**：`Disabled`
- **SATA Controller Mode**：`AHCI`
- **Graphic Device**：`Switchable Graphics`（或 `UMA Only`）
- **Fast Boot**：`Disabled`
- **Intel Virtualization Technology (VT-x)**：`Enabled`
- **Intel VT-d**：`Disabled`（或保持开启，config 已启用 `DisableIoMapper = true`）
- **CFG Lock**：如 BIOS 无该选项，config 已启用 `AppleXcpmCfgLock = true`

---

## 安装后睡眠与电源管理设置（pmset）

为确保睡眠与唤醒稳定，进入 macOS 后请在终端执行以下命令：

```bash
sudo pmset -a hibernatemode 0
sudo pmset -a autopoweroff 0
sudo pmset -a standby 0
sudo pmset -a powernap 0
sudo pmset -a proximitywake 0
sudo pmset -a tcpkeepalive 0
sudo pmset -a womp 0
sudo pmset -a networkoversleep 0
```

---

## 驱动列表（Kexts）

共保留 16 个启用驱动包（`Kernel -> Add` 共 19 项，含 `VoodooPS2Controller` 子插件）：

| Kext | 版本 | 用途 |
| --- | --- | --- |
| `Lilu.kext` | `1.7.2` | 核心内核补丁框架 |
| `VirtualSMC.kext` | `1.3.8` | SMC 模拟核心 |
| `FeatureUnlock.kext` | `1.1.8` | 解锁随航、通用控制等受限特性 |
| `USBMap.kext` | `1.0` | USB 端口定制映射（`MacBookPro14,3`） |
| `BigSurSDXC.kext` | `1.9.0` | O2 Micro SD 读卡器驱动（配合 `AppleSDXC` 排除项） |
| `ECEnabler.kext` | `1.0.6` | 读取多字节 EC 寄存器，用于电池状态 |
| `YogaSMC.kext` | `1.5.3` | 联想 EC / VPC 快捷键与传感器支持 |
| `CpuTscSync.kext` | `1.1.2` | CPU TSC 同步，改善睡眠唤醒与性能 |
| `WhateverGreen.kext` | `1.7.2` (`R720-mod`) | 核显驱动与 Ventura 13.7.8 CDCLK / 热插拔修复 |
| `AppleALC.kext` | `1.9.5` | 板载声卡驱动（ALC235，`layout-id = 14`） |
| `SMCBatteryManager.kext` | `1.3.8` | 电池电量管理 |
| `SMCProcessor.kext` | `1.3.8` | CPU 温度监控 |
| `VoodooPS2Controller.kext` | `2.3.7` | PS/2 键盘与触控板（启用 `VoodooInput 1.1.6`、`VoodooPS2Keyboard`、`VoodooPS2Trackpad`） |
| `BrightnessKeys.kext` | `1.0.3` | 亮度调节快捷键支持 |
| `RealtekRTL8111.kext` | `2.5.0` | Realtek 有线网卡驱动 |
| `SATA-100-series-unsupported.kext` | `0.5.1` | 100 系列芯片组 SATA 控制器支持 |

---

## ACPI 补丁列表（SSDT）

共 17 个已启用的 `.aml` 文件，配合 `GPRW -> XPRW` 与 `_OSI -> XOSI` 两项 ACPI 重命名：

| SSDT | 作用 |
| --- | --- |
| `SSDT-PLUG.aml` | 注入 `plugin-type = 1`，启用 CPU 原生电源管理 |
| `SSDT-OC-XOSI.aml` | 配合 `_OSI -> XOSI` 补丁模拟 Windows 系统版本 |
| `SSDT-PNLF.aml` | 笔记本内屏背光亮度控制 |
| `SSDT-EC.aml` | 伪造 macOS 兼容的嵌入式控制器（EC） |
| `SSDT-SBUS.aml` | 补全 SMBus (`BUS0`) 设备 |
| `SSDT-DMAC.aml` | 补全 DMAC 设备 |
| `SSDT-MCHC.aml` | 补全 MCHC 设备 |
| `SSDT-MEM2.aml` | 补全 MEM2 设备 |
| `SSDT-SLPB.aml` | 补全睡眠按钮设备 |
| `SSDT-GPRW.aml` | 配合 `GPRW -> XPRW` 防止 USB / 瞬醒问题 |
| `SSDT-dGPU-Off.aml` | 屏蔽 NVIDIA 独显供电降低功耗 |
| `SSDT-ALS0.aml` | 模拟环境光传感器以保存亮度设置 |
| `SSDT-PMCR.aml` | 补全 PMCR 设备 |
| `SSDT-PS2K.aml` | 键盘映射与快捷键补丁 |
| `SSDT-ECRW.aml` | 联想 EC 读写辅助 |
| `SSDT-SDXC.aml` | O2 Micro SD 读卡器属性注入 |
| `SSDT-USBX.aml` | USB 供电属性注入（Darwin Only） |

---

## 致谢与免责声明

### 致谢
- [Acidanthera](https://github.com/acidanthera) 提供 OpenCore、Lilu、VirtualSMC、WhateverGreen、AppleALC、FeatureUnlock、CpuTscSync、VoodooPS2、BrightnessKeys
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) OpenCore 安装指南
- [CorpNewt](https://github.com/corpnewt) 提供 GenSMBIOS、USBMap
- [1Revenger1](https://github.com/1Revenger1/ECEnabler) 提供 ECEnabler
- [zhen-zen](https://github.com/zhen-zen/YogaSMC) 提供 YogaSMC
- [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X) 提供 RealtekRTL8111
- [BigSurSDXC](https://github.com/daliansky) / 社区维护者提供相关 SD 读卡器与 SATA 支持

### 免责声明
- 本仓库仅供学习与技术交流使用，请严格遵守 Apple 软件许可协议，并在使用前做好重要数据备份。
- 作者不对使用本 EFI 造成的任何数据丢失或硬件故障承担责任。
- 本仓库采用 [MIT License](LICENSE) 开源。
