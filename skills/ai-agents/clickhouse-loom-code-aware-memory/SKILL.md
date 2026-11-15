---
name: clickhouse-loom-code-aware-memory
description: ClickHouse 开源的编码 Agent 共享记忆与实时代码索引系统 Loom：将 Agent 笔记与对应代码绑定，自动识别代码变更导致的“过期记忆”，支持多 Agent 共享读写。
category: ai-agents
quality_score: 82
source_urls:
  - https://x.com/AverageAiBro/status/2121404497180455340
  - https://clickhouse.com/blog/introducing-loom-agent-memory-that-keeps-up-with-your-code
authors:
  - "@AverageAiBro"
date_collected: 2026-11-15
---

# ClickHouse `Loom`：随代码演进自动判鲜的 Agent 共享记忆

## 适用场景（When to Use）
- 团队或个人运行多个编码 Agent，发现 Agent 留下的历史笔记在代码重构后迅速失效，导致后续会话被过时记忆误导。

## 核心机制（Core Concept）
`Loom` 将共享记忆与实时代码索引存放在同一个本地 ClickHouse 数据库（需要 Docker + ClickHouse `26.5+`）中：
- **笔记与代码绑定**：Agent 保存笔记时自动关联到其所描述的代码位置，下一轮会话能判断该条笔记是否已经过期（stale）。
- **多 Agent 共享读写**：多个 Agent 指向同一个 Loom 实例即可读写同一份代码记忆。

## 局限与注意事项（Pitfalls & Gotchas）
- 语义检索需要自备模型 API Key。
- 代码索引**仅能看到已 commit 并 push 的代码**，本地未提交的临时改动不会被索引覆盖。

## 参考来源（References）
- 官方博客：[Introducing Loom: Agent Memory That Keeps Up With Your Code](https://clickhouse.com/blog/introducing-loom-agent-memory-that-keeps-up-with-your-code)
- 原帖摘要：[@AverageAiBro](https://x.com/AverageAiBro/status/2121404497180455340)
