# 小米 R3G 最终版固件（ImmortalWrt 24.10.6）

最终版：`r3g-firmware 24.10.6-r2`，内核 6.6.133，目标 `ramips/mt7621` / `xiaomi_mi-router-3g`。

## 固件文件

- `immortalwrt-...-squashfs-sysupgrade.bin`：20,440,192 字节（19.49 MiB），OpenWrt 内升级首选
- `...-squashfs-kernel1.bin` / `...-squashfs-rootfs0.bin`：原厂小米固件首次刷入
- `...-initramfs-kernel.bin`：Breed / TFTP 应急
- `...manifest`、`config.r3g.defconfig`、`BUILD-INFO.txt`、`SHA256SUMS`

## 默认值

| 项 | 值 |
|---|---|
| 管理地址 | http://192.168.31.1 |
| SSH | root / r3g2026! |
| 2.4G | Xiaomi_R3G / r3g2026wifi |
| 5G | Xiaomi_R3G_5G / r3g2026wifi5 |

> 首次登录后请立即修改 root 密码和 Wi-Fi 密码。

## 功能

- 4G 模块（option / AT / 3ginfo-lite）
- 4G 转 USB 上网（RNDIS / ECM / NCM / EEM / Huawei-NCM / QMI / MBIM，自动 usbwan）
- OpenClash 0.47.156（首次执行 `openclash-core-install` 下载内核）
- TurboACC：fullcone NAT1 + 软件 flow offloading + BBR
- luci-theme-7dollar 1.0.20（首启自动启用）
- 中文 LuCI / HTTPS / ttyd

## 刷机

### 已装 OpenWrt

```sh
sysupgrade -n /tmp/immortalwrt-ramips-mt7621-xiaomi_mi-router-3g-squashfs-sysupgrade.bin
```

或 LuCI → 系统 → 备份/刷写。

### 原厂小米固件

先开 SSH，把 `kernel1.bin` / `rootfs0.bin` 传到 `/tmp`：

```sh
mtd write ...kernel1.bin kernel1
mtd write ...rootfs0.bin rootfs0
nvram set flag_try_sys1_failed=1
nvram commit
reboot
```

> 不要写 Bootloader / factory 分区。

## 验证

```sh
cat /sys/bus/usb/devices/1-1/idProduct   # 0581
ip -4 addr show eth1                      # 192.168.0.x
ifstatus usbwan
uci get 3ginfo.@3ginfo[0].network         # usbwan
/usr/share/3ginfo-lite/3ginfo.sh json | head -6
```

## 注意

- OpenClash 升级到 0.48.x 时保留 `luci-compat`，否则会报 `module 'luci.cbi.datatypes' not found`。
- dnsmasq-full 升级时的 `resolve_conffiles` / `-opkg` 提示是 opkg 保护本机配置，不是失败。
- R3G 的 MT7621 没有温度传感器，LuCI 不显示 CPU 温度是正常的。
- 官方 kmod 与本内核 vermagic 不匹配，不要在线安装 kmod。

## 致谢

本项目在开发过程中使用/参考了以下开源项目，感谢作者与社区：

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) — 固件源码与基础系统
- [luci-theme-7dollar](https://github.com/itsmaiGe/luci-theme-7dollar) — LuCI 7Dollar 主题
- [OpenClash](https://github.com/vernesong/OpenClash) — OpenClash
- [turboacc](https://github.com/mufeng05/turboacc) — TurboACC（流卸载 / FullCone NAT / BBR）

Thanks to the authors and contributors of these projects.
