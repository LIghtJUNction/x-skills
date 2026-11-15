---
name: pi-agent-virtual-model-routing
description: Use Pi Coding Agent's registerVirtualModel() plugin API to route user turns across flagship and lightweight models without breaking prompt cache or session tree state.
category: ai-agents
quality_score: 76
source_urls:
  - https://x.com/cdexsta/status/2121906911687889102
  - https://x.com/cdexsta/status/2121906390843191753
authors:
  - "@cdexsta"
date_collected: 2026-11-15
---

# Pi Coding Agent 虚拟模型动态路由（Virtual Models）

## 适用场景（When to Use）
- 在终端使用 Pi Coding Agent 时，希望在单次会话中自动混搭不同档位的模型（例如：架构规划阶段用旗舰模型，写单测、改错别字或工具调用阶段切到低成本轻量模型），避免手动频繁执行 `/model` 切换。
- 不想在本地额外维护独立的 HTTP 代理服务器或外挂脚本来实现模型路由。

## 核心原理 / 背景（Core Concept）
Pi Coding Agent 的插件系统新增了 `Virtual models`（虚拟模型）机制：插件通过 `pi.registerVirtualModel()` 向模型列表注册一个不直接绑定单一后端 API 的虚拟入口（如 `auto` 或 `phased`）。

该机制解决了动态切换模型时的两个核心工程难题：
1. **Prompt 缓存保护（Continuation / Retry 锁死）**：在 Agent 循环执行工具调用（continuation）或报错重试（retry）期间，路由默认**锁死在上一轮使用的物理模型**上，确保 Prompt Cache 命中；仅当用户发起新的输入回合（user turn）时才重新执行路由决策。
2. **会话树状态持久化（Session Tree State）**：路由插件可携带 `state`，直接保存在会话分支树（Session Tree）上。执行分支分叉、`/tree` 回溯或上下文压缩时，路由调度状态不会丢失。

## 实操步骤（Step-by-Step）
1. **编写 TypeScript 路由插件**：
   - 在插件中调用 `pi.registerVirtualModel()` 注册虚拟模型名称（如 `auto` 或 `phased`）。
   - 在路由回调中读取当前会话状态，按任务阶段返回目标物理模型（例如：新需求/规划阶段返回旗舰模型，进入测试/修错等执行阶段返回轻量模型）。
2. **利用状态与默认锁死语义**：
   - 将阶段状态存储在虚拟模型的 `state` 中，交由 Session Tree 随会话分支自动管理。
   - 依赖框架在 tool continuation 和 retry 期间保持物理模型不变的默认行为，无需在插件中重复编写防抖/缓存锁逻辑。
3. **在 CLI 中选用虚拟模型**：
   - 启动或切换模型时选择已注册的虚拟模型入口（如 `auto`），后续由插件在每个 user turn 自动完成调度。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **避免在工具循环中间强行切换模型**：若绕过默认机制在单次 user turn 的工具调用中途切换物理模型，会导致 Prompt 缓存失效并增加延迟与费用。
- **区分用户回合与内部循环**：路由逻辑应围绕 user turn 的意图变化或显式阶段状态设计，而非针对每次 API 请求无状态随机切换。

## 验证方式（Verification）
- 在 Pi CLI 中选择注册的虚拟模型，先发起架构设计类请求（观察日志路由到旗舰模型），随后发起简单测试/修改请求（观察路由到轻量模型），并在工具连续调用过程中确认未发生模型跳变；使用 `/tree` 回溯分支后确认路由状态保持一致。

## 参考来源（References）
- 原帖：[@cdexsta (1)](https://x.com/cdexsta/status/2121906911687889102)
- 原帖：[@cdexsta (2)](https://x.com/cdexsta/status/2121906390843191753)
