---
name: multi-agent-planner-coder-reviewer-pipeline
description: 基于单一轻量模型（Mistral Small / mistral-small-latest）+ LangChain + Streamlit 的 4 阶段“计划→初稿→独立盲审→修正”多角色编码流水线实战模式与本地部署指南。
category: ai-agents
quality_score: 81
source_urls:
  - https://x.com/_moto___/status/2121804812274852227
authors:
  - "@_moto___"
date_collected: 2026-11-15
---

# 单模型 4 阶段“计划→初稿→盲审→修正”编码流水线实战

## 适用场景（When to Use）
- 希望在不使用昂贵旗舰模型的情况下，通过工程化的角色分工与低随机性（`temperature=0.1`）提升轻量模型（如 Mistral Small）生成 Python 代码的质量与规范性。
- 需要直观对比初稿代码与审查修正后代码的差异，或学习如何用不同系统提示词编排多阶段 Coding Agent。

## 核心原理 / 背景（Core Concept）
所谓的“3 个智能体（Planner / Coder / Reviewer）”本质上是**对同一个 LLM 传入不同的 System Prompt 连续调用 4 次**，其质量提升来自与人类研发团队一致的职责隔离：
1. **Plan（计划役）**：只做步骤拆解、函数签名与异常边界规划，不写代码。
2. **Draft（实现役初稿）**：严格按计划编写带类型注解（type hints）与 docstring 的 Python 代码。
3. **Blind Review（独立审查役）**：**刻意不向 Reviewer 传入 Planner 的计划，只传入初稿代码**，避免审查者被原计划先入为主地“带偏”，从而客观从 Bug、异常边界、PEP 8、性能、安全性 5 个维度指出“哪里错、为什么、怎么改”。
4. **Refine（实现役终稿）**：汇总计划 + 初稿 + 审查意见三方上下文，定向完成最终修正。

## 实操步骤（Step-by-Step）
1. **准备环境（需 Python 3.9+ 及 Mistral API Key）**：
   ```bash
   git clone <Hands-On-AI-Engineering 仓库>
   cd Hands-On-AI-Engineering/ai_agents/multi_agent_coding_assistant
   python -m venv .venv
   source .venv/bin/activate  # Windows 使用 .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **配置密钥**：
   ```bash
   cp .env.example .env
   # 在 .env 中填入 MISTRAL_API_KEY=你的密钥（也可启动后直接在界面输入）
   ```
3. **启动 Streamlit 界面并运行流水线**：
   ```bash
   streamlit run <app入口文件>
   ```
   打开 `http://localhost:8501`，输入需求（例如“编写接收数值列表并返回均值、中位数、标准差的 Python 函数”），点击 `Run Pipeline`。
4. **按需定制角色提示词**：
   - 修改项目中的 4 份 System Prompt，即可快速替换审查维度（例如将 Reviewer 改为“安全专项代码审计员”）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **单次请求消耗 4 倍 API 调用**：每次 `Run Pipeline` 会触发 4 次 LLM 调用，需留意配额与延迟。
- **README 与实际模型标识差异**：文档可能标注为 `Mistral Small 4`，但代码实际指定的是 `mistral-small-latest`，当官方更新别名指向时底层模型行为会随之变化。
- **仅单轮审查（Single-Pass Review）**：当前流程在终稿修正后没有二次复审闭环，复杂任务仍需人工或额外循环兜底。

## 验证方式（Verification）
- 在 Streamlit 页面展开 4 个阶段的输出面板，对比“初稿”与“最终版”是否已完整吸收 Reviewer 指出的 Bug、异常边界与 PEP 8 改进项。

## 参考来源（References）
- 实战解析帖：[@_moto___](https://x.com/_moto___/status/2121804812274852227)（基于开源项目 `Hands-On-AI-Engineering/ai_agents/multi_agent_coding_assistant`）
