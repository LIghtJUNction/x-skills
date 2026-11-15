---
name: mnemos-continuity-mcp-memory
description: 使用开源本地 MCP 记忆服务 mnemos-continuity（基于 SQLite 与衰减/强化机制）为 Claude Code、Codex、Gemini CLI、Cursor 等 Agent 提供跨会话持久化连续记忆。
category: ai-agents
quality_score: 86
source_urls:
  - https://x.com/IBuzovskyi/status/2121916020017254762
authors:
  - "@IBuzovskyi"
date_collected: 2026-11-15
---

# 基于 Mnemos (mnemos-continuity) 的本地 MCP Agent 连续记忆架构

## 适用场景（When to Use）
- 每次开启新会话都需要向 Claude Code、Codex、Gemini CLI、Hermes、OpenClaw 或 Cursor 重复解释项目偏好、纠错历史与当前工作进度。
- 希望记忆数据完全存储在本地单文件 SQLite（`~/.mnemos`），不依赖外部账号或托管云服务，且卸载工具后记忆文件仍归用户保留。

## 核心原理 / 背景（Core Concept）
Mnemos（由 Riley-Coyote 开源，Apache-2.0 协议，PyPI 包名 `mnemos-continuity`）是一个本地 MCP 服务器，核心机制包括：
1. **12 个 MCP 记忆工具**：Agent 自主决定何时记录持久信息（偏好、纠错、架构决策、当前进度）、召回记忆、修正错误记忆或回答记忆提出的问题；每条笔记会标注写入它的模型名称。
2. **会话唤醒与交接（Handoff）**：Claude Code 与 Codex 在首轮对话前自动加载记忆与上一会话留下的 handoff；其他 MCP Agent 在首次工具调用时加载。在 Claude Code 中，每条消息最多可自动浮现 3 条相关记忆。
3. **仿生记忆衰减与强化**：长期未使用的记忆会进入休眠（dormant）进而归档（archived），但永不物理删除；每次召回都会强化记忆并建立关联；当记忆衰减时系统会追问其“教训”，使经验长于细节保留。

### 项目方盲测基准（2026 年 10 月，对比 Claude Code 内置 memory / CLAUDE.md）
- **3 个月 / 30 项任务**：内置记忆召回率 35% vs Mnemos 65%（成本降低 22%）。
- **2 年 / 64 个密封问题**：14% vs 41%；开启 Agent 全部常规工具时为 22% vs 42%（成本降低 8%）。
- **叠加内置记忆使用**：召回率从 35% 提升至 58%。

## 实操步骤（Step-by-Step）
前置条件：Python 3.10+，macOS 或 Linux（Windows 下记忆核心可用，但定时任务部分需要 macOS/Linux）。

1. **安装并下载本地 Embedding 模型**：
   ```bash
   pip install "mnemos-continuity[mcp,embeddings]"
   mnemos embeddings download
   ```
2. **连接编码 Agent**（不带 `--write` 时仅预览配置变更）：
   ```bash
   # 支持 claude-code, codex, gemini, hermes, openclaw
   mnemos connect claude-code --write

   # Cursor 用户
   mnemos mcp install cursor
   ```
3. **查看与审计当前记忆库**：
   ```bash
   mnemos log
   ```
   该命令会打开本地页面展示 `~/.mnemos` 中存储的全部记忆条目。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **体积与依赖权衡**：安装 `[embeddings]` 额外依赖会拉取 PyTorch（数百 MB）与约 90 MB 的本地模型；若不安装 embeddings，召回将退化为纯关键词匹配。
- **并非代码/文档搜索引擎**：Mnemos 仅保存 Agent 主动提炼的偏好、决策与交接状态，应与现有的代码检索或文档 RAG 并存使用。
- **隐私与后台消耗边界**：默认纯本地 SQLite 运行，无 API key；但“quiet hours”后台整理任务若未在安装时关闭，会通过你自己的 Claude 套餐运行（相关 thinking 会发往 Anthropic）。Gemini embeddings 与 cue judge 仅在手动开启时调用外部服务。
- **卸载残留**：卸载软件会保留 `~/.mnemos` 目录，如需彻底清除需手动删除该目录。

## 验证方式（Verification）
- 执行 `mnemos connect <agent>` 确认配置预览无误后加 `--write` 写入。
- 在新会话中修正 Agent 的某项编码偏好并结束会话，随后新开会话验证其是否在首轮前自动携带上一会话的 handoff 与偏好记忆。
- 运行 `mnemos log` 确认条目已写入本地 `~/.mnemos` SQLite 文件并标注了模型签名。

## 参考来源（References）
- 原帖：https://x.com/IBuzovskyi/status/2121916020017254762 （`@IBuzovskyi`）
