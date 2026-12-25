# Hackintosh OpenCore EFI — ASRock H610M / i3-12100F / RX 480 (macOS Tahoe)

![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.x-purple?logo=apple)
![Bootloader](https://img.shields.io/badge/OpenCore-1.0.8-success)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacPro7%2C1-lightgrey)

![macOS Tahoe Screenshot](screenshot.png)

OpenCore `1.0.8` EFI configuration for **ASRock H610M-HDV/M.2 + Intel Core i3-12100F (Alder Lake) + Sapphire NITRO+ RX 480 OC 4 GB (Polaris)** tested on **macOS Tahoe 26.x** (up to `26.7.5` / `25G450`).

> [!IMPORTANT]
> **Before booting**, you **must** generate your own SMBIOS (`MacPro7,1`) using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and fill in `MLB`, `ROM`, `SystemSerialNumber`, and `SystemUUID` under `PlatformInfo -> Generic` in `EFI/OC/config.plist`. They are intentionally left blank in this repository.

> [!NOTE]
> **Performance Note for RX 480 (Polaris) on Tahoe**: Apple no longer bundles precompiled `amdgpu_gfx803` Metal binary archive slices in macOS Tahoe's *Liquid Glass* UI & `iconservicesagent`, causing on-the-fly shader compilation and noticeable icon/app launch delays on Polaris GPUs. For the smoothest daily experience on an RX 480, use the **[`main` (Sequoia)](../../tree/main)** branch instead, or enable **Tinted / Reduce Transparency** on Tahoe.

---

## Branches

| Branch | macOS Version | Status | Notes |
| :--- | :--- | :--- | :--- |
| **[`main`](../../tree/main)** | **macOS Sequoia 15.x** | **Recommended** | Smoothest daily performance on RX 480 (Polaris / Metal 2). |
| **`tahoe`** *(this branch)* | **macOS Tahoe 26.x** | Working *(Experimental)* | OpenCore `1.0.8`, tested up to `26.7.5`, native Wi-Fi/BT & OTA working. |

---

## Hardware Specifications

| Component | Details |
| :--- | :--- |
| **Motherboard** | ASRock H610M-HDV/M.2 (Intel 600-Series) |
| **CPU** | Intel® Core™ i3-12100F (4 Cores / 8 Threads, up to 4.30 GHz — spoofed as Comet Lake) |
| **GPU** | Sapphire NITRO+ Radeon™ RX 480 OC 4 GB (Polaris, Metal 2 Native) |
| **RAM** | Kingston Fury Beast 16GB (2x8GB) DDR4 3200 MT/s Dual-Channel |
| **Wi-Fi / Bluetooth** | Realtek RTL8822CE (`0x0BDA:0xC123`) — Native Wi-Fi & BT |
| **Ethernet** | Intel® I219-V Gigabit LAN (`IntelMausiEthernet.kext`) |
| **Audio** | Realtek® ALC897 (`AppleALC`, `layout-id = 66`) |
| **SMBIOS** | `MacPro7,1` |

---

## What Works & What Doesn't

### Working
- ✅ **CPU Power Management** (XCPM active with Turbo Boost via `SSDT-PLUG-ALT` + `ProvideCurrentCpuInfo`; no `CpuTopologyRebuild` needed for 4P / 0E i3-12100F)
- ✅ **Power States** (Sleep, Wake, Restart, and Shutdown working properly)
- ✅ **GPU Hardware Acceleration** (RX 480 Metal 2 via `WhateverGreen.kext` + `ResizeAppleGpuBars = 0`)
- ✅ **Native Wi-Fi** (`AirportRTW.kext` v2.3.3 Tahoe build — native macOS Wi-Fi menu & Control Center, no companion app needed)
- ✅ **Native Bluetooth** (`RealtekBluetoothFirmware.kext` v1.0.2 + `BlueToolFixup.kext` v2.7.3 + NVRAM BT keys + mapped `HS14` internal port)
- ✅ **Ethernet** (`IntelMausiEthernet.kext` v3.0.3)
- ✅ **Audio** (`AppleALC.kext` v1.9.8, `layout-id = 66`; note: macOS Tahoe may require OCLP AppleHDA root patch depending on build)
- ✅ **USB 2.0 & USB 3.0 Mapping** (12 mapped ports via `USBToolBox` v1.2.0 + `UTBMap.kext`: `HS01–HS04`, `HS06`, `HS08–HS09`, `HS14` Internal BT, `SS01–SS04` USB 3.0)
- ✅ **OpenCanopy GUI Picker** (`Acidanthera\GoldenGate`, 3s timeout)
- ✅ **macOS Tahoe OTA Updates** (tested updating to `26.7.5` with `RestrictEvents` `revpatch=sbvmm,cpuname`)
- ✅ **Apple iServices** (iCloud, App Store, iMessage, FaceTime — requires your own generated `MacPro7,1` SMBIOS)
- ✅ **Dual-Boot Friendly** (`CustomSMBIOSGuid = true` & `UpdateSMBIOSMode = Custom`)

### Not Working / Limitations
- ❌ **AirDrop / Continuity (AWDL)** — Not supported on Realtek RTW88 (`RTL8822CE`). Use [LocalSend](https://localsend.org) as a fast local Wi-Fi alternative.
- ⚠️ **UI / Icon Lag on Polaris (`amdgpu_gfx803`)** — Due to missing `gfx803` Metal binary archive slices in Tahoe (see note above).
- ❌ **SIP / SecureBootModel** — `SecureBootModel` is `Disabled` and `csr-active-config` is `030A0000` (required for `AMFIPass`, `AirportRTW`, and OCLP root patches).

---

## Included Kexts & ACPI

### ACPI (`EFI/OC/ACPI`)
- `SSDT-EC.aml`
- `SSDT-PLUG-ALT.aml`
- `SSDT-RTCAWAC.aml`
- `SSDT-SBUS.aml`
- `SSDT-USBX.aml`
- `SSDT-USB-Reset.aml`

### Kexts (`EFI/OC/Kexts`)
| Kext | Version | Purpose |
| :--- | :--- | :--- |
| `Lilu.kext` | `1.7.3` | Core patch engine |
| `AMFIPass.kext` | `1.4.1` | AMFI compatibility for Tahoe / OCLP & `AirportRTW` |
| `AirportRTW.kext` | `2.3.3` | Native Realtek Wi-Fi (`MinKernel: 25.0.0`, Tahoe build) |
| `AppleALC.kext` | `1.9.8` | Onboard audio (`layout-id = 66`) |
| `RealtekBluetoothFirmware.kext` | `1.0.2` | Realtek Bluetooth firmware uploader |
| `BlueToolFixup.kext` | `2.7.3` | Bluetooth fixup for macOS 12–26 (Tahoe compatible) |
| `IntelMausiEthernet.kext` | `3.0.3` | Intel Ethernet |
| `RestrictEvents.kext` | `1.1.7` | CPU naming (`i3-12100F`), OTA (`sbvmm`), `MacPro7,1` memory warning fix |
| `VirtualSMC.kext` + `SMCProcessor` + `SMCSuperIO` | `1.3.8` | SMC emulation & sensors |
| `USBToolBox.kext` + `UTBMap.kext` | `1.2.0` / `1.1` | 12-port USB mapping (`HS14` BT + `SS01–SS04` USB 3.0) |
| `WhateverGreen.kext` | `1.7.1` | AMD RX 480 graphics patches |

---

## Recommended BIOS Settings (ASRock H610M)

| Disable | Enable |
| :--- | :--- |
| Fast Boot | Above 4G Decoding |
| Secure Boot | XHCI Hand-off |
| CSM (Compatibility Support Module) | SATA Mode: AHCI |
| CFG Lock *(if option exists; `AppleXcpmCfgLock` is enabled as fallback)* | Re-Size BAR *(supported with `ResizeAppleGpuBars = 0`)* |

---

## Post-Install, OTA & Bluetooth Tips

- **Recommended Sleep / Power Settings (Post-Install)**: Run the following command in Terminal so Sleep/Wake works reliably without hibernation issues:
  ```bash
  sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0
  ```
- **OTA Updates**: Temporarily set `Enabled: false` for `RealtekBluetoothFirmware.kext` and `BlueToolFixup.kext` before starting an OTA update, then re-enable them after the update completes.
- **Bluetooth Cold Boot**: Always do a **Shut Down → Power On (cold boot)** after enabling Bluetooth or booting from Windows so `RealtekBluetoothFirmware.kext` initializes cleanly.

---

## Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore (`1.0.8`), Lilu, VirtualSMC, WhateverGreen, AppleALC, RestrictEvents, BrcmPatchRAM (`BlueToolFixup`), and IntelMausi.
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install Guide.
- [souissiak1-maker/AirportRTW](https://github.com/souissiak1-maker/AirportRTW) for native Realtek Wi-Fi support on Tahoe.
- [USBToolBox](https://github.com/USBToolBox/tool) for USB port mapping.
