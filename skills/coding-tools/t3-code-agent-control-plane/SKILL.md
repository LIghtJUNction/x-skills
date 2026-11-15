---
name: t3-code-agent-control-plane
description: 使用开源多端控制面 T3 Code（npx t3@latest）统一管理 Claude Code、Codex、Cursor 等本地 Coding Agent，实现桌面与移动端随时审批与 Git Worktree 推送。
category: coding-tools
quality_score: 74
source_urls:
  - https://x.com/ohyeahx1/status/2121811226326155409
authors:
  - "@ohyeahx1"
date_collected: 2026-11-15
---

# T3 Code：跨端统一管理 Coding Agent 的开源控制面

## 适用场景（When to Use）
- 离开工位后无法得知本地运行的 Coding Agent 是否已完成任务、卡住或正在等待人工审批。
- 同时使用多种 Agent（Claude Code、Codex、Cursor、OpenCode 及支持 ACP 的 Agent），希望在桌面、Web、iOS 和 Android 间无缝接管同一会话并直接审阅、推送代码变更。

## 核心原理 / 背景（Core Concept）
**T3 Code**（MIT 开源，GitHub 60,693+ Stars）定位为本地 Coding Agent 的统一控制面：
- **单服务端多端同步**：由一个服务端统一管理会话线程，在桌面端、Web、iOS 与 Android 上同步呈现相同线程，支持在桌面发起任务、离开工位后用手机审批下一步。
- **每线程独立 Git Worktree**：每个线程自动分配独立的 `git worktree`，支持直接在线查看 Diff 并一键推送。
- **零二次加价**：不倒卖 Token、不绑定新订阅，直接驱动用户本地已登录授权的各类 Agent。

## 实操步骤（Step-by-Step）
1. **一键启动控制面**：
   ```bash
   npx t3@latest
   ```
2. **连接已登录的 Coding Agent**：
   - 将本地已配置的 Claude Code、Codex、Cursor、OpenCode 或其他 ACP 兼容 Agent 接入 T3 Code 服务端。
3. **跨端发起与审批工作流**：
   - 在桌面端启动编码线程，T3 Code 会为该线程分配独立 `git worktree`。
   - 离开工位后通过 Web / iOS / Android 客户端接收状态更新并执行下一步审批；确认 Diff 无误后一键执行 Push。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **依赖本地既有 Agent 认证状态**：T3 Code 仅作为控制面驱动已有工具，使用前需确保各 Coding Agent 本身已完成登录与权限配置。
- **多 Worktree 磁盘清理**：长期开启大量线程会累积多个 `git worktree`，合并推送后应及时清理废弃线程对应的 Worktree。

## 验证方式（Verification）
- 执行 `npx t3@latest` 启动服务后，在桌面端创建一个测试线程，确认其创建了独立 `git worktree`，并在移动端或浏览器中能实时看到线程状态、审批并查看 Diff。

## 参考来源（References）
- 原帖作者：`@ohyeahx1` — https://x.com/ohyeahx1/status/2121811226326155409
