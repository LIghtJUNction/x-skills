---
name: self-hosted-aws-github-runners-spot
description: 使用 terraform-aws-github-runner、AWS m7a Spot 实例与 Packer 镜像自建 GitHub Actions Runner，将日均 CI 成本从 $300–400 降至 ~$100–150。
category: productivity-ops
quality_score: 81
source_urls:
  - https://x.com/Road_Kill11/status/2121265447668748354
authors:
  - "@Road_Kill11"
date_collected: 2026-11-15
---

# 自建 AWS Spot GitHub Actions Runner 降本方案

## 适用场景（When to Use）
- 团队在托管 CI/CD 厂商上的日均费用过高（例如 $300–400/天），且拥有 AWS 云积分（Startup Credits）或希望自主控制构建算力成本。
- 需要单次任务独占、用完即毁（ephemeral）的隔离构建环境，同时保持与原付费平台相当的计算性能。

## 核心原理 / 背景（Core Concept）
利用开源模块 `terraform-aws-github-runner` 在 AWS 上编排临时 Spot 实例作为 GitHub Actions 自托管 Runner：
- **算力选型**：选用 **AWS `m7a` Spot 实例**（每个 vCPU 对应完整物理核心），实测单次完整测试套件耗时 **52 compute-minutes**，与原付费 CI 厂商性能持平。
- **暖池 + 用完即毁**：常驻 **10 台 VM 组成的暖池（Warm Pool）**，覆盖 `2 / 4 / 8 vCPU` 规格以实现秒级接单；每个 Job 独占一台全新 Spot VM，任务结束后立即销毁。
- **镜像一致性**：基于开发机相同的初始化脚本，通过 **Packer** 构建单一标准化 AMI 镜像，减少环境漂移。

## 实操步骤（Step-by-Step）
1. **构建统一构建镜像（Packer）**：
   - 复用团队开发机的环境配置脚本，使用 Packer 打包统一的 Runner AMI，避免在每个 Job 启动时重复安装基础依赖。
2. **部署 `terraform-aws-github-runner`**：
   - 使用开源 Terraform 模块 `terraform-aws-github-runner` 部署编排架构。
   - 实例类型配置为 **`m7a` Spot 实例**，按任务需求划分 `2 / 4 / 8 vCPU` 规格。
   - 配置 **10 台 VM 的暖池（Warm Pool）**，确保日常并发 Job 能在数秒内调度启动，并在任务结束后自动销毁实例。
3. **切换仓库 Workflow**：
   - 将 GitHub Actions workflow 的 `runs-on` 指向自建 Runner 标签并运行完整测试套件对比耗时。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **实例冷启动带来轻微延迟**：实测全量测试套件端到端耗时从付费厂商的 **5.1 分钟**小幅上升至 **5.6 分钟**，多出的 ~0.5 分钟主要消耗在 VM 启动阶段；当并发任务超出暖池容量时，需通过适当扩大暖池规模来抵消启动等待。
- **整体迁移耗时参考**：熟练团队完成整套切换与小问题排查约需 **2 小时**（作者借助 Opus 在约 20 分钟内解决了配置上的小坑）。

## 验证方式（Verification）
- 对比迁移前后的核心指标（原帖实测数据）：
  - **成本**：由 `$300–400/天` 降至 `~$100–150/天`（使用 AWS Credits 时实际现金支出为 `$0`）。
  - **计算性能**：单次运行消耗的 compute-minutes 与原平台一致（实测同为 52 compute-minutes）。
  - **端到端耗时**：核对测试套件总耗时（5.1 min -> 5.6 min）是否在团队可接受范围内，必要时调大 Warm Pool。

## 参考来源（References）
- 原帖作者：`@Road_Kill11` — https://x.com/Road_Kill11/status/2121265447668748354
