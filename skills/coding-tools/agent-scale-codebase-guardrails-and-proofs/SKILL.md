---
name: agent-scale-codebase-guardrails-and-proofs
description: 当团队 PR 吞吐量因 AI Coding Agent 从每日数个激增至数百个时，通过“代码即记忆、禁用高歧义模式、目录隔离、Lint 替代注释、审阅验证产物与形式化方法”守住代码库质量。
category: coding-tools
quality_score: 82
source_urls:
  - https://x.com/Rigario/status/2121886119524761883
authors:
  - "@Rigario"
date_collected: 2026-11-15
---

# 大规模 AI Coding Agent 协作的代码库护栏与“审阅证明”工作流

## 适用场景（When to Use）
- 团队重度使用 AI Coding Agent 后，代码产出和 PR 审查负载急剧上升（例如从每天 ~3 个 PR 暴涨到 ~300 个 PR），技术债和架构腐化开始像杂草一样蔓延。
- 发现 Agent 经常写出“表面能跑但破坏架构边界”的补丁（例如在渲染进程引入主进程代码、用注释敷衍绕过问题、或滥用 `useEffect` 与命令式定时器）。

## 核心原理 / 背景（Core Concept）
该实践源自 AIE 演讲中的一线工程经验：与 Agent 协作如同从“使用计算器”转向“使用电子表格”，核心瓶颈不再是打字速度，而是**上下文污染与审查带宽**。
- **代码即记忆（Code is Memory）**：代码库本身是 Agent 最大的输入上下文——仓库里有什么模式，下一个 Agent 就会照抄什么模式。坏代码会迅速传染整个仓库。
- **审阅“证明”而非逐行审阅代码**：人类审查者无法按旧方式逐行阅读 300 个 PR/天，必须将审查对象压缩为可验证的产出（视频、截图、架构图、形式化证明）。

## 实操步骤（Step-by-Step）
1. **一刀切禁用需要“微妙权衡”的易错特性**
   - 在业务产品代码中**全面禁止 `useEffect`**（仅允许封装在底层 API 如 Dune APIs 内部使用），直接从类别上消灭一整类生命周期与状态同步 Bug。
   - **禁止命令式定时器（imperative timers）**：防止 Agent 用定时器去“打补丁”掩盖架构冲突，从而避免引发 GC 抖动（GC churn）和界面卡顿（jank）。
2. **把目录结构变成硬性上下文边界**
   - 将架构隔离直接体现在顶层目录中（例如将 Electron 的 `main` 与 `renderer` 拆分为独立的顶层目录）。
   - 使用依赖图分析器（dependency-graph analyzer）强制禁止跨目录非法导入，彻底阻止 Agent 把主线程代码误引入渲染进程。
3. **禁用 99% 的代码注释，改用带修复指引的 Lint 规则**
   - Agent 常利用注释和文档来“论证自己为什么不按正确方式实现”，且注释极易过时又无法被机器强制执行。
   - 将规范转化为自定义 Lint 规则，并在 **Lint 报错信息中直接告诉 Agent 应该如何从根因上修复**。
4. **建立“功能地图”与技能内嵌 CLI，审阅验证产物**
   - 维护一份面向用户功能的“Feature Map”（类似站点地图），为所有 Agent 提供统一的功能词汇表。
   - 将可复用、可测试的驱动逻辑封装为自定义 CLI 放进 Agent Skills 中，既保证测试一致性，又大幅节省 Token。
   - Code Review 聚焦于**验证产物（Verification Artifacts）**：录屏视频、截图、状态图与形式化证明，而非纯文本 Diff。
5. **在关键核心路径引入形式化方法与基于属性的 UI 测试**
   - 使用 **TLA+** 对跨设备通知流等复杂分布式状态进行模型检测（Model Checking）。
   - 使用 **Lean** 对虚拟化库（virtualization library）等底层关键组件做形式化证明（注意它并非银弹，而是用来兜底已发现的深层 Bug）。
   - 使用 **Bombadil** 进行基于属性的 UI 测试（Property-based UI testing），通过随机交互序列持续校验不变量。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **不要指望靠口头规范或文档约束 Agent**：只要代码库里还留有反例，Agent 就会继续复制；只要没用依赖图分析或 Lint 阻断，边界就会被绕过。
- **形式化方法不是银弹**：TLA+ 和 Lean 应精准投入在跨设备同步、虚拟化核心库等高风险模块，而非全仓铺开。

## 验证方式（Verification）
- 检查代码库 Lint 与依赖图门禁：确认 `useEffect`、命令式定时器及跨层导入（如 `renderer` -> `main`）在 CI 中直接阻断失败。
- 抽查近期 PR 审查流程，确认人类审阅者主要依据附带的录屏/截图/测试报告或形式化校验结果做出合并决策。

## 参考来源（References）
- 原帖整理：[@Rigario](https://x.com/Rigario/status/2121886119524761883)
