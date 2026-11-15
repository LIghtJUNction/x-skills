---
name: antigravity-dynamic-workflows
description: Use Google Antigravity's /run-workflow command (Dynamic Workflows) to generate and run inspectable Python orchestration scripts for parallel or sequential multi-agent coding tasks.
category: ai-agents
quality_score: 81
source_urls:
  - https://x.com/LenardReads/status/2121692141235667102
  - https://x.com/MilanGlow/status/2121639224374186009
authors:
  - "@LenardReads"
  - "@MilanGlow"
date_collected: 2026-11-15
---

# Google Antigravity `/run-workflow` 多智能体动态编排指南

## 适用场景（When to Use）
- 需要将单个编码或代码审查任务拆分为多个可并行或串行执行的子任务（例如：批量审查自 `main` 分支以来变更的 Python 文件），同时避免大量文件读取和日志污染主对话上下文。
- 希望将自然语言任务转化为**可审查、可保存、可重复运行**的 Python 编排脚本，而不是依赖易偏离方向的长对话。
- 在 Google Antigravity（2.32.0+，支持 App 与 CLI，面向 Google AI Pro / Ultra 订阅）中编排多智能体工作流。

## 核心原理 / 背景（Core Concept）
Google Antigravity 在 2.32.0 版本中引入了 Dynamic Workflows（`/run-workflow`）：
1. **代码即编排**：输入 `/run-workflow <任务描述>` 后，智能体会编写一段 Python 脚本来调度多个子智能体，并在执行前展示脚本供用户审批。
2. **独立后台进程**：脚本经用户批准后，使用应用自带的 Python 在后台独立进程中运行；每个子智能体在各自独立的对话上下文中执行，从而将文件读取与测试日志与主对话隔离。
3. **两种核心调度原语**：
   - `parallel()`：同时处理所有条目；**只要其中一项失败，其余所有并行任务都会被取消**。
   - `pipeline()`：按顺序逐项串行执行。
4. **模型与工作区隔离**：每个子智能体可单独指定模型档位（`flash_lite` / `flash` 用于常规检查，`pro` 用于复杂推理）与工作区模式（`branch` 选项为并发修改代码的智能体提供独立的 Git worktree）。
5. **与 `/swarm` 的边界**：当子智能体之间**无需相互通信**、可按批处理或流水线调度时使用 `/run-workflow`；当智能体之间需要**互相协商接口或互审代码**时，应改用 `/swarm`。

## 实操步骤（Step-by-Step）
1. **发起工作流任务**：
   在 Antigravity 对话或 CLI 中输入 `/run-workflow` 及清晰的任务目标、模型与输出要求，例如：
   ```text
   /run-workflow List the Python files changed since main, review each one in parallel for unhandled exceptions using the flash model, and give me a one-line verdict per file
   ```
2. **审查并批准生成的脚本**：
   Antigravity 会先生成一段简短的 Python 编排脚本并请求批准。确认其调度逻辑（`parallel()` / `pipeline()`）、模型档位及工作区配置（若涉及并行写代码，确认已启用 `branch` worktree 隔离）后再放行。
3. **后台执行与结果汇总**：
   脚本在后台运行并分发任务给多个子智能体，最终将每个文件的简明结论汇总返回至主对话。
4. **沉淀复用**：
   对于验证有效的工作流，将生成的 `.py` 脚本保存下来，后续直接复用运行，无需每次重新生成。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **`parallel()` 的全盘取消（Fail-Fast）行为**：`parallel()` 中只要有一个子任务失败，其余所有仍在运行的并行任务都会被取消——即最弱的一个子任务决定整批成败。应对方式：
  - 保持单批任务规模较小（Keep batches small）。
  - 如需局部容错，应在编排脚本中自行编写重试逻辑。
- **并发编辑未隔离工作区**：多个智能体同时修改代码时若未启用 `branch` 工作区隔离（Git worktree），会产生文件写冲突。
- **过度分配高阶模型**：常规扫描或简单检查应显式指定 `flash` 或 `flash_lite`，仅在需要复杂推理的环节使用 `pro`。

## 验证方式（Verification）
- 在执行前检查生成的 Python 脚本是否符合预期的 `parallel()` / `pipeline()` 结构及模型/工作区参数。
- 运行完成后核对返回的逐条目结论（如每个变更文件的异常处理审查结论）是否完整覆盖所有目标文件，且主对话未被冗长的中间文件读取日志刷屏。

## 参考来源（References）
- [@LenardReads 原帖](https://x.com/LenardReads/status/2121692141235667102)
- [@MilanGlow 原帖](https://x.com/MilanGlow/status/2121639224374186009)
