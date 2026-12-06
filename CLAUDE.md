# pixel-11pro-root

Google Pixel 11 Pro（`grizzly`）开源 Root 手册、Magisk 配置清单与原厂未修补 `init_boot.img` 备份仓库。

## 边界（强制）

- **公开开源仓库零敏感信息**：严禁提交任何个人设备序列号、手机号、IMEI、ICCID、私网 IP、密钥或个人已修补镜像（`magisk_init_boot.img` 已由 `.gitignore` 屏蔽）。
- **只存纯原厂 `init_boot.img`**：所有归档镜像必须提取自 Google 官方原厂包并附 `SHA256SUMS.txt`，按 `backups/<BuildID>/` 目录隔离。
- **职责单一**：5G/VoLTE Magisk 模块源码独立维护在 `imelonkid/pixel-mtk-5g`。
