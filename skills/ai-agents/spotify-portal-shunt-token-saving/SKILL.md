---
name: spotify-portal-shunt-token-saving
description: Spotify 开源 AI 编程插件集 portal-ai-plugins（Portal + Shunt）：通过 Hook 拦截超 350 行大文件读取并将简单任务分流给低成本模型，在 16.2 万行 Java 项目中实测减少 82%–94% 上下文 Token。
category: ai-agents
quality_score: 81
source_urls:
  - https://x.com/TiagerBao/status/2121921690645233677
  - https://github.com/spotify/portal-ai-plugins
authors:
  - "@TiagerBao"
date_collected: 2026-11-15
---

# `portal-ai-plugins`：用 Hook 拦截大文件读取与模型分流节省 82%–94% Token

## 适用场景（When to Use）
- 在大型代码库（如十万行以上 Java/Monorepo 项目）中使用 Claude Code、Codex、Cursor 等 Agent 时，模型频繁整文件读取大文件或用高价主力模型生成模板代码，导致上下文迅速耗尽。

## 核心设计（Portal & Shunt Architecture）
Spotify 开源的 [spotify/portal-ai-plugins](https://github.com/spotify/portal-ai-plugins) 包含两部分：
1. **Portal 插件**：支持 Claude Code、Codex、Cursor 与 pi，可搜索内部服务、查询技术文档、检查服务状态并支持 Fleetshift 批量任务。
2. **Shunt 插件（针对 Claude Code）**：
   - **Hook 拦截大文件**：拦截超过 **350 行**的完整文件读取，避免主上下文被大文件撑爆。
   - **高低模型分层**：将大文件读取、模板代码生成等简单任务分流给更便宜的 AiKA 模型处理，把复杂调试与架构决策留给 Claude。
   - **脚本化委派**：使用预置脚本执行委派，而不是让 Agent 每次临时拼接命令。
- **实测参考**：Spotify 在一个 16.2 万行的 Java 项目中测试，报告上下文 Token 减少了 **82%–94%**。

## 局限与注意事项（Pitfalls & Gotchas）
- 上述 82%–94% 为特定内部场景测试结果；且 Shunt 插件依赖支持 AiKA 的 Portal 环境，并非开箱即用，外部团队可重点借鉴其 **“350 行 Hook 拦截 + 脚本委派 + 大小模型分流”** 的架构模式。

## 参考来源（References）
- 项目仓库：[spotify/portal-ai-plugins](https://github.com/spotify/portal-ai-plugins)
- 原帖解析：[@TiagerBao](https://x.com/TiagerBao/status/2121921690645233677)
