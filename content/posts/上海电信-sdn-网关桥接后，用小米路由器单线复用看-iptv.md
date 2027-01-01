+++
title = "上海电信 SDN 网关桥接后，用小米路由器单线复用看 IPTV"
date = 2026-12-30
draft = false
tags = [ "网络", "iptv", "openwrt", "小米路由器", "udpxy" ]
categories = [ "技术" ]
summary = "光猫改桥接后 IPTV 看不了，但上海电信 SDN 网关后台根本没有 VLAN 设置。其实光猫已经把 VLAN 85 透传过来了，直接在小米主路由上起子接口并部署 udpxy，就能让全家设备看上 4K 直播。"
+++

# 上海电信 SDN 网关桥接后，用小米路由器单线复用看 IPTV

把家里的上海电信光猫改成桥接模式后，宽带拨号和内网都清爽了不少，但随之而来一个小问题：IPTV 看不了了。

按网上的常规教程，改完桥接要恢复 IPTV，通常得进光猫后台配置 VLAN 绑定。可我打开 `192.168.1.1` 一看，页面里根本找不到宽带设置和 VLAN 菜单。折腾下来才发现，问题比想象中简单得多：**光猫这边根本不用动**，直接在主路由上把 VLAN 85 接住，再配上 `udpxy`，不仅 IPTV 恢复了，家里所有手机、电脑和电视都能直接连 Wi-Fi 看 4K 直播。

<!--more-->

## 为什么光猫后台没有 VLAN 设置

先看一眼家里的网络设备：

- **光猫**：上海电信智能随选网关（SDN 网关），型号 `BYZR GP1700`（10GEPON），已改桥接。
- **主路由**：小米 BE6500 标准版（已开 SSH，基于 OpenWrt 18.06 / IPQ5332）。

SDN 网关和传统光猫不太一样，它的业务配置都是上海电信云端控制器统一远程下发的。本地 `192.168.1.1` 管理界面被精简得只剩设备状态、重置 LOID 和恢复出厂几个选项，本身就没有开放 WAN 连接或 VLAN 绑定页面。

但换个角度想：既然光猫已经改了桥接，它会不会默认就把 IPTV 的 VLAN 标签透传到主路由的 WAN 口了？如果透传了，就完全不需要去折腾光猫。

## 确认 WAN 口是否已经透传 VLAN 85

SSH 登录小米主路由，先确认当前 WAN 口名称：

```sh
uci get network.wan.ifname
```

我这台机器上返回的是 `eth1.4`。看了一眼 `/etc/config/network`，小米的交换机配置使用了 QinQ（`PortvlanQinqMode = stag`），物理 WAN 口进来之后会打上一层外层标签 `4` 送到 CPU，再由 `eth1.4` 剥离外层标签。这意味着如果光猫发过来的数据包本身带有内层 VLAN 85 标签，在 `eth1.4` 上再建一个 VLAN 85 子接口就能直接收到。

上海电信 IPTV 的组播直播通道走的是 **VLAN 85**。为了不影响正在拨号的 `pppoe-wan`，我做了一个无损测试——建一个临时子接口，并用 `-s /bin/true` 跑一次 DHCP（只测能不能拿到租约，不改任何路由和 DNS）：

```sh
ip link add link eth1.4 name iptv85 type vlan id 85
ip link set iptv85 up
udhcpc -i iptv85 -n -q -t 3 -T 2 -s /bin/true
ip link del iptv85
```

结果立刻返回了租约：

```text
udhcpc: broadcasting discover
udhcpc: broadcasting select for 30.162.x.x, server 30.162.0.1
udhcpc: lease of 30.162.x.x obtained from 30.162.0.1, lease time 1200
```

这就说明光猫改桥接后，**VLAN 85 已经顺着原来那根 WAN 网线透传到主路由了**。同一根网线上同时跑着两条互不干扰的通道：

```text
                ┌── Untagged ──▶ eth1.4 ──▶ pppoe-wan（原有上网）
光猫 ──一根网线──┤
                └── VLAN 85  ──▶ iptv85 ──▶ 组播专网（30.x.x.x）
                                                │
                                             udpxy
                                                │
                             http://192.168.28.1:4022/rtp/...
                                                │
                                   局域网手机 / 电脑 / 电视播放
```

既然主路由已经能拿到 IPTV 专网的 IP，接下来只要把组播转成局域网 HTTP 单播（`udpxy`），全家设备就都能看了，而且不占宽带下行带宽，也不会在 Wi-Fi 里引发组播风暴。

## 踩到的两个小坑

在小米主路由上装 `udpxy` 时，顺手避开了两个比较隐蔽的坑：

### 1. musl 版本不兼容

小米这版固件虽然内核是 5.4，但用户态基于 OpenWrt 18.06，C 库是较老的 **musl 1.1**（32 位 `time_t`）。我一开始随手从 OpenWrt 22.03 源里下了一个 `udpxy`，一运行就报错：

```text
Error relocating /data/etc/iptv/udpxy: __localtime64: symbol not found
```

原因就是 OpenWrt 22.03 之后切换到了 musl 1.2（64 位 `time_t`）。换成 **OpenWrt 21.02.7** 对应架构（`arm_cortex-a7_neon-vfpv4`）的 `udpxy` 包，只有 33KB，提取出来就能直接运行。

### 2. 持久化目录空间

小米路由器根目录 `/` 是只读 SquashFS，`/data` 分区也经常接近写满。但看 `df -h` 会发现 `/data/etc` 挂载在独立的 `sec_cfg` 分区上，通常还有几 MB 可读写空间且重启不丢。把 `udpxy` 二进制和脚本都放在 `/data/etc/iptv/` 里最稳妥。

## 具体配置过程

### 1. 下载并提取 `udpxy`

如果是其他 CPU 架构（例如 ARM64 的 `aarch64_cortex-a53`），先通过 `cat /etc/openwrt_release` 确认 `DISTRIB_ARCH`，替换下面链接中的架构名即可：

```sh
mkdir -p /tmp/udpxy_pkg /data/etc/iptv
curl -sL https://downloads.openwrt.org/releases/21.02.7/packages/arm_cortex-a7_neon-vfpv4/packages/udpxy_1.0-25.0-1_arm_cortex-a7_neon-vfpv4.ipk -o /tmp/udpxy_pkg/udpxy.ipk
cd /tmp/udpxy_pkg && tar -xzf udpxy.ipk && tar -xzf data.tar.gz
cp /tmp/udpxy_pkg/usr/bin/udpxy /data/etc/iptv/udpxy
chmod +x /data/etc/iptv/udpxy
rm -rf /tmp/udpxy_pkg
```

### 2. 编写专用的 DHCP 脚本

为了绝对不影响正常上网，这里不用系统默认的 `udhcpc` 脚本，单独写一个只配置接口 IP 和 `224.0.0.0/4` 组播路由的精简脚本，**不碰默认网关，也不改 `/etc/resolv.conf`**：

```sh
cat << 'EOF' > /data/etc/iptv/udhcpc.script
#!/bin/sh
[ -z "$1" ] && exit 1
case "$1" in
  deconfig)
    ip addr flush dev "$interface" 2>/dev/null
    ;;
  bound|renew)
    ip addr flush dev "$interface" 2>/dev/null
    ip addr add "$ip/${mask:-24}" broadcast "${broadcast:-+}" dev "$interface" 2>/dev/null
    ip route replace 224.0.0.0/4 dev "$interface" 2>/dev/null
    ;;
esac
exit 0
EOF
chmod +x /data/etc/iptv/udhcpc.script
```

### 3. 编写启动脚本并配置开机自启

启动脚本负责建子接口、关 `rp_filter`、强制 IGMPv2、补防火墙规则，以及拉起 `udhcpc` 和 `udpxy`。注意这里做了两处细节处理：
- `udpxy` 加上了 `-a br-lan`，确保只监听局域网，不暴露到公网；
- 开机早期防火墙首次执行脚本时，WAN 口（`eth1.4`）可能还没初始化好，所以如果接口暂时不存在，会在后台循环等待最多 60 秒直到 WAN 口就绪再拉起：

```sh
cat << 'EOF' > /data/etc/iptv/start.sh
#!/bin/sh
IFACE=iptv85
PARENT=$(uci -q get network.wan.ifname)
[ -z "$PARENT" ] && PARENT=eth1.4

apply_iptv() {
  if ! ip link show "$IFACE" >/dev/null 2>&1; then
    ip link add link "$PARENT" name "$IFACE" type vlan id 85 2>/dev/null
  fi
  ip link set "$IFACE" up 2>/dev/null

  sysctl -w net.ipv4.conf.all.rp_filter=0 >/dev/null 2>&1
  sysctl -w net.ipv4.conf.$IFACE.rp_filter=0 >/dev/null 2>&1
  sysctl -w net.ipv4.conf.$IFACE.force_igmp_version=2 >/dev/null 2>&1

  iptables -C INPUT -i "$IFACE" -p igmp -j ACCEPT 2>/dev/null || iptables -I INPUT 1 -i "$IFACE" -p igmp -j ACCEPT
  iptables -C INPUT -i "$IFACE" -p udp -d 224.0.0.0/4 -j ACCEPT 2>/dev/null || iptables -I INPUT 1 -i "$IFACE" -p udp -d 224.0.0.0/4 -j ACCEPT
  iptables -C INPUT -i br-lan -p tcp --dport 4022 -j ACCEPT 2>/dev/null || iptables -I INPUT 1 -i br-lan -p tcp --dport 4022 -j ACCEPT

  PID=$(cat /var/run/udhcpc-iptv85.pid 2>/dev/null)
  if [ -z "$PID" ] || ! kill -0 "$PID" 2>/dev/null; then
    /sbin/udhcpc -i "$IFACE" -p /var/run/udhcpc-iptv85.pid -s /data/etc/iptv/udhcpc.script -b -R >/dev/null 2>&1
  fi

  if ! pidof udpxy >/dev/null 2>&1; then
    /data/etc/iptv/udpxy -a br-lan -p 4022 -m "$IFACE" -c 10 -B 65536 >/dev/null 2>&1
  fi
}

if ip link show "$PARENT" >/dev/null 2>&1; then
  apply_iptv
else
  (
    i=0
    while [ $i -lt 30 ]; do
      if ip link show "$PARENT" >/dev/null 2>&1; then
        apply_iptv
        exit 0
      fi
      sleep 2
      i=$((i + 1))
    done
  ) &
fi
exit 0
EOF
chmod +x /data/etc/iptv/start.sh
```

和之前处理 Quest 3 DNS 转发一样，把脚本挂到 UCI 的 `firewall` include 上。**一定要加上 `reload='1'`**，否则路由器重启后 WAN 口就绪触发 `fw3 reload` 时不会重新执行这个脚本；另外顺手在持久化 `crontab` 里加一条每 5 分钟的保活兜底：

```sh
uci set firewall.iptv_udpxy=include
uci set firewall.iptv_udpxy.type='script'
uci set firewall.iptv_udpxy.path='/data/etc/iptv/start.sh'
uci set firewall.iptv_udpxy.enabled='1'
uci set firewall.iptv_udpxy.reload='1'
uci commit firewall

# 可选：每 5 分钟保活检查，防止异常退出
grep -q '/data/etc/iptv/start.sh' /etc/crontabs/root 2>/dev/null || echo '*/5 * * * * /data/etc/iptv/start.sh >/dev/null 2>&1' >> /etc/crontabs/root
/etc/init.d/cron reload 2>/dev/null

/data/etc/iptv/start.sh
```

等两三秒确认一下状态：

```sh
ip -o -4 addr show iptv85
ip route show 224.0.0.0/4
ps | grep -E 'udpxy|udhcpc' | grep -v grep
```

浏览器访问 `http://192.168.28.1:4022/status`（换成自己的路由器 IP），看到 udpxy 状态页就说明服务端已经就绪。

## 频道源变化与实测播放

这里还有一个容易踩坑的地方：以前网上流传的上海电信组播源大多是 `239.45.x.x:5140`，我实测下来这部分地址基本已经超时停用；现在上海电信的主力直播组播网段已经迁移到了 **`233.18.204.x:5140`**。

我从 GitHub 上的开源列表（`ihipop/Shanghai-IPTV` 的 `tel_mu.m3u8`）拿了一份节目单，把里面的 `rtp://` 批量替换成 `http://192.168.28.1:4022/rtp/` 并去掉末尾的 `?fcc=...` 参数，写脚本逐台抓了一下 MPEG-TS 流同步头（`0x47`）：

- 总计 113 个频道，**111 个实测秒开可播**（仅 2 个失效）。
- 其中包含 **15 个 4K 频道**（CCTV-4K、CCTV16 4K、东方卫视 4K、湖南/江苏/北京/广东卫视 4K、BesTV 电影/记录 4K 等），以及完整的央视、卫视、上海本地台和五星体育。

几个常用频道的转换格式示例：

```text
东方卫视 4K  http://192.168.28.1:4022/rtp/233.18.204.224:5140
CCTV-4K     http://192.168.28.1:4022/rtp/233.18.204.188:5140
CCTV-1      http://192.168.28.1:4022/rtp/233.18.204.52:5140
五星体育     http://192.168.28.1:4022/rtp/233.18.204.58:5140
```

把生成好的 `.m3u` 文件直接丢给各端播放器就能看：

- **电脑**：PotPlayer、VLC
- **电视 / 盒子**：TiviMate、Kodi、酷9、影视仓
- **手机 / Apple TV**：APTV、iPlayTV、VLC

## 附：卸载与还原

如果以后不想用了，删掉 UCI 钩子、停掉进程和子接口，再清空目录即可彻底恢复原状：

```sh
uci delete firewall.iptv_udpxy && uci commit firewall
sed -i '\|/data/etc/iptv/start.sh|d' /etc/crontabs/root 2>/dev/null
/etc/init.d/cron reload 2>/dev/null
killall udpxy 2>/dev/null
kill $(cat /var/run/udhcpc-iptv85.pid 2>/dev/null) 2>/dev/null
ip link del iptv85 2>/dev/null
rm -rf /data/etc/iptv
```
