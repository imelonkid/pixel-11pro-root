<div align="center">

# pixel-11pro-root

**Anti-brick Root Handbook, Magisk v31.1 Stack & Verified Stock `init_boot.img` Archive for Google Pixel 11 Pro (`grizzly`).**

[![Device](https://img.shields.io/badge/Device-Pixel%2011%20Pro%20(grizzly)-4285F4?style=flat-square&logo=google&logoColor=white)](#stock-init_bootimg-archive)
[![Android](https://img.shields.io/badge/Android-17%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#stock-init_bootimg-archive)
[![Modem](https://img.shields.io/badge/Modem-MediaTek%20M90%2FT900-10B981?style=flat-square)](#whats-inside)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

**English** | [简体中文](README_zh.md)

</div>

---

## Why This Repo?

Rooting the **Google Pixel 11 Pro (`grizzly`, Tensor G6 + MediaTek M90/T900)** on Android 17 comes with several new quirks compared to older Pixel generations:

- **15+ GB Factory Images**: Google does not distribute `init_boot.img` separately — users otherwise have to download a **15.36 GB** factory zip just to extract an **8 MB** `init_boot.img`.
- **Magisk v31.1 Changes**: Built-in *Systemless Hosts* and *Superuser Access* toggles were removed; legacy ad-blockers like AdAway 6.1.4 fail to locate `/system_ext/bin/su`.
- **MediaTek Modem Shift**: Pixel 11 switched from Samsung Exynos to MediaTek, breaking legacy Qualcomm/Exynos 5G/VoLTE modules on 5G SMS.

This repository provides:
1. **Verified, unmodified stock `init_boot.img` backups** organized by Build ID (with SHA-256 checksums) — download 8 MB instead of 15 GB.
2. **A single-file interactive HTML Handbook** ([`pixel-11-pro-root-handbook.html`](pixel-11-pro-root-handbook.html)) with animated SVG architecture diagrams, Magisk v31.1 settings checklist, recommended module & app stack, deep troubleshooting logs, and Android 17 → 18 OTA upgrade precautions.

---

## Stock `init_boot.img` Archive

> **CRITICAL ANTI-BRICK WARNINGS**
> 1. **Exact Device & Build Match Only**: Run `adb shell getprop ro.product.device && adb shell getprop ro.build.id` first. **NEVER** flash this on Pixel 11 (`cubs`), Pro XL (`kodiak`), Fold (`yogi`), or carrier builds with suffixes (e.g. `.B1`). Mismatched `init_boot.img` causes bootloops.
> 2. **100% Unmodified Stock Images**: Every file here is extracted directly from Google's official factory image. Patch it yourself using official **Magisk / KernelSU / APatch**, and keep the original stock file for `fastboot flash init_boot init_boot.img` recovery.
> 3. **Never Relock Bootloader While Rooted**: Relocking with a patched `init_boot` will brick the device.

| Device | Codename | Android / Build ID | Official Source Factory Image | Size | SHA-256 | Download |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Pixel 11 Pro | `grizzly` | Android 17 · `CD1A.261005.003` (Oct 2026 Global) | `grizzly-cd1a.261005.003-factory-7c6dad8a.zip` (15.36 GB) | 8.0 MiB | [`SHA256SUMS.txt`](backups/CD1A.261005.003/SHA256SUMS.txt) (`1dcb0bc0...`) | [**Download `init_boot.img`**](backups/CD1A.261005.003/init_boot.img?raw=true) |

---

## What's Inside

- **[`pixel-11-pro-root-handbook.html`](pixel-11-pro-root-handbook.html)** — Warm minimalist single-file HTML handbook (download & open in any browser):
  - Animated SVG architecture diagrams (Magisk boot chain + `CarrierConfig` / `com.android.imsstack` flow)
  - Complete **Magisk v31.1** toggle checklist (`Zygisk Next 1.5.3` + `Shamiko 1.2.5` + `bindhosts` + `Pixel MTK 5G`)
  - Companion apps (`Clash Meta`, `Shelter` dual WeChat, `LocalSend`)
  - Real-device troubleshooting logs (FRP proxy bypass, AdAway/su, dual-SIM, `mSmsTL is null`, 67s CSFB data stall)
  - Lossless 4-step OTA upgrade & Android 17 → 18 major upgrade checklist + Fastboot recovery commands
- **[`backups/`](backups/)** — Per-Build unmodified stock `init_boot.img` backups + `SHA256SUMS.txt`.

---

## Quick Root Summary (Pixel 11 Pro)

```bash
# 1. Verify exact device & build
adb shell getprop ro.product.device && adb shell getprop ro.build.id

# 2. Unlock bootloader (wipes userdata; eSIM on eUICC is preserved)
adb reboot bootloader && fastboot flashing unlock

# 3. Push stock init_boot.img, patch with official Magisk (Patch Firmware/Image -> Select from storage)
adb push backups/CD1A.261005.003/init_boot.img /sdcard/Download/
adb pull /sdcard/Download/magisk_patched-XXXXX.img ./magisk_init_boot.img

# 4. Flash init_boot (NOT boot!) & reboot
adb reboot bootloader
fastboot flash init_boot ./magisk_init_boot.img
fastboot reboot
```

### Emergency Unbrick
Hold **Power + Volume Down** (10–15s) to enter Fastboot, then flash back the stock `init_boot.img`:
```bash
fastboot flash init_boot backups/CD1A.261005.003/init_boot.img
fastboot reboot
```

---

## Companion Open-Source Project

- **[`imelonkid/pixel-mtk-5g`](https://github.com/imelonkid/pixel-mtk-5g)** — Clean, zero-`system.prop` Magisk / KernelSU / APatch module to unlock 5G (SA+NSA), VoLTE, 5G SMS & UT on MediaTek-based Pixel 11+ devices (verified on China Mobile & China Unicom).

---

## License

Released under the [MIT License](LICENSE). Official `init_boot.img` binaries remain the property of Google LLC and are archived unmodified for backup/recovery convenience.
