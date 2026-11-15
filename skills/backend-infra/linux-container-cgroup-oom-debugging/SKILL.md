---
name: linux-container-cgroup-oom-debugging
description: 排查“宿主机监控显示仍有大量空闲内存，但容器内进程却被 OOM Killer 杀掉”的 cgroup 内存上限故障思路。
category: backend-infra
quality_score: 73
source_urls:
  - https://x.com/coder_onchain/status/2121880381548847340
authors:
  - "@coder_onchain"
date_collected: 2026-11-15
---

# Linux 容器 cgroup 内存上限触发 OOM Killer 排查

## 适用场景（When to Use）
- 宿主机监控（或 `free -h`）显示仍有充足可用内存，但容器内的应用进程却突然退出并触发 OOM Killer。

## 核心原理（Core Concept）
容器受独立的 **cgroup 内存上限**（如 Docker `--memory` 或 Kubernetes `resources.limits.memory`）约束。即使宿主机全局仍有空闲物理内存，只要容器自身用量触及 cgroup 限额，内核同样会触发该 cgroup 内的 OOM Killer 杀掉进程。

## 排查步骤（Troubleshooting）
1. **不要只看宿主机 `free -h`**，应直接核查容器的 cgroup 内存限制与当前用量：
   - cgroup v2：检查 `/sys/fs/cgroup/memory.max` 与 `/sys/fs/cgroup/memory.current`（以及 `memory.events` 中的 `oom` / `oom_kill` 计数）。
   - cgroup v1：检查 `/sys/fs/cgroup/memory/memory.limit_in_bytes` 与 `memory.usage_in_bytes`。
2. 核查内核日志（`dmesg -T | grep -i oom`）或容器运行时事件（`docker inspect` / `kubectl describe pod` 中的 `OOMKilled`），确认触发 OOM 的具体 cgroup 路径与超限进程。

## 参考来源（References）
- 原帖经验：[@coder_onchain](https://x.com/coder_onchain/status/2121880381548847340)
