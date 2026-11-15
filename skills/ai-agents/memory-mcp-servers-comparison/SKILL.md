---
name: memory-mcp-servers-comparison
description: 8 款开源 AI Agent 记忆 MCP Server 对比与安装命令速查（basic-memory、claude-mem、mempalace、mcp-memory-service、LongMemory、cognee、graphiti 等），含隐私与注入风险提示。
category: ai-agents
quality_score: 86
source_urls:
  - https://x.com/mcpprogrammer/status/2121302978908877279
authors:
  - "@mcpprogrammer"
date_collected: 2026-11-15
---

# 8 款开源 Memory MCP Server 选型与快速接入指南

## 适用场景（When to Use）
- 使用 Claude Code、Cursor 或 Codex 时，厌倦了每次开启新会话都要重新解释项目背景，希望为 Agent 接入跨会话持久化记忆。

## 8 款主流方案对比与安装命令

1. **`basicmachines-co/basic-memory`**（AGPL-3.0）
   - 特点：本地纯 Markdown 文件 + 知识图谱，人类可直接打开、编辑并用 Git 管理。
   - 安装：`claude mcp add basic-memory -- uvx --prerelease=allow basic-memory mcp`
   - 仓库：[basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory)

2. **`thedotmack/claude-mem`**（Apache-2.0）
   - 特点：通过 Hooks 自动记录每次工具调用，无需手动保存；按“索引 → 时间线 → 按需拉取详情”三步召回。
   - 安装：`npx claude-mem install`（默认开启遥测，可用 `npx claude-mem telemetry disable` 关闭）。
   - 仓库：[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

3. **`MemPalace/mempalace`**（MIT）
   - 特点：逐字原文保存对话（不做摘要损失细节），在上下文压缩前通过 Hook 自动保存，本地提供 47 个 MCP 工具。**注意仅从 GitHub 官方仓库或 PyPI 安装，谨防仿冒站点。**
   - 仓库：[MemPalace/mempalace](https://github.com/MemPalace/mempalace)

4. **`doobidoo/mcp-memory-service`**（Apache-2.0）
   - 特点：自托管统一记忆服务（MCP + REST API + OAuth + Dashboard），可让 Claude Code、LangGraph、CrewAI 共享同一份决策记录。
   - 安装：`pip install "mcp-memory-service[sqlite]"`，随后 `claude mcp add memory -- memory server`。
   - 仓库：[doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service)

5. **`CaviraOSS/LongMemory`**（Apache-2.0）
   - 特点：基于本地 SQLite 的不可变时序记忆，带来源溯源（Provenance），适合“历史决策随时间演进”的项目。
   - 运行：`longmemory mcp --db .longmemory/project.db --project current`
   - 仓库：[CaviraOSS/LongMemory](https://github.com/CaviraOSS/LongMemory)

6. **`topoteretes/cognee`**（Apache-2.0）
   - 特点：将文档、代码与对话转为自托管知识图谱；支持 Claude Code 插件或 `cognee-mcp`。
   - 仓库：[topoteretes/cognee](https://github.com/topoteretes/cognee)

7. **`getzep/graphiti`**（Apache-2.0）
   - 特点：基于 Docker + Neo4j 的时序上下文图谱，支持实体与混合检索。**注意：参考服务端默认无鉴权，严禁暴露在不可信网络。**
   - 仓库：[getzep/graphiti](https://github.com/getzep/graphiti)

8. **`supermemoryai/supermemory`**（MIT）
   - 特点：免自托管云端记忆（`https://mcp.supermemory.ai/mcp`），自动抽取事实并消解矛盾。注意数据存储在第三方服务器，涉密项目慎用。
   - 仓库：[supermemoryai/supermemory](https://github.com/supermemoryai/supermemory)

## 安全警告（Security Gotcha）
- **记忆库也是密钥泄露与持久性提示词注入的新攻击面**：接入客户项目或生产仓库前，务必检查哪些内容会被自动写入记忆库。

## 参考来源（References）
- 原帖整理：[@mcpprogrammer](https://x.com/mcpprogrammer/status/2121302978908877279)
