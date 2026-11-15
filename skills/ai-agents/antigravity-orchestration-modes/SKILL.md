---
name: antigravity-orchestration-modes
description: Select and configure the right Antigravity orchestration mode (/boost, /swarm, /run-workflow, /teamwork, or 1-on-1) independently from model choice based on task shape and file contention.
category: ai-agents
quality_score: 78
source_urls:
  - https://x.com/zg0820/status/2121817663274201104
authors:
  - "@zg0820"
date_collected: 2026-11-15
---

# Antigravity 协同编排模式选型指南（/boost, /swarm, /run-workflow, /teamwork）

## 适用场景（When to Use）
- 在 Antigravity 中开展中大型编码、排障或批量代码审查任务时，需要决定使用普通一对一对话还是 `/boost`、`/swarm`、`/run-workflow`、`/teamwork`。
- 需要避免因误用多 Agent 模式导致文件写冲突、共享资源阻塞或配额暴涨。

## 核心原理 / 背景（Core Concept）
Antigravity 中**「选模型（下拉菜单 + Low/Medium/High 思考强度）」与「选组织方式（斜杠命令）」是两条正交的轴**，换模型不会自动切换组织方式。四条斜杠命令并非「能力越来越强的四个档位」，而是解决四种不同结构的问题：
- **不加斜杠（普通 1-on-1）**：日常改文件、看代码、写摘要；不确定时先用它，发现量大或需验真再切命令。
- **`/boost`**：专攻**单个高难度问题**（原因不明的并发 bug、数字对不上、需要反复证伪）。走三轮：先路由判断（DeepCoder 实现 vs DeepInvestigator 查根因）→ 派隔离小队写实现/找茬/重跑测试 → 主控按用户原话逐条核对。不适合「同时改 20 个文件」。
- **`/swarm`**：适合**可按物理文件切开、且工蜂间需要通过共享黑板交接商量**的任务。当前窗口变为不写代码的 Coordinator，工蜂冷启动、仅认公开任务书、点名才醒（休眠不烧 token）。要求写入文件物理不碰撞，通常每 2–4 个开发工蜂配 1 个只读 Verifier。
- **`/run-workflow`**：适合**按脚本发任务、按 JSON Schema 收结果**的批量独立任务（如 50 篇摘要、逐文件独立审查）。Agent 生成短 Python 脚本（使用 `phase`、`agent`、`parallel`、`pipeline` 原语），用户批准后在后台执行，工蜂之间互不可见。
- **`/teamwork`**：适合**数小时到数天的仓库级大项目**（跨几十个文件的迁移、持续硬件/Oracle 对测、长程数学证明）。包含 Sentinel 总控、按里程碑轮换防止上下文腐烂的 Project Orchestrator、只读 Explorers、隔离目录 Workers 与对抗质检 Critic。

## 实操步骤（Step-by-Step）

### 1. 四问决策树（自上而下匹配）
1. **是否为数小时到数天的大项目/跨几十文件迁移？** 是 → `/teamwork`
2. **是否为一道必须反复证伪验证的单个难题？** 是 → `/boost`
3. **任务能否量化切分成多个子任务？** 否 → 不打斜杠命令（普通 1-on-1）
4. **切开后工蜂之间是否需要边做边商量交接？** 是 → `/swarm`；否 → `/run-workflow`

### 2. `/swarm` 提示词模板（确保文件写入隔离）
```text
Refactor checkout into three files that do not share writes: src/checkout/validate.ts, src/checkout/charge.ts, src/checkout/receipt.ts. One worker per file. Add one verifier. Coordinator does not write code.
```

### 3. `/run-workflow` 最小可改 Python 原语示例
```python
phase("Discover")
files = await agent(
    "List the Go files under pkg/foo that call Bar(). Paths only.",
    schema={"type": "array", "items": {"type": "string"}},
)

phase("Review")
reviews = await parallel(files, lambda f: agent(
    f"Review {f} for misuse of Bar(). Reply in 3 bullets or 'OK'.",
    schema={"type": "string"},
    role=f"Review {f}",
))
```

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **共享资源拆不动时不要用 `/swarm`**：如果任务卡在单一主线程、单一 MCP 连接或同一份锁文件（lockfile），开再多工蜂也会在入口堵死。
- **配额消耗**：`/swarm` 和 `/teamwork` 会为每个工蜂启动独立 Agent，配额消耗远快于单窗口 1-on-1；小修复与单 bug 不要开 `/teamwork`。
- **脚本审批**：`/run-workflow` 默认需要人工批准生成的 Python 脚本（Turbo 预设除外），首次运行会解包 Antigravity 自带 Python。

## 验证方式（Verification）
- 启动 `/swarm` 前检查各工蜂分配的目标文件路径无重叠，且明确包含至少 1 个只读 Verifier。
- 启动 `/run-workflow` 时检查每个 `agent()` 调用是否都提供了清晰的 `schema` 约束和完整上下文（因为工蜂互相不可见）。

## 参考来源（References）
- 原帖作者 `@zg0820`：https://x.com/zg0820/status/2121817663274201104
