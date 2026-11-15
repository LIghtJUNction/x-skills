---
name: github-agentic-workflows-safe-outputs
description: Run AI PR review workflows in GitHub Actions using github/gh-aw with Markdown-defined tasks, read-only repo access, and Safe Outputs permission isolation.
category: productivity-ops
quality_score: 77
source_urls:
  - https://x.com/HimanshuRawal05/status/2121835524507988012
authors:
  - "@HimanshuRawal05"
date_collected: 2026-11-15
---

# GitHub Agentic Workflows（gh-aw）只读审查与 Safe Outputs 权限隔离

## 适用场景（When to Use）
- 希望在 GitHub PR 打开或更新时，自动调用 Codex、Claude 或 Gemini 检查缺失测试、高风险变更与文档漂移（documentation drift）。
- 要求严格遵循最小权限原则：不给 Coding Agent 仓库直接写权限，同时又能将审查结果安全发布为 PR Review 或 Comment。

## 核心原理 / 背景（Core Concept）
GitHub Agentic Workflows（`github/gh-aw`）允许开发者用 Markdown 定义 AI 驱动的仓库任务，并通过 GitHub Actions 执行。其核心价值在于**将“Agent 的调查分析权限”与“向仓库发布结果的写权限”物理拆离**：
1. Agent 以受限的**只读权限**读取代码、Issue 和 PR，分析变更并起草审查意见。
2. 一个独立的 **Safe Outputs** 进程在发布 PR Review 或评论之前，先校验 Agent 请求执行的 GitHub 操作是否合规。
3. 工作流指令、权限边界与触发器全部以文件形式保存在仓库中，可通过 Git 进行审计与 Code Review。

## 实操步骤（Step-by-Step）
1. **安装 GitHub CLI 扩展并初始化**：
   ```bash
   gh extension install github/gh-aw
   gh aw init
   ```
2. **生成 Agentic Workflow 定义**：
   让 Coding Agent 生成对应工作流（可指定 Codex、Claude 或 Gemini 作为引擎）：
   > Create a GitHub Agentic Workflow that reviews every new PR for missing tests, risky changes and documentation drift. Use Codex as the engine, read-only repository access, and Safe Outputs to publish review findings.
3. **人工审查生成的文件**：
   - 仔细检查生成的 `.github/workflows/*.md` 指令文件。
   - 检查编译生成的 `.lock.yml` 工作流文件，确认触发器、只读权限声明与 Safe Outputs 配置符合预期。
4. **配置密钥并在测试仓库先行验证**：
   - 将所需的模型 API 凭据（如 Codex API credentials）配置为 GitHub Actions Secret。
   - **先在一次性测试仓库（throwaway repository）提交并推送两个文件**，触发 PR 验证触发器、权限隔离与 Safe Outputs 行为正常后，再接入正式项目。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **不要直接在生产主仓库试跑**：权限与触发器配置错误可能导致意外评论风暴或权限过宽，务必先在 throwaway 仓库验证 `.md` 与 `.lock.yml`。
- **AI 审查并非万无一失**：Safe Outputs 解决的是“不给多余写权限”的安全边界问题，而非保证 AI 审查结论 100% 准确，仍需人类对高风险变更把关。

## 验证方式（Verification）
- 在测试仓库创建或更新一个故意缺少测试或存在文档不一致的 PR。
- 在 GitHub Actions 运行日志中确认 Agent 步骤以只读仓库权限运行，且审查评论由 Safe Outputs 校验后成功发布到 PR 上。

## 参考来源（References）
- 原帖：[@HimanshuRawal05](https://x.com/HimanshuRawal05/status/2121835524507988012)
