---
name: microsoft-tokeneconomizer-agent-plugin
description: 使用微软开源插件 TokenEconomizer 从历史 Agent 会话中学习仓库事实并裁剪未使用的工具定义，在 SWE-Bench 上为 Claude Code / Codex / Copilot CLI 降低 18.4%–30.9% Token 成本。
category: ai-agents
quality_score: 83
source_urls:
  - https://x.com/CodeByNZ/status/2121906179588735472
  - https://github.com/microsoft/TokenEconomizer
authors:
  - "@CodeByNZ"
date_collected: 2026-11-15
---

# `TokenEconomizer`：不改 Agent 本体降低 18%–31% Token 消耗

## 适用场景（When to Use）
- 频繁触发 Claude Code、Codex、Copilot CLI 或 Pi 的每周 Token 额度上限。
- 发现 Agent 每次新开会话都在重复探索相同的仓库结构，或每次请求都携带大量从未被调用的工具定义（Tool Definitions）。

## 核心机制（How It Works）
`microsoft/TokenEconomizer` 是一个免费开源插件，直接复用同一仓库中已跑过的历史会话：
1. **沉淀仓库事实**：记住 Agent 在多次会话中反复重新发现的仓库关键事实，避免重复检索与试错。
2. **裁剪无用工具定义**：由于每次 API 请求都会附带全部工具 Schema，插件会停止加载该任务/仓库下从未使用的工具定义。
3. **跨客户端兼容**：支持 Claude Code、Codex、Copilot CLI 与 Pi。
4. **实测收益**：在 SWE-Bench 的 5 组 Agent-Model 组合上实现 **18.4%–30.9%** 的成本下降。

## 参考来源（References）
- 项目仓库：[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)
- 原帖解读：[@CodeByNZ](https://x.com/CodeByNZ/status/2121906179588735472)
