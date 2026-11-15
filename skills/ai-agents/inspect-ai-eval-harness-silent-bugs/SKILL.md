---
name: inspect-ai-eval-harness-silent-bugs
description: 升级 Inspect AI 至 0.3.290 修复静默评测偏差（超时误判、双 BOS token、同名任务冲突、无限重试）并排查日志 API Key 泄漏风险
category: ai-agents
quality_score: 78
source_urls:
  - https://x.com/Khaled865412521/status/2121913952296710541
  - http://github.com/UKGovernmentBEIS/inspect_ai/releases/tag/0.3.290
authors:
  - "@Khaled865412521"
date_collected: 2026-11-15
---

# Inspect AI 0.3.290 评测基座静默 Bug 修复与密钥审计

## 适用场景（When to Use）
- 使用 `inspect-ai` 运行 LLM 评测（Evals）或 Agent 基准测试，需要确保历史与当前评测分数未被评测框架本身的 Bug 静默污染。
- 曾使用较旧版本运行 vLLM / SGLang 后端并将运行日志分享给他人，需要评估凭证泄漏风险。

## 核心原理 / 背景（Core Concept）
基准测试的结果可信度受限于其评测 Harness。Inspect AI 在 `0.3.290` 版本中修复了多个不会直接报错崩溃、但会导致评测分数失真或请求卡死的静默缺陷，同时修复了 vLLM 与 SGLang 服务 API Key 写入日志与启动错误输出的安全问题。

## 实操步骤（Step-by-Step）

1. **升级 Inspect AI 至 0.3.290 或更高版本**：
   ```bash
   pip install -U inspect-ai
   ```
2. **排查并重跑受以下静默 Bug 影响的历史评测**：
   - `math()` 超时误判：此前 `math()` 评测超时会被记录为“回答错误（wrong answers）”，而非“超时（timeouts）”。
   - Hugging Face 提供方双 BOS token：此前针对 Gemma 与 Llama 3 模型会发送两个 BOS token。
   - `eval()` 同名任务冲突：`eval()` 可能执行了以相同名称注册的另一个任务。
   - Anthropic 长请求无限重试：此前在 10 分钟读取超时（10 minute read timeout）触发时可能无限重试。
3. **安全审计与密钥轮换**：
   - `0.3.290` 起，vLLM 和 SGLang 服务的 API Key 不再写入日志或启动错误信息。
   - **若此前分享过旧版本的评测日志或启动报错输出，立即轮换（rotate）对应的 vLLM / SGLang API Key。**
4. **按需启用新增模型支持**：
   - 新增提供方/模型支持：Gemini 4 Carbon 与 Hydrogen、Mistral Large 4、Meta Muse Ember 与 Wonder 1.0；Kimi K3 现已支持 `low` 与 `high` 推理强度（reasoning effort）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **历史分数不可直接横向对比**：若历史基准测试命中了 `math()` 超时、Gemma/Llama 3 双 BOS token 或同名任务覆盖问题，旧分数可能存在系统性偏差，升级后需对受影响评测进行重跑。
- **日志外发前脱敏**：即便框架修复了 vLLM/SGLang Key 的日志写入问题，分享历史日志前仍应排查是否残留敏感环境变量或服务凭证。

## 验证方式（Verification）
- 升级后检查包版本确认 `>= 0.3.290`，并在受影响的评测集（尤其是使用 `math()`、Hugging Face Gemma/Llama 3、同名注册任务或 Anthropic 长上下文请求的任务）上重跑基准测试以核对指标变化。

## 参考来源（References）
- 原帖：[@Khaled865412521](https://x.com/Khaled865412521/status/2121913952296710541)
- 发布说明：[UKGovernmentBEIS/inspect_ai v0.3.290](http://github.com/UKGovernmentBEIS/inspect_ai/releases/tag/0.3.290)
