## EFI OpenCore for ASRock H610M + i3-12100F + RX 480

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.x-blue.svg)](https://github.com/acidanthera/OpenCorePkg)
[![macOS Sequoia](https://img.shields.io/badge/macOS-Sequoia%2015.x-orange.svg)](https://www.apple.com/macos/sequoia/)
[![SMBIOS](https://img.shields.io/badge/SMBIOS-MacPro7%2C1-success.svg)]()
[![Status](https://img.shields.io/badge/Status-Fully%20Working-brightgreen.svg)]()

![macOS Sequoia Screenshot](screenshot.png)

Ready-to-use OpenCore EFI configuration for **ASRock H610M-HDV/M.2** with **Intel Core i3-12100F** and **Sapphire NITRO+ RX 480 OC 4 GB**.

---

## 💻 Hardware Specifications

| Component | Specification |
| :--- | :--- |
| **Motherboard** | ASRock H610M-HDV/M.2 |
| **CPU** | Intel® Core™ i3-12100F (4 Cores / 8 Threads, up to 4.30 GHz) |
| **GPU** | Sapphire NITRO+ Radeon™ RX 480 OC 4 GB (Metal 3 Supported) |
| **RAM** | Kingston Fury Beast 16GB (2x8GB) DDR4 3200 MT/s Dual-Channel |
| **Audio** | Realtek® ALC897 (`layout-id = 77`) |
| **Ethernet** | Intel® I219-V Gigabit LAN |
| **Wi-Fi / BT** | Realtek RTL8822CE *(Optional kext included)* |
| **Storage** | SATA SSD (TRIM Enabled) / NVMe M.2 |

---

## 📦 Kexts & Versions

| Kext | Version | Function |
| :--- | :--- | :--- |
| **Lilu** | `1.7.3` | Arbitrary kext and process patcher |
| **VirtualSMC** | `1.3.8` | Advanced Apple SMC emulator |
| **SMCProcessor** | `1.3.8` | CPU temperature sensor |
| **SMCSuperIO** | `1.3.8` | Motherboard & fan speed sensor |
| **WhateverGreen** | `1.7.1` | Graphics driver & display patches |
| **AppleALC** | `1.9.8` | Native audio support (`alcid=77`) |
| **IntelMausiEthernet** | `3.0.3` | Intel Gigabit Ethernet LAN driver |
| **RestrictEvents** | `1.1.7` | CPU name cosmetic & OTA update patch |
| **USBPorts** | `1.0` | Custom native USB map (14 Ports + 5 Gbps SuperSpeed) |
| **rtw88** *(Optional)* | `1.0.1` | Realtek RTL8822CE Wi-Fi driver |
| **RealtekBluetoothFirmware** *(Optional)* | `1.0.2` | Realtek Bluetooth firmware injector |

---

## ✅ What's Working

- [x] CPU Power Management & Turbo Boost
- [x] Full GPU Hardware Acceleration (Metal 3 & QE/CI)
- [x] Audio Output & Input (ALC897)
- [x] Intel Gigabit Ethernet LAN
- [x] USB 2.0 & USB 3.0 SuperSpeed (5 Gbps)
- [x] SATA SSD TRIM Support (`ThirdPartyDrives = true`)
- [x] Sleep, Wake, Restart, and Shutdown
- [x] Fast Boot (`LauncherOption = Full`, `Timeout = 2s`)
- [x] Wi-Fi (Realtek RTL8822CE working via Starskiff app)
- [ ] Bluetooth (Realtek RTL8822CE Bluetooth not working on macOS Sequoia)
- [x] iServices (Generate your own serials)

---

## ⚙️ Recommended BIOS Settings

* **Disable**: `CSM`, `Secure Boot`, `Intel SGX`, `CFG Lock`.
* **Enable**: `Above 4G Decoding`, `VT-x`, `AHCI Mode`, `Primary Graphics: PCIe`.

---

## ⚠️ Notes Before Booting

> [!IMPORTANT]
> Please generate your own unique serials using **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)** with the model **`MacPro7,1`** and update the `PlatformInfo -> Generic` section in `config.plist` before signing into your Apple ID / iCloud.

---

## 👏 Credits

* [Apple](https://www.apple.com/) for macOS.
* [Acidanthera](https://github.com/acidanthera) for OpenCore Bootloader and essential kexts.
* [Dortania](https://dortania.github.io/) for the OpenCore Install Guide.
* [OpenCore Simplify](https://github.com/lzhoang2801/OpCore-Simplify) by lzhoang2801.
* [thegwchr](https://github.com/thegwchr) for the Realtek Wi-Fi & Bluetooth project.
