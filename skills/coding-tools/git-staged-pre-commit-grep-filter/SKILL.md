---
name: git-staged-pre-commit-grep-filter
description: Enforce a fast two-grep pre-commit filter on git diff --cached to block leaked credentials, debug leftovers, and machine-specific paths before code review.
category: coding-tools
quality_score: 81
source_urls:
  - https://x.com/vodka_boy/status/2121638608054386700
authors:
  - "@vodka_boy"
date_collected: 2026-11-15
---

# Git 暂存区双 Grep 提交前拦截（Pre-Commit Filter）

## 适用场景（When to Use）
- 在提交代码或进入人工 Code Review 前，用不到一分钟自动拦截常见低级失误，避免将注意力浪费在机械性检查上。
- 防止测试通过但包含硬编码密钥、调试残留（`console.log` / `debugger` / `TODO`）或本机绝对路径的代码被推送到远程仓库。

## 核心原理 / 背景（Core Concept）
许多高危或尴尬的提交失误（例如调试时临时粘贴进配置文件的真实 API Key、打印出来的用户邮箱、仅在本人电脑有效的 `/Users/...` 绝对路径）**不会导致单元测试失败**，却会在评审疏忽时直接进入远端仓库。

将检查固化为 **Git Pre-Commit Hook（返回非零退出码阻断提交）**，比依赖个人习惯更可靠——“习惯在赶时间时总会失守，而 Hook 的非零退出码在周五傍晚 6 点也无法被说服放行”。

## 实操步骤（Step-by-Step）
1. **在提交前针对暂存区（`--cached`）执行以下两条正则检查**：
   - 检查疑似密钥/凭证赋值：
     ```bash
     git diff --cached | grep -nE '(api[_-]?key|secret|password|token)[[:space:]]*[:=]'
     ```
   - 检查新增行（`^\+`）中的调试残留与本机绝对路径：
     ```bash
     git diff --cached | grep -nE '^\+.*(TODO|FIXME|console\.log|debugger|/Users/|/home/)'
     ```
2. **集成到 `.git/hooks/pre-commit`**（若任一规则命中则返回非零退出码阻止提交）：
   ```bash
   #!/usr/bin/env bash
   set -euo pipefail

   if git diff --cached | grep -nE '(api[_-]?key|secret|password|token)[[:space:]]*[:=]'; then
     echo "ERROR: Potential credential detected in staged diff." >&2
     exit 1
   fi

   if git diff --cached | grep -nE '^\+.*(TODO|FIXME|console\.log|debugger|/Users/|/home/)'; then
     echo "ERROR: Debug leftover or machine-specific path detected in staged diff." >&2
     exit 1
   fi
   ```
   赋予执行权限：`chmod +x .git/hooks/pre-commit`。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **区分检查目标**：第二条规则使用 `^\+.*` 仅匹配本次**新增**的行，避免被历史代码中的 `TODO` 或路径误伤；第一条规则对整个 `git diff --cached` 扫描，需注意测试夹具中合法的占位符（如 `token: "test"`）可能触发误报，必要时可在本地确认后微调或使用 `--no-verify` 显式放行。
- **定位是“前置过滤器”而非完整评审**：这两条 grep 不替代代码逻辑评审，而是先把整类低级噪声清出评审视野，让人工评审的 10 分钟真正花在架构与边界条件判断上。

## 验证方式（Verification）
- 在测试分支暂存一条包含 `console.log("test")` 或 `api_key = "dummy"` 的改动并执行 `git commit`，确认 Hook 打印行号并中断提交（退出码非 0）。

## 参考来源（References）
- 原帖：[@vodka_boy](https://x.com/vodka_boy/status/2121638608054386700)
