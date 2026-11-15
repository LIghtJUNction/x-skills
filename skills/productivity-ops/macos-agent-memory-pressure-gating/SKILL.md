---
name: macos-agent-memory-pressure-gating
description: Diagnose and gate heavy build or test jobs on shared macOS hosts running many concurrent coding agents using kernel VM pressure levels instead of free-memory percentages or per-process RSS.
category: productivity-ops
quality_score: 93
source_urls:
  - https://x.com/NatureBlueee/status/2121732484870160495
authors:
  - "@NatureBlueee"
date_collected: 2026-11-15
---

# macOS 并发编码 Agent 内存压力诊断与任务门控（heavy-run）

## 适用场景（When to Use）
- 在内存有限的 macOS 开发机（如 24 GB Mac）上同时运行多个后台编码 Agent（例如 20–40+ 个 Claude Code 进程）时，需要诊断系统卡顿或冻结原因。
- 多个 Agent 会并发触发 `npm run build`、Python 多进程池或渲染等高内存任务，需要防止多个重任务同时启动导致整机冻死。

## 核心原理 / 背景（Core Concept）
基于在一台 24 GB Mac 上连续多天每分钟采样（11,732 分钟记录，其中 1,081 分钟处于 `warning`，占 9.2%）的实测复盘，关于并发 Agent 机器上的内存压力有三个反直觉结论：

1. **进程总 RSS 在高压时反而显得更低**：在 `warning` 分钟内，Claude Code 进程的内存中位数为 6.0 GB，低于正常分钟的 6.6 GB。原因在于内存紧张时 macOS 会压缩非活跃内存页（`warning` 分钟压缩内存中位数达 8.4 GB，正常分钟为 5.3 GB），导致单个进程的常驻内存读数缩小。因此**不能用进程总 RSS 作为是否启动重任务的信号**。
2. **可用内存百分比（Free %）同样不可靠**：在剩余内存为 45%–49% 的 1,266 分钟里，有 572 分钟处于 `warning` 状态（约 45%），Agent 无法仅凭“还有 47% 空闲内存”做安全判断。
3. **进程数量与系统内存压力高度相关**：一个后台 Agent 至少对应 2 个 Claude Code 进程（主进程 + 仅占数十 MB 的终端宿主）。按分钟统计 20 个以上进程时的 `warning` 占比：
   - 20–29 个进程：3,954 分钟中仅 **0.5%** 为 `warning`
   - 30–39 个进程：6,802 分钟中 **8.0%** 为 `warning`
   - 40 个以上进程：962 分钟中 **54.1%** 为 `warning`（剔除 11 月 1 日连续近 4 小时处于 warning 的极端单日后，其余 382 分钟中仍有 **21.5%** 为 `warning`）

因此，正确的做法是**以系统报告的 VM 压力等级为准**，并用全局队列锁串行化重任务，而不是让每个 Agent 自行估算或分配静态内存配额。

## 实操步骤（Step-by-Step）

### 1. 开启每分钟内存与进程遥测日志
在多 Agent 共享的 macOS 机器上，每分钟记录一行监控数据：
- 系统 VM 压力等级（`1` = normal，`2` = warning，`4` = critical）：
  ```bash
  sysctl -n kern.memorystatus_vm_pressure_level
  ```
- 空闲内存百分比、压缩内存（compressed memory）、Swap 使用量
- Claude Code 进程数量及总内存占用
- 内存占用前 15 的进程（当压力达到 `warning` 或以上时，额外保存前 30 个进程及其完整命令行）

建议将日志保留周期设长于 8 天，避免回顾历史高压时段时丢失进程数上下文。连续记录三天后，核对 `warning` 时段是跟随进程总内存还是跟随进程数量。

### 2. 使用 `heavy-run` 包装器串行门控重任务
对构建、测试池等高内存命令加上包装器（例如 `heavy-run npm run build`），实现以下门控逻辑：
1. **全局单并发锁目录**：整台机器同一时间只允许一个重任务运行（使用锁目录 `lockdir`）。如果持有锁的进程已经退出，队列中的下一个任务负责清理陈旧锁。
2. **仅在系统压力正常时放行**：核心判断语句为：
   ```bash
   [ "$(sysctl -n kern.memorystatus_vm_pressure_level)" = 1 ] && mkdir lockdir
   ```
3. **轮询退避与超时退出**：若当前不满足条件，每 15 秒重试一次，最多等待 30 分钟；超时仍未获得锁则以退出码 `75` 退出。
4. **降低调度优先级与后台执行**：任务实际执行时使用 `nice -n 10` 降低优先级；由于排队等待可能超过 Agent 工具默认的 2 分钟超时，应在后台运行。

### 3. 超大任务的机器级分流
对于预期需要 8 GB 及以上内存的任务（如大型构建或大规模渲染），不建议在本地共享机排队等待，直接路由到另一台机器执行。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **仅在启动前检查，不监控运行中状态**：`heavy-run` 只在任务启动前检查一次压力等级，任务开始后不再拦截。
- **无法限制并发进程总数**：`heavy-run` 不能限制同时常驻的 Agent 或进程数量。若机器上常驻 42–47 个轻量级 Agent 进程（单进程平均仅 ~170 MB），即使没有重任务在跑，系统仍可能连续数小时处于 `warning`。
- **持续 `warning` 时的饥饿问题**：由于门控严格要求压力等级为 `1`（normal），当机器长期停留在等级 `2`（warning）时，重任务会在等待 30 分钟后以退出码 `75` 空手退出，需要上层具备重试或异地调度策略。
- **并非所有死机/重启都由内存引起**：作者在一次事故前最后一条记录显示压力正常且有 60% 空闲内存，两分钟后机器仍发生重启。

## 验证方式（Verification）
1. 在终端运行 `sysctl -n kern.memorystatus_vm_pressure_level`，确认正常空闲状态下返回 `1`。
2. 连续 3 天收集每分钟遥测日志，对比 `warning` 分钟与正常分钟的进程数分布、压缩内存变化及 `free %`。
3. 模拟并发触发两次 `heavy-run <command>`，验证第二个任务会进入 15 秒轮询等待，且在压力非 `1` 时不会抢占启动，超过 30 分钟返回退出码 `75`。

## 参考来源（References）
- [@NatureBlueee 原帖](https://x.com/NatureBlueee/status/2121732484870160495)
