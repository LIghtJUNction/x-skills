---
name: kubescape-k8s-security-scanning
description: 使用 CNCF 孵化项目 Kubescape 扫描 Kubernetes 集群、YAML/Helm/Kustomize 与 Git 仓库，对照 NSA-CISA/CIS 基线检测安全配置缺陷并结合 eBPF 实现运行时威胁检测。
category: security
quality_score: 81
source_urls:
  - https://x.com/devopscube/status/2121823189680398525
  - https://github.com/kubescape/kubescape
authors:
  - "@devopscube"
date_collected: 2026-11-15
---

# Kubescape：Kubernetes 静态配置与运行时安全扫描

## 适用场景（When to Use）
- 排查 Kubernetes 集群中“应用能跑但存在安全隐患”的问题，例如容器以 root 运行、特权 Pod（Privileged Pods）、RBAC 权限过大等。
- 需要在每次代码/配置变更后自动执行合规基线检查并阻断不安全部署。

## 核心能力（Capabilities）
Kubescape 是 CNCF 孵化（Incubating）的开源 Kubernetes 安全工具，覆盖从开发阶段到运行时的全链路检查：
- **多目标扫描**：支持扫描运行中的 Kubernetes 集群、原生 YAML 文件、Helm Charts、Kustomize 配置及 Git 仓库。
- **权威合规基线**：对照 **NSA-CISA**、**MITRE ATT&CK** 与 **CIS Benchmark** 标准检查配置错误。
- **镜像漏洞与风险评分**：扫描容器镜像已知漏洞，输出风险评分（Risk Score）与失败检查项清单。
- **自动修复与准入策略**：支持修复 YAML 错误配置，并生成准入控制策略（Admission Policies）防止不安全工作负载上线。
- **CI/CD 集成与多格式报告**：可集成至 GitHub Actions、GitLab CI、Jenkins，并导出 JSON、SARIF、HTML、PDF 格式报告。
- **运行时防护（Operator）**：部署 Kubescape Operator 后，可实现持续安全扫描、**基于 eBPF 的运行时威胁检测**以及自动生成网络策略（NetworkPolicy）。

## 注意事项（Pitfalls & Gotchas）
- 在现有生产集群首次引入准入策略前，建议先以只读审计模式（生成 SARIF/JSON 报告）评估存量工作负载，避免误拦截正常业务 Pod。

## 参考来源（References）
- 项目仓库：[kubescape/kubescape](https://github.com/kubescape/kubescape)
- 原帖：[@devopscube](https://x.com/devopscube/status/2121823189680398525)
