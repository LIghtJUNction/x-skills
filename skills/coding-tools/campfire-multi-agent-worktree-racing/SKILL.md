---
name: campfire-multi-agent-worktree-racing
description: 使用开源工具 stretchcloud/campfire（bunx the-campfire）在隔离的 Git Worktree 中并行运行不同编码 Agent（Claude Code、Codex、Goose、Aider、OpenHands）同题竞技并追踪真实成本。
category: coding-tools
quality_score: 84
source_urls:
  - https://x.com/stretchcloud/status/2121918634062704968
  - https://github.com/stretchcloud/campfire
authors:
  - "@stretchcloud"
date_collected: 2026-11-15
---

# `Campfire`：多款编码 Agent 同题并行竞技与成本对比

## 适用场景（When to Use）
- 不想凭感觉（vibes）猜测 Claude Code、Codex、Goose、Aider 或 OpenHands 谁更擅长某个复杂任务，希望让多个不同 Agent 在隔离的 Git Worktree 中同时做同一道题并对比真实结果与 Token 成本。

## 核心功能与使用方法（Features & Usage）
自托管一键启动：

```bash
bunx the-campfire
```

- **Agent Races（多 Agent 赛马）**：将同一个任务同时分发给多个不同后端，各自在独立 Git Worktree 中执行，在一个浏览器标签页内并排对比产出质量。
- **成本仪表盘与自动看板**：追踪每个后端在当前任务上消耗的费用，并根据 Agent 自身的工具调用自动更新看板状态，无需人工手动拖卡片。

## 选型经验提示（Maintenance Caveat）
- 该领域工具迭代极快（例如此前拥有 27k Star 的 Vibe Kanban 在背后公司停运后迅速沉寂）。将工作流深度绑定某个工具前，务必考察其许可证（如 MIT）与维护可持续性。

## 参考来源（References）
- 项目仓库：[stretchcloud/campfire](https://github.com/stretchcloud/campfire)
- 原帖对比分析：[@stretchcloud](https://x.com/stretchcloud/status/2121918634062704968)
