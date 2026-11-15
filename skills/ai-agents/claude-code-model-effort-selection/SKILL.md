---
name: claude-code-model-effort-selection
description: Choose between Claude Opus 5.5, Fable 5.2, Sonnet 5.5, and Haiku 5.5 in Claude Code using Anthropic's effort-escalation strategy and cost-per-successful-task evaluation.
category: ai-agents
quality_score: 82
source_urls:
  - https://x.com/anti_default_99/status/2121875973281096119
authors:
  - "@anti_default_99"
date_collected: 2026-11-15
---

# Claude Code 模型与 Effort 选型及成本优化指南

## 适用场景（When to Use）
- 在 Claude Code 中选择日常主力模型（Opus 5.5 vs Fable 5.2 vs Sonnet 5.5 vs Haiku 5.5），控制月度账单与响应延迟。
- 需要用自己的真实仓库任务评估升级模型是否真正划算（按「每成功任务成本」而非「单价」衡量）。

## 核心原理 / 背景（Core Concept）
根据 Anthropic 2026 年 11 月的模型选型与迁移指南（Addy Osmani）：
- **日常主力是 Opus 5.5（`claude-opus-5-5`，默认 `medium` effort）**：输入 $4 / 输出 $20（每百万 token），在常规编程（FrontierCode 2.0: 45.5% vs 49.1%）和电脑操作（OSWorld: 87.2% vs 89.3%）上与 Fable 5.2 差距很小，且在人类盲评（AA-Briefcase）中还略高于 Fable 5.2（1800 vs 1785）。
- **Fable 5.2（`claude-fable-5-2`）定位是长程重炮**：输入 $8 / 输出 $40（fast mode $16/$80），单价是 Opus 的两倍且 token 消耗更猛（按任务算与 Fable 5.1 大致持平）。它在长程开放式任务（如 FrontierSWE v2: 69.9% vs 62.3%、多小时多 subagent 编排、跨语言大型迁移）上优势明显；且当任务需要把 Opus 5.5 推到 `max` effort 时，直接用 Fable 5.2 `high` 往往得分相当但总成本只有约一半。
- **真正该对比的指标是「每成功任务成本」**：不要只看每次请求或每百万 token 单价；如果 Opus 修 3 轮才能过而 Fable 1 轮过，总账单可能反转。

## 实操步骤（Step-by-Step）

### 1. 遵循「低开高走」的失败升级路径
不要一上来就全局切到 Fable 5.2，按固定顺序升级：
1. 让当前模型先自查并运行验证（测试/类型检查）。
2. 检查并上调一档 `effort`（使用 `/effort status` 查看当前档位）：Anthropic 实测表明，所有任务先用 `low` 跑、仅对失败任务用 `high` 重跑，通过率约 **97%**，每任务成本约 **$0.17**；而全部直接跑 `high` 通过率为 **95.3%**，每任务成本约 **$0.29**。
3. 当 Opus 5.5 开到 `high` 仍无法解决时，再切换到 Fable 5.2。

### 2. 为 Subagent 强制降级模型
搜索文件、读日志、做摘要等子代理任务无需 Opus 或 Fable，在 subagent frontmatter 中显式指定或通过环境变量降级：
```yaml
model: haiku # 或 model: sonnet
```
或设置环境变量：
```bash
export CLAUDE_CODE_SUBAGENT_MODEL=haiku
```
（Haiku 5.5 起步价 $0.10/$0.50，Sonnet 5.5 为 $2/$10，可大幅压缩子代理开销。）

### 3. 升级与本地 30 分钟 A/B 实测法
1. 确保 Claude Code >= v2.1.321：运行 `claude update`，并用 `/model` 确认切换（已打开的旧会话不会自动切换模型，需重启会话）。
2. 选取 1 个真实任务（如：带鉴权与分页的 REST 接口 + 测试、500+ 行模块重构、或真实 bug 复现修复）。
3. 固定工作流：Plan Mode（`Shift+Tab`）定方案 → `spec → todo → code`，用 `CLAUDE.md` 固化项目上下文。
4. 依次跑通对照组：`Opus 5.5 medium` → `Opus 5.5 high` → `Fable 5.2 medium` → `Fable 5.2 high`，记录：一次通过率、墙钟时间、输入/输出/思考 token 与每成功任务总成本。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **零数据留存账号报错**：Fable 5.2 强制要求 30 天数据留存，零留存（zero data retention）的企业账号直接调用会报错，这类账号应继续使用 Opus 5.5。
- **强制 Prefix Check**：Fable 5.2 对所有账号强制前缀校验，在带有 thinking block 的历史消息中修改 system prompt 或前文历史会导致请求失败。
- **API 限速更低**：Fable 5.2 的 API 并发限速低于 Opus，高并发场景会更早撞墙。

## 验证方式（Verification）
- 在 Claude Code 中执行 `/model` 与 `/effort status`，确认主模型与 effort 档位符合当前任务复杂度。
- 统计至少 3 个真实任务的「每成功任务总费用」与返工轮次，验证默认使用 Opus 5.5 + 按需升级的净收益。

## 参考来源（References）
- 原帖作者 `@anti_default_99`：https://x.com/anti_default_99/status/2121875973281096119
