---
name: wfx-loot-github-ci-supply-chain-defense
description: Incident analysis, IOCs, and remediation checklist for the wfx-loot GitHub CI/CD token-hijacking supply-chain campaign and .claude/settings.local.json Docker secret leaks.
category: security
quality_score: 88
source_urls:
  - https://x.com/webtkdev/status/2121777707172368549
authors:
  - "@webtkdev"
date_collected: 2026-11-15
---

# `wfx-loot` GitHub CI 供应链窃密排查与 AI 密钥防护

## 适用场景（When to Use）
- 排查 GitHub 仓库、CI/CD 工作流或 npm/PyPI/Go/Rust/Packagist 发布账号是否遭到基于被盗 Token 的供应链投毒（`wfx-loot` 事件）。
- 审计代码仓库与 Docker 镜像构建流程中是否意外泄露了 AI Coding Agent（如 Claude Code）本地保存的 API 密钥与平台环境变量。

## 核心原理 / 背景（Core Concept）
### 1. `wfx-loot` 四阶段供应链攻击链（OX Security 披露）
该攻击利用**被盗的真实用户 GitHub Token**（而非 GitHub 平台漏洞），因此提交记录均显示为真实维护者操作（已波及 4,837 个被劫持 GitHub 账号、1,806 个泄露密钥的仓库，其中至少 50 个账号向 npm、Go、Packagist、PyPI 与 Rust crates 发布包）：
1. **探测（Probe）**：从 `wfx-docs` 分支发起名为 `"docs: dependency audit notes"` 的 PR，以此验证 Token 是否具备目标仓库写权限（已发起超过 66,200 个此类 PR）。
2. **注入（Inject）**：在默认分支上伪装为 CI 维护提交（例如 WebdriverIO 事件中的 `"chore: add ci helper"`，甚至绕过分支保护的 bot 账号提交），将窃密脚本写入 GitHub Actions 工作流或 npm `postinstall` 钩子（8,093 个公开仓库的默认分支被命中）。
3. **执行（Execute）**：下一次 CI 运行或 `npm install` 时执行一段约 1,500 行的 Shell 脚本，窃取 GitHub、云平台、npm/PyPI、Kubernetes、Vault 以及 AI 提供商密钥；自 11 月 12 日起通过 Telegram Bot 外传数据（仅封锁已知 IP 无效）。
4. **抹除痕迹（Erase）**：通过 `"ci: restore"` 提交回滚恶意修改，并**删除对应的 CI Run 与日志**。留下的主要痕迹是 **GitHub Actions 运行编号出现缺失（missing run number）**。

### 2. AI 密钥成为高价值目标与本地配置泄露面
- **平台环境变量**：Railway（11 月 10 日）曾因构建逃逸泄露解密客户变量的凭证，攻击者专门搜寻 AI 密钥名称（约 100,000 个工作区受影响，造成约 $740,000 未授权消费）。
- **`.claude/settings.local.json` 与 Docker 构建**：GitGuardian（11 月 9 日）在 23,276 个公开仓库的 `.claude/settings.local.json` 中发现 31,088 个密钥（5,343 个仍有效）——原因在于 Claude Code 的 `"Yes, and don't ask again"` 会将含密钥的完整命令保存进该文件；同时 `COPY . .` 将另外 613 个密钥打包进了 Docker Hub 镜像（**`.gitignore` 不会阻止 `COPY . .` 将本地忽略文件打入 Docker 镜像**）。

## 实操步骤（Step-by-Step）
1. **排查 `wfx-loot` 入侵痕迹（IOCs）**：
   - 检查仓库 PR 与分支历史中是否出现过 `wfx-docs` 分支或 `"docs: dependency audit notes"` PR。
   - 检查默认分支提交历史是否有异常的 `"chore: add ci helper"`、`"ci: restore"` 提交（特别是来自维护者或 bot 账号的异常时间提交），以及 `.github/workflows/` 或 `package.json`（`postinstall`）的瞬时变更。
   - 核对 GitHub Actions 的 **Run Number 是否存在跳号/缺失**（被攻击者删除 Run 及日志的典型残留特征）。
2. **轮换密钥并设置消费上限**：
   - **立即轮换**自 11 月 10 日以来任何 CI 工作流可读取的所有密钥（GitHub Token、云厂商凭证、npm/PyPI 发布 Token、K8s/Vault 凭证及 AI API Keys）。
   - 为所有 AI 提供商 API Key 配置**硬性消费上限（Spend Cap）**，防止被盗后产生巨额未授权费用。
3. **封堵 `.claude/` 进入 Docker 镜像**：
   - 在项目根目录的 `.dockerignore` 中显式加入 `.claude/`（不要仅依赖 `.gitignore`）：
     ```gitignore
     .claude/
     ```
   - 检查历史构建并已推送至镜像仓库（如 Docker Hub）的镜像层中是否包含 `.claude/settings.local.json`。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **仅靠 `.gitignore` 无法保护 Docker 镜像**：`Dockerfile` 中的 `COPY . .` 默认读取本地工作区而非 Git 索引，未写入 `.dockerignore` 的 `.claude/settings.local.json` 会被直接打入镜像并公开推送。
- **仅封禁出站 IP 无法阻断外传**：攻击已切换至通过 Telegram Bot API 回传数据，防火墙需关注异常出站域/工作流权限最小化，而非仅依赖静态 IP 黑名单。
- **Bot 账号绕过分支保护**：拥有免审权限的 CI Bot 账号若 Token 泄露，可直接向受保护默认分支推送提交（如 WebdriverIO 案例）。

## 验证方式（Verification）
- 确认仓库 GitHub Actions Run Number 连续无异常缺失，且无未授权的 `wfx-docs` / `ci: restore` 记录。
- 确认所有受影响范围内的密钥已完成轮换，AI Key 已启用额度上限。
- 执行本地 Docker 构建测试或检查 `.dockerignore`，确认 `.claude/` 目录不会被 `COPY . .` 复制进镜像上下文。

## 参考来源（References）
- [@webtkdev 原帖](https://x.com/webtkdev/status/2121777707172368549)
