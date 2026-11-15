---
name: prompting-claude-fable-52-agents
description: Adapt system prompts, effort levels, subagent tool descriptions, and refusal handling for Claude Fable 5.2 agents based on Anthropic's official prompting guide.
category: ai-agents
quality_score: 84
source_urls:
  - https://x.com/swordBluesy/status/2121925958185730437
authors:
  - "@swordBluesy"
date_collected: 2026-11-15
---

# Claude Fable 5.2 智能体提示词与参数调优指南

## 适用场景（When to Use）
- 将旧版模型（如早期 Claude/Opus）的 Agent 系统提示词迁移到 **Claude Fable 5.2** 时，出现过度保守、中途停工、子代理泛滥、长调用链沉默或 400 报错等问题。
- 需要依据 Anthropic 官方《Prompting Claude Fable 5.2》（2026 年 11 月）优化长程编码 Agent 的完成率与 token 成本。

## 核心原理 / 背景（Core Concept）
Fable 5.2 对指令极度听话（甚至“过于当真”）：从旧模型沿用下来的强硬约束（如“never retry”、“别想直接答”、大额 token 预算提示、僵硬字数限制）反而会拖累新模型表现。核心转变是从「用规则管住弱模型」转向「**调对 effort 档位 + 说清代码归属与边界**」。

Anthropic 官方实测关键结论：
- 在系统提示词中加入「做完再停 + 诊断非致命错误后重试」的指引，可使长任务**未完成就提前结束的会话减少约一半**（输出 token 约增 30%）。
- 加入「你是这个代码库的所有者和长期维护者，设计由你决定」，可使模型**主动合并重复代码的比例从 <10% 提升到约 75%**（代价是输出 token 约增 70%–80%，且可能顺手修改未要求的部分）。
- 在 `high` 档下把子代理的成本与适用边界写进工具描述，可使**子代理派生数量约减半**。

## 实操步骤（Step-by-Step）

### 1. 用 `effort` 档位替代「别思考」提示词
- 先用 API 默认的 `high`，再实测对比 `medium` 与 `xhigh`（不要直接照搬旧模型档位）：
  - `low`：快速来回、边界清晰的任务、大批量小活
  - `medium`：边聊边写代码、日常知识工作
  - `high`：高难度编程、研究、长时间无人值守（注意：`high` 以上连“你好”都会先思考）
  - `xhigh`：仅用于实测确认有提升的最难任务；`max`：用于测上限
- 简单请求直接切低 `effort`，**删掉“别想了直接答”**类旧提示词。

### 2. 防止长任务提前收工，并给出明确批准
- 在系统提示词中明确要求：**用户要求的活未做完不要停**；遇到报错、超时、文件被锁、工具失败先诊断，非真阻碍则重试或换工具；仅对明确标记不可碰的文件、故意未授权限和安全护栏绕开并如实说明。
- 人工批准下一步时**不要只回复“继续”**（容易让模型卡住），要写清具体动作，例如：`是，在测试库上跑迁移`。

### 3. 按需声明代码归属权（Ownership）
- 希望模型主动重构、合并重复代码时，写入：`你是这个代码库的所有者和长期维护者，它的设计由你决定。`
- 如果代码属于用户且只希望做最小改动，**不要写这句**（否则可能额外增改测试、文档甚至现有功能行为，且收尾总结常漏报小改动，需人工审查 diff）。

### 4. 解决长串工具调用时的「装哑巴」问题
- 在客户端检查 `thinking.display`：该字段默认是 `omitted`，只渲染文本块的界面会显得完全静默。
- 三种改善方式（任选其一或组合）：
  1. 要求开头一句话说明计划、中途简短更新、结尾给一份可单独看懂的小结（输出约增 20%）。
  2. 系统提示词加入：`每调用几次工具，用一行话告诉用户进展`。
  3. 宿主程序统计连续无文本输出的步数，超阈值后追加提醒：`用户好一阵没听到你的消息了，用几个字说说在做什么，然后继续`（官方测试最长沉默约减半）。

### 5. 管住子代理与清理旧提示词
- 检查 subagent 默认模型，并在子代理工具描述中写清：**每个子代理增加多少成本、何时值得派、如何下任务**。
- 清理记忆/指令文件中的旧规则：删掉 `never retry`、固定强制派子代理、给模型看的冗余 token 预算、“把上个答案当作已完成”、字数硬限制；把 `never 删文件` 改为 `删文件前请先征求批准`；明确列出无需审批的例行步骤（原例中“给对话外的人发消息需批准”导致无人审批模拟中约一半日常请求被扣住）。
- 若需对外输出报告，要求把重点放在最前几句、不用自编缩写、使用短句。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **严禁在对话中途修改前文**：以下所有系统提示词与工具调整**只在新对话中生效**。在包含 thinking block 的请求中途修改 `system`、`tools` 或历史消息，API 会直接返回 `400` 错误。
- **拒绝响应（Refusal）排查**：当 `stop_reason` 为 `refusal` 时，类别包括 `cyber`、`bio`、`frontier_llm`、`reasoning_extraction`、`general_harms`。**切勿在提示词中要求模型把推理过程写出来**（会触发 `reasoning_extraction` 拒绝），需要看推理摘要请将 `thinking.display` 设为 `summarized`。
- **高风险操作保留硬确认**：清理过时谨慎规则的同时，不可逆与高风险操作仍必须在流程层保留人工确认。

## 验证方式（Verification）
- 在新会话中测试修改后的系统提示词与 `effort` 配置，确认无 `400` 前缀校验错误或 `reasoning_extraction` 拒绝。
- 对比调整前后的长任务完整度（是否中途询问“要我继续吗”）、子代理调用次数以及 `git diff` 范围。

## 参考来源（References）
- 原帖编译 `@swordBluesy`（S1哥 编译自 Anthropic 官方《Prompting Claude Fable 5.2》）：https://x.com/swordBluesy/status/2121925958185730437
