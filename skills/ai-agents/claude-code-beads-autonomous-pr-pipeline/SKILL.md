---
name: claude-code-beads-autonomous-pr-pipeline
description: 基于 Gastown Beads 任务看板与 Claude Code 远程控制的零人工干预多角色全自动 PR 交付流水线实战架构。
category: ai-agents
quality_score: 79
source_urls:
  - https://x.com/deepumohanp/status/2121931858669629620
authors:
  - "@deepumohanp"
date_collected: 2026-11-15
---

# 基于 Gastown Beads 与 Claude Code 的全自动 PR 交付流水线

## 适用场景（When to Use）
- 个人或小团队希望通过多 Agent 分工持续推进产品迭代（日均 20–30 个 PR），并将人类工程师的角色收拢为产品优先级决策与关键 UX 审批。
- 需要在低成本云主机（如 Hetzner VPS）上以远程控制方式运行 Claude Code，随时通过手机与 Agent 协作。

## 核心原理 / 背景（Core Concept）
该工作流通过**角色分层 + 模型分级 + Tick 轮询 + 多道自动化审查门禁**实现高吞吐无人值守交付（累计已合并 900+ PR）：
1. **角色职责分离**：
   - **PO（Product Owner）Agent**：负责将需求写入 **Gastown Beads** 任务卡片、定期清扫技术债与低质代码（slop）并建单、调度 `ux-designer` 子 Agent 生成设计产物供人类审批、标记任务就绪与优先级，并在确认符合产品方向后关闭 Beads。
   - **Staff Engineer Agent**：负责梳理待处理 Beads（确保队列中至少有 12 个就绪任务）、拉起实现子 Agent、与 PO 对齐工程标准，并审查 UI 截图。
   - **Implementation Subagent**：严格按指令执行编码，不擅自发明新方案。
2. **模型分级策略（Model Tiering）**：
   - 决策、架构与审查门禁（PO、Staff、Review Gates）运行在 **Opus 5.5**。
   - 具体编码实现子 Agent 运行在 **Sonnet**，在保证指令遵循度的同时控制推理成本。
3. **心跳驱动（Tick Loop）**：
   - PO 与 Staff Agent 均运行在定时循环中，每次 tick 自动巡检状态并触发下一步动作。

## 实操步骤（Step-by-Step）
1. **搭建远程运行环境**：
   - 在低成本 VPS（如 Hetzner 主机）部署 Claude Code 并启用远程控制（Remote Control），以便通过手机端随时与 PO/Staff 对话沟通产品方向与架构标准。
2. **配置任务队列与就绪水位**：
   - 使用 **Gastown Beads** 作为任务状态中枢。
   - 配置 Staff Agent 定期精化（refine）待处理卡片，保持至少 **12 个**处于可领取（ready）状态的任务，防止实现阶段空转。
3. **接入 UX 审批节点**：
   - 当需求涉及界面变更时，由 PO 拉起 `ux-designer` 子 Agent 按团队规范生成设计产物（artefact），由人类工程师审阅、批注并批准后再进入开发。
4. **配置自动化 PR 审查门禁**：
   - 要求每个 PR 必须依次通过以下审查步骤：
     - `/code-review`
     - `/simplify`
     - `/security-review`
   - 若涉及 UI 改动，自动附带截图由 Staff 与 PO Agent 双重核验。
5. **配置定期技术债清扫**：
   - 让 PO Agent 定期执行代码库巡检（sweeps），识别 slop 与技术债务并自动创建新的 Beads 卡片。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **端到端测试与截图是主要吞吐瓶颈**：在日均 20–30 个 PR 的负载下，廉价 VPS（如入门级 Hetzner 主机）的算力瓶颈主要集中在 E2E 测试与 UI 截图生成，提速需优先优化 CI 并发度与测试环境资源。
- **规则与技能文件需持续维护**：多月运行下来，需要持续同步更新流程规范、架构决策与 `agent-skills` 文档，确保 Agent 上下文干净且与当前需求对齐。
- **实现阶段限制自由发挥**：明确约束 Sonnet 实现子 Agent 严格按既有设计与规范落地，避免偏离架构。

## 验证方式（Verification）
- 观察 Gastown Beads 队列的就绪任务水位是否稳定维持在设定阈值（如 >= 12）。
- 抽查已合并 PR 是否均完整经过 `/code-review`、`/simplify`、`/security-review` 及 UI 截图校验（如适用），并核对 E2E CI 耗时。

## 参考来源（References）
- 原帖作者：`@deepumohanp` — https://x.com/deepumohanp/status/2121931858669629620
