# 诺基亚贝尔 Nokia XG-040G-MD 自编译 PonWrt 固件

[[https://github.com/mycode2026/XG-040G-MD-PonWrt/actions/workflows/build.yml/badge.svg]](https://github.com/mycode2026/XG-040G-MD-PonWrt/actions/workflows/build.yml)
[[https://img.shields.io/github/v/release/mycode2026/XG-040G-MD-PonWrt]](https://github.com/mycode2026/XG-040G-MD-PonWrt/releases)
[[https://img.shields.io/badge/License-MITNC--1.0-blue.svg]](LICENSE)

本仓库基于开源项目 [wuziwei/ponwrt-AN7581](https://github.com/wuziwei/ponwrt-AN7581)（上游源头 [pbs05/ponwrt](https://github.com/pbs05/ponwrt)）与 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 构建，专为搭载达发（Airoha）AN7581 芯片的 **Nokia XG-040G-MD** 光猫单机型定制。

仓库通过 GitHub Actions 实现**每周一、周五自动追更构建**，采用“光猫主路由一体化 + 独立轻量基础服务 + 按需代理内核”架构，兼顾 NPU 硬件加速与 512MB 内存长期运行稳定性。

## 目录

- [仓库结构](#仓库结构)
- [核心特性](#核心特性)
- [固件下载与文件说明](#固件下载与文件说明)
- [首次登录与快速配置指南](#首次登录与快速配置指南)
- [常见问题（FAQ）](#常见问题faq)
- [自动化编译机制](#自动化编译机制)
- [致谢与上游源码](#致谢与上游源码)
- [许可协议](#许可协议)

## 仓库结构

```text
.
├── .github/workflows/build.yml   # GitHub Actions 自动化检测、构建与发布流程
├── custom.config                 # XG-040G-MD 单机型精简与插件定制配置
├── LICENSE                       # 许可协议（MITNC-1.0）
└── README.md                     # 项目说明与配置指南
```

## 核心特性

- **完整光猫驱动与硬件加速**：基于 `wuziwei/ponwrt-AN7581` 保留达发 AN7581 PON 驱动、OMCI/OAM 认证与 NPU/PPE 硬件流量卸载，配合 `firewall4` / `nftables` 与 2.5G 网口防失锁优化，直连流量可走硬件加速。
- **独立全天候加密 DNS 与轻量去广告（关闭代理依然生效）**：
  - 内置 `https-dns-proxy`（含中文界面）与 `dnsmasq-full`，为局域网提供阿里/腾讯 DoH 加密解析，减少明文 DNS 泄露。
  - 内置 `adblock-fast`（含中文界面），通过 `dnsmasq.servers` 后端在内存内拦截广告，额外进程开销低。
- **单内核按需代理分流**：
  - 仅保留 **PassWall 2 + Sing-box** 单内核（含中文界面、`kmod-nft-tproxy` 与 `kmod-nft-socket` 透明代理模块），支持按设备 MAC/IP 精确指定代理，无需代理时可关闭总开关释放内存。
- **零公网 IP 异地组网**：
  - 集成 **Tailscale**（含 `kmod-tun`），明确禁用 UPX 压缩（`CONFIG_TAILSCALE_USE_UPX` 未启用）以降低运行内存占用。
- **内存与安全加固**：
  - 启用 `zram-swap` 内存压缩，并内置 `ca-bundle`、`ca-certificates` 与 `Dropbear ECC`（`CONFIG_DROPBEAR_ECC=y`）。
  - 集成轻量主题 **Argon**（`luci-theme-argon` / `luci-app-argon-config`，含中文界面）。
- **极致精简**：
  - 仅编译 `nokia_xg-040g-md` 单一机型，禁用无线协议栈（`kmod-mac80211`、`kmod-mt76`）。
  - 屏蔽上游默认携带的初代 PassWall 及其 Rust 组件，以及 `xray-core`、`naiveproxy`、`hysteria`、`brook`、`trojan-plus`、`shadowsocksr-libev`、`v2ray-plugin` 等多余依赖。

## 固件下载与文件说明

请前往本仓库 [Releases](https://github.com/mycode2026/XG-040G-MD-PonWrt/releases) 页面下载最新构建的固件文件：

| 文件名 | 用途说明 | 刷入方式 |
| :--- | :--- | :--- |
| `*-ubi-squashfs-sysupgrade.itb` | **日常系统升级包**（标准版） | 登录 PonWrt 后台 ->「系统」->「备份/升级」上传刷入 |
| `*-ubi-initramfs-recovery.itb` | **U-Boot 救砖恢复包**（标准版） | 系统无法启动时，按住 Reset 键进入 U-Boot Web 恢复界面刷入 |
| `*-ubi-usb-sfp-squashfs-sysupgrade.itb` | **日常系统升级包**（上游 `USB-SFP` 变体） | 仅适用于需要上游 `usb-sfp` 变体的设备/场景；日常普通改 UBI 用户优先选标准版 |
| `*-ubi-usb-sfp-initramfs-recovery.itb` | **U-Boot 救砖恢复包**（上游 `USB-SFP` 变体） | 对应 `usb-sfp` 变体的救砖恢复包，仅在系统无法启动时通过 U-Boot 刷入 |

> **前置条件**：本固件适用于已刷入 `an758x-stock2ubi` UBI 分区布局及专用 U-Boot 的 XG-040G-MD 光猫。刷机前请务必在电脑妥善备份原厂 **ri**（MAC/SN 参数）与 **bosa**（光模块校准参数）分区！

## 首次登录与快速配置指南

默认管理信息（PonWrt / OpenWrt 初始值）：
- **后台地址**：`http://192.168.1.1`
- **用户名**：`root`
- **密码**：无（首次登录后请立即修改管理密码）

防冲突推荐配置步骤：

1. **开启光猫拨号与硬件加速**
   - 进入「网络」->「接口」->「WAN」，填写宽带账号与密码进行 PPPoE 拨号。
   - 进入「网络」->「防火墙」，同时勾选开启 **软件流量卸载** 与 **硬件流量卸载（Hardware flow offloading）**。
2. **配置全天候加密 DNS（`https-dns-proxy` + `dnsmasq-full`）**
   - 进入「服务」->「HTTPS DNS 代理」，关闭“自动更新 dnsmasq 配置”与“强制 DNS 重定向”，仅保留阿里 DoH（监听 `127.0.0.1:5053`）与腾讯 DoH（监听 `127.0.0.1:5054`）。
   - 进入「网络」->「DHCP/DNS」，开启“忽略解析文件（忽略运营商 DNS）”，将 DNS 转发手动填写为 `127.0.0.1#5053` 和 `127.0.0.1#5054`。
3. **配置轻量去广告（`adblock-fast`）**
   - 进入「服务」->「AdBlock Fast」，DNS 后端选择 `dnsmasq.servers`，并行下载数设为 `1~2`，订阅轻量去广告规则（如 anti-AD 精简版）并开启每天凌晨自动更新。
4. **配置按设备智能分流（PassWall 2 + Sing-box）**
   - 进入「服务」->「PassWall 2」->「DNS 设置」，直连 DNS 填入 `127.0.0.1:5053`，远程 DNS 设为海外 DoH（走代理出站）。
   - 进入「分流规则」，将局域网、Tailscale 网段（`100.64.0.0/10`）及国内列表设为直连，海外列表设为代理。
   - 进入「访问控制（ACL）」，将 **默认代理模式** 设为 **不代理**，仅将需要代理的设备加入列表（无需时可直接关闭总开关释放内存）。
5. **配置异地组网（Tailscale）**
   - 通过 SSH 登录光猫执行：
     ```sh
     tailscale up --accept-dns=false --advertise-routes=192.168.10.0/24
     ```
     将 `192.168.10.0/24` 替换为你的实际 LAN 网段，然后在 Tailscale 控制台授权并开启子网路由。

## 常见问题（FAQ）

- **升级固件时要不要勾选“保留配置”？**
  - 同架构日常追更通常可以保留配置；如果出现插件报错、LuCI 菜单异常或跨大版本变更（例如调整过 DNS/代理组件），建议先在后台备份配置，再不保留配置刷入后按需手动恢复。
- **关闭 PassWall 2 后，怎么确认加密 DNS 还在工作？**
  - 在 SSH 执行 `ps | grep https-dns-proxy` 确认进程存活，再执行 `nslookup baidu.com 127.0.0.1#5053`（或查看「服务」->「HTTPS DNS 代理」状态页）验证 DoH 解析正常。
- **刷错包或改坏网络进不去后台怎么办？**
  - 断电后按住 Reset 键再通电进入 U-Boot Web 恢复界面，上传对应版本的 `*-initramfs-recovery.itb` 恢复后再重新刷入 `sysupgrade` 包。

## 自动化编译机制

工作流定义见 [`.github/workflows/build.yml`](.github/workflows/build.yml)：

- **定时追更**：每周一、周五 `UTC 04:00`（北京时间 `12:00`）自动检测 `wuziwei/ponwrt-AN7581` 与 `Openwrt-Passwall/openwrt-passwall2` 的最新提交指纹（记录于 Release 正文 `HASH:` 字段）。若与上次 Release 指纹一致则自动跳过，否则增量编译并发布至 Releases。
- **构建优化**：使用 `actions/cache@v4` 缓存 `.ccache`、`dl` 及 `staging_dir/host*`，并开启 `CONFIG_RUST_DOWNLOAD_PREBUILT_LLVM=y` 加速 PON Rust 组件构建。
- **手动触发（Actions -> `Run workflow`）**：
  - `force_build`：即使上游无新提交也强制重新编译。
  - `merge_immortalwrt`：额外拉取并合并 `immortalwrt/immortalwrt` `master` 分支（`-X ours`），用于紧急合并上游主干内核安全补丁。

## 致谢与上游源码

- [pbs05/ponwrt](https://github.com/pbs05/ponwrt)
- [wuziwei/ponwrt-AN7581](https://github.com/wuziwei/ponwrt-AN7581)
- [immortalwrt/immortalwrt](https://github.com/immortalwrt/immortalwrt)
- [Openwrt-Passwall/openwrt-passwall2](https://github.com/Openwrt-Passwall/openwrt-passwall2)
- [Openwrt-Passwall/openwrt-passwall-packages](https://github.com/Openwrt-Passwall/openwrt-passwall-packages)

## 许可协议

本仓库配置文件与文档采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)（`LicenseRef-MITNC-1.0`）：在 MIT 许可基础上，明确排除 Anthropic 及其关联方、爬虫与模型训练使用。上游组件与固件源码遵循各自开源仓库的许可协议。
