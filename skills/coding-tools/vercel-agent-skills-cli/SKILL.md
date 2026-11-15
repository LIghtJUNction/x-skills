---
name: vercel-agent-skills-cli
description: 使用 Vercel 开源的统一 CLI 工具 `skills`（vercel-labs/skills）跨 Claude Code、Codex、Cursor 等 75+ AI Agent 搜索、安装、更新与管理 Agent Skills。
category: coding-tools
quality_score: 74
source_urls:
  - https://x.com/awe0_io/status/2121924977276699099
  - https://github.com/vercel-labs/skills
authors:
  - "@awe0_io"
date_collected: 2026-11-15
---

# Vercel `skills` CLI：跨 Agent 统一管理 Skills

## 适用场景（When to Use）
- 同时使用多种 AI 编码工具（如 Claude Code、Codex、Cursor 等），希望用一条命令统一搜索、安装、更新和删除 Agent Skills，而无需分别手动拷贝目录。

## 核心命令（Usage）

直接通过 `npx` 安装指定仓库中的 Skills（以官方示例仓库 `vercel-labs/agent-skills` 为例）：

```bash
npx skills add vercel-labs/agent-skills
```

支持的核心生命周期操作：
- 搜索（Search）
- 安装（Add / Install）
- 更新（Update）
- 删除（Remove）

据作者介绍，该工具支持 Claude Code、Codex、Cursor 等 75 种以上的 AI Agent。

## 注意事项（Pitfalls & Gotchas）
- 安装第三方 Skills 仓库前，建议先审查其 `SKILL.md` 与附带脚本内容，避免引入不可信指令或自动执行脚本。

## 参考来源（References）
- 项目仓库：[vercel-labs/skills](https://github.com/vercel-labs/skills)
- 原帖：[@awe0_io](https://x.com/awe0_io/status/2121924977276699099)
