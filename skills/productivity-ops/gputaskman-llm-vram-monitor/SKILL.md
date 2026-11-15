---
name: gputaskman-llm-vram-monitor
description: Monitor per-process GPU load, VRAM usage, and local LLM weight vs KV-cache memory clues using gputaskman.
category: productivity-ops
quality_score: 73
source_urls:
  - https://x.com/my0x4c/status/2121799915584012462
authors:
  - "@my0x4c"
date_collected: 2026-11-15
---

# `gputaskman`：GPU 进程与本地大模型显存（权重/KV Cache）排查工具

## 适用场景（When to Use）
- 本机 GPU 占用率飙升或显存快满，需要快速定位究竟是哪个进程在消耗资源。
- 运行本地大语言模型（LLM）时，希望查看模型信息以及权重、KV Cache 等显存占用的拆分线索。

## 核心原理 / 背景（Core Concept）
`gputaskman`（GitHub: `shanselman/gputaskman`）是一个面向 GPU 的命令行任务管理器。除了展示基础 GPU 负载与显存总量外，它还会尽量列出具体占用进程，并在检测到本地大模型运行时展示模型信息与权重/KV Cache 的显存拆分线索。

工具会明确区分**直接测量的显存数据**与**推算/估算的模型权重及缓存拆分**，帮助排查显存异常。

## 实操步骤（Step-by-Step）
1. **安装与启动（二选一）**：
   - 使用 `uv` 安装（需 Python 3.11+）：
     ```bash
     uv tool install gputaskman
     gputaskman
     ```
   - 或从 GitHub Releases 下载 Windows 便携版解压后直接运行 `gputaskman.exe`。
2. **常用交互快捷键**：
   - `s`：切换排序方式
   - `a`：显示全部进程
   - `m`：切换简洁 / 详细界面
   - `?`：查看各项指标说明

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **区分实测值与估算值**：该项目仍处于早期开发阶段，部分模型权重与 KV Cache 拆分属于估算值（界面中已标注区别），仅用于排查“显存被谁吃满”的方向性定位，不应作为精确账单。

## 验证方式（Verification）
- 启动 `gputaskman` 后按 `a` 与 `?`，确认能正常列出当前占用 GPU 的进程列表及指标含义说明。

## 参考来源（References）
- 原帖：[@my0x4c](https://x.com/my0x4c/status/2121799915584012462)
- GitHub 仓库：[shanselman/gputaskman](https://github.com/shanselman/gputaskman)
