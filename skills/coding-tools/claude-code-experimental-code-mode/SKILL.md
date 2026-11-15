---
name: claude-code-experimental-code-mode
description: Claude Code 实验性 Code Mode（CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1）使用指南，让模型通过一段 JavaScript 在本地 REPL 批量编排并过滤多步工具调用，同时明确其环境限制与权限模型。
category: coding-tools
quality_score: 85
source_urls:
  - https://x.com/shao__meng/status/2121899873083764877
  - https://code.claude.com/docs/en/code-mode
authors:
  - "@shao__meng"
date_collected: 2026-11-15
---

# Claude Code 实验性 Code Mode 批量工具编排指南

## 适用场景（When to Use）
- 需要执行“跨大量文件批量修改同一处逻辑”、“先检索再过滤筛选后才精读”或“同时运行多个独立命令”的任务。
- 希望减少传统单步 `Bash`/`Read`/`Edit` 往返轮次，避免大量中间搜索输出直接撑爆上下文窗口。

## 核心原理 / 背景（Core Concept）
默认模式下，Claude 每次只能调用一个工具，看完输出后再决定下一步。开启实验性 **Code Mode** 后，Claude 会先编写一段 JavaScript 代码，在本地会话的 REPL 中**一次性编排多个工具调用**：
1. 多个独立命令可以并行执行。
2. 上一步的输出可直接传递给下一步，无需往返经过大模型。
3. 中间产生的海量输出可在 JS 代码中先过滤筛选，仅将最终需要的文件路径或测试结果返回给模型上下文。

## 实操步骤（Step-by-Step）
1. **启用 Code Mode**：设置环境变量 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`（可在当前 Shell 中临时设置，或写入用户级 `~/.claude/settings.json`）。首次启用时，Claude Code 会请求用户确认。
2. **查看底层执行代码**：对话界面仍会按常规展示每一次工具调用（如编辑的 Diff）；如需查看实际生成的 JS 编排代码，按 `Ctrl+O` 打开记录并展开 `Code` 行即可。
3. **企业全局禁用**：如需在组织内统一禁用，可在托管设置（Managed Settings）中将该环境变量设为 `0`。
4. **安全审查 Hook**：常规的 `deny`/`ask` 规则和 `PreToolUse` hook 仍会对代码内的每一次工具调用生效；若需审查 JS 代码本身，可编写匹配 `REPL` 的 hook，从 `tool_input.code` 读取 JS 源码。

## 常见坑点与注意事项（Pitfalls & Gotchas）
1. **项目级配置故意不生效**：将 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` 写入仓库内的项目设置文件不会生效，这是为了防止克隆下来的第三方仓库偷偷替用户开启该功能。
2. **严格的环境与模型限制**：
   - 仅支持终端交互式会话，不支持 `-p`、Agent SDK、VS Code 面板、桌面端与云端会话。
   - 不支持网关、Bedrock、Google Cloud 或 Microsoft Foundry，也不能使用 API key helper。
   - 仅支持 Opus 5.5、Sonnet 5.5、Haiku 5.5 和 Fable 5.2。
   - 开启 agent teams、OpenTelemetry 导出或 `DISABLE_TELEMETRY` 时无法启动。
   - 恢复（resume）由 Code Mode 开启的会话时，也必须保持开启 Code Mode。
3. **运行超时与 Auto 模式权限变化**：
   - 代码在前台运行最长 **10 分钟**；放入后台最长 **2 小时**（要求会话以 `auto` 或 `bypassPermissions` 模式启动）。
   - 在 `auto` 模式下，分类器审查的是**整段 JS 代码**而非单个工具调用，且无法预见运行时才算出的动态路径（如搜索结果拼接出的路径）；因此必须依赖显式 `deny`/`ask` 规则或 `PreToolUse` hook 兜底关键调用。

## 验证方式（Verification）
- 在终端交互式会话中设置 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` 启动 Claude Code，完成首次确认后下发跨文件检索+修改+测试任务，按 `Ctrl+O` 确认存在可展开的 `Code` 执行记录。

## 参考来源（References）
- 原帖：[@shao__meng on X](https://x.com/shao__meng/status/2121899873083764877)
- 官方文档：[Claude Code - Code Mode](https://code.claude.com/docs/en/code-mode)
