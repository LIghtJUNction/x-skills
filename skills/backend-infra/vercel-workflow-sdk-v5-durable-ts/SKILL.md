---
name: vercel-workflow-sdk-v5-durable-ts
description: 使用 Vercel Workflow SDK 5（"use workflow" / "use step"）编写抗崩溃、支持跨部署持久化与端到端加密的异步 TypeScript 长流程。
category: backend-infra
quality_score: 77
source_urls:
  - https://x.com/aidevnewss/status/2121285821957542372
authors:
  - "@aidevnewss"
date_collected: 2026-11-15
---

# Vercel Workflow SDK 5 持久化异步 TypeScript 工作流

## 适用场景（When to Use）
- 需要在 Next.js、Nuxt、SvelteKit、TanStack Start 或 FastAPI 等全栈框架中编排长耗时、跨数小时/数天的异步任务。
- 要求工作流在遇到进程崩溃、服务重新部署或长时间休眠等待（sleep）时能自动恢复进度，且等待期间不消耗计算资源。

## 核心原理 / 背景（Core Concept）
Vercel Workflow SDK 5（Apache-2.0 开源）通过两个轻量级指令将普通 `async` TypeScript 函数转化为持久化工作流：
- `"use workflow"`：标记顶层编排函数，自动接管执行状态持久化。
- `"use step"`：标记子步骤函数，SDK 自动保存每步结果、在失败时自动重试，并在等待期间挂起休眠而不空耗算力。
- **v5 性能与安全升级（Vercel 官方对比 v4 基准测试）**：
  - 步骤间切换提速 **5.7 倍**（p75 延迟由 `618 ms` 降至 `109 ms`）。
  - 长运行后期开销降低 **25 倍**（`1,748 ms` 降至 `70 ms`）。
  - 1,020 步工作流总耗时由 **21 分钟**缩短至 **3 分钟**。
  - **端到端加密**：每个 payload 均采用 **AES-256-GCM** 加密（每次运行独立密钥），且支持在任意 Vercel Function 区域执行。

## 实操步骤（Step-by-Step）
1. **声明工作流与步骤**：
   - 在持久化编排函数顶部添加 `"use workflow"` 指令，在需要断点保存与自动重试的异步子函数中添加 `"use step"` 指令。
2. **编写标准异步逻辑**：
   - 使用常规 `async/await` 串联各步骤与长等待逻辑，无需手动编写状态机或外部队列粘合代码。
3. **部署与跨区域运行**：
   - 集成至支持的框架（Next.js、Nuxt、SvelteKit、TanStack Start 等）并部署，确保运行期间的重试、休眠与跨部署恢复由 SDK 自动接管。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **基准测试条件限制**：上述 5.7× / 25× 性能数据基于单区域内 **1 KB payload** 的步骤测得，Vercel 明确提示该基准不能直接作为所有业务场景的通用性能预测（大 payload 或跨区域场景表现会不同）。
- **Python SDK 状态**：若计划在 FastAPI 等 Python 后端中使用，需注意其 **Python SDK 目前仍处于 Beta 阶段**，生产上线前需充分验证。

## 验证方式（Verification）
- 触发一个包含多步 `"use step"` 与休眠等待的 `"use workflow"` 实例，在执行中途模拟步骤失败重试或触发一次应用重新部署，验证工作流能否从中断点恢复并完成端到端加密记录。

## 参考来源（References）
- 原帖作者：`@aidevnewss` — https://x.com/aidevnewss/status/2121285821957542372
