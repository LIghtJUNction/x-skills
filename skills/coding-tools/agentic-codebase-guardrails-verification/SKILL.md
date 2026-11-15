---
name: agentic-codebase-guardrails-verification
description: Scale AI-assisted PR throughput by replacing prose rules and code comments with deterministic lint rules, banning nuanced APIs like useEffect, and shifting token budget to formal/runtime verification.
category: coding-tools
quality_score: 88
source_urls:
  - https://x.com/SungJinIn2/status/2121700478509776981
  - https://x.com/poteto/status/2121673563489140863
authors:
  - "@SungJinIn2"
  - "@poteto"
date_collected: 2026-11-15
---

# 高频 AI 协作代码库护栏与验证体系（禁注释/禁 useEffect/确定性检查）

## 适用场景（When to Use）
- 团队大量使用 Coding Agent（如 Cursor 等）高频产出 PR，发现代码库中开始蔓延临时 Hack（如 `setTimeout`/`requestAnimationFrame`）、误用的复杂 API（如 `useEffect`）或跨进程错误导入。
- 人工逐行 Review PR 已成为瓶颈，需要将质量保障从“写更长的 Markdown 提示词规则”升级为“编译器、Lint 与自动化验证artifact 驱动”。

## 核心原理 / 背景（Core Concept）
来自 `@poteto`（Lauren）在月均 11,000 个团队 PR（个人 3,000 个 PR）、回滚率控制在 0.5% 且应用性能提升的工程实践：
- **现有代码库是 Agent 最大的输入源**：Agent 不仅会用注释为自己的临时 Hack 辩护，后续 Agent 还会把这些带注释的 Hack 当成既定模式到处复制。
- **散文规则无法被编译器强制执行**：Markdown 规则（如 `agents.md`）容易被 Agent 忽略或过度机械化套用；将纠正转化为**确定性代码检查（Lint / 依赖分析器 / API 封装）**才是可复现的护栏。
- **验证成本反转**：在 Agent 时代，形式化验证（TLA+、Lean）和属性测试不再昂贵，可将约 70% 的日常 Token 预算投入验证而非生成。

## 实操步骤（Step-by-Step）
1. **禁用 99% 的代码注释，用确定性 Lint 替代 Markdown 规则**：
   - 清理并禁止解释性/借口性代码注释（尤其是用来合理化 `setTimeout`、`requestAnimationFrame` 等在声明式 UI 中打补丁的命令式定时器）。
   - 每当纠正了 Agent 的一次错误，思考如何将其写成**自定义 Lint 规则或编译器检查**，而不是向 `agents.md` 追加一行文字。
2. **封禁需要“微妙直觉（nuance）”的 API 与物理隔离目录边界**：
   - 在所有业务产品代码中禁用 React `useEffect`，将其锁定在少数受控的内部框架 API 内部，一次性消除该类 Bug。
   - 对架构边界采用显式命名与依赖分析：例如在 Electron 应用中建立顶层目录 `electron-renderer` 与 `electron-main`，并通过依赖分析器与 Lint 规则**严禁两者互相导入**，防止主线程代码混入渲染进程导致长任务卡顿。
3. **将约 70% 的 Token 预算分配给多层次验证**：
   - **形式化与属性验证**：让 Agent 编写并维护 **TLA+** 模型（验证多设备通知等复杂并发状态流）、**Lean** 数学证明（验证自定义 UI 虚拟化库无闪烁/抖动），以及使用 **Bombadil** 进行 UI 属性测试（property-based testing）。
   - **运行时与共享词汇表**：为 Agent 提供可复用的自定义 CLI、Chrome DevTools 访问能力，以及一份“功能地图（feature map）”站点地图，让人类与 Agent 共享精确界面术语，避免 Token 浪费。
4. **用“验证产物审查”替代逐行读代码**：
   - 让 Agent 插件栈生成面向终端用户的**状态机图（state chart）**，并录制操作**视频与截图**。
   - 审查者通过对比状态机图、录屏与形式化证明结果，在几秒内判断 Agent 是否真正理解需求，而非在海量样板代码中逐行找茬。
5. **先净化内循环（Inner Loop），再自动化外循环（Outer Loop）**：
   - 在接入“每日发布自动 Fuzz 测试 → 自动提 PR 修复 → 自动合并”的云端自治工厂之前，先持续清理内循环代码库中的废弃代码与懒惰变通方案（案例中投入约 6 个月清理），防止外循环以工业级速度复制低质代码。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **内循环未干净就上全自动外循环**：如果现有仓库本身充满反模式，接入全自动云端 Agent 只会高速烧掉大量 Token 并生产更多垃圾代码。
- **过度依赖提示词文档**：长篇规则文档会让 Agent 要么找借口绕过，要么死板曲解某条小修小补的规则；能进 CI/Lint 的绝不留在 Prose 里。

## 验证方式（Verification）
- 检查仓库 Lint 与依赖分析配置，确认业务代码中使用 `useEffect` 或跨 `electron-renderer`/`electron-main` 导入会直接触发构建/检查失败。
- 统计并跟踪团队 PR 回滚率（revert rate）与关键端到端性能指标（如启动时间、输入延迟），验证高吞吐下质量未退化。
- 抽查 PR 交付物，确认包含可审阅的状态机图、录屏/截图或对应的验证测试/证明结果。

## 参考来源（References）
- 整理帖：[@SungJinIn2](https://x.com/SungJinIn2/status/2121700478509776981)
- 原分享者：[@poteto](https://x.com/poteto/status/2121673563489140863)
