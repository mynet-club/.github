# mynet-club

> 以「连接选择权」为核心的自主网络系统 — MyNet 全栈网络管理平台。

## 项目一览

### 核心平台

| 仓库 | 说明 | 技术栈 |
|------|------|--------|
| [mynet](https://github.com/mynet-club/mynet) | 网络管理系统 — 节点管理、路由配置、实时监控 | Vue 3 · Quasar |
| [mynet_back](https://github.com/mynet-club/mynet_back) | VPN SaaS 管理后端 — 多租户架构 | Laravel 11 · PHP |
| [mynet_ctl](https://github.com/mynet-club/mynet_ctl) | 控制面板 | PHP |

### 客户端

| 仓库 | 说明 | 技术栈 |
|------|------|--------|
| [mynet_tui](https://github.com/mynet-club/mynet_tui) | 跨平台组网客户端 — 支持 Linux / OpenWrt | Go |
| [mynet_client](https://github.com/mynet-club/mynet_client) | 跨平台网络客户端 — CLI + WebUI | Node.js |
| [mynet_gui](https://github.com/mynet-club/mynet_gui) | GUI 管理界面 | Vue 3 · Quasar |
| [mynet_lua](https://github.com/mynet-club/mynet_lua) | OpenWrt LuCI 管理界面 | Lua |

### 官网 & 生态

| 仓库 | 说明 | 技术栈 |
|------|------|--------|
| [mynet_web](https://github.com/mynet-club/mynet_web) | MyNet 官方网站 | Vue |
| [mynet_javis](https://github.com/mynet-club/mynet_javis) | Javis 个人 AI 助理 — 基于 GNB P2P 穿透服务 | PHP |
| [mynet_utc](https://github.com/mynet-club/mynet_utc) | UDP to TCP 协议转换 | C |
| [net-tools](https://github.com/mynet-club/net-tools) | macOS / Linux / FreeBSD / OpenWrt 网络工具集合 | Shell |

## 架构

```
                        ┌─────────────────┐
                        │   mynet_web     │  ← 官网
                        └────────┬────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
     ┌────────▼────────┐ ┌──────▼──────┐ ┌─────────▼────────┐
     │    mynet_back    │ │    mynet    │ │    mynet_ctl     │
     │   API + Admin    │ │   管理系统   │ │    控制面板       │
     └────────┬────────┘ └──────┬──────┘ └──────────────────┘
              │                 │
              └────────┬────────┘
                       │
       ┌───────────────┼───────────────┐
       │               │               │
  ┌────▼────┐   ┌──────▼──────┐ ┌──────▼──────┐
  │mynet_tui│   │mynet_client │ │ mynet_gui   │
  │  Go TUI │   │ Node.js CLI │ │  Vue GUI    │
  └─────────┘   └─────────────┘ └─────────────┘
```

## 核心能力

- **多租户 SaaS** — 基于 Laravel 的 VPN 服务管理平台，支持多租户隔离
- **跨平台客户端** — Go / Node.js / Vue 多端覆盖，支持 Linux、macOS、OpenWrt
- **P2P 穿透** — 基于 GNB 的个人 AI 助理穿透服务，无需公网 IP
- **网络工具** — 丰富的命令行网络工具集，覆盖 macOS / Linux / FreeBSD / Alpine / OpenWrt

## 许可证

各项目独立授权，详见各仓库 LICENSE。
