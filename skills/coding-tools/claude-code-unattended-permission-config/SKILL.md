---
name: claude-code-unattended-permission-config
description: Fix unattended Claude Code 2.1.325+ runs stalling on sandboxed Bash, /loop skills, and read-only git prompts using exact config keys and CLI flags.
category: coding-tools
quality_score: 80
source_urls:
  - https://x.com/Awanioz/status/2121872484551291213
authors:
  - "@Awanioz"
date_collected: 2026-11-15
---

# Claude Code 2.1.325+ 无人值守权限弹窗卡死排查与配置

## 适用场景（When to Use）
- 升级到 Claude Code `2.1.325` 及以上版本后，发现原本在沙箱内自动执行的 Bash 命令突然重新弹出权限确认。
- 使用 `/loop`、定时任务或自动化脚本在无人值守模式下运行 Claude Code 时，流程意外卡在权限等待。

## 核心原理 / 背景（Core Concept）
从 Claude Code **`2.1.325`** 开始，出于安全收紧策略，三类原本可能静默放行的操作改为默认走常规权限确认流程，若未显式配置授权，无人值守任务会静默挂起等待人工确认：
1. 沙箱内的 Bash 命令默认不再自动放行。
2. `/loop` 与定时任务在调用声明了 `allowed-tools` 或 `hooks` 的 Skill 前会请求确认。
3. 在未受信任仓库中执行只读 `git` 命令也会先询问权限。

（注：仍建议升级，因为 `2.1.321` 修复了 MCP OAuth 在服务端重定向时将 refresh token 发送到其他主机的问题。）

## 实操步骤（Step-by-Step）
根据你的自动化场景，在配置或启动参数中逐项显式授权：
1. **恢复沙箱内 Bash 无弹窗自动执行**：
   在 Claude Code 设置中将 `sandbox.autoAllowBashIfSandboxed` 设为 `true`。
2. **放行 `/loop` 与定时任务调用带工具/钩子的 Skill**：
   将对应技能按 `Skill(<name>)` 格式添加到 `permissions.allow` 列表中（将 `<name>` 替换为实际 Skill 名称）。
3. **授权未信任仓库的只读 git 操作**：
   启动命令时通过 `--add-dir` 参数显式将该仓库目录加入信任范围。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **仅在受控自动化环境放开 `autoAllowBashIfSandboxed`**：开启该选项意味着沙箱内 Bash 命令恢复无确认直通，使用前应确认沙箱隔离边界符合安全要求。
- **Skill 名称需精确匹配**：配置 `Skill(name)` 时需与 Skill 声明的名称一致，否则 `/loop` 仍会暂停等待确认。

## 验证方式（Verification）
- 在无人值守环境或 `/loop` 任务中触发一次沙箱内 Bash 命令、目标 Skill 调用以及目标仓库的只读 `git status`，确认全程无交互弹窗阻塞并顺利完成。

## 参考来源（References）
- 原帖：[@Awanioz](https://x.com/Awanioz/status/2121872484551291213)
