---
name: production-agent-rag-12-patterns
description: 生产级 AI Agent 与 RAG 系统的 12 项核心工程架构模式，涵盖 Token 预算中间件、混合重排检索、持久化状态机、轨迹评测 CI 门禁与跨 Agent 注入防护。
category: ai-agents
quality_score: 83
source_urls:
  - https://x.com/AIWorldSpeaks/status/2121834653329899912
authors:
  - "@AIWorldSpeaks"
date_collected: 2026-11-15
---

# 生产级 AI Agent 与 RAG 系统 12 项工程架构模式

## 适用场景（When to Use）
- 将演示级别的 LLM / RAG / Agent 原型升级为可观测、可恢复、成本可控的生产系统。
- 设计多 Agent 协作、长周期工作流或安全边界时进行架构查漏补缺。

## 核心工程模式清单（12 Architecture Patterns）

### 检索与上下文管理（Retrieval & Context）
1. **Dynamic Context Assembler**：请求前预检中间件，严格按系统提示词、检索文档与工具 Schema 分配 Token 预算（上下文溢出是生产 Agent 最常见的隐性故障）。
2. **Hybrid Reranking Search Stack**：结合 BM25 稀疏检索 + `pgvector` 稠密向量检索 + Cross-Encoder 重排，解决纯向量检索在精确关键词匹配上的短板。
3. **GraphRAG Knowledge Extractor**：将非结构化文档抽取为 Neo4j 实体与关系图谱，支持多跳推理。
4. **Self-Correcting Agentic RAG**：检索 Agent 对召回片段自检、改写歧义查询，并在置信度过低时主动拒答（Abstain），避免幻觉编造。

### 状态持久化与工具协议（State & Tools）
5. **Durable State Machine Workflow**：使用 Temporal 或 LangGraph 构建带检查点（Checkpoint）、指数退避重试与异步人工审批（如 Slack Approval Gate）的有向无环图，替代重启即丢失状态的 `while True` 循环。
6. **Raw MCP Server & Client**：不依赖黑盒封装 SDK，直接基于 JSON-RPC 实现带最小作用域权限控制的 Model Context Protocol（MCP）服务端（如暴露本地 Postgres）。
7. **3-Tier Memory & Eviction Engine**：分层管理工作草稿区（Scratchpad）、情景会话压缩与带 TTL 淘汰策略的语义向量记忆，防止无限上下文导致 OOM 与幻觉。

### 多 Agent 协作、评测与安全（Swarm, Evals & Security）
8. **Typed Multi-Agent Swarm**：多 Agent 间（如 Researcher → Coder → Reviewer）传递严格类型化的 Pydantic 状态对象而非原始文本，防止上下文漂移。
9. **Trajectory Eval CI Gate**：在 GitHub Actions 中针对“工具调用轨迹（Tool-Call DAG）”而非仅针对最终答案进行回归评测，阻断异常轨迹合入。
10. **Inter-Agent Security & PII Proxy**：在 Agent 之间插入代理中间件，将 PII 替换为 UUID 并剥离恶意指令，防止跨 Agent 的间接提示词注入（Agent A 被诱导劫持 Agent B 的工具）。
11. **Semantic Cache & Routing Gateway**：根据 Prompt 熵值将简单请求路由至本地 8B 模型、复杂推理路由至 70B API，并对相同意图做语义缓存以降低延迟与成本。
12. **Public Architecture Teardown**：针对 Swarm 拓扑、状态机设计、RAG 评测指标与单任务成本（Cost-per-Task）输出系统化架构拆解文档。

## 参考来源（References）
- 原帖：[@AIWorldSpeaks](https://x.com/AIWorldSpeaks/status/2121834653329899912)
