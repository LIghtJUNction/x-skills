---
name: yogurt-local-meeting-mcp
description: 开源本地优先（Local-first）AI 会议纪要与转写工具 Yogurt：无需 Bot 入会，基于 whisper.cpp + llama.cpp 全离线运行，并内置只读本地 MCP Server 供 AI 助手检索会议记录。
category: ai-agents
quality_score: 84
source_urls:
  - https://x.com/michabbb/status/2121921185189667211
  - https://github.com/FrigadeHQ/yogurt
authors:
  - "@michabbb"
date_collected: 2026-11-15
---

# Yogurt：本地优先 AI 会议纪要与内置 MCP Server 方案

## 适用场景（When to Use）
- 需要将 Zoom、Microsoft Teams 或 Google Meet 会议内容自动转写并生成纪要，但出于隐私/合规原因**禁止第三方 Bot 加入会议或将音频上传云端**。
- 希望把历史会议纪要与逐字稿通过 **MCP（Model Context Protocol）** 安全接入本地 AI 助手进行问答与检索。

## 核心特性与技术栈（Tech Stack）
- **开源协议**：MIT License，无需账号，所有字节保留在本地设备。
- **实时转写**：基于 `whisper.cpp` 运行 Whisper（支持 `large-v3-turbo` 或更小模型，支持 99 种语言的多语言模式）；在受支持的 Mac 上结合 Apple `SpeechAnalyzer` 实现实时出词，同时由 Whisper 生成最终保存的逐字稿。
- **本地摘要与问答**：通过 `llama.cpp` 运行本地开源权重模型（如 Gemma 4、gpt-oss 或 Qwen3，按硬件自动/自选匹配）。首次下载约 5 GB–14 GB+ 模型后即可完全离线工作。
- **说话人识别与导出**：支持自动检测 Zoom、Teams、Meet 通话并提示录制；在 macOS 上可读取参会人名称完成说话人归因（Speaker Attribution）；笔记支持文件夹管理、全文检索与 Markdown 导出。
- **内置本地 MCP Server**：提供只读（read-only）本地 MCP 接口，允许 AI 助手读取会议、笔记与逐字稿；默认关闭，开启后在 Mac/Linux 上通过权限为 `0600` 的本地 Socket 提供访问。

## 系统与硬件要求（Requirements）
- **操作系统**：
  - Apple Silicon Mac（macOS 14.4+）
  - Windows 10+（x64）
  - Ubuntu 22.04+（x64）
- **内存**：最低 8 GB RAM（中等配置硬件可选用较小的摘要模型）。

## 注意事项（Pitfalls & Gotchas）
- 首次使用需预留 5 GB–14 GB+ 磁盘空间下载本地语音与语言模型。
- 说话人名称自动归因（读取 Zoom/Teams/Meet 参会人名）目前主要在 macOS 上支持。
- 内置 MCP Server 默认关闭，启用时注意保持其只读与 `0600` Socket 权限配置，避免本地多用户环境越权读取。

## 参考来源（References）
- 项目仓库：[FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt)
- 原帖解析：[@michabbb](https://x.com/michabbb/status/2121921185189667211)
