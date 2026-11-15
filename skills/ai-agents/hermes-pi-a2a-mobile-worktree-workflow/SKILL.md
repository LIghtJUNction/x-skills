---
name: hermes-pi-a2a-mobile-worktree-workflow
description: 使用 Hermes 作为调度大脑、pi 作为执行器，通过 A2A 协议与 Git Worktree 隔离实现纯手机端远程驱动的编码工作流。
category: ai-agents
quality_score: 78
source_urls:
  - https://x.com/imhaoyi/status/2121785403334180935
authors:
  - "@imhaoyi"
date_collected: 2026-11-15
---

# Hermes + pi 基于 A2A 与 Git Worktree 的纯移动端编码工作流

## 适用场景（When to Use）
- 工程师希望摆脱全天坐在电脑前盯终端、手动看 diff 的模式，转为在移动端（手机）异步下达任务并验收 PR。
- 需要将 Issue 拆解、Git Worktree 隔离执行与自动代码评审解耦为双层 Agent 架构以控制成本。

## 核心原理 / 背景（Core Concept）
该方案采用**强弱模型分层 + A2A（Agent-to-Agent）通信 + Worktree 隔离**：
1. **调度与评审层（Hermes）**：运行在旗舰级模型（如 `gpt-6-astra` 或 `opus-5.5`）上，负责阅读 Issue、将需求切分为小任务、为每个任务创建独立的 Git Worktree、派发执行器，并在执行完成后决定是提交 PR 还是打回重做。
2. **编码执行层（pi）**：运行在中端高性价比模型（如 `ds-v4.1-flash`、`sonnet`、`terra`）上，且尽可能精简插件（minimal plugins），专注于在指定 Worktree 内完成具体编码任务。
3. **协同协议**：Hermes 与 `pi` 之间通过 **A2A（Agent-to-Agent）** 协议通信，任务完成后由 `pi` 回调通知 Hermes。

## 实操步骤（Step-by-Step）
1. **配置双层模型与精简执行器**：
   - 为 **Hermes** 绑定旗舰推理模型（`gpt-6-astra` / `opus-5.5`）承担拆解与评审职责。
   - 为 **`pi`** 绑定中端模型（`ds-v4.1-flash` / `sonnet` / `terra`），并移除非必要插件以降低上下文噪声与延迟。
2. **建立 A2A 编排链路**：
   - 配置 Hermes 与 `pi` 通过 `a2a` 通信：Hermes 读取 Issue -> 拆分为细粒度子任务 -> 为每个子任务创建独立 `git worktree` -> 分发给 `pi` 执行。
3. **设置自动验收闭环**：
   - `pi` 完成后 ping Hermes，由 Hermes 检查变更结果并决定直接发起 PR 或退回 `pi` 返工。
   - 人类工程师在移动端异步查看已产出的 PR 列表并做最终确认。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **“全程黑盒”与审查信任风险（Boxes all the way down）**：当连 diff 审查都交由旗舰模型自动完成时，人类工程师对代码细节的掌控力会大幅下降，需警惕早期“vibe coding”式的盲区放大。
- **自建方案 vs 托管平台（`grok-bot` / `chatgpt-dot`）的权衡**：虽然 `grok-bot`、`chatgpt-dot` 开箱即用内置 `grok-cli`/`codex` 与原生 A2A 通信，但存在代码托管在第三方服务器、受内容审核限制、以及**单一账号封禁导致全部工作流丢失**的风险。对数据敏感的项目应优先自托管。

## 验证方式（Verification）
- 派发一组多任务 Issue，检查 Hermes 是否为每个子任务创建独立 Git Worktree，且 `pi` 完成后能触发 Hermes 的自动评审与 PR 创建/打回逻辑。

## 参考来源（References）
- 原帖作者：`@imhaoyi` — https://x.com/imhaoyi/status/2121785403334180935
