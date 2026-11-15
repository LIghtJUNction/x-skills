---
name: context-mode-sandbox-fts5
description: 使用 context-mode 本地插件将大型工具输出（测试日志、curl 响应、MCP 返回）隔离在沙箱并建立 SQLite FTS5 索引，通过 ctx_* 工具按需检索以防止编码 Agent 上下文窗口过早压缩。
category: coding-tools
quality_score: 78
source_urls:
  - https://x.com/Khaled865412521/status/2121920596883681613
authors:
  - "@Khaled865412521"
date_collected: 2026-11-15
---

# 使用 context-mode 防止大型工具输出撑爆编码 Agent 上下文

## 适用场景（When to Use）
- 在 Claude Code、Codex、Gemini CLI、oh-my-pi (OMP) 等编码 Agent 中执行测试、抓包或调用 MCP 时，原始输出（大段测试日志、`curl` dump、MCP 响应）直接灌入上下文，导致会话过早触发压缩（compaction）。
- 希望在零遥测（Zero telemetry）的本地环境下，让 Agent 只拉取所需片段而非整段原始输出。

## 核心原理 / 背景（Core Concept）
`context-mode`（v2.2.0）是一个免费本地插件：
1. **沙箱拦截**：将高体积工具输出放在沙箱中执行与暂存，避免原始字节直接进入对话上下文。
2. **SQLite FTS5 索引**：对输出内容建立本地 SQLite FTS5 全文索引。
3. **按需工具检索**：向主 Agent 及已配置 `mcp` 条目的子 Agent 暴露 `ctx_*` 工具，由 Agent 按关键词或片段精准拉取所需信息。

## 实操步骤（Step-by-Step）
1. **安装或更新插件**（以 Claude Code 与 Codex 为例）：
   ```bash
   # Claude Code
   claude plugin update context-mode@context-mode

   # Codex（v2.2.0 起从缓存走 plugin 路由）
   codex plugin marketplace upgrade context-mode
   ```
2. **子 Agent 集成**：在子 Agent 配置中授予 `mcp` 条目后，子 Agent 同样可使用 `ctx_*` 工具访问索引后的输出。
3. **健康检查**：如在 Codex 环境下遇到 hook 配置异常，可运行插件自带的 `doctor` 检查缺失的 pinned hook 名称并修复。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **自报指标需实测验证**：项目方宣称可减少“99% 字节数”，属于项目自身声明，建议在自己最重的测试/日志会话中实测对比压缩触发频率与 token 消耗。
- **兼容性**：v2.2.0 已支持包括 Claude Code、Codex、Gemini CLI 及第 11 个受支持 Agent `oh-my-pi` (OMP) 在内的多种终端编码工具。

## 验证方式（Verification）
- 在包含大量测试输出或长 JSON 响应的任务中对比启用前后上下文占用与触发自动 compaction 的轮次。
- 确认子 Agent 拥有 `mcp` 权限后能正常调用 `ctx_*` 工具检索日志片段。

## 参考来源（References）
- 原帖：https://x.com/Khaled865412521/status/2121920596883681613 （`@Khaled865412521`）
