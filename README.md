# Nokia XG-040G-MD 定制版 PonWrt 自动化编译固件

本仓库基于 [wuziwei/ponwrt-AN7581](https://github.com/wuziwei/ponwrt-AN7581)（追踪上游 [pbs05/ponwrt](https://github.com/pbs05/ponwrt) 与 ImmortalWrt 安全更新），专为 **诺基亚贝尔 XG-040G-MD**（达发 Airoha AN7581 四核 1.2GHz / 512MB RAM / 256MB NAND）定制编译。

内置完整的光猫底层 PON 驱动、硬件加速（NPU/PPE）以及轻量化的科学上网、全屋加密 DNS 去广告与设备管控功能，适合**光猫直接拨号（路由模式）**日常主力使用。

---

## ✨ 固件核心特性与预装插件

* **完整光猫与硬件加速支持：** 完整保留达发 AN7581 PON 光口驱动、OMCI/OAM 认证、LED 指示灯修复及 PPPoE/NAT 硬件流量卸载（HWNAT/PPE）。
* **翻墙 + 全屋加密 DNS + 去广告（`PassWall 2` + `Sing-box` 单内核）：**
  * 仅编译 `sing-box` 单内核（支持 VLESS/Reality、VMess、Trojan、Hysteria2 等全主流协议），大幅节省闪存与内存。
  * 支持通过「访问控制」按 MAC/IP 指定少数设备翻墙，其余普通设备直连满血走硬件加速，同时全屋设备统一享受 DoH/DoT 加密 DNS 与规则去广告。
* **零内存占用设备管控（`luci-app-access-control`）：** 基于 `nftables` 原生防火墙实现按 MAC 地址与时间段一键断网控制，无后台驻留进程。
* **内存与安全加固：**
  * 启用 `zram-swap` 内存压缩，确保 512MB 内存加载大型广告规则库稳如泰山。
  * 同步上游最新安全补丁（包含 Dropbear `2026.95+` 修复版本，安全支持 ECDSA 与 Ed25519）。
* **自动化安全追更：** GitHub Actions 每周一、周五自动检测上游仓库与插件源更新，有安全修复自动增量编译并发布至 Releases。

---

## 📥 固件下载与文件说明

请前往本仓库右侧的 **[Releases](../../releases)** 页面下载最新构建的固件文件：

| 文件名关键词 | 用途说明 |
| :--- | :--- |
| `*nokia_xg-040g-md-ubi-squashfs-sysupgrade.itb` | **日常 Web 后台升级包**（已刷入 PonWrt / UBI 分区布局用户直接下载此文件升级） |
| `*nokia_xg-040g-md-ubi-initramfs-recovery.itb` | **U-Boot 救砖恢复包**（仅在系统无法启动时通过 U-Boot Web 恢复界面刷入） |

---

## 🚀 刷机与升级指南

### 1. 已有 PonWrt 系统升级（推荐）
1. 登录当前光猫 PonWrt 管理后台，进入 **「系统 -> 备份/升级」**。
2. 点击 **「生成备份」** 保存当前配置至本地电脑（**重要：请确保你已备份过原厂的 `ri` 与 `bosa` 校准分区**）。
3. 点击 **「刷写固件...」**，上传下载的 `*-sysupgrade.itb` 文件：
   * 若此前为纯净版 PonWrt，可勾选 **「保留配置」** 直接升级；
   * 若此前安装过其他代理插件，建议**取消勾选「保留配置」**进行全新升级，避免旧配置冲突。

### 2. 首次从原厂系统刷机
本固件基于 **UBI 分区布局**，原厂系统请先通过 `an758x-stock2ubi` 工具备份 `ri`、`bosa` 分区并刷入支持 UBI 的 U-Boot 后，再刷入本固件（切勿与 `tcboot` 纯路由布局固件混刷）。

---

## ⚙️ 推荐初始化配置（3 分钟上手）

1. **开启硬件加速：** 进入「网络 -> 防火墙」，勾选 **硬件流量卸载（Hardware flow offloading）** 并保存。
2. **开启全屋加密 DNS 与去广告：**
   * 进入「服务 -> PassWall 2 -> DNS 设置」，将默认 DNS 协议设为 `DoH`（如国内 `https://dns.alidns.com/dns-query`，海外 `https://cloudflare-dns.com/dns-query`）。
   * 在「规则列表」中订阅 `anti-AD` 等去广告规则并设为「屏蔽（Block）」，主界面勾选 **「DNS 重定向」**。
3. **设置指定设备翻墙：**
   * 进入「服务 -> PassWall 2 -> 访问控制」，将默认代理模式设为 **`不代理`**。
   * 在下方客户端列表中填入指定设备的 MAC 地址或静态 IP，单独设为 **`中国列表以外`** 即可。

---

## 🙏 致谢与上游源码

* [pbs05/ponwrt](https://github.com/pbs05/ponwrt)
* [wuziwei/ponwrt-AN7581](https://github.com/wuziwei/ponwrt-AN7581)
* [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
* [Openwrt-Passwall/openwrt-passwall2](https://github.com/Openwrt-Passwall/openwrt-passwall2)
