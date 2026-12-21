# 诺基亚贝尔 Nokia XG-040G-MD 自编译 PonWrt 固件

本仓库基于开源项目 **wuziwei/ponwrt-AN7581**（上游源头 **pbs05/ponwrt**）与 **ImmortalWrt** 构建，专为搭载达发（Airoha）AN7581 芯片的 **Nokia XG-040G-MD** 光猫定制。

通过 GitHub Actions 实现**每周一、周五自动安全追更**，采用“光猫主路由一体化 + 独立轻量基础服务 + 按需代理内核”架构，兼顾满血 NPU 硬件加速与 512MB 内存长期运行稳定性。

## ✨ 固件核心特性

- **完整光猫与满血硬件加速：** 完整保留达发 AN7581 光口 PON 驱动、OMCI/OAM 认证、2.5G 网口防失锁优化及 NPU/PPE 硬件流量卸载（直连流量跑满线速，CPU 占用极低）。
- **独立全天候加密 DNS 与轻量去广告（关闭代理依然生效）：**
  - 内置 **https-dns-proxy**，为局域网提供全天候阿里/腾讯 DoH 加密解析，彻底消除明文 DNS 泄露。
  - 内置 **adblock-fast** 配合 `dnsmasq-full`，规则直接驻留内存拦截广告，几乎不占额外进程资源。
- **现代化单内核按需分流：**
  - 内置 **PassWall 2 + Sing-box 单内核**，支持按设备 MAC/IP 精确指定走代理，其余普通设备 100% 走硬件加速直连；无需翻墙时可直接关闭总开关释放内核内存。
- **零公网 IP 异地组网：**
  - 集成 **Tailscale**（官方裁剪编译版，禁用 UPX 以保护运行内存），无需公网 IPv4/IPv6 即可随时远程管理光猫后台与家庭内网。
- **安全与内存双加固：**
  - 实时同步 ImmortalWrt 官方安全补丁（含修复时序侧信道漏洞的 Dropbear 与最新内核安全修复）。
  - 内置 **zram-swap** 内存压缩技术，确保 512MB 物理内存长期稳定不溢出。

## 📥 固件下载与文件说明

请前往本仓库右侧的 **Releases** 页面下载最新编译的固件文件：

| 文件名特征 | 用途说明 | 刷入方式 |
| :--- | :--- | :--- |
| `*-ubi-squashfs-sysupgrade.itb` | **日常系统升级包**（最常用） | 登录现有 PonWrt 后台 ->「系统」->「备份/升级」直接上传刷入 |
| `*-ubi-initramfs-recovery.itb` | **U-Boot 救砖恢复包** | 仅在系统无法启动时，按住 Reset 键进入 U-Boot Web 恢复界面刷入 |

⚠ **前置条件：** 本固件适用于已刷入 `an758x-stock2ubi` UBI 分区布局及专用 U-Boot 的 XG-040G-MD 光猫。刷机前请务必确保已在电脑妥善备份原厂 **ri**（MAC/SN 参数）与 **bosa**（光模块校准参数）分区！

## 🚀 刷入后快速配置指南（防冲突规范）

1. **开启光猫拨号与满血硬件加速**
   - 进入「网络」->「接口」->「WAN」，填写宽带账号与密码进行 PPPoE 拨号。
   - 进入「网络」->「防火墙」，同时勾选开启 **软件流量卸载** 与 **硬件流量卸载（Hardware flow offloading）**，确保全屋直连流量满血走 NPU 加速。
2. **配置全天候加密 DNS（https-dns-proxy + dnsmasq-full）**
   - 进入「服务」->「HTTPS DNS 代理」，关闭“自动更新 dnsmasq 配置”与“强制 DNS 重定向”，仅保留阿里 DoH（监听 `127.0.0.1:5053`）与腾讯 DoH（监听 `127.0.0.1:5054`）。
   - 进入「网络」->「DHCP/DNS」，开启“忽略解析文件（忽略运营商 DNS）”，手动将 DNS 转发填写为 `127.0.0.1#5053` 和 `127.0.0.1#5054`。
3. **配置轻量全屋去广告（adblock-fast）**
   - 进入「服务」->「AdBlock Fast」，DNS 后端选择 `dnsmasq.servers`，并行下载数设为 `1~2`，订阅一套轻量去广告规则（如 anti-AD 精简版）并开启每天凌晨自动更新。
4. **配置按设备智能分流（PassWall 2 + Sing-box）**
   - 进入「服务」->「PassWall 2」->「DNS 设置」，直连 DNS 填入 `127.0.0.1:5053`，远程 DNS 设为海外 DoH（走代理出站）。
   - 进入「分流规则」，将局域网、Tailscale 网段（`100.64.0.0/10`）及国内列表设为直连，海外列表设为代理。
   - 进入「访问控制（ACL）」，将 **默认代理模式** 设为 **不代理**，仅将需要翻墙的手机/电脑加入列表指定代理（不用时可直接关闭总开关释放内存）。
5. **配置异地组网（Tailscale）**
   - 通过 SSH 登录光猫执行 `tailscale up --accept-dns=false --advertise-routes=192.168.10.0/24`（替换为你的实际 LAN 网段），在网页控制台授权并开启子网路由即可。

## ⚙ 自动化编译机制

- **自动追更频率：** 每周一、周五（UTC 04:00 / 北京时间 12:00）自动检测上游 PonWrt 与 PassWall 2 源码提交。若上游无更新则自动跳过，有更新则自动增量编译并发布至 Releases。
- **手动应急编译：** 支持在仓库 Actions 页面点击 `Run workflow` 随时手动触发编译。

## 🙏 致谢与上游源码

* [pbs05/ponwrt](https://github.com/pbs05/ponwrt)
* [wuziwei/ponwrt-AN7581](https://github.com/wuziwei/ponwrt-AN7581)
* [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
* [Openwrt-Passwall/openwrt-passwall2](https://github.com/Openwrt-Passwall/openwrt-passwall2)
