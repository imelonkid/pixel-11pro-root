<div align="center">

# pixel-11pro-root

**Google Pixel 11 Pro（`grizzly`）防变砖 Root 分步清单、Magisk v31.1 完整配置与原厂未修补 `init_boot.img` 归档仓库。**

[![机型](https://img.shields.io/badge/Device-Pixel%2011%20Pro%20(grizzly)-4285F4?style=flat-square&logo=google&logoColor=white)](#原厂-init_bootimg-镜像下载)
[![系统](https://img.shields.io/badge/Android-17%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#原厂-init_bootimg-镜像下载)
[![基带](https://img.shields.io/badge/Modem-MediaTek%20M90%2FT900-10B981?style=flat-square)](#架构总览)
[![协议](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[English](README.md) | **简体中文**

</div>

---

## 为什么创建这个仓库？

给 **Google Pixel 11 Pro（`grizzly`，Tensor G6 + 联发科 M90/T900 基带）** 做 Android 17 Root 时，有很多与老款 Pixel 截然不同的新变化：

- **原厂全量包超过 15 GB**：Google 不单独提供 `init_boot.img`，机友往往要下载 **15.36 GB** 的完整工厂包，只为了抠出一个 **8 MB** 的 `init_boot.img`。
- **Magisk v31.1 界面变化**：移除了内置「系统无感 hosts」和「超级用户访问权限」，老版 AdAway 6.1.4 无法识别 `/system_ext/bin/su`。
- **联发科基带切换**：Pixel 11 起切换为联发科基带，旧高通/三星 5G 模块容易引发 5G 短信发送失败。

> **完整离线手册**：如需查看全部 Magisk v31.1 开关明细、5G `CarrierConfig` 通道对比图、深度排障实录与明年 Android 17 → 18 跨大版本升级防变砖清单，请点击下载 [**`pixel-11-pro-root-handbook.html`**](pixel-11-pro-root-handbook.html?raw=true) 用浏览器直接打开。

---

## 架构总览

![Magisk 启动挂载与模块运行时交互图](assets/magisk-architecture-zh.svg)

---

## 原厂 `init_boot.img` 镜像下载

> **防变砖红线（刷前必看）**
> 1. **必须一字不差匹配机型与 Build 号**：先执行 `adb shell getprop ro.product.device && adb shell getprop ro.build.id` 核对。**严禁**用于 Pixel 11（`cubs`）、Pro XL（`kodiak`）、Fold（`yogi`）或带运营商后缀的版本（如 `.B1` 软银版），版本不匹配刷入会卡开机。
> 2. **100% 纯原厂未修补镜像**：均直接提取自 Google 官方原厂包，请自行使用官方 **Magisk / KernelSU / APatch** 修补后再刷入，并保留原版用于 `fastboot flash init_boot init_boot.img` 救砖。
> 3. **Root 状态下严禁回锁 Bootloader**：修改过启动镜像回锁会直接变砖。

| 机型 | 代号 | Android / Build 号 | 原厂来源包 | 大小 | SHA-256 校验 | 直接下载 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Pixel 11 Pro | `grizzly` | Android 17 · `CD1A.261005.003`（2026-10 国际版） | `grizzly-cd1a.261005.003-factory-7c6dad8a.zip`（15.36 GB） | 8.0 MiB | [`SHA256SUMS.txt`](backups/CD1A.261005.003/SHA256SUMS.txt)（`1dcb0bc0...`） | [**点击下载 `init_boot.img`**](backups/CD1A.261005.003/init_boot.img?raw=true) |

---

## 防变砖 Root 完整步骤与每步检查清单

### 操作前自检清单
- [ ] **非运营商锁机**：在「设置 → 系统 → 开发者选项」中，**OEM 解锁** 可以正常打开（非灰色）。
- [ ] **备份全部重要数据**：解锁 Bootloader 会清空普通用户数据（*注：独立 eUICC 芯片里的 eSIM 会完好保留*）。
- [ ] **硬件就绪**：电量 ≥ 60%，可靠数据线直插电脑 USB 口。
- [ ] **核对精确版本号**：确认设备代号与 Build 号完全匹配。

### 第 1 步：安装最新版 `platform-tools` 并授权 ADB
```bash
# macOS（Windows 请去官网下载最新 Android SDK Platform-Tools）
brew install --cask android-platform-tools
adb --version && fastboot --version
adb devices
adb shell getprop ro.product.device && adb shell getprop ro.build.id
```
**本步检查清单：**
- [ ] `adb devices` 显示 `device`（若为 `unauthorized`，请在手机弹窗勾选「一律允许」并点允许）。
- [ ] 输出的代号为 `grizzly`，且 Build 号与要下载的 `init_boot.img` **一字不差一致**。

### 第 2 步：下载并校验原厂 `init_boot.img`
从上方表格直接下载对应版本的 `init_boot.img`（8 MB），校验 SHA-256：
```bash
shasum -a 256 init_boot.img
# CD1A.261005.003 应输出：
# 1dcb0bc0b4c9940e4505b2529d735cf6eb3d82f03ec3a0ca6ee572005f7fdc87
```
**本步检查清单：**
- [ ] SHA-256 与 `SHA256SUMS.txt` 完全一致。
- [ ] 电脑保留这份未修改的原版 `init_boot.img` 作为救砖保命底牌。

### 第 3 步：解锁 Bootloader *（已解锁可跳过）*
```bash
adb reboot bootloader
fastboot devices
fastboot flashing unlock
# 手机端：音量键选中 "Unlock the bootloader" → 电源键确认
fastboot reboot
```
**本步检查清单：**
- [ ] Fastboot 界面下方 `Device state` 已变为红色 **`unlocked`**。
- [ ] 清除数据并进入开机向导（*若触发 Google FRP 无离线设置，可开启电脑代理「允许局域网连接」并在手机 Wi-Fi 高级选项填手动代理联网验证原 PIN*）。
- [ ] 进桌面后重新开启 **开发者选项 → USB 调试**，重新运行 `adb devices` 完成授权。

### 第 4 步：使用官方 Magisk 修补 `init_boot.img`
1. 前往官方仓库下载最新稳定版 Magisk APK：[topjohnwu/Magisk/releases](https://github.com/topjohnwu/Magisk/releases)。
2. 安装 Magisk 并推送原版 `init_boot.img` 到手机：
   ```bash
   adb install Magisk-*.apk
   adb push init_boot.img /sdcard/Download/
   ```
3. 手机端打开 **Magisk** → **安装** → **Patch Firmware/Image** → **Select from storage**（*⚠️ 切勿选下载最新官方包*）→ 选中 `Download/init_boot.img` → 点 **LET'S GO** → 等待出现 `All done!`。
4. 拉回电脑并核对文件大小：
   ```bash
   adb shell "ls -lh /sdcard/Download/"
   adb pull /sdcard/Download/magisk_patched-XXXXX.img ./magisk_init_boot.img
   ls -lh init_boot.img magisk_init_boot.img
   ```
**本步检查清单：**
- [ ] 拉回的 `magisk_init_boot.img` 大小精确为 **`8.0M`（`8,388,608 bytes`）**，与原版完全一致（不能为 0 字节）。

### 第 5 步：刷入 `init_boot` 分区并验证 Root
```bash
adb reboot bootloader
fastboot devices
fastboot flash init_boot ./magisk_init_boot.img
fastboot reboot
```
**本步检查清单：**
- [ ] 刷入分区严格为 **`init_boot`**（⚠️ 千万不要刷成 `boot`！），终端输出 `Writing 'init_boot_a'`（或 `_b`）→ `OKAY` → `Finished`。
- [ ] 开机后打开 **Magisk**（若提示修复运行环境点确定重启一次），顶部「当前」显示具体版本号（如 `31.1`），Root 成功！

### 第 6 步：推荐装机收尾清单
- [ ] **隐藏 Root**：刷入 `Zygisk Next` + `Shamiko`；Magisk 设置中保持内置 **Zygisk 关闭**、**遵守排除列表关闭**、**限制超级用户权能关闭**，在「配置排除列表」勾选银行/支付/游戏 App。
- [ ] **全局去广告**：刷入 `bindhosts` 模块，在 Magisk 模块页点击 **「操作（Action）」** 一键生效。
- [ ] **国内 5G (SA+NSA) + VoLTE + 5G 短信**：刷入配套自研模块 [**`imelonkid/pixel-mtk-5g`**](https://github.com/imelonkid/pixel-mtk-5g)。

---

## 应急救砖

若刷完卡在 Google 标志超过 3 分钟：
1. 长按 **电源键 + 音量下键** 10~15 秒强制进入 Fastboot。
2. 刷回原版 `init_boot.img` 无损恢复：
   ```bash
   fastboot flash init_boot backups/CD1A.261005.003/init_boot.img
   fastboot reboot
   ```
3. 若因不兼容模块导致无限重启，开机亮 Logo 时长按 **音量下键** 进安全模式自动禁用全部模块，或电脑运行 `adb wait-for-device shell magisk --remove-modules`。

---

## 完整离线手册与关联项目

- **下载完整离线 HTML 手册**：[**`pixel-11-pro-root-handbook.html`**](pixel-11-pro-root-handbook.html?raw=true)（含双电子脉冲 SVG 架构图、Magisk v31.1 全开关核对表、Shelter 微信双开、深度排障实录、4 步无损 OTA 与 Android 17 → 18 升级指南）。
- **关联 5G 模块仓库**：[**`imelonkid/pixel-mtk-5g`**](https://github.com/imelonkid/pixel-mtk-5g)（专为联发科基带 Pixel 11+ 打造的纯净 5G + VoLTE + 5G 短信模块）。

---

## 开源协议

手册与文档基于 [MIT License](LICENSE) 开源。原厂 `init_boot.img` 版权归 Google LLC 所有，仅作未修改的备份与救砖便民归档。
