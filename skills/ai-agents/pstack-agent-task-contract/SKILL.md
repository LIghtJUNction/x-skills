---
name: pstack-agent-task-contract
description: 基于 Lauren Tan 开源 pstack 工具包的 Agent 任务契约与按需技能调度规范，通过显式绑定作用域、基线固定、证据记录与修复循环防止 Agent 越界修改与虚假验收。
category: ai-agents
quality_score: 78
source_urls:
  - https://x.com/0xChonsy/status/2121730042099306942
  - http://doctor.build
authors:
  - "@0xChonsy"
date_collected: 2026-11-15
---

# pstack Agent 任务契约与按需技能调度规范

## 适用场景（When to Use）
- 为主编程 Agent（Main Agent）设计系统提示词或编排框架，使其根据具体任务按需选择技能，而不是一次性加载全部技能导致上下文膨胀或误操作。
- 需要严格约束自主编码 Agent 的修改边界、验证证据与回滚路径，避免 Agent 仅凭“看起来合理”的猜测就宣称问题已修复。

## 核心原理 / 背景（Core Concept）
`pstack`（由 SpaceXAI 工程师 Lauren Tan 开源）将 Agent 的一次任务执行拆解为 10 个强约束阶段，核心思想是：**先绑定契约与基线（`[task.contract]` / `[baseline.capture]`），按需路由子技能（`[skill.dispatch]`），用与交付形态匹配的真实检查收口（`[proof.match]` / `[evidence.record]`），并把重复犯错固化为工程护栏（`[recurrence.control]`）**。

## 实操步骤（Step-by-Step）

### 1. 任务契约与基线固定（`[task.contract]`）
在执行任何修改前，显式绑定任务边界与基线状态：
- `BIND repo := [REPO]`、`BIND task := [TASK]`、`BIND success := [OBSERVABLE_SUCCESS]`
- `BIND scope := [PERMITTED_PATHS_AND_ACTIONS]`、`BIND access := [APPROVED_TOOLS_AND_PERMISSIONS]`
- `BIND stop_when := [LIMIT_OR_BLOCKER]`
- `PIN baseline.commit` 与 `PIN baseline.worktree_diff`，保留无关改动并始终保留回滚路径。

### 2. 按需技能调度（`[skill.dispatch]`）
禁止无差别调用所有可用技能（`- DISPATCH every available skill`），改为先读取仓库指令、检查任务与缺失上下文，再按问题类型路由：
- 梳理当前机制、调用链与数据流 → `/how`
- 追溯现有设计的历史依据 → `/why`
- 关联实现细节与设计意图 → `/teach`
- 恢复过往调研结论 → `/recall`
- 定义调用方接口、类型与边界 → `/architect`
- 对比同一任务的多种备选方案 → `/arena`
- 分发相互独立的子任务 → `/swarm`
- 用证据质疑当前候选方案 → `/interrogate`

并行实施前必须先定义共享接口、划分文件所有权，并严格区分“已证实原因”与“推断”。

### 3. 解析验证器与复现基线（`[verifier.resolve]` & `[baseline.capture]`）
- 优先复用仓库现有的启动脚本、驱动与检查流程；若缺失验证器则使用 `/create-verification-skill` 补齐。
- 记录精确的 `launch.command`、`launch.cwd`、`launch.ready`，检查实例、已测构建与依赖权限，只清理本次运行产生的资源并保留采集的日志/Trace 证据。
- 拒绝将“听起来合理”的诊断直接当成根因：必须在记录的基线版本上稳定复现问题、保存输入样本或交互步骤，再打上最小内聚补丁，保持原有类型与特性边界。

### 4. 分形态验收与证据留存（`[proof.match]` & `[evidence.record]`）
根据变更类型匹配对应的确定性验证方式：
- **UI**：跑通受影响的用户完整路径
- **CLI**：捕获 `stdout`、`stderr` 与退出码
- **Parser**：处理已保存的 Fixture 并检查输出
- **Storage**：回读已写入的数据
- **Performance**：在受控构建、输入、负载与缓存状态下对比基线与候选 Profile（遵循 `/benchmark-checklist`）

分别运行类型检查、Lint 与回归测试，并为每项检查记录完整证据字段：`requirement`、`tested_commit`、`tested_worktree_diff`、`command_or_action`、`relevant_environment`、`expected_result`、`observed_result`、`exit_code_if_applicable`、`artifact_paths`、`status`（`PASS` / `FAIL` / `NOT_RUN`）及 `blocker_if_any`。

### 5. 修复循环与防复发控制（`[repair.loop]` & `[recurrence.control]`）
- 若检查 `FAIL`，仅在作用域内修复已证实的根因并重跑受影响检查；若代码或环境变化，必须使旧证据失效并重跑。
- 严格校验 `evidence.commit == returned.commit` 与 `evidence.worktree_diff == returned.worktree_diff`。
- 遇到停止条件或前置条件缺失时立即中止（`HALT`），明确报告缺失项、责任人与下一步动作。
- 通过 `/reflect` 与 `/correct` 固化防复发机制，优先级依次为：**架构或数据结构约束 → 类型/Lint/CI → 行为回归测试 → 书面规范**，避免反复口头提醒却不改门禁。

### 6. 输出与并行闸门（`[review.output]` & `[autonomy.gate]`）
- 最终返回必须包含：`revision`、`change`、`checks`、`artifacts`、`unresolved` 与 `next_action`，且所有必需检查均需在最终返回的代码状态上通过。
- 在开启并行工作前，必须先具备可重复的本地验证手段、显式权限隔离、决策日志与升级条件。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **证据漂移**：Agent 在跑完测试后又顺手改了代码，导致返回代码的 `commit`/`worktree_diff` 与验证证据不一致，必须用 `evidence.commit == returned.commit` 硬性拦截。
- **只靠提示词约束复发**：重复在 Review 中口头警告同一类问题效果极差，应按“架构/类型/Lint/测试/文档”的优先级将经验下沉为自动化检查。
- **依赖特定工具链命令**：Prompt 中的 `/poteto-mode`、`/create-verification-skill` 等斜杠命令与 `doctor.build` 需配合 `pstack` 工具链或其等效本地技能定义使用。

## 验证方式（Verification）
- 检查 Agent 输出的最终报告是否包含完整的 `revision`、`checks`（含 `PASS`/`FAIL`/`NOT_RUN` 状态与退出码）及 `artifacts` 路径。
- 确认所有修改均落在 `BIND scope` 允许的路径内，且 `evidence.worktree_diff` 与最终工作区 diff 完全一致。

## 参考来源（References）
- 原帖：[0xChonsy on X](https://x.com/0xChonsy/status/2121730042099306942)
- 关联链接：[doctor.build](http://doctor.build)
