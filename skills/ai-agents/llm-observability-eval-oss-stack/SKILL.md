---
name: llm-observability-eval-oss-stack
description: 10 个用于 AI/LLM 应用监控、链路追踪、提示词测试与自动化评测（Evals）的开源 GitHub 项目清单与选型参考。
category: ai-agents
quality_score: 76
source_urls:
  - https://x.com/DivyanshT91162/status/2121916365237883077
authors:
  - "@DivyanshT91162"
date_collected: 2026-11-15
---

# LLM 应用可观测性与评测开源工具栈选型

## 适用场景（When to Use）
- 为生产环境中的 LLM 应用、RAG 管道或 AI Agent 搭建调用追踪（Tracing）、成本监控、Prompt 版本管理与自动化评测（Evals）。
- 需要在开源方案中对比选型，避免绑定单一闭源 SaaS。

## 开源项目分类清单（Curated Stack）

### 1. 全链路追踪与 Prompt 管理（Observability & Tracing）
- **Langfuse** ([langfuse/langfuse](https://github.com/langfuse/langfuse))：追踪 LLM 调用、管理 Prompt、监控 Token 成本与调试 AI 应用。
- **Arize Phoenix** ([Arize-ai/phoenix](https://github.com/Arize-ai/phoenix))：面向 LLM 应用与 AI Agent 的可观测性与评测平台。
- **OpenLIT** ([openlit/openlit](https://github.com/openlit/openlit))：基于 OpenTelemetry 标准的 AI 应用监控方案，适合已有 OTel 体系的团队。
- **W&B Weave** ([wandb/weave](https://github.com/wandb/weave))：追踪、评估与持续改进生成式 AI 应用。
- **MLflow** ([mlflow/mlflow](https://github.com/mlflow/mlflow))：统一管理、评估和监控传统 ML 模型与 LLM 应用。

### 2. 自动化评测与安全测试（Evals & Red-Teaming）
- **Promptfoo** ([promptfoo/promptfoo](https://github.com/promptfoo/promptfoo))：测试 Prompt、横向对比不同模型输出，并支持对 AI 系统执行安全评测。
- **DeepEval** ([confident-ai/deepeval](https://github.com/confident-ai/deepeval))：类似单元测试框架，提供指标、测试用例与自动化 LLM 评测。
- **TruLens** ([truera/trulens](https://github.com/truera/trulens))：追踪与评估 LLM 实验、RAG 管道与 AI Agent。

### 3. 数据质量与 Agent 外部数据接入
- **Whylogs** ([whylabs/whylogs](https://github.com/whylabs/whylogs))：持续追踪数据质量与监控 ML 管道漂移。
- **Oxylabs Web API MCP** ([oxylabs/web-api-mcp](https://github.com/oxylabs/web-api-mcp))：通过 Model Context Protocol (MCP) 将网页数据接入 AI Agent。

## 选型建议（Selection Tips）
- **已有 OpenTelemetry 基础设施**：优先评估 `OpenLIT` 或 `Arize Phoenix`。
- **CI/CD 中的 Prompt 回归与安全测试**：优先引入 `Promptfoo` 或 `DeepEval`。
- **需要开箱即用的成本统计与 Prompt 管理**：`Langfuse` 是社区最常见的起点。

## 参考来源（References）
- 原帖汇总：[@DivyanshT91162](https://x.com/DivyanshT91162/status/2121916365237883077)
