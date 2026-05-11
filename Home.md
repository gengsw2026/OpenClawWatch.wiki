# OpenClawWatch 使用指南

## 项目简介

OpenClawWatch 是一款远程监控 Mac 系统状态的 iOS APP。通过 iPhone 实时查看 Mac 的 CPU、内存、磁盘、网络等资源使用情况。

## 功能特性

- **系统监控**：实时 CPU 使用率、内存占用、磁盘空间
- **网络监控**：接口状态、连接数、网关/DNS 信息
- **进程管理**：Top 10 CPU 占用进程列表
- **历史数据**：网络流量趋势图（小时/天/月）
- **远程连接**：支持局域网 + Cloudflare 隧道外网访问

## 技术栈

| 组件 | 技术 |
|------|------|
| iOS 客户端 | SwiftUI |
| 监控服务器 | Python 3 + psutil |
| 远程隧道 | Cloudflare Tunnel |
| 数据存储 | SQLite |
| 域名 | monitor.gengsw.com |

## 快速开始

1. **启动服务器**
   ```bash
   python3 OpenClawWatch_Server.py
   ```

2. **启动 Cloudflare 隧道**
   ```bash
   cloudflared tunnel run openclawwatch
   ```

3. **手机连接**
   - 打开 iOS APP
   - 选择「远程连接」
   - 输入 `https://monitor.gengsw.com`
   - 点击连接

## 项目仓库

- GitHub: https://github.com/gengsw2026/OpenClawWatch
