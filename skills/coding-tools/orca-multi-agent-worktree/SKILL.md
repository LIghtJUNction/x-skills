---
name: orca-multi-agent-worktree
description: 使用开源多 Agent 协同工作台 stablyai/orca（基于原生 Git Worktree 隔离、Manager-Worker 编排与 Client-Server 远程运行时），避免多个 AI Coding Agent 在同一工作区互相覆盖代码。
category: coding-tools
quality_score: 88
source_urls:
  - https://x.com/ChuckBass14291/status/2121917761257648326
  - https://github.com/stablyai/orca
authors:
  - "@ChuckBass14291"
date_collected: 2026-11-15
---

# Orca：基于 Git Worktree 隔离的多 AI Coding Agent 协同工作台

## 适用场景（When to Use）
- 需要同时运行多个编码 Agent（如 Claude Code、Codex、Cursor CLI）并行处理复杂需求、Bug 排查或多方案对比验证。
- 希望在本地或远程服务器/Cloud VM 上持续运行 Agent，即使笔记本休眠也不中断，并能集中审查各分支 Diff。

## 核心架构（Core Architecture）
1. **Git Worktree 隔离层**：每个任务拥有独立的工作目录、Git 分支和 Agent 终端，底层依赖原生 `git worktree`（而非简单复制目录），彻底消除文件覆盖、上下文污染与分支冲突。
2. **Manager-Worker 多 Agent 编排**：主 Agent 接收复杂任务并拆解为子任务，调度多个 Worker Agent 在各自独立 Worktree 中并行执行，最后汇总结果；支持 Chat UI 与原生 CLI 双模式无缝切换。
3. **Client-Server 远程运行时解耦**：支持本地运行、SSH 远程主机、自托管 Remote Server 及独立 Cloud VM（底层兼容 SSH、Tailscale）。服务端持久化保存项目、Worktree、终端与 Agent 会话，客户端随时接入。
4. **人机协作审查闭环**：内置 Diff Review、行级批注（将修改意见直接打回给 Agent）、Git 提交/PR 与 CI 失败反馈；提供 **Design Mode**，可在内置浏览器点击页面元素提取 HTML、CSS 与选择器直接交给 Agent 修改。

## 推荐工作流（Workflow）
```text
拆分任务 → 创建独立 Git Worktree → 多 Agent 并行执行 → 集中审查 Diff 与行级批注 → 反馈修正 → 提交合并
```
Orca 不绑定特定模型或付费 VPS，可直接使用开发者已有的 Agent 订阅与自有算力资源。

## 注意事项（Pitfalls & Gotchas）
- 多 Agent 并行产出多个分支 Diff 后，工程瓶颈会从“生成代码”转移到“任务拆解与 Diff 审查”，需配合自动化测试与 CI 门禁筛选最优实现。

## 参考来源（References）
- 项目仓库：[stablyai/orca](https://github.com/stablyai/orca)（MIT License，TypeScript）
- 原帖解析：[@ChuckBass14291](https://x.com/ChuckBass14291/status/2121917761257648326)
