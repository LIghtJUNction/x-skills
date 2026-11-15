---
name: alibaba-open-code-review
description: Run deterministic file selection and rule matching paired with LLM code review using Alibaba's open-code-review CLI and agent delegation mode.
category: coding-tools
quality_score: 77
source_urls:
  - https://x.com/Khaled865412521/status/2121690451530875361
authors:
  - "@Khaled865412521"
date_collected: 2026-11-15
---

# Open Code Review：确定性选文 + LLM 审查的混合代码审查 CLI

## 适用场景（When to Use）
- 现有的编码代理在做代码审查时经常漏掉变更文件、上下文关联断裂，或把审查意见标错行号。
- 希望在不额外申请 API Key 的前提下，直接复用 Claude Code、Codex、Cursor、Kimi Code 或 OpenCode 当前会话的模型来完成低 Token 消耗的分支审查。

## 核心原理 / 背景（Core Concept）
`alibaba/open-code-review`（Apache-2.0）将“确定性工程逻辑”与“LLM 语义审查”拆开：
- **确定性代码负责**：筛选变更文件、将关联文件打包、匹配规则、精确定位评论行号。
- **LLM Agent 仅负责**：阅读打包后的上下文并执行实际代码审查与按需拉取补充上下文。

根据官方自测基准（同模型对比 Claude Code）：精度更高，且 Token 消耗约为 Claude Code 的 **1/9**，但代价是召回率（Recall）较低。

## 实操步骤（Step-by-Step）
1. 确保本地 **Git 版本 >= 2.41**。
2. 全局安装 CLI：
   ```bash
   npm install -g @alibaba-group/open-code-review
   ```
3. 配置模型提供方：
   ```bash
   ocr config provider
   ```
   （若使用 Claude Code、Codex、Cursor、Kimi Code 或 OpenCode 插件的 Delegation 模式，可直接委托现有代理的模型执行审查，无需额外 API Key。）
4. 针对目标分支执行审查：
   ```bash
   ocr review --from main --to your-branch
   ```

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **Git 版本硬性要求**：必须使用 Git 2.41 及以上版本，旧版本 Git 会导致文件筛选或 diff 定位异常。
- **精度与召回率权衡（Trade-off）**：官方基准显示该方案精度更高、Token 成本显著更低（约 1/9），但召回率较低，不适合作为唯一的安全/缺陷兜底防线。

## 验证方式（Verification）
- 运行 `git --version` 确认 >= 2.41。
- 在测试分支运行 `ocr review --from main --to your-branch`，检查输出评论是否准确绑定到目标文件的正确行号，且无漏文件现象。

## 参考来源（References）
- 原帖：[@Khaled865412521](https://x.com/Khaled865412521/status/2121690451530875361)
- GitHub 仓库：[alibaba/open-code-review](http://github.com/alibaba/open-code-review)
