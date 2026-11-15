---
name: datasette-agent-local-sqlite-chat
description: Turn any SQLite database into a local-model chat-with-your-data agent via OpenAI-compatible endpoints using datasette-agent and datasette-llm.
category: ai-agents
quality_score: 74
source_urls:
  - https://x.com/Khaled865412521/status/2121907009314328634
authors:
  - "@Khaled865412521"
date_collected: 2026-11-15
---

# `datasette-agent` + `datasette-llm`：基于本地模型的 SQLite 对话式分析

## 适用场景（When to Use）
- 希望直接对本地 SQLite 数据库（`.db`）用自然语言提问、探索表结构或执行查询，而不把数据发送到外部云端服务。
- 已经在本地通过 LM Studio、Ollama 或 `llama.cpp` server 部署了支持工具调用（tool-calling）的模型，并希望通过 OpenAI 兼容接口直接接入 Datasette。

## 核心原理 / 背景（Core Concept）
`datasette-llm`（0.1a11）可直接对接任意 OpenAI 兼容端点（LM Studio、Ollama、`llama.cpp` server 或托管网关），无需额外安装模型适配器插件；配合 `datasette-agent`（0.6a0）提供的首页聊天框与 `#` 标签引用能力（用于引用数据表和已保存查询），即可将任意 SQLite 文件转化为本地对话式数据分析 Agent。

## 实操步骤（Step-by-Step）
1. 在本地推理服务（如 LM Studio）中启动一个支持工具调用（tool-calling）的模型，并记录其 OpenAI 兼容 `api_base` 与模型名称。
2. 使用 `uvx` 启动带有 `datasette-agent` 的 Datasette，并通过 `-s plugins.datasette-llm.default_model` 传入包含 `model`、`model_name` 与 `api_base` 的 JSON 字典：
   ```bash
   uvx --with datasette-agent datasette --root mydata.db \
     -s plugins.datasette-llm.default_model '{"model": "...", "model_name": "...", "api_base": "http://localhost:1234/v1"}'
   ```
3. 在浏览器中打开 `/-/agent`，使用自然语言提问，并可通过 `#` 标记引用特定数据表或已保存查询（stored queries）。
4. 若偏好命令行交互，可直接使用终端模式：
   ```bash
   datasette agent chat mydata.db
   ```

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **Alpha 版本需锁定版本号**：`datasette-agent`（0.6a0）与 `datasette-llm`（0.1a11）均处于 alpha 阶段，接口与行为可能变动，生产或长期脚本中应显式锁定版本。
- **写操作 SQL 需人工审批**：聊天中生成的写入类 SQL（Write SQL）不会自动静默执行，需要在对话界面中人工确认批准。
- **版本升级修复**：`datasette-agent 0.6a0` 修复了此前每条消息被重复发送两次给模型的问题，避免使用更早的旧版。

## 验证方式（Verification）
- 启动服务后访问 `/-/agent`，输入自然语言问题并确认模型能通过工具调用读取 `mydata.db` 返回结果。
- 测试在命令行执行 `datasette agent chat mydata.db`，确认本地端点可正常响应；触发一条写操作查询时，确认系统弹出审批确认提示。

## 参考来源（References）
- 原帖：[@Khaled865412521](https://x.com/Khaled865412521/status/2121907009314328634)
- 相关文章：[Simon Willison: datasette-llm](http://simonwillison.net/2026/Nov/14/datasette-llm/)
