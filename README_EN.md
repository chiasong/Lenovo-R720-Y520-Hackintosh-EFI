# Lenovo Legion R720 / Y520 Hackintosh OpenCore EFI

**English** | [中文](README.md)

A cleaned, SMBIOS-sanitized, hardware-verified OpenCore EFI configuration for the **Lenovo Legion R720-15IKBN / Y520-15IKBN**.

| Item | Info |
| --- | --- |
| Laptop Model | Lenovo Legion R720-15IKBN / Y520-15IKBN |
| Bootloader | OpenCore `1.0.8` (Release, `REL-108-2026-09-27`) |
| Tested macOS | macOS Ventura `13.7.8` (`22H730`) |
| SMBIOS | `MacBookPro14,3` |
| Boot Args | `keepsyms=1 -wegnoegpu unfairgva=7 igfxhpdafix=1 igfxcdclkfix=1 igfxrpsc=1` |

---

## Hardware Specifications

| Component | Hardware / Chipset | Notes |
| --- | --- | --- |
| CPU | Intel Core i7-7700HQ (Kaby Lake, 4C/8T, 2.8 GHz) | Native CPU power management (`SSDT-PLUG.aml`) |
| iGPU | Intel HD Graphics 630 (`0x591b`) | 2048 MB VRAM, Metal 3, 4K@60Hz via USB-C / DP |
| dGPU | NVIDIA GeForce GTX 1050 / 1050 Ti / 1060 | Disabled via `SSDT-dGPU-Off.aml` + `-wegnoegpu` |
| Chipset | Intel HM175 (100 Series) | With `SATA-100-series-unsupported.kext` |
| Audio | Realtek ALC235 (`0x10EC0235`) | AppleALC `layout-id = 14` (speakers, mic, DP/HDMI audio) |
| Ethernet | Realtek RTL8111/8168 (`0x10ec:0x8168`) | `RealtekRTL8111.kext` v2.5.0 |
| Wi-Fi & Bluetooth | Swapped Broadcom BCM94360 series (`0x14e4:0x43a0` / `BCM20702B0`) | Native Apple AirPort on Ventura (AirDrop, Handoff, Universal Control, Auto Unlock) |
| Card Reader | O2 Micro SD Card Reader (`0x1217:0x8621`) | `BigSurSDXC.kext` v1.9.0 + `SSDT-SDXC.aml` + `AppleSDXC` exclude |
| Storage | SATA SSD (Intel 600p NVMe `0x8086:0xf1a5` shielded) | See notes below if using a compatible NVMe SSD |
| Display | 15.6" FHD IPS (`LG Display LP156WF6-SPK6`) | EDID override included + external 4K@60Hz via USB-C / DisplayPort |
| Input | PS/2 Keyboard & Trackpad | `VoodooPS2Controller.kext` v2.3.7 + `SSDT-PS2K.aml` + `BrightnessKeys` + `YogaSMC` |

---

## Status

### Working
- [x] Native CPU Turbo Boost and power management
- [x] Intel HD Graphics 630 acceleration (Metal 3, 2048 MB VRAM)
- [x] Built-in backlight control and brightness keys (`SSDT-PNLF.aml` + `BrightnessKeys.kext`)
- [x] External 4K@60Hz display and audio output via USB-C / DisplayPort
- [x] Internal speakers, internal microphone, and Bluetooth audio
- [x] Gigabit Ethernet (Realtek RTL8111/8168)
- [x] Broadcom Wi-Fi & Bluetooth (AirDrop, Handoff, Universal Control, Auto Unlock)
- [x] Battery percentage and status (`ECEnabler` + `SMCBatteryManager`)
- [x] Keyboard, trackpad gestures, and Lenovo function keys (`YogaSMC`)
- [x] O2 Micro SD Card Reader
- [x] Custom USB port mapping (`USBMap.kext` for `MacBookPro14,3`)
- [x] Sleep and wake (with the `pmset` commands below)
- [x] Hardware video decoding / DRM (`unfairgva=7`)

### Not Working / Disabled
- [ ] NVIDIA discrete GPU (unsupported on macOS; disabled via `SSDT-dGPU-Off.aml` and `-wegnoegpu` to save power and reduce heat)

---

## Important Notes Before Use

1. **Generate Your Own SMBIOS**
   `EFI/OC/config.plist` in this repository uses sanitized placeholders. Before booting, generate fresh `MacBookPro14,3` values with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and replace the following under `PlatformInfo -> Generic`:
   - `MLB`
   - `SystemSerialNumber`
   - `SystemUUID`
   - `ROM` (your Ethernet MAC address or a random 6-byte hex value)

2. **M.2 NVMe Slot Shield (Intel 600p)**
   `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x1D,0x0)/Pci(0x0,0x0)` sets `class-code = <FF FF FF 00>` to disable an incompatible Intel 600p NVMe SSD (`0x8086:0xf1a5`). If you use a macOS-compatible NVMe SSD, **delete** this entry.

3. **Built-in Display EDID Override (`LG LP156WF6-SPK6`)**
   `AAPL00,override-no-connect` under `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x2,0x0)` is specific to the `LG Display LP156WF6-SPK6` panel. If your laptop has a different panel and shows screen issues, remove or replace this key.

4. **Wi-Fi / Bluetooth Differences**
   - This EFI targets a swapped **Broadcom BCM94360** card, which works natively on **macOS Ventura 13**.
   - If you use a stock **Intel** Wi-Fi card, add `AirportItlwm.kext` (or `itlwm.kext`), `IntelBluetoothFirmware.kext`, and `BlueToolFixup.kext` (plus `IntelBTPatcher.kext` if needed) and update `config.plist`.
   - On **macOS Sonoma 14+**, Broadcom cards require `IOSkywalkFamily` downgrade and OCLP root patches.

5. **Custom `WhateverGreen.kext` (R720-mod v1.7.2)**
   This EFI ships a customized `WhateverGreen.kext` (`R720-mod Ventura 13.7.8 CDCLK fix`) paired with `igfxhpdafix=1 igfxcdclkfix=1 igfxrpsc=1` to fix Kaby Lake CDCLK / hotplug issues on Ventura 13.7.8. **Do not blindly overwrite it with stock WhateverGreen.**

6. **SIP Configuration**
   `csr-active-config` is currently `EF0F0000` (Base64: `7w8AAA==`, SIP disabled). If you want SIP enabled, change it to `00000000` (Base64: `AAAAAA==`).

---

## Recommended BIOS Settings

- **Secure Boot**: `Disabled`
- **SATA Controller Mode**: `AHCI`
- **Graphic Device**: `Switchable Graphics` (or `UMA Only`)
- **Fast Boot**: `Disabled`
- **Intel Virtualization Technology (VT-x)**: `Enabled`
- **Intel VT-d**: `Disabled` (or enabled with `DisableIoMapper = true`, which is already set)
- **CFG Lock**: If unavailable in BIOS, `AppleXcpmCfgLock = true` is already enabled

---

## Post-Install Sleep / Power Management (`pmset`)

Run the following commands in Terminal for reliable sleep and wake:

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

## Kexts

16 enabled kext bundles (19 entries in `Kernel -> Add` including `VoodooPS2Controller` PlugIns):

| Kext | Version | Purpose |
| --- | --- | --- |
| `Lilu.kext` | `1.7.2` | Kernel patching framework |
| `VirtualSMC.kext` | `1.3.8` | SMC emulation core |
| `FeatureUnlock.kext` | `1.1.8` | Unlocks Sidecar, Universal Control, etc. |
| `USBMap.kext` | `1.0` | Custom USB port map (`MacBookPro14,3`) |
| `BigSurSDXC.kext` | `1.9.0` | O2 Micro SD card reader driver (with `AppleSDXC` block) |
| `ECEnabler.kext` | `1.0.6` | Enables reading multi-byte EC battery fields |
| `YogaSMC.kext` | `1.5.3` | Lenovo EC / VPC hotkeys and sensors |
| `CpuTscSync.kext` | `1.1.2` | Synchronizes CPU TSC across cores |
| `WhateverGreen.kext` | `1.7.2` (`R720-mod`) | iGPU patching with Ventura 13.7.8 CDCLK / hotplug fix |
| `AppleALC.kext` | `1.9.5` | Onboard audio (Realtek ALC235, `layout-id = 14`) |
| `SMCBatteryManager.kext` | `1.3.8` | Battery monitoring and status |
| `SMCProcessor.kext` | `1.3.8` | CPU temperature monitoring |
| `VoodooPS2Controller.kext` | `2.3.7` | PS/2 keyboard & trackpad (`VoodooInput 1.1.6`, `VoodooPS2Keyboard`, `VoodooPS2Trackpad`) |
| `BrightnessKeys.kext` | `1.0.3` | Hardware brightness key events |
| `RealtekRTL8111.kext` | `2.5.0` | Realtek Gigabit Ethernet driver |
| `SATA-100-series-unsupported.kext` | `0.5.1` | Intel 100 Series SATA controller support |

---

## ACPI SSDTs

17 enabled `.aml` tables alongside `GPRW -> XPRW` and `_OSI -> XOSI` ACPI rename patches:

| SSDT | Purpose |
| --- | --- |
| `SSDT-PLUG.aml` | Injects `plugin-type = 1` for native CPU power management |
| `SSDT-OC-XOSI.aml` | OS emulation paired with `_OSI -> XOSI` rename |
| `SSDT-PNLF.aml` | Laptop backlight device |
| `SSDT-EC.aml` | Fake macOS-compatible Embedded Controller |
| `SSDT-SBUS.aml` | SMBus (`BUS0`) device fix |
| `SSDT-DMAC.aml` | DMAC device fix |
| `SSDT-MCHC.aml` | MCHC device fix |
| `SSDT-MEM2.aml` | MEM2 device fix |
| `SSDT-SLPB.aml` | Sleep button device |
| `SSDT-GPRW.aml` | Prevents instant wake paired with `GPRW -> XPRW` |
| `SSDT-dGPU-Off.aml` | Disables NVIDIA dGPU power |
| `SSDT-ALS0.aml` | Fake Ambient Light Sensor for brightness persistence |
| `SSDT-PMCR.aml` | PMCR device fix |
| `SSDT-PS2K.aml` | PS/2 keyboard mapping patch |
| `SSDT-ECRW.aml` | Lenovo EC read/write helper |
| `SSDT-SDXC.aml` | O2 Micro SD card reader properties |
| `SSDT-USBX.aml` | USB power properties (Darwin only) |

---

## Credits & Disclaimer

### Credits
- [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, FeatureUnlock, CpuTscSync, VoodooPS2, and BrightnessKeys
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) OpenCore Install Guide
- [CorpNewt](https://github.com/corpnewt) for GenSMBIOS and USBMap
- [1Revenger1](https://github.com/1Revenger1/ECEnabler) for ECEnabler
- [zhen-zen](https://github.com/zhen-zen/YogaSMC) for YogaSMC
- [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X) for RealtekRTL8111
- Community contributors for `BigSurSDXC` and `SATA-100-series-unsupported`

### Disclaimer
- This repository is provided for educational purposes. Back up your data before making any EFI or system changes.
- The author assumes no responsibility for any data loss or hardware damage.
- Released under the [MIT License](LICENSE).
