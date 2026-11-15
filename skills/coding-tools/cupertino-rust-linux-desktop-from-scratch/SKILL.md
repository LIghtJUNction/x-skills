---
name: cupertino-rust-linux-desktop-from-scratch
description: 开源实验项目 Cupertino（GPL-3.0）：完全用 Rust 从零构建的 Linux 桌面栈（自研 GPU 合成器、内核直连输入/netlink/蓝牙守护进程、隔离重启架构与 MCP 桌面控制）。
category: coding-tools
quality_score: 80
source_urls:
  - https://x.com/orafaelfragoso/status/2121927899083063444
  - https://github.com/orafaelfragoso/cupertino
authors:
  - "@orafaelfragoso"
date_collected: 2026-11-15
---

# `Cupertino`：用 Rust 从零构建的模块化 Linux 桌面栈

## 适用场景（When to Use）
- 研究 Rust 编写 Linux 合成器（Compositor）、直连内核（Netlink / Input / Bluetooth）无 C 库依赖的系统架构，或探索原生支持 MCP 的桌面环境。

## 架构亮点（Architecture Highlights）
作者耗时两周从零构建（基于 Arch Linux，GPL-3.0），未复用 GNOME/KDE、NetworkManager、BlueZ、libinput 或 UPower：
- **GPU 合成器与自研 UI 工具包**：自研合成器/窗口管理器与 `CupertinoKit`（提供 C 与 Rust SDK）。
- **直连内核的 Rust 守护进程**：键盘鼠标直接读取内核输入（无 libinput/C 库），网络守护进程通过 Netlink 管理 Wi-Fi/DHCP/rfkill，蓝牙与电源守护进程同样直连内核。
- **故障隔离与自愈**：Dock、菜单栏、控制中心均为围绕合成器运行的独立小进程；任一组件崩溃时合成器自动拉起，桌面不会卡死。
- **AI 原生接口**：`cupertino` CLI 提供面向 AI 的结构化输出，并支持基于用户逐应用授权的 MCP 桌面控制。

## 注意事项（Pitfalls & Gotchas）
- 当前属于极早期实验版本，作者明确提示**尚不适合作为日常主力桌面（Not ready yet for daily driving）**。

## 参考来源（References）
- 项目仓库：[orafaelfragoso/cupertino](https://github.com/orafaelfragoso/cupertino)
- 原帖分享：[@orafaelfragoso](https://x.com/orafaelfragoso/status/2121927899083063444)
