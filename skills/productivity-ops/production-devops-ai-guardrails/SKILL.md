---
name: production-devops-ai-guardrails
description: 生产级 DevOps 配置与 AI 辅助生成时的安全约束清单（覆盖 Docker、GitHub Actions、Terraform、Kubernetes Gateway API、IAM、GitOps 等），避免 AI 生成“仅本地能跑但生产高危”的配置。
category: productivity-ops
quality_score: 82
source_urls:
  - https://x.com/Dhanush_Nehru/status/2121813175838679165
authors:
  - "@Dhanush_Nehru"
date_collected: 2026-11-15
---

# 生产级 DevOps 配置与 AI Prompt 约束清单

## 适用场景（When to Use）
- 使用 AI 编程助手生成 Dockerfile、GitHub Actions、Terraform、Kubernetes Manifests 或服务器/云网络配置时。
- 评审 AI 生成的基础设施代码（IaC）或 CI/CD 流水线，防止将“默认以 root 运行、使用 `latest` 标签、硬编码密钥”等隐患带入生产环境。

## 核心原理（Core Concept）
通用 Prompt（如 *"write me a Dockerfile"*）往往产出“本地能跑但生产不安全”的最小配置。有效约束公式为：

> **Tool + Environment + Security + Failure Handling + What to Avoid**

始终显式告知 AI **禁止项（What to Avoid）**：`latest` 标签、root 用户、通配符 IAM 权限、硬编码密钥，且**绝不让 AI 直接对生产环境执行变更（必须先 review plan）**。

## 分领域约束清单（Checklist & Prompt Constraints）

### 1. 容器与 Kubernetes
- **Dockerfile**：使用 multi-stage build、固定基础镜像版本（pinned base image version）、非 root 用户（non-root user）、镜像层中不含密钥（no secrets in layers）、配置 `.dockerignore`。
- **Kubernetes 工作负载**：设置 `resources.requests` 与 `limits`、配置 `livenessProbe` 与 `readinessProbe`、以非 root 运行、启用只读根文件系统（`readOnlyRootFilesystem`）。
- **Kubernetes 网络**：使用 **Gateway API**，不要使用 `ingress-nginx`（已于 2026 年 3 月退役）。

### 2. CI/CD、IaC 与 GitOps
- **GitHub Actions**：将 Actions 固定到具体 commit SHA（pin actions to commit SHAs）、遵循最小权限 `permissions`、缓存依赖、启用 fail-fast。
- **Terraform**：使用带锁的远程状态（remote state with locking）、可复用模块（reusable modules）、禁止硬编码密钥、在 `apply` 前先执行 `plan`。
- **GitOps**：使用 Argo CD，将 Git 作为唯一真实来源（source of truth），禁止在生产环境手动执行 `kubectl`。
- **发布策略**：采用金丝雀（canary）或蓝绿（blue-green）发布、健康检查、支持一键回滚（one-command rollback）。

### 3. 安全、密钥与供应链
- **IAM**：最小权限原则，禁止通配符 Action（no wildcard actions），使用短期凭证（short-lived credentials）。
- **Secrets**：使用密钥管理器（Secrets Manager），定期轮换密钥，绝不提交 `.env` 文件到仓库。
- **Supply Chain**：生成 SBOM、镜像漏洞扫描、镜像签名（signed images）、固定依赖版本（pinned dependencies）。

### 4. 主机、网络、数据库与可观测性
- **Linux 服务器**：仅允许 SSH 密钥登录、禁用 root 登录、配置防火墙白名单、开启自动安全更新。
- **云网络**：使用私有子网（private subnets）、禁止对 `0.0.0.0/0` 开放 SSH、最小访问安全组。
- **数据库**：部署在私有子网、开启静态加密（encryption at rest）、配置自动备份并**实际测试恢复流程**。
- **可观测性**：OpenTelemetry 链路追踪、Prometheus 指标、结构化 JSON 日志、基于 SLO 配置告警。
- **成本与故障**：为所有资源打标签（tag）、设置预算告警、合理选型（right-size）；准备 Runbook、On-call 告警规则与无指责复盘（blameless postmortem）模板。

## 常见坑点（Pitfalls & Gotchas）
- AI 生成的配置在笔记本电脑上能运行，但上线后容易出现权限过大（root / `*`）、无资源限制导致 OOM 邻居干扰、或使用已退役组件（如 `ingress-nginx`）。
- 切勿跳过 `terraform plan` 或让 Agent 自动 `apply` 到生产环境。

## 验证方式（Verification）
- 对生成的 Dockerfile / K8s YAML / Terraform 代码逐项对照上述清单审查，确保无 `:latest`、无硬编码密钥、已配置非 root 与资源限制。

## 参考来源（References）
- 原帖：[@Dhanush_Nehru](https://x.com/Dhanush_Nehru/status/2121813175838679165)
