# Hackintosh OpenCore EFI — ASRock H610M / i3-12100F / RX 480

![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.x-blue?logo=apple)
![Bootloader](https://img.shields.io/badge/OpenCore-Release-success)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacPro7%2C1-lightgrey)

![macOS Screenshot](screenshot.png)

OpenCore EFI configuration for **ASRock H610M-HDV/M.2 + Intel Core i3-12100F (Alder Lake) + Sapphire NITRO+ RX 480 OC 4 GB (Polaris)** running **macOS Sequoia**.

> [!IMPORTANT]
> **Before booting**, you **must** generate your own SMBIOS (`MacPro7,1`) using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and fill in `MLB`, `ROM`, `SystemSerialNumber`, and `SystemUUID` under `PlatformInfo -> Generic` in `EFI/OC/config.plist`. They are intentionally left blank in this repository.

---

## Branches

This repository maintains separate branches for each macOS release:

| Branch | macOS Version | Status | Notes |
| :--- | :--- | :--- | :--- |
| **`main`** *(this branch)* | **macOS Sequoia 15.x** | **Recommended** | Smoothest daily performance on AMD Polaris (`RX 480` / Metal 2) with full UI transparency. |
| **[`tahoe`](../../tree/tahoe)** | **macOS Tahoe 26.x** | Working *(Experimental)* | OpenCore `1.0.8`, native Wi-Fi/BT, OTA tested (`26.7.5`). UI *Liquid Glass* is heavier on Polaris (`amdgpu_gfx803`). |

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
| **Audio** | Realtek® ALC897 (`AppleALC`, `layout-id = 98`) |
| **SMBIOS** | `MacPro7,1` |

---

## What Works & What Doesn't

### Working
- ✅ **CPU Power Management** (XCPM enabled via `SSDT-PLUG-ALT` + `ProvideCurrentCpuInfo`; no `CpuTopologyRebuild` needed since i3-12100F has 4 P-cores / 0 E-cores)
- ✅ **Power States** (Sleep, Wake, Restart, and Shutdown working properly)
- ✅ **GPU Hardware Acceleration** (RX 480 Metal 2 native via `WhateverGreen.kext`)
- ✅ **Native Wi-Fi** (Realtek RTL8822CE via `AirportRTW.kext` — works directly in Control Center / macOS Wi-Fi menu)
- ✅ **Native Bluetooth** (`RealtekBluetoothFirmware.kext` + `BlueToolFixup.kext` + mapped internal USB port `HS14`)
- ✅ **Ethernet** (`IntelMausiEthernet.kext`)
- ✅ **Audio** (`AppleALC.kext`, `layout-id = 98`)
- ✅ **USB 2.0 & USB 3.0 Mapping** (12 mapped ports via `USBToolBox` + `UTBMap.kext`: `HS01–HS04`, `HS06`, `HS08–HS09`, `HS14` Internal BT, `SS01–SS04` USB 3.0)
- ✅ **macOS OTA Updates** (`RestrictEvents` with `revpatch=sbvmm,cpuname`)
- ✅ **Apple iServices** (iCloud, App Store, iMessage, FaceTime — requires your own generated `MacPro7,1` SMBIOS)
- ✅ **Dual-Boot Friendly** (`CustomSMBIOSGuid = true` & `UpdateSMBIOSMode = Custom`)

### Not Working / Limitations
- ❌ **AirDrop / Continuity (AWDL)** — Not supported on Realtek RTW88 (`RTL8822CE`). Use [LocalSend](https://localsend.org) as a fast local Wi-Fi alternative.
- ❌ **SIP / SecureBootModel** — `SecureBootModel` is `Disabled` and custom `csr-active-config` (`030A0000`) is set for `AMFIPass` / unsigned kexts.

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
- `Lilu.kext`
- `AMFIPass.kext`
- `AirportRTW.kext` *(Sequoia build, `MinKernel: 24.0.0`)*
- `VirtualSMC.kext`, `SMCProcessor.kext`, `SMCSuperIO.kext`
- `AppleALC.kext`
- `WhateverGreen.kext`
- `RestrictEvents.kext`
- `IntelMausiEthernet.kext`
- `USBToolBox.kext` + `UTBMap.kext` *(12 ports)*
- `RealtekBluetoothFirmware.kext` + `BlueToolFixup.kext`

---

## Recommended BIOS Settings (ASRock H610M)

| Disable | Enable |
| :--- | :--- |
| Fast Boot | Above 4G Decoding |
| Secure Boot | XHCI Hand-off |
| CSM (Compatibility Support Module) | SATA Mode: AHCI |
| CFG Lock *(if option exists; `AppleXcpmCfgLock` is enabled as fallback)* | EHCI/XHCI USB Support |
| Intel SGX / Serial Port *(if present)* | Re-Size BAR *(optional; disable if experiencing GPU boot issues with `ResizeAppleGpuBars = -1`)* |

---

## Notes & Troubleshooting

- **Recommended Sleep / Power Settings (Post-Install)**: Run the following command in Terminal so Sleep/Wake works reliably without hibernation issues:
  ```bash
  sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0
  ```
- **Bluetooth Cold Boot**: If Bluetooth shows off/unavailable after switching from Windows, perform a **full Shut Down and power on (cold boot)** so `RealtekBluetoothFirmware.kext` uploads clean firmware.
- **OTA Updates**: If an OTA installer hangs during reboot, temporarily set `Enabled: false` for `RealtekBluetoothFirmware.kext` and `BlueToolFixup.kext`, complete the update, then re-enable them.
- **Audio Layout**: If your H610M board variant has no audio with `layout-id = 98`, try `66` (or another valid layout for your Realtek codec).

---

## Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, RestrictEvents, BrcmPatchRAM (`BlueToolFixup`), and IntelMausi.
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install Guide.
- [souissiak1-maker/AirportRTW](https://github.com/souissiak1-maker/AirportRTW) for native Realtek Wi-Fi support.
- [USBToolBox](https://github.com/USBToolBox/tool) for USB port mapping.
