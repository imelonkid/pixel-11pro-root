<div align="center">

# pixel-11pro-root

**Google Pixel 11 Pro（`grizzly`）防变砖 Root 手册、Magisk v31.1 完整配置清单与原厂未修补 `init_boot.img` 归档仓库。**

[![机型](https://img.shields.io/badge/Device-Pixel%2011%20Pro%20(grizzly)-4285F4?style=flat-square&logo=google&logoColor=white)](#原厂-init_bootimg-镜像下载)
[![系统](https://img.shields.io/badge/Android-17%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#原厂-init_bootimg-镜像下载)
[![基带](https://img.shields.io/badge/Modem-MediaTek%20M90%2FT900-10B981?style=flat-square)](#仓库内容一览)
[![协议](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[English](README.md) | **简体中文**

</div>

---

## 为什么创建这个仓库？

给 **Google Pixel 11 Pro（`grizzly`，Tensor G6 + 联发科 M90/T900 基带）** 做 Android 17 Root 时，有很多与老款 Pixel 截然不同的新变化：

- **原厂全量包超过 15 GB**：Google 不单独提供 `init_boot.img`，机友往往要下载 **15.36 GB** 的完整工厂包，只为了抠出一个 **8 MB** 的 `init_boot.img`。
- **Magisk v31.1 界面变化**：移除了内置「系统无感 hosts」和「超级用户访问权限」，老版 AdAway 6.1.4 无法识别 `/system_ext/bin/su`。
- **联发科基带切换**：Pixel 11 起切换为联发科基带，旧高通/三星 5G 模块容易引发 5G 短信发送失败。

本仓库旨在帮助同机型机友**少走弯路、零变砖风险**：
1. **提供经 SHA-256 校验的纯原厂 `init_boot.img` 直接下载**（仅 8 MB，免下 15 GB 原厂包）。
2. **附带单文件离线 HTML 完整手册**（[`pixel-11-pro-root-handbook.html`](pixel-11-pro-root-handbook.html)），包含电子脉冲交互 SVG 架构图、Magisk v31.1 配置清单、模块/App 维护表、深度排障实录与 OTA / Android 18 跨大版本升级指南。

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

## 仓库内容一览

- **[`pixel-11-pro-root-handbook.html`](pixel-11-pro-root-handbook.html)** —— 暖米白极简风格离线手册（下载后浏览器打开）：
  - 2 张带电子脉冲效果的 SVG 架构图（Magisk 启动挂载链路 + 5G `CarrierConfig` / `com.android.imsstack` 消费对比图）
  - **Magisk v31.1** 逐项设置核对表（`Zygisk Next 1.5.3` + `Shamiko 1.2.5` + `bindhosts` + `Pixel MTK 5G`）
  - 配套软件配置（`Clash Meta`、`Shelter` 原生微信双开、`LocalSend`）
  - 真实排障复盘（FRP 代理过检、AdAway 找不到 `su`、双卡与 `mSmsTL is null`、换卡 67 秒断流）
  - 月度 4 步无损保 Root OTA 升级 + Android 17 → 18 跨大版本防变砖清单
- **[`backups/`](backups/)** —— 按 Build 号隔离归档的纯原厂 `init_boot.img` 与 `SHA256SUMS.txt`。

---

## 核心 Root 命令速查（Pixel 11 Pro）

```bash
# 1. 核对精确机型与 Build 号
adb shell getprop ro.product.device && adb shell getprop ro.build.id

# 2. 解锁 Bootloader（清空普通数据；独立 eUICC 芯片里的 eSIM 会保留）
adb reboot bootloader && fastboot flashing unlock

# 3. 推送原版 init_boot.img 到手机，用官方 Magisk 修补（Patch Firmware/Image → Select from storage）
adb push backups/CD1A.261005.003/init_boot.img /sdcard/Download/
adb pull /sdcard/Download/magisk_patched-XXXXX.img ./magisk_init_boot.img

# 4. 刷入 init_boot 分区（切勿刷 boot！）并重启
adb reboot bootloader
fastboot flash init_boot ./magisk_init_boot.img
fastboot reboot
```

### 应急救砖
卡 Google 标志时，长按 **电源键 + 音量下键** 10~15 秒进 Fastboot，刷回对应版本原厂 `init_boot.img` 即可无损恢复：
```bash
fastboot flash init_boot backups/CD1A.261005.003/init_boot.img
fastboot reboot
```

---

## 关联开源项目

- **[`imelonkid/pixel-mtk-5g`](https://github.com/imelonkid/pixel-mtk-5g)** —— 专为联发科基带 Pixel 11+ 打造的纯净 5G（SA+NSA）+ VoLTE + 5G 短信 + UT 解锁模块（中国移动 + 中国联通真机实测全通）。

---

## 开源协议

手册与文档基于 [MIT License](LICENSE) 开源。原厂 `init_boot.img` 版权归 Google LLC 所有，仅作未修改的备份与救砖便民归档。
