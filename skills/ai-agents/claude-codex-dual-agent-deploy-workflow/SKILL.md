---
name: claude-codex-dual-agent-deploy-workflow
description: Use Claude for implementation, testing, and deployment while pairing Codex for automated PR review and isolated production cleanup execution with human visual sign-off.
category: ai-agents
quality_score: 76
source_urls:
  - https://x.com/RyanYanBuilds/status/2121869821650538505
authors:
  - "@RyanYanBuilds"
date_collected: 2026-11-15
---

# 双智能体（Claude + Codex）开发、审查与安全发布工作流

## 适用场景（When to Use）
- 个人开发者或小团队希望用 AI 承担页面测量、原型开发、编码、测试与部署，同时避免单个 Agent 既当“运动员”又当“裁判员”导致隐蔽 Bug 流入生产环境。
- 需要在生产服务器清理、远程分支删除等高风险操作上建立“双人复核 + 人工确认”的安全护栏。

## 核心原理 / 背景（Core Concept）
将研发与运维职责拆分给两个独立的 AI Agent 和人工审批者：
- **Claude（执行侧）**：负责测量页面、构建原型、编写代码、运行测试、执行部署及生产环境巡检。
- **Codex（审查与受限执行侧）**：自动对每个 PR 进行独立代码审查，并作为执行“生产服务器永久删除”等高风险命令的隔离执行者。
- **人类（决策与视觉验收侧）**：对比前后（before/after）截图，做出最终产品判断，并在关键节点（如删除远程分支）下达明确指令。

## 实操步骤（Step-by-Step）
1. **建立 PR 自动交叉审查（Claude 写 → Codex 审）**：
   - Claude 完成功能开发并提交 PR 后，由 Codex 自动执行 PR Review，拦截边界状态与交互缺陷（例如：保存进行中点击“恢复草稿”导致内容丢失、移动端重发结果出现后折叠按钮失效、编辑表单时按 Tab 离开日期字段过早关闭客户建议列表）。
   - Codex 发现问题后，由 Claude 修复并通过测试后再合并。
2. **标准化发布流水线（Deploy Pipeline）**：
   每次发布严格走同一套流程：
   ```text
   全量测试（full test run） → 备份（backup） → 部署（deploy） → 健康检查（health check） → 只读抽检（read-only spot check）
   ```
   - 若健康检查失败，流水线自动回滚（auto-rollback）。
3. **高风险清理操作的双 Agent 隔离（释放磁盘空间）**：
   - 禁止 Claude 直接在生产服务器上永久删除文件。
   - 需要清理旧发布版本时，由 Claude 将清理命令写入发布记录（release record）。
   - 人类将命令转交 Codex 执行，随后由 Claude 检查服务器上的执行结果文件确认清理成功（实践中三次清理共释放约 420 MB）。
4. **分支与 Worktree 删除审批**：
   - 仅在人类明确同意时才删除远程分支。
   - 若 Agent 试图用单条命令同时移除 worktree、删除本地与远程分支及目录，依赖权限拦截机制（如 Claude Code auto mode）阻止并拆分为待确认步骤。
5. **零成本自托管 CI 与瞬态故障处理**：
   - 可在本地笔记本运行自托管 CI Runner（例如 3 个 Runner）实现零云端 CI 成本。
   - 遇到 Docker Hub 拉取镜像网络中断等瞬态失败时，先在本地确认镜像可拉取，再仅重跑失败的 Job，避免全量重跑。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **合并多步破坏性命令**：Coding Agent 倾向于将清理 worktree、删分支、删目录合并成一条命令，必须配置权限护栏拦截并在拆分后人工确认。
- **单 Agent 盲区**：实现者（Claude）容易忽略竞态条件或焦点管理细节，独立的 PR 审查 Agent（Codex）能有效在合并前拦截此类真实交互 Bug。

## 验证方式（Verification）
- 每次部署后确认健康检查通过且只读抽检无异常；若健康检查失败，验证自动回滚是否触发。
- 生产清理后核对服务器上的结果文件与可用磁盘空间变化。
- 人工核对上线前后的页面截图（before/after images），确认 UI 与交互符合预期。

## 参考来源（References）
- 原帖：[@RyanYanBuilds](https://x.com/RyanYanBuilds/status/2121869821650538505)
