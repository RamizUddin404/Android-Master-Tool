![Android Master Tool](./assets/banner.svg)

[![Top Language](https://img.shields.io/github/languages/top/RamizUddin404/Android-Master-Tool)](https://github.com/RamizUddin404/Android-Master-Tool)
[![Last Commit](https://img.shields.io/github/last-commit/RamizUddin404/Android-Master-Tool)](https://github.com/RamizUddin404/Android-Master-Tool/commits/master)
[![Python 3.x](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/downloads/)

# Android Master Tool

A command-line console for managing an Android device over **ADB and Fastboot** — from one terminal menu. It detects a connected device, shows its model and connection status, and runs common device tasks without typing raw `adb` / `fastboot` commands.

## What this does

`android_master_tool.py` is a single-file Python tool. It opens a colour terminal dashboard, checks whether a device is connected over USB (or visible in Fastboot mode), and lets you run device operations from a numbered menu — screenshots, APK install/extract, debloating, reboots, bootloader unlock and flashing a patched boot image.

## Features

- **Device detection** — auto-detects a connected device via `adb devices`, shows model and serial; also detects Fastboot mode.
- **Hardware diagnostics** — battery status (`dumpsys battery`) and storage usage (`df -h /data`).
- **Media capture** — take a screenshot and pull it to the PC (`cap_<timestamp>.png`).
- **Batch APK install** — install every `.apk` in a folder in one go.
- **Extract APK** — pull an installed app's APK off the phone by package name.
- **System debloater** — uninstall a package for the current user without root (`pm uninstall -k --user 0`).
- **Input simulator** — type text or send the Home key event to the device.
- **Wireless ADB** — enable ADB over TCP on port 5555 (`adb tcpip 5555`).
- **Device health** — thermal service dump (`dumpsys thermalservice`).
- **Power menu** — reboot normally, to Recovery, or to Bootloader.
- **Fastboot tools** — reboot to bootloader, `fastboot flashing unlock`, and flash a patched boot image (`fastboot flash boot <patched_boot.img>`).
- **Rooting roadmap** — built-in step-by-step guide for unlocking and rooting (enable OEM unlocking, reboot to bootloader, unlock, flash patched boot image).

> Note: the menu lists a few extra entries (App Manager, Network & Ports, Process List, Live Logcat, Screen Config, Logcat Saver) that are not yet implemented in the script — selecting them returns to the menu.

## Install / Usage

### Prerequisites

- **Python 3.x**
- **ADB & Fastboot** installed on your system
- **USB Debugging** enabled on your Android device

### Termux (Android)

```bash
pkg install python git nmap -y
git clone https://github.com/RamizUddin404/Android-Master-Tool.git
cd Android-Master-Tool
python android_master_tool.py
```

### Linux / Windows

```bash
git clone https://github.com/RamizUddin404/Android-Master-Tool.git
cd Android-Master-Tool
python android_master_tool.py
```

Connect your phone with USB Debugging on, pick an action from the menu, and press `Q` to exit.

## Project structure

```text
Android-Master-Tool/
├── android_master_tool.py   # The whole tool — menu UI, ADB/Fastboot wrappers
├── assets/
│   └── banner.svg           # README banner
└── README.md                # This file
```

## Disclaimer

For educational and authorized device management only. It uses official Android APIs (ADB/Fastboot). Unlocking a bootloader and flashing images can erase data or brick a device — **always back up your data first**. The creator is not responsible for misuse, data loss, or damage.

---

Developed by [Ramiz Uddin](https://github.com/RamizUddin404)
