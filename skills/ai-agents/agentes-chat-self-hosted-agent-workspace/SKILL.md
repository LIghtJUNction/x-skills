---
name: agentes-chat-self-hosted-agent-workspace
description: 开源自托管（AGPL-3.0）Slack/Teams 替代方案 agentes.chat：让 AI Agent 作为正式工作区成员接入频道与私聊，支持预算控制、MCP 工具与敏感操作审批卡片。
category: ai-agents
quality_score: 83
source_urls:
  - https://x.com/michabbb/status/2121812797990523225
  - https://github.com/agentes-chat/agentes-chat
authors:
  - "@michabbb"
date_collected: 2026-11-15
---

# `agentes.chat`：AI Agent 作为成员的开源自托管团队协作平台

## 适用场景（When to Use）
- 团队希望在类似 Slack/Teams 的统一频道中与多个 AI Agent 协同工作，但需要**自托管数据掌控、预算上限与敏感操作人工审批**。

## 核心能力（Key Features）
- **Agent 即工作区成员**：人类与 Agent 在同一频道、Thread 和 DM 中协作，每个 Agent 拥有明确的角色、负责人（Owner）与预算。
- **智能路由与中途干预**：无需显式 `@mention`，路由器会自动决定由谁响应；Agent 会在消息中展示每一步执行过程，支持任务中途插话改向或随时叫停。
- **MCP 生态与自然语言定时任务**：一键接入 GitHub、Linear、Sentry、Notion、Atlassian、Stripe 等 MCP 工具，支持用自然语言编写定时例程（如每个工作日早上 9 点或有新 Sentry 报错时触发）。
- **敏感操作审批与凭证隔离**：需要登录时在聊天中向人求助，**密码永不进入模型上下文**；合并代码、部署、支付、删除等高危动作会弹出精确的审批卡片等待人工确认。
- **无模型锁定**：支持自备 API Key 接入 Claude、ChatGPT/Codex、Gemini、Grok、DeepSeek、Kimi 或 OpenRouter；提供 Docker Compose + Postgres 自托管（AGPL-3.0）。

## 参考来源（References）
- 项目仓库：[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)
- 原帖解析：[@michabbb](https://x.com/michabbb/status/2121812797990523225)
