---
name: content-addressed-merge-queue-git-notes
description: Eliminate parallel agent merge drift on main by replacing snapshot-and-promote with a tip-owning merge queue, content-addressed check caching, git notes verification, bypass detection, and server-side release validation.
category: productivity-ops
quality_score: 86
source_urls:
  - https://x.com/_PankajBora/status/2121626100535369997
authors:
  - "@_PankajBora"
date_collected: 2026-11-15
---

# 内容寻址合并队列与 Git Notes：消除并行 Agent 合并漂移

## 适用场景（When to Use）
- 多个开发工程师或 Coding Agent 并行提交 PR，出现“每个分支 CI 全绿，但合并后 `main` 变红”的合并漂移（Merge Drift）问题。
- 曾尝试“全量合入 `main` + 夜间快照门禁提升 `stable` 分支（snapshot-and-promote）”模式，但发现漂移发现过晚，且单个无关变更失败会阻塞整批发布。
- 需要在不重跑完整 CI 的前提下实现已验证提交的秒级安全回滚，并防止绕过队列直接推送到 `main` 的提交进入发布流程。

## 核心原理 / 背景（Core Concept）
当多个分支并行开发并合并时，分支测试针对的是旧的 `main` tip，而实际合入的是另一个已被其他分支推进的 `main` tip，最终落在 `main` 上的代码组合从未被完整测试过。

**核心原则：漂移不是靠“多测”解决的，而是靠“测对提交”解决的（Drift isn't solved by testing more. It's solved by testing the right commit.）。**

与其维护 `main` + `stable` 双分支并做回溯合并（back-merge），不如让合并队列直接接管 `main` 的 tip：
1. **队列拥有 `main` tip**：对候选变更与当前 `main` tip 计算合并结果 `merge(candidates, tip)` 并直接测试该合并提交；通过后落地的**正是刚测过的那个提交**。
2. **批处理与二分定位**：若一批候选合并测试失败，队列自动拆分批次（bisect/split）直到定位出问题提交，其余无辜变更照常合入。
3. **内容寻址检查缓存（Content-Addressed Check Cache）**：每项检查的结果以“它所读取的全部输入”的哈希为键（包括输入文件、lockfile、工具版本与测试夹具 fixture 版本）。哈希一致则直接复用通过结果，哈希变化则重跑。
4. **Git Notes 审计记录**：每个合入的提交都附带一条 `git note`，记录其 tree 以及每项检查的哈希与结果。回滚只需切回上一个带有完整通过记录的提交，无需等待新一轮 CI。

## 实操步骤（Step-by-Step）

1. **用 Tip 独占式合并队列替代 Snapshot-and-Promote**
   - 取消 `stable` 分支与夜间快照晋级流程，避免单点失败阻塞整批变更及复杂的 back-merge。
   - 配置合并队列独占 `main` 的写入权：每次取出一批候选 PR，在临时工作区生成 `merge(candidates, current_main_tip)`。
   - 仅当该精确合并提交通过所有门禁检查后，才将 `main` 快进/推进到该提交。
   - 若批次失败，按二分法拆分子批次重测，隔离出导致冲突或回归的提交，放行其余通过的提交。

2. **实现基于输入哈希的检查复用**
   - 为每项 CI 检查定义精确的输入边界，计算内容哈希：
     - 源码输入文件（input files）
     - 依赖锁文件（lockfile）
     - 构建/测试工具版本与测试夹具（tool and fixture versions）
   - 执行检查前先查询该哈希是否已有通过记录：相同哈希直接继承通过状态（carry over），不同哈希才触发实际执行。

3. **为每个合入提交写入 Git Note**
   - 在提交合入 `main` 时，将以下元数据写入该提交关联的 `git note`：
     - 提交对应的 `tree` 标识
     - 各项检查的输入哈希（check hash）与执行结果（pass/fail）
   - 当生产需要回滚时，直接查找上一个带有完整通过 `git note` 的历史提交并回退，无需等待重跑 CI。

4. **配置旁路推送（Bypass）自检保护**
   - 正常情况下所有提交均经队列合入并带有 `git note`；若有人绕过队列直接推送提交到 `main`，该提交将缺失对应的 `git note` 记录。
   - 合并队列在合入任何新批次前，先检查当前 `main` tip 是否存在有效记录；若发现无记录的旁路提交，队列必须先对当前 `main` 独立执行一次完整检查。
   - 若检查失败，将 `main` 标记为破损（broken）状态并暂停后续常规合入，直到修复提交落地。

5. **强制服务端发布验证（Server-Side Release Verification）**
   - 发布系统绝不轻信外部请求体（request payload）中声称的“测试已通过”状态。
   - 发布触发时，由发布服务端自行 `fetch` `main` 仓库，校验目标提交本身，并直接从仓库读取该提交的 `git note`，确认所有必需检查均显示通过后才允许发布。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **输入哈希漏算依赖项**：若内容寻址哈希漏掉了 lockfile、编译器/测试工具版本或测试 fixture 版本，会导致环境或依赖升级后误复用旧的“通过”结果，掩盖真实故障。
- **信任客户端/CI Webhook 传参**：发布门禁若只读取流水线请求参数而非服务端直接从 Git 仓库拉取并校验 `git note`，一旦发生旁路推送或参数伪造就会放行未验证代码。
- **双分支维护成本**：保留 `snapshot-and-promote` 与 `stable` 分支会导致团队在修补与 back-merge 上消耗大量精力，且一旦主干长期积压失败，所有无关 PR 都会被连坐阻塞。

## 验证方式（Verification）
- **漂移消除验证**：并发提交两个各自单独绿灯但存在语义冲突（如接口签名变更与新调用方）的 PR，确认第二个 PR 在队列中与更新后的 `main` tip 合并测试时被拦截，不会导致 `main` 变红。
- **旁路检测验证**：模拟直接向 `main` 推送一个未经过队列（无 `git note`）的提交，确认队列在下次合入前自动触发对 `main` 的独立校验，且发布服务端拒绝发布该无记录提交。
- **快速回滚验证**：检查已合入提交的 `git note` 内容是否包含 tree 与全部检查哈希/结果，确认回滚到上一已知良好提交时无需重跑全量 CI。

## 参考来源（References）
- 原帖作者 `@_PankajBora`：https://x.com/_PankajBora/status/2121626100535369997
