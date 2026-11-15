---
name: claude-code-git-hook-rule-enforcement
description: 通过 Claude Code PostToolUse Hook 与 Git commit-msg Hook 构建确定性规则强制系统，解决长会话和上下文压缩后模型遗忘 CLAUDE.md 规则与审批检查点漂移的问题。
category: coding-tools
quality_score: 84
source_urls:
  - https://x.com/0xSolty/status/2121722091087270031
authors:
  - "@0xSolty"
date_collected: 2026-11-15
---

# 用 Git Hook 与 PostToolUse 强制执行 Claude Code 项目规则

## 适用场景（When to Use）
- 在长耗时编码会话（尤其是经历多轮上下文压缩 / compaction 之后），发现模型逐渐偏离 `CLAUDE.md` 规范。
- 出现计划检查点漂移（例如原定 2 个审批检查点却被模型反复请求审批 10 次、擅自挪动步骤顺序、修改成功标准或重复提议已存在规则）时。

## 核心原理 / 背景（Core Concept）
不要依赖 LLM 的“记忆”来遵守流程约束，而是用**确定性代码和 Git 钩子**强制执行边界：
1. **提交门禁（`.git/hooks/commit-msg`）**：在 Git 提交阶段校验 commit message 中是否包含必需的计划元数据（commit trailer），缺失则直接拒绝提交。
2. **提交后上下文热注入（`PostToolUse`）**：每次 Git 提交成功后，通过 `.claude/settings.json` 注册的 `PostToolUse` 钩子运行脚本（实测耗时仅 `0.07–0.11 秒`），从 commit trailer 解析已完成项，并将精确的 `CLAUDE.md` 规则及下一步已批准计划重新注入模型上下文。

## 实操步骤（Step-by-Step）
1. **规划文件结构**：
   - `CLAUDE.md`：存放项目核心规则与已批准的执行计划（含各阶段检查点）。
   - `.claude/settings.json`：注册 `PostToolUse` hook。
   - `tools/after_commit.py`：检测成功执行的 Git commit，解析 trailer 中的已完成计划项，输出精确规则文本与下一阶段计划步骤（不要只输出“请去读 CLAUDE.md”的泛泛提醒）。
   - `.git/hooks/commit-msg`：校验 commit 是否附带规定的计划元数据 trailer，不合规时阻断提交。
2. **使用结构化 Prompt 生成并审查 Diff（先审后装）**：
   向 Claude Code 提供如下指令要求先输出 Diff 再安装：
   ```text
   Build me a deterministic rule-enforcement system for this project:
   Read my CLAUDE.md, current project plan and Git configuration. Identify rules that can be enforced automatically.
   Create a PostToolUse hook that detects successful Git commits.
   After each commit, inject the exact relevant CLAUDE.md rules into Claude's context, not just a reminder to read them.
   Extract the completed plan item from the commit trailer and inject the next approved step and its go-points.
   Create a Git commit-msg hook that rejects commits missing the required plan metadata.
   Add tests for valid commits, missing metadata, failed commits and false-positive matches.
   Keep all existing project instructions unchanged.
   Show me every file as a diff first. Nothing gets installed until I approve.
   ```
3. **补充自动化测试**：
   - 覆盖 4 类用例：合法提交（valid commits）、缺失元数据（missing metadata）、失败提交（failed commits）以及非提交命令的误匹配（false-positive matches）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **仅注入“提醒去读文件”效果有限**：`PostToolUse` 必须直接注入相关的具体规则条目和下一步行动点，而不是只打印一句提示让模型自己重新读取 `CLAUDE.md`。
- **防止 Hook 误触发**：`tools/after_commit.py` 需要准确识别真正的成功 `git commit` 工具调用，避免在其他 git 命令或失败命令后错误推进计划状态。
- **保留人工审批门禁**：生成脚本和修改 `.git/hooks/` 前务必先看 Diff，确认不会覆盖已有项目指令。

## 验证方式（Verification）
- 运行针对 4 种场景（合法提交、缺 trailer 提交、失败提交、非 commit 命令误匹配）的单元测试，确认 `commit-msg` 能准确拦截不合规提交。
- 实测一次真实提交后 `PostToolUse` 脚本的执行耗时（参考基准 `0.07–0.11 秒`）并检查模型上下文是否准确接收到下一阶段规则。

## 参考来源（References）
- 原帖：[@0xSolty](https://x.com/0xSolty/status/2121722091087270031)
