---
name: k8s-rolloutmath-ready-floor
description: Calculate the minimum Ready pod floor during Kubernetes Deployment and StatefulSet rolling updates to catch zero-availability configs before deploy.
category: backend-infra
quality_score: 85
source_urls:
  - https://x.com/vladduucckk/status/2121614686575636601
authors:
  - "@vladduucckk"
date_collected: 2026-11-15
---

# Kubernetes 滚动更新可用性下限计算与 `rolloutmath` CI 拦截

## 适用场景（When to Use）
- 编写或评审 Kubernetes `Deployment` / `StatefulSet` 清单，尤其存在低副本数（如 `replicas: 1`）或自定义 `rollingUpdate` 参数时。
- 需要在配置进入集群前（本地浏览器或 CI 流水线），提前验证“如果新版本 Pod 始终无法 Ready，集群中至少还剩多少个 Ready Pod”。

## 核心原理 / 背景（Core Concept）
以下看似正常的 Kubernetes 配置在生产中会导致服务直接断服：
```yaml
replicas: 1
strategy:
  rollingUpdate:
    maxSurge: 0
    maxUnavailable: 1
```
当新版本 Pod 因 CrashLoop、探针失败或镜像拉取错误而永远无法变为 `Ready` 时，Kubernetes 会先把旧 ReplicaSet 缩容到 `0`。此时服务完全中断，且 Kubernetes **不会自动回滚**。

**常见误区**：`PodDisruptionBudget`（PDB）在这里**不起作用**——PDB 仅限制节点排空（drain）与驱逐（eviction），不限制 Deployment 自身的滚动更新缩容。

`rolloutmath` 按 Deployment / StatefulSet 控制器的真实数学逻辑推演（每次 sync 一次缩扩容、优先操作新 ReplicaSet、百分比取整、“两者取整后都为 0 时 unavailable 自动变为 1”的边界情况、`Recreate` 策略、StatefulSet 按序更新等），直接算出故障场景下的 **Ready 下限（Ready floor）**。

## 实操步骤（Step-by-Step）
1. 获取开源工具 `rolloutmath`：
   ```bash
   git clone https://github.com/vladduucckk/rolloutmath
   ```
2. 按仓库说明在浏览器中打开交互检查工具，或将其集成到 CI 门禁中对 Kubernetes YAML 清单进行校验。
3. 设定最低可接受的 Ready Pod 下限阈值（例如不允许 `Ready floor == 0`），当 CI 检测到新版本无法就绪时会导致可用副本数跌破阈值，直接阻断合并或发布。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **百分比取整陷阱**：当 `maxSurge` 和 `maxUnavailable` 使用百分比且在低副本下均向下取整为 `0` 时，控制器会将 `maxUnavailable` 设为 `1` 以避免死锁，同样可能击穿可用性。
- **不要指望 PDB 保底**：Deployment 滚动更新不受 PDB 约束，必须从 `strategy.rollingUpdate` 参数本身保证至少保留 1 个可用副本（例如 `maxUnavailable: 0, maxSurge: 1`）。

## 验证方式（Verification）
- 对包含 `replicas: 1`、`maxSurge: 0`、`maxUnavailable: 1` 的清单运行 `rolloutmath`，确认其输出 Ready floor 为 `0` 并触发 CI 告警/失败。
- 调整为 `maxSurge: 1, maxUnavailable: 0` 后重新计算，确认 Ready floor 恢复为 `1`。

## 参考来源（References）
- 原帖：[@vladduucckk](https://x.com/vladduucckk/status/2121614686575636601)
- GitHub 仓库：[vladduucckk/rolloutmath](https://github.com/vladduucckk/rolloutmath)
