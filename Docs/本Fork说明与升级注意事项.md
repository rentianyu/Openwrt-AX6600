# 本 Fork 说明与升级注意事项

> 本仓库是 [ones20250/Openwrt-AX6600](https://github.com/ones20250/Openwrt-AX6600) 的个人定制 fork，设备为京东云雅典娜 AX6600（RE-CS-02 / IPQ6010）。
> 上游源码：`ones20250/immortalwrt_ipq` @ **owrt** 分支（上游 main 已于 2026-10-15 停更）。

---

## 一、与原版的差异

### 只构建 PLUS 版
`QCA-ALL.yml` 的 matrix 已固定 `PROFILE: [PLUS]`，不产出 PURE。

### 已移除（相对上游 PLUS）
| 组件 | 移除原因 |
|---|---|
| PassWall2 | 与 OpenClash 冲突，统一用 OpenClash |
| Docker 全家桶（dockerman / docker / dockerd / compose / tini / kmod-veth / kmod-ikconfig / kmod-nf-ipvs） | 1GB 内存不跑容器 |
| AdGuard Home | 已有 adblock + dnsmasq |
| DDNS（luci-app-ddns + 4 个服务商子包） | 已有 frp / tailscale / cloudflared 三条通道 |
| WireGuard（kmod-wireguard / wireguard-tools / luci-proto-wireguard） | 改用 Tailscale |
| Samba4 文件共享 | 不用 SMB |
| **USB 打印机组**（kmod-usb-printer / printer-support / p910nd / luci-app-p910nd） | 家用为 WiFi 网络打印机，走 IPP 631 / RAW 9100 直连打印机，不经过路由器 |
| wolplus / wolultra | WOL 网络唤醒工具，用不上（家里电脑走智能插座电源方案）|

### 新增（相对上游）
| 组件 | 用途 |
|---|---|
| `tailscale`（官方 CLI 版） | 内网穿透 / 组网。不装第三方 luci-app-tailscale —— 它与官方包的 init/config 冲突、UCI schema 不兼容 |
| `frpc` + `luci-app-frpc` | 对接自建 frps |
| `cloudflared` + `luci-app-cloudflared` | Cloudflare Tunnel（服务默认不启用） |
| OpenClash | 主力透明代理（meta 内核按需下载），替代原 PassWall2 |

### 继承上游的新能力
- **Qualcomm PPE 开源硬件加速 + Linux flowtable 硬件卸载**（取代旧的 QSDK NSS offload）
- **SONiC FullCone NAT1**（全锥 NAT，游戏/穿透友好）
- **DoH 待命模式插件**（`https-dns-proxy`，默认禁用不接管 DNS）
- **fstrim 定时**（延长 eMMC 寿命）
- PPE 硬件 QoS（`luci-app-qca-ppe-qos`）、路由器工具（`luci-app-router-tool`）

---

## 二、升级注意事项（务必先读）

### 1. 分区红线
上游 PLUS 包约 160MB，要求 `rootfs` 分区 **> 200MB**（原厂 60MB 分区绝对不能刷 PLUS）。

本机实测（2026-11-29）：

```
overlayfs:/overlay   1.9G   209.9M 已用   1.7G 可用   11%
/dev/mmcblk0p27      109.2G  11.1M 已用  → /opt 独立数据盘
```

根文件系统为 f2fs overlay（`/dev/loop0 → /rom/overlay`），容量充足，可直接刷。

### 2. 「保留配置」不等于「保留整个 overlay」
`sysupgrade` 默认重置内部 Flash 的 overlay 分区。若 Docker / 容器数据位于 overlay，升级前必须先导出到电脑或独立分区。

本机 `/opt`（mmcblk0p27，109GB）是独立分区，**sysupgrade 不会动它**——`/opt` 上的 daily_signin、platmon、unicom、weeny、taskm 等业务脚本与数据不受影响。

### 3. 升级后必须精准清理 NSS 遗留项（本机核对结果）

升级前（旧 NSS 架构固件）本机存在以下遗留项，升级到 PPE 架构后**必须清理**，否则会产生失效的防火墙钩子：

```bash
# 1) NSS 防火墙 include 钩子（本机实测存在，节类型 script、路径 /etc/firewall.d/qca-nss-ecm）
uci show firewall | grep -i nss
#   firewall.qcanssecm=include
#   firewall.qcanssecm.type='script'
#   firewall.qcanssecm.path='/etc/firewall.d/qca-nss-ecm'

# 2) NSS 频率配置（新固件无对应服务，属残留）
cat /etc/config/nss_freq
#   config nss_freq 'settings'
#       option level 'mid'
```

清理命令（**先备份，只删这两项，严禁覆盖整份 firewall 配置**）：

```bash
cp /etc/config/firewall /etc/config/firewall.bak.$(date +%Y%m%d%H%M%S)

# 严格核对后再删：只删指向旧 NSS 脚本的 include 节
if [ "$(uci -q get firewall.qcanssecm)" = "include" ]; then
  case "$(uci -q get firewall.qcanssecm.path)" in
    /etc/firewall.d/qca-nss-ecm|/etc/firewall.d/qca-nss|/etc/firewall.nss|/etc/init.d/qca-nss-ecm)
      uci delete firewall.qcanssecm
      uci commit firewall
      echo "已清理 firewall.qcanssecm"
      ;;
    *) echo "路径不匹配旧 NSS 脚本，保留不动";;
  esac
fi

# NSS 频率配置（可选清理，留着也无害）
mv /etc/config/nss_freq /root/nss_freq.bak.$(date +%Y%m%d%H%M%S)

/etc/init.d/firewall reload
```

> 注意：`firewall.qcanssecm` **只在旧 NSS 固件上存在**。若升级后 `uci show firewall | grep nss` 已无输出，说明保留配置未带入该项，无需处理。

### 4. DoH 插件默认待命
`https-dns-proxy` 随固件安装但**默认不启用**，不会接管 dnsmasq 的 53 端口。若现有 DNS 架构（adblock + dnsmasq 自定义 `address=`）运行良好，保持关闭即可。

### 5. 打印链路与本机无关
打印机是 WiFi 网络机（192.168.10.111），客户端直接走 IPP 631 / 9100，不经过路由器。本固件不包含任何打印共享组件。

---

## 三、刷机后回归清单

- [ ] WiFi：2.4G 信道 3（本机调优值，非上游默认 11）、5G ch36 HE80、SSID / 密码沿用
- [ ] `flow_offloading=1`、dnsmasq `min_cache_ttl=300`
- [ ] adblock allowlist：bilibili 三域 + `jf.10010.com`
- [ ] aiapi 直连：dnsmasq `address=` 两条 + fw4 `aiapi_direct` DNAT
- [ ] 服务：tailscale / cloudflared 隧道（op.xbta.cc）/ frpc / platmon / daily_signin / unicom / weeny / taskm
- [ ] `/opt` 挂载正常（f2fs，109GB）
- [ ] 静态 DHCP 租约、op6 IPv6 DDNS
- [ ] NSS 遗留项已清理（见上）
- [ ] 性能实测：内网 iperf3 吞吐 + 大流量下载时 CPU 占用（对比旧 NSS 架构）
- [ ] 打印：`curl -o /dev/null -w "%{http_code}" http://192.168.10.111:631/` 应 200

---

## 四、构建

```
Actions → QCA-ALL → Run workflow
  - TEST=true  仅生成 .config（约 3 分钟，产物为 Release 里的 Config-*.txt）
  - TEST=false 完整编译（约 1.5~2.5 小时，首次无 ccache）
```

> ⚠️ GitHub 对长期不活动的 fork 仓库会自动禁用 Actions（dispatch 报 422 `Actions has been disabled`，但 API `actions/permissions` 仍显示 enabled）。需本人在网页 https://github.com/rentianyu/Openwrt-AX6600/actions 点一次「I understand my workflows, go ahead and enable them」，API 无法绕过。
