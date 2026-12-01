"# 小米 R3G 最终版固件（ImmortalWrt 24.10.6）\n\n\n最终版：`r3g-firmware 24.10.6-r2`，内核 6.6.133，目标 `ramips/mt7621` / `xiaomi_mi-router-3g`。\n\n\n## 固件文件\n\n\n- `immortalwrt-...-squashfs-sysupgrade.bin`：20,440,192 字节（19.49 MiB），OpenWrt 内升级首选\n- `...-squashfs-kernel1.bin` / `...-squashfs-rootfs0.bin`：原厂小米固件首次刷入\n- `...-initramfs-kernel.bin`：Breed / TFTP 应急\n- `...manifest`、`config.r3g.defconfig`、`BUILD-INFO.txt`、`SHA256SUMS`\n\n\n## 默认值\n\n\n| 项 | 值 |\n|---|---|\n| 管理地址 | http://192.168.31.1 |\n| SSH | root / r3g2026! |\n| 2.4G | Xiaomi_R3G / r3g2026wifi |\n| 5G | Xiaomi_R3G_5G / r3g2026wifi5 |\n\n\n> 首次登录后请立即修改 root 密码和 Wi-Fi 密码。\n\n\n## 功能\n\n\n- 4G 模块（option / AT / 3ginfo-lite）\n- 4G 转 USB 上网（RNDIS / ECM / NCM / EEM / Huawei-NCM / QMI / MBIM，自动 usbwan）\n- OpenClash 0.47.156（首次执行 `openclash-core-install` 下载内核）\n- TurboACC：fullcone NAT1 + 软件 flow offloading + BBR\n- luci-theme-7dollar 1.0.20（首启自动启用）\n- 中文 LuCI / HTTPS / ttyd\n\n\n## 刷机\n\n\n已装 OpenWrt：\n\n\n```sh\nsysupgrade -n /tmp/immortalwrt-ramips-mt7621-xiaomi_mi-router-3g-squashfs-sysupgrade.bin\n```\n\n\n原厂小米固件：先开 SSH，把 `kernel1.bin` / `rootfs0.bin` 传到 `/tmp`：\n\n\n```sh\nmtd write ...kernel1.bin kernel1\nmtd write ...rootfs0.bin rootfs0\nnvram set flag_try_sys1_failed=1\nnvram commit\nreboot\n```\n\n\n> 不要写 Bootloader / factory 分区。\n\n\n## 注意\n\n\n- OpenClash 升级到 0.48.x 时保留 `luci-compat`，否则会报 `module 'luci.cbi.datatypes' not found`。\n- dnsmasq-full 升级时的 `resolve_conffiles` / `-opkg` 提示是 opkg 保护本机配置，不是失败。\n- R3G 的 MT7621 没有温度传感器，LuCI 不显示 CPU 温度是正常的。\n- 官方 kmod 与本内核 vermagic 不匹配，不要在线安装 kmod。\n\n"

## 致谢

本项目在开发过程中使用/参考了以下开源项目，感谢作者与社区：

- [luci-theme-7dollar](https://github.com/itsmaiGe/luci-theme-7dollar) — LuCI 7Dollar 主题
- [OpenClash](https://github.com/vernesong/OpenClash) — OpenClash
- [turboacc](https://github.com/mufeng05/turboacc) — TurboACC（流卸载 / FullCone NAT / BBR）

Thanks to the authors and contributors of these projects.
