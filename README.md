# 小米 R3G 最终版固件（ImmortalWrt 24.10.6 / r3g-firmware 24.10.6-r4）

最终版：`r3g-firmware 24.10.6-r4`，内核 6.6.133，目标 `ramips/mt7621` / `xiaomi_mi-router-3g`。

## 下载

固件二进制只放在 Releases，仓库根目录仅保留说明与配置：

- 最新版：https://github.com/minteashop/xiaomi-r3g-immortalwrt-final/releases/latest
- r4：https://github.com/minteashop/xiaomi-r3g-immortalwrt-final/releases/tag/v24.10.6-r4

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
- ZTE 19d2:0548 虚拟光驱模式自动 eject 到 19d2:0581
- OpenClash 0.47.156（首次执行 `openclash-core-install` 下载内核）
- TurboACC：fullcone NAT1 + 软件 flow offloading + BBR
- luci-theme-7dollar 1.0.20（首启自动启用）
- 中文 LuCI / HTTPS / ttyd
- **r3g-netgate**：开机先等上游（4G / 有线）拿到地址，再让 OpenClash 启动，避免节点误选导致断网
- **r3g-openclash-tune**：修正 OpenClash「访问检查」在慢速链路上的误报（`--connect-timeout 3` → `8`）

## 开机闸门（r3g-netgate）

配置在 `/etc/config/r3g`：

```sh
config netgate 'netgate'
	option enabled '1'          # 是否启用
	option timeout '180'         # 最长等待秒数
	option check_ip '223.5.5.5'  # 连通性判定 IP
	option check_dns 'www.baidu.com'   # 连通性判定域名
	option interfaces 'usbwan wan'     # 候选出口
```

工作方式：

1. `S95r3g-netgate` 在 OpenClash（`S99openclash`）之前运行；
2. 4G 模块若停在 `19d2:0548` 虚拟光驱模式，先 eject 切到 `0581`；
3. 周期性 `ifup` 候选出口（已 up 的不动，避免无谓的 DHCP 重取）；
4. 判定「有默认路由 且（ping 通 IP 或 DNS 能解析）」；
5. 就绪后放行 → OpenClash 才开始启动；超时（默认 180s）则 fail-open 放行，不卡开机；
6. 上游晚到时，后台观察并在必要时补启动 OpenClash。

查看状态：

```sh
logread | grep r3g-netgate
cat /tmp/r3g-netgate.status
cat /tmp/r3g-netgate.log
```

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
- OpenClash 运行中不要执行 `fw4 reload` / `/etc/init.d/firewall reload`：OpenClash 的看门狗检测到防火墙被外部改动会自停并把 `enable` 置 0。
- OpenClash 升级/重装后，`r3g-openclash-tune` 会在下次开机自动重新打上访问检查修正；也可手动执行 `/etc/init.d/r3g-openclash-tune start`。

## 致谢

本项目在开发过程中使用/参考了以下开源项目，感谢作者与社区：

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) — 固件源码与基础系统
- [luci-theme-7dollar](https://github.com/itsmaiGe/luci-theme-7dollar) — LuCI 7Dollar 主题
- [OpenClash](https://github.com/vernesong/OpenClash) — OpenClash
- [turboacc](https://github.com/mufeng05/turboacc) — TurboACC（流卸载 / FullCone NAT / BBR）

Thanks to the authors and contributors of these projects.
