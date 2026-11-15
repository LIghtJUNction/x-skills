---
name: claude-code-permissions-audit
description: Audit and harden Claude Code command permissions using /permissions, settings.local.json, and repo-level deny/allow rules.
category: security
quality_score: 75
source_urls:
  - https://x.com/liorpesoa/status/2121590506115236279
authors:
  - "@liorpesoa"
date_collected: 2026-11-15
---

# Claude Code 权限审计与 Deny/Allow 安全基线

## 适用场景（When to Use）
- 在长期使用 Claude Code 时频繁点击过 `"yes, don't ask again"`，导致代理可能已拥有高危命令（如 `rm`、`git push`、部署脚本）的无确认执行权限。
- 需要为团队仓库建立统一的 Claude Code 权限安全基线，同时避免日常测试/Lint 命令反复弹窗确认。

## 核心原理 / 背景（Core Concept）
Claude Code 会将开发者在本地交互时点击 `"yes, don't ask again"` 的授权记录保存在项目根目录的 `.claude/settings.local.json`（通常被 `.gitignore` 忽略，仅对当前开发者生效）。而团队共享的权限规则应写入 `.claude/settings.json` 并提交到仓库。

权限求值遵循 **`deny` 优先（deny wins）** 原则：如果某条命令同时匹配 `allow` 和 `deny` 列表，最终会被拦截。因此可以安全地放宽常用开发命令，同时显式封锁敏感文件读取与危险操作。

## 实操步骤（Step-by-Step）
1. **查看当前已放行权限**：
   在 Claude Code 中执行：
   ```text
   /permissions
   ```
   检查所有无需人工确认即可执行的命令列表。
2. **清理本地历史高危授权**：
   删除 `rm`、`git push`、部署脚本以及任何可能触及生产环境的命令授权；同时直接检查 `.claude/settings.local.json` 中累积的本地放行项。
3. **在仓库级配置中添加 `deny` 规则**：
   编辑 `.claude/settings.json`，显式禁止读取环境变量文件与执行 `git push`：
   ```json
   {
     "permissions": {
       "deny": [
         "Read(./.env)",
         "Read(./.env.*)",
         "Bash(git push:*)"
       ],
       "allow": [
         "Bash(npm run test:*)",
         "Bash(npm run lint)"
       ]
     }
   }
   ```
4. **按需放行低风险高频命令**：
   通过 `allow` 列表放行测试与代码检查命令（如 `npm run test:*`、`npm run lint`），让代理只在真正高风险的操作时请求确认。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **本地放行容易失控**：`.claude/settings.local.json` 被 git 忽略，团队成员各自累积的 `"don't ask again"` 授权不会出现在 PR 审查中，必须定期用 `/permissions` 审计。
- **利用 `deny` 兜底**：由于 `deny` 优先级高于 `allow`，即使某条规则范围较宽，只要在 `deny` 中明确排除敏感路径或高危子命令即可拦截。

## 验证方式（Verification）
- 在 Claude Code 中再次运行 `/permissions`，确认高危命令已从免确认列表中移除，且 `.claude/settings.json` 中的 `deny`/`allow` 规则已生效。

## 参考来源（References）
- 原帖：[@liorpesoa](https://x.com/liorpesoa/status/2121590506115236279)
