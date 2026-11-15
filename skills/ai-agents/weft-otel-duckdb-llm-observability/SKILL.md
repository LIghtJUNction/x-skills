---
name: weft-otel-duckdb-llm-observability
description: 使用开源轻量级 OTel 原生 LLM 可观测性后端 Weft（FastAPI + DuckDB/Parquet + SQLite），以约 50MB 内存开销替代多服务追踪栈，实现 OTLP 链路追踪、Prompt 标签版本管理与自动化评测。
category: ai-agents
quality_score: 79
source_urls:
  - https://x.com/SomeshGhaturle/status/2120896174672519223
  - http://github.com/somesh-ghaturle/weft
authors:
  - "@SomeshGhaturle"
date_collected: 2026-11-15
---

# Weft：基于 OTel + DuckDB/Parquet 的轻量级自托管 LLM 可观测性方案

## 适用场景（When to Use）
- 个人开发者或中小团队在构建 LLM 应用时，希望获得链路追踪（Tracing）、Prompt 版本管理与评测（Evals）能力，但不想维护一套庞大的多服务基础设施（如独立的 Postgres、ClickHouse、Worker 集群）。
- 已有 OpenTelemetry SDK / Collector，希望直接通过标准 OTLP/HTTP 协议接入低成本、单机可跑的自托管后端。

## 核心原理 / 背景（Core Concept）
Weft（MIT 开源）将传统重型 LLM 可观测性平台拆解为极简的单后端架构：
- **技术栈**：FastAPI 后端 + **DuckDB / Parquet** 存储与查询 Traces + SQLAlchemy（开箱即用支持 **SQLite**，也支持 Postgres）存储元数据 + Next.js 前端 UI。
- **为何轻量**：Trace 数据直接落盘为 Parquet 文件并用 DuckDB 查询，兼具低存储成本与可移植性，在约 **1000 万（~10M）Spans** 规模下依然保持快速查询。
- **与自托管 Langfuse 的实测对比（作者提供）**：
  - 空闲内存（Idle RAM）：`~50 MB` vs `~500 MB`
  - 启动时间（Startup）：`< 5s` vs `~30s`
  - 托管成本（Hosting cost）：`~$5–20/mo` vs `~$50–200/mo`
  - 数据库依赖：SQLite 开箱即用 vs 必须 Postgres

## 实操步骤（Step-by-Step）
1. **部署 Weft 后端与前端**：
   - 从 `somesh-ghaturle/weft` 拉取代码并启动 FastAPI 服务与 Next.js UI（默认使用 SQLite + 本地 Parquet 存储，无需额外配置 Postgres）。
2. **接入 OpenTelemetry 链路追踪**：
   - 将任意 OpenTelemetry SDK、OTel Collector 或 Weft 自带的 Python SDK 的导出目标指向 Weft 的 **OTLP/HTTP** 接口。
   - 在 Web UI 中通过 Trace 列表与瀑布流视图（Waterfall view）排查延迟与调用链。
3. **管理 Prompt 版本与构建评测集**：
   - 为 Prompt 配置标签（如 `production`），让线上应用按标签拉取对应版本。
   - 直接从真实线上 Traces 中筛选样本生成评测数据集（Datasets）。
4. **运行自动化评测（Evals）**：
   - 使用内置评测器 `exact_match`、`regex`、`schema_validity`、`llm_judge` 或挂载自定义评测器对数据集运行回归测试。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **早期项目与语言限制**：目前仅提供 **Python SDK**（其他语言需通过标准 OTel SDK/Collector 发送 OTLP/HTTP），RAG 专用评测器与 ClickHouse 大规模扩展路径尚在规划中。
- **规模上限**：DuckDB + Parquet 适合中小规模及千万级 Span（~10M spans）场景；若单集群 Span 量级远超此范围，需评估后续 ClickHouse 扩展方案。

## 验证方式（Verification）
- 启动服务后确认空闲内存与启动时间符合轻量预期，并通过 OTLP/HTTP 发送一条测试 Trace，在 Web UI 瀑布流视图中确认 Span 正确渲染且底层已生成 Parquet 文件。
- 使用 `production` 标签拉取一次 Prompt，并针对一条已采集的 Trace 运行 `schema_validity` 或 `exact_match` 评测验证闭环。

## 参考来源（References）
- 作者原帖：[@SomeshGhaturle](https://x.com/SomeshGhaturle/status/2120896174672519223)
- 开源仓库：[somesh-ghaturle/weft](http://github.com/somesh-ghaturle/weft)
