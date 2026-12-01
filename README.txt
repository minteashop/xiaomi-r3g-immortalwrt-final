小米 R3G 最终版固件（ImmortalWrt 24.10.6 / r3g-firmware 24.10.6-r2）快速说明
================================================

固件：immortalwrt-ramips-mt7621-xiaomi_mi-router-3g-squashfs-sysupgrade.bin
大小：20,440,192 字节（19.49 MiB），R3G NAND 镜像上限 121.5 MiB。

管理地址：http://192.168.31.1
SSH：root / r3g2026!
2.4G：Xiaomi_R3G / r3g2026wifi
5G  ：Xiaomi_R3G_5G / r3g2026wifi5

已包含：
  - 4G 模块（option / AT / 3ginfo）
  - 4G 转 USB 上网（RNDIS/ECM/NCM/EEM/Huawei-NCM/QMI/MBIM 驱动 + usbwan 自动接管）
  - ZTE 19d2:0548 虚拟光驱模式自动 eject → 19d2:0581（CDC Ethernet + 4 串口）
  - OpenClash 0.47.156（内核需首次执行 openclash-core-install 下载）
  - TurboACC（fullcone NAT1 + 软件 flow offloading + BBR）
  - luci-theme-7dollar 1.0.20（首启自动启用）
  - 中文 LuCI / HTTPS / ttyd

4G 验证：
  插 4G 模块后看：
    cat /sys/bus/usb/devices/1-1/idProduct     # 应为 0581（不是 0548）
    ip -4 addr show eth1                        # 应有 192.168.0.x
    uci show network | grep -A8 usbwan
    ifstatus usbwan
    ping -c 2 223.5.5.5

3ginfo 验证：
    uci get 3ginfo.@3ginfo[0].device            # /dev/ttyUSB2
    uci get 3ginfo.@3ginfo[0].network           # usbwan
    /usr/share/3ginfo-lite/3ginfo.sh json | head -6
    # conn_time / rx / tx 不应为 "-"

刷机：
  A. 已装 OpenWrt：LuCI 刷 sysupgrade.bin，或
     sysupgrade -n /tmp/...sysupgrade.bin
  B. 原厂小米固件：先开 SSH，然后把 kernel1.bin / rootfs0.bin 传到 /tmp：
     mtd write ...kernel1.bin kernel1
     mtd write ...rootfs0.bin rootfs0
     nvram set flag_try_sys1_failed=1
     nvram commit
     reboot

注意：
  - 不要写 Bootloader / factory 分区。
  - 首次登录后立即修改 root 密码和 Wi-Fi 密码。
  - OpenClash 首次使用：SSH 执行 openclash-core-install，
    或 LuCI → 服务 → OpenClash → 版本更新 → 下载内核。
  - OpenClash 若在线升级到 0.48.x，务必保留 luci-compat：
    缺少它会报 "module 'luci.cbi.datatypes' not found"。
    修复：opkg update && opkg install luci-compat
  - dnsmasq-full 升级时出现 resolve_conffiles / dhcp-opkg / dnsmasq.conf-opkg
    是 opkg 保护本机配置的正常提示，不是失败；不要直接覆盖。
    “udhcpc: no lease, failing” 通常是 wan 口没插网线，4G 的 usbwan 不受影响。
  - R3G 的 MT7621 没有温度传感器，LuCI 不显示 CPU 温度是正常的；
    无 /sys/class/thermal、无 hwmon，不是固件漏编。
  - 官方 kmod 与本内核 vermagic 不匹配，不要在线安装 kmod。

详细过程见：小米R3G-24.10.6-turbo-4G-openclash-编译过程文档.md
