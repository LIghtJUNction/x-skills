---
name: google-harness2-self-improving-agent
description: Google Research 开源的 Harness²：在不微调模型权重的前提下，让 Agent 通过多候选对比自动迭代优化自身的系统提示词、工具、记忆与子 Agent 编排（Harness）。
category: ai-agents
quality_score: 82
source_urls:
  - https://x.com/DailyDoseOfDS_/status/2121898510056554552
  - https://github.com/google-research/harness2
authors:
  - "@DailyDoseOfDS_"
date_collected: 2026-11-15
---

# `Harness²`：无需微调权重的自进化 Agent Harness 架构

## 适用场景（When to Use）
- 希望突破“人工写死一次 System Prompt / Tools / Memory 后所有任务一成不变”的静态 Agent 局限。
- 需要 Agent 在没有标准答案或外部 Grader 的开放式工作任务中持续自我改进。

## 核心原理（Core Concept）
**Harness** 指包裹在模型外围的一切工程组件（系统提示词、工具、记忆、Skills、子 Agent）。`google-research/harness2` 在保持模型权重完全不动的前提下，让 Agent 自主优化 Harness：
1. **单任务多候选对比（无需标准答案）**：针对当前任务提出若干 Harness 修改方案，运行多个候选版本（可借助 OpenCode 或 Codex 执行），通过对比不同运行轨迹与行为差异合成更优 Harness。
2. **跨任务经验迁移**：每次任务完成后，保存最终收敛的 Harness 以及在多次运行中经受住检验的经验笔记；下次遇到新任务时直接在此基础上演进，而不是从零开始。
3. **广度与深度探索**：支持同时横向尝试多个候选 Harness（wide），或单线逐步迭代精化（deep）。

## 参考来源（References）
- 项目仓库：[google-research/harness2](https://github.com/google-research/harness2)
- 原帖解析：[@DailyDoseOfDS_](https://x.com/DailyDoseOfDS_/status/2121898510056554552)
