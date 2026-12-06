<div align="center">

# pixel-11pro-root

**Anti-brick Root Handbook, Step-by-Step Checklist, Magisk v31.1 Stack & Verified Stock `init_boot.img` Archive for Google Pixel 11 Pro (`grizzly`).**

[![Device](https://img.shields.io/badge/Device-Pixel%2011%20Pro%20(grizzly)-4285F4?style=flat-square&logo=google&logoColor=white)](#stock-init_bootimg-archive)
[![Android](https://img.shields.io/badge/Android-17%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#stock-init_bootimg-archive)
[![Modem](https://img.shields.io/badge/Modem-MediaTek%20M90%2FT900-10B981?style=flat-square)](#architecture-overview)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

**English** | [简体中文](README_zh.md)

</div>

---

## Why This Repo?

Rooting the **Google Pixel 11 Pro (`grizzly`, Tensor G6 + MediaTek M90/T900)** on Android 17 comes with several key differences from older Pixel generations:

- **15+ GB Factory Images**: Google does not distribute `init_boot.img` separately — users otherwise have to download a **15.36 GB** factory zip just to extract an **8 MB** `init_boot.img`.
- **Magisk v31.1 Changes**: Built-in *Systemless Hosts* and *Superuser Access* toggles were removed; legacy ad-blockers like AdAway 6.1.4 fail to detect `/system_ext/bin/su`.
- **MediaTek Modem Shift**: Pixel 11 moved from Samsung Exynos to MediaTek, breaking legacy Qualcomm/Exynos 5G/VoLTE modules on 5G SMS.

> **Full Offline Handbook**: For deep troubleshooting logs, the full Magisk v31.1 toggle table, MediaTek `CarrierConfig` dual-channel diagrams, and Android 17 → 18 upgrade checklists, download and open [**`pixel-11-pro-root-handbook.html`**](pixel-11-pro-root-handbook.html?raw=true) directly in your browser.

---

## Architecture Overview

![Magisk Boot & Runtime Architecture](assets/magisk-architecture-en.svg)

---

## Stock `init_boot.img` Archive

> **CRITICAL ANTI-BRICK WARNINGS**
> 1. **Exact Device & Build Match Only**: Run `adb shell getprop ro.product.device && adb shell getprop ro.build.id` first. **NEVER** flash this on Pixel 11 (`cubs`), Pro XL (`kodiak`), Fold (`yogi`), or carrier builds with suffixes (e.g. `.B1`). Mismatched `init_boot.img` causes bootloops.
> 2. **100% Unmodified Stock Images**: Every file here is extracted directly from Google's official factory image. Patch it yourself with official **Magisk / KernelSU / APatch**, and keep the original stock file for `fastboot flash init_boot init_boot.img` recovery.
> 3. **Never Relock Bootloader While Rooted**: Relocking with a patched `init_boot` will brick the device.

| Device | Codename | Android / Build ID | Official Source Factory Image | Size | SHA-256 | Download |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Pixel 11 Pro | `grizzly` | Android 17 · `CD1A.261005.003` (Oct 2026 Global) | `grizzly-cd1a.261005.003-factory-7c6dad8a.zip` (15.36 GB) | 8.0 MiB | [`SHA256SUMS.txt`](backups/CD1A.261005.003/SHA256SUMS.txt) (`1dcb0bc0...`) | [**Download `init_boot.img`**](backups/CD1A.261005.003/init_boot.img?raw=true) |

---

## Step-by-Step Root Guide & Checklists (Anti-Brick)

### Pre-Flight Checklist
- [ ] **Carrier unlocked**: In *Settings → System → Developer options*, **OEM unlocking** is toggleable (not greyed out).
- [ ] **Full data backup**: Unlocking the bootloader wipes `userdata` (photos, apps, settings). *Note: eSIM stored on the eUICC chip is preserved.*
- [ ] **Hardware ready**: Battery ≥ 60%, reliable USB cable plugged directly into your computer.
- [ ] **Exact Build verified**: Confirm codename & Build ID before downloading `init_boot.img`.

### Step 1: Install Latest `platform-tools` & Authorize ADB
```bash
# macOS (Windows: download latest Android SDK Platform-Tools zip)
brew install --cask android-platform-tools
adb --version && fastboot --version
adb devices
adb shell getprop ro.product.device && adb shell getprop ro.build.id
```
**Checklist:**
- [ ] `adb devices` shows `device` (not `unauthorized` — tap "Always allow" on the phone popup).
- [ ] `ro.product.device` outputs `grizzly` and `ro.build.id` matches the stock `init_boot.img` you download.

### Step 2: Download & Verify Stock `init_boot.img`
Download the matching `init_boot.img` from the table above (8 MB) and verify its SHA-256:
```bash
shasum -a 256 init_boot.img
# Expected for CD1A.261005.003:
# 1dcb0bc0b4c9940e4505b2529d735cf6eb3d82f03ec3a0ca6ee572005f7fdc87
```
**Checklist:**
- [ ] SHA-256 matches `SHA256SUMS.txt` identically.
- [ ] Keep this unmodified `init_boot.img` in a safe folder as your emergency unbrick backup.

### Step 3: Unlock Bootloader *(Skip if already unlocked)*
```bash
adb reboot bootloader
fastboot devices
fastboot flashing unlock
# On phone: Volume keys -> "Unlock the bootloader" -> Power to confirm
fastboot reboot
```
**Checklist:**
- [ ] Fastboot screen shows `Device state: unlocked` (red) before rebooting.
- [ ] Phone wipes and boots into setup wizard *(if Google FRP blocks offline setup, share your computer's proxy over Wi-Fi Advanced → Manual Proxy to verify your previous PIN)*.
- [ ] Re-enable **Developer options → USB debugging** on the home screen and re-authorize `adb devices`.

### Step 4: Patch `init_boot.img` with Official Magisk
1. Download the latest official Magisk APK from [topjohnwu/Magisk/releases](https://github.com/topjohnwu/Magisk/releases).
2. Install Magisk and push the stock `init_boot.img` to the phone:
   ```bash
   adb install Magisk-*.apk
   adb push init_boot.img /sdcard/Download/
   ```
3. On the phone: open **Magisk** → **Install** → **Patch Firmware/Image** → **Select from storage** *(do NOT pick "Download latest factory image")* → select `Download/init_boot.img` → **LET'S GO** → wait for `All done!`.
4. Pull the patched image back to your computer and verify its size:
   ```bash
   adb shell "ls -lh /sdcard/Download/"
   adb pull /sdcard/Download/magisk_patched-XXXXX.img ./magisk_init_boot.img
   ls -lh init_boot.img magisk_init_boot.img
   ```
**Checklist:**
- [ ] Patched file `magisk_init_boot.img` is **8.0M** (`8,388,608 bytes`), identical in size to stock `init_boot.img` (never 0 bytes).

### Step 5: Flash `init_boot` Partition & Verify Root
```bash
adb reboot bootloader
fastboot devices
fastboot flash init_boot ./magisk_init_boot.img
fastboot reboot
```
**Checklist:**
- [ ] Flashed **`init_boot`** (NEVER `boot`!). Terminal outputs `Writing 'init_boot_a'` (or `_b`) → `OKAY` → `Finished`.
- [ ] After boot, open **Magisk** → tap OK if prompted for additional setup → **Installed** displays the Magisk version (e.g. `31.1`).

### Step 6: Recommended Post-Root Stack
- [ ] **Root Hiding**: Install `Zygisk Next` + `Shamiko`; in Magisk Settings keep built-in **Zygisk OFF**, **Enforce DenyList OFF**, **Restrict Superuser Capabilities OFF**, and check banking/payment apps in **Configure DenyList**.
- [ ] **System-wide Adblock**: Install `bindhosts` module and tap **Action** in Magisk Modules.
- [ ] **5G (SA+NSA) + VoLTE + 5G SMS**: Install companion module [**`imelonkid/pixel-mtk-5g`**](https://github.com/imelonkid/pixel-mtk-5g).

---

## Emergency Unbrick

If the phone gets stuck on the Google logo for > 3 minutes after flashing:
1. Hold **Power + Volume Down** for 10–15 seconds to enter Fastboot.
2. Flash back your verified stock `init_boot.img`:
   ```bash
   fastboot flash init_boot backups/CD1A.261005.003/init_boot.img
   fastboot reboot
   ```
3. If an incompatible Magisk module causes a bootloop, hold **Volume Down** during the boot logo to enter Safe Mode (auto-disables all modules), or run `adb wait-for-device shell magisk --remove-modules`.

---

## Full Interactive Handbook & Companion Project

- **Download Full HTML Handbook**: [**`pixel-11-pro-root-handbook.html`**](pixel-11-pro-root-handbook.html?raw=true) — includes interactive SVG diagrams, full Magisk v31.1 toggle checklist, Shelter dual-WeChat setup, deep troubleshooting logs, and lossless OTA / Android 18 upgrade guide.
- **Companion 5G Module**: [**`imelonkid/pixel-mtk-5g`**](https://github.com/imelonkid/pixel-mtk-5g) — Clean 5G (SA+NSA) & VoLTE module for MediaTek Pixel 11+ devices.

---

## License

Released under the [MIT License](LICENSE). Official `init_boot.img` binaries remain the property of Google LLC and are archived unmodified for backup/recovery convenience.
