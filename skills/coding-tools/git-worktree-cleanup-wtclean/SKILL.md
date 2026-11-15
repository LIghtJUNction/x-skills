---
name: git-worktree-cleanup-wtclean
description: 真实磁盘清理实战：AI Coding Agent 长期使用后残留数百个 Git Worktree 占用数十 GB 空间（主要是 node_modules），使用开源工具 git-wtclean 安全清理死 Worktree 并保留未提交改动、运行中进程与 .env。
category: coding-tools
quality_score: 90
source_urls:
  - https://x.com/_ar9av/status/2121830559425171911
  - https://github.com/Ar9av/wtclean
authors:
  - "@_ar9av"
date_collected: 2026-11-15
---

# 清理 Coding Agent 残留的大量 Git Worktree（`git-wtclean`）

## 适用场景（When to Use）
- 长期使用 Claude Code、Codex、Orca 等支持 Git Worktree 隔离的编码 Agent 后，发现笔记本磁盘空间莫名其妙被吃光。
- 需要批量清理废弃 Worktree 及其庞大的 `node_modules` / 构建产物，但担心误删尚有未提交代码、后台进程或 `.env` 密钥的工作区。

## 真实案例（First-Hand Experience）
作者发现电脑磁盘持续告急后深入排查，结果发现自己的 Coding Agents 在 **101 个仓库中留下了 287 个孤立 Git Worktree，合计占用 54 GB 空间**（绝大多数是重复的 `node_modules`）。于是开发了开源清理工具 `wtclean`，首次运行即安全清除了 194 个废弃 Worktree。

## 安装与使用（Usage）

```bash
pipx install git-wtclean
```

`git-wtclean` 会自动识别并跳过以下仍需保留的 Worktree，仅移除真正“死亡”的残留：
- 包含未提交改动（uncommitted work）的 Worktree
- 仍有活跃进程正在运行的 Worktree
- 包含 `.env` 等敏感本地配置文件的 Worktree

## 验证方式（Verification）
- 运行清理前先查看待清理列表，确认含 `.env` 或未提交变更的活跃 Worktree 均被跳过；清理后用 `df -h` 核对释放的磁盘空间。

## 参考来源（References）
- 项目仓库：[Ar9av/wtclean](https://github.com/Ar9av/wtclean)
- 原帖经历：[@_ar9av](https://x.com/_ar9av/status/2121830559425171911)
