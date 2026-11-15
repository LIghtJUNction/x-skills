---
name: claude-security-multi-agent-scanner
description: Use Anthropic's claude-security plugin to run multi-agent vulnerability discovery, adversarial verification, and isolated scratch-repo patch generation.
category: security
quality_score: 80
source_urls:
  - https://x.com/0xgloob/status/2121699344189374688
  - https://code.claude.com/docs/en/claude-security
authors:
  - "@0xgloob"
date_collected: 2026-11-15
---

# Claude Security Multi-Agent Scanner & Patch Verifier

## 适用场景（When to Use）
- 需要对代码库或 PR 分支进行深度语义安全审计，并希望减少传统静态分析或单次 LLM 扫描带来的大量误报。
- 希望在隔离环境中生成经过测试验证的最小化安全补丁，而不是直接修改当前工作区。

## 核心原理 / 背景（Core Concept）
`claude-security` 是 Anthropic 官方提供的 Claude Code 安全插件，核心设计是**对抗式多阶段验证（Find → Try to disprove → Patch → Try to disprove again）**：
1. **架构测绘与威胁建模**：先由 Agent 基于源码构建架构图与威胁模型。
2. **漏洞挖掘**：多个 Agent 基于威胁模型分头寻找潜在漏洞。
3. **独立复核降噪**：每条发现必须经过独立的 Verifier Agent 尝试证伪，无法站住脚的发现不会进入报告。
4. **隔离补丁与三项担保**：补丁仅在仓库的临时副本（scratch copy）中起草，绝不直接改动当前 checkout；随后由独立 Agent 运行测试并审查 diff，仅当同时满足「修复目标漏洞」「未引入新漏洞」「未改动无关逻辑」三项条件时才输出补丁，否则只输出原因说明。

## 实操步骤（Step-by-Step）

### 1. 安装并运行插件
在 Claude Code 会话中执行：
```text
/plugin install claude-security@claude-plugins-official
/claude-security
```

### 2. 使用结构化提示词执行分级扫描与补丁验证
```text
Run a security pass on this repo:
1. /claude-security scan my API layer at high
2. For every critical and high finding, explain the exploit in one paragraph I could show my team
3. Suggest patches for those, and tell me which ones were reviewed without a test run
4. Then scan my branch before I open the PR, and compare it with the full scan
```

### 3. 查看报告与应用补丁
- 扫描结果保存在带时间戳的目录中，包含：影响面（impact）、利用场景（exploit scenario）、严重程度（severity）、置信度（confidence），以及带 CWE 标签的 SARIF 文件（可直接接入 GitHub Code Scanning）。
- 补丁不会自动应用，需人工逐条执行 `git apply` 并提交独立 PR（one patch, one `git apply`, one PR）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **结果非确定性**：同一份代码连续运行两次可能发现不同问题，建议关键路径多跑一次或提高扫描档位（`at high`）。
- **只扫描已提交代码**：变更扫描（change scan）只读取已提交的 Git 状态，运行前务必先 `git commit` 或 `git stash`，否则扫描的是旧状态。
- **计费与会话驻留**：扫描消耗当前会话的模型额度，长扫描需要保持 Claude Code 会话处于打开状态。
- **不能替代 SAST/SCA**：它的定位类似人类安全研究员的推理，不能替代传统静态分析（SAST）或依赖漏洞扫描器。

## 验证方式（Verification）
- 检查时间戳报告目录中是否生成完整的 Markdown 报告与带 CWE 标签的 `.sarif` 文件。
- 对每个生成的补丁，确认输出中明确标注是否经过了完整测试运行，并在本地 `git apply` 后运行项目测试套件验证回归。

## 参考来源（References）
- 原帖作者 `@0xgloob`：https://x.com/0xgloob/status/2121699344189374688
- 官方文档：https://code.claude.com/docs/en/claude-security
