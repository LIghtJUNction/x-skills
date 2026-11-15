---
name: claude-code-claudemd-auto-mode-tuning
description: Optimize Claude Code reliability at scale by removing all-caps prohibitions from CLAUDE.md, enabling auto mode, auditing prompts with /doctor prompt-audit, and using exit code 2 in test hooks.
category: coding-tools
quality_score: 85
source_urls:
  - https://x.com/balance0014/status/2121804313726951578
  - https://x.com/NotAIpotato/status/2121901448896356560
authors:
  - "@balance0014"
  - "@NotAIpotato"
date_collected: 2026-11-15
---

# Claude Code CLAUDE.md 精简、Auto Mode 与 Hook 退出码调优

## 适用场景（When to Use）
- 团队同时运行多个长周期 Claude Code 会话，频繁手动点击命令确认已成为瓶颈，或发现代理工具调用过多、执行结果反而变差时。
- `CLAUDE.md` 中堆积了大量 `IMPORTANT`、`NEVER`、`think hard` 等强硬禁令，需要清理过时或互相冲突的提示词指令时。
- 在测试 Hook 中发现测试失败（退出码 1）但 Claude Code 仍将任务标记为完成时。

## 核心原理 / 背景（Core Concept）
根据 Anthropic Claude Code 工程师 Lydia Hallie 在 AI Engineer 大会上的分享（其团队同时运行数十个长会话，每日合并改动从 5 月约 2,500 次增长到 9 月超过 30,000 次）：
- **大写禁令会适得其反**：在 `CLAUDE.md` 中堆砌 `IMPORTANT`、`NEVER` 等大写警告会误导模型，导致更多无效的工具调用和更差的结果。
- **人工逐条确认并不安全**：团队统计显示，人工点击仅能拦截约 14% 的危险命令，而 Auto Mode 可拦截约 89%，但仍有约 11% 的漏网风险需要通过显式拒绝规则（deny rules）兜底。

## 实操步骤（Step-by-Step）
1. **启用自动权限模式（Auto Mode）**
   - 将权限切换为 `auto mode`（Anthropic 自 8 月起已将其设为默认模式），避免对每条命令逐一人工确认。
2. **清理 `CLAUDE.md` 中的噪音指令**
   - 删除 `CLAUDE.md` 里的 `IMPORTANT`、`NEVER`、`think hard` 等强硬/元指令。
   - **仅保留代码本身无法看出的上下文**，例如：`src/legacy` 目录在当前仓库中看似未被引用，但实际上仍在为移动端 App 提供支持。
3. **运行提示词审计**
   - 在 Claude Code（需 `2.1.283` 或更高版本）中执行：
     ```text
     /doctor prompt-audit
     ```
   - 该命令会检查 `CLAUDE.md`、`skills` 与 `subagents` 中针对旧模型的过时写法、指向不存在文件的引用以及互相冲突的规则，先输出报告与修改建议，确认后才改动文件。
   - 若只想审计单个 skill 或目录（避免波及全局配置），可传入目标路径：
     ```text
     /doctor prompt-audit .claude/skills/deploy
     ```
4. **为不可逆操作配置显式拒绝规则（Deny Rules）**
   - 针对 Auto Mode 仍可能放行的约 1 成高危操作，在权限配置中明确拒绝，例如：
     - 禁止读取 `.env` 文件
     - 禁止执行 `git reset --hard`
5. **修正测试 Hook 的退出码**
   - 在用于运行测试的 Hook 脚本中，如果测试失败需要让 Claude Code 回去修改代码，**必须返回退出码 `2`**，而不是退出码 `1`。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **Hook 退出码 `1` 不会打断完成判定**：使用 Hook 跑测试时，返回退出码 `1` 仍会被 Claude Code 标记为任务完成；只有返回退出码 `2` 才会触发代理继续修复。
- **不要完全依赖 Auto Mode 拦截高危操作**：Auto Mode 虽可将危险命令拦截率从人工的 14% 提升至 89%，但不可逆操作仍必须写入拒绝规则。
- **版本要求**：`/doctor prompt-audit` 命令需要 Claude Code `2.1.283` 或更高版本。
- **`/doctor prompt-audit` 默认会扫描 `~/.claude/`**：不仅扫描当前项目，还会一并检查用户主目录下的全局配置。若接受其对 `~/.claude/` 的修改建议，所有项目都会同时受影响，务必先核对文件路径再确认。
- **无响应排查（`disableBundledSkills`）**：`/doctor prompt-audit` 依赖内置的 `/claude-api` skill；若执行后无反应，检查配置中是否开启了 `disableBundledSkills`。

## 验证方式（Verification）
- 在 Claude Code 中执行 `/doctor prompt-audit`，确认输出不再报告过时或互相矛盾的 `CLAUDE.md` 规则。
- 触发一次故意失败的测试 Hook，验证返回退出码 `2` 时 Claude Code 会自动继续排查与修复，而非直接结束任务。

## 参考来源（References）
- 原帖整理：[@balance0014](https://x.com/balance0014/status/2121804313726951578)（转述 Anthropic 工程师 Lydia Hallie 于 AI Engineer 大会演讲及官方文档）
- 补充边界与排查经验：[@NotAIpotato](https://x.com/NotAIpotato/status/2121901448896356560)（`/doctor prompt-audit` 扫描范围、路径限定与 `disableBundledSkills` 依赖）
