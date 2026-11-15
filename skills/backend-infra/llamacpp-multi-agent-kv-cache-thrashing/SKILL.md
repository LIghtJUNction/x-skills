---
name: llamacpp-multi-agent-kv-cache-thrashing
description: 排查并修复多个 Agent 共用同一 llama.cpp 服务端时因 --parallel 1 与 --cache-ram 溢出导致的 60 秒以上随机长延迟
category: backend-infra
quality_score: 86
source_urls:
  - https://x.com/mngaonkar/status/2121864046320464252
  - https://gist.github.com/mngaonkar/4bba73df28ad6b0717db963f74fc8225
authors:
  - "@mngaonkar"
date_collected: 2026-11-15
---

# llama.cpp 多 Agent 共用服务端 KV Cache 抖动排查与修复

## 适用场景（When to Use）
- 两个或多个 AI Agent 共享同一个 `llama.cpp` 推理服务端（`llama-server`）。
- 请求出现随机性的 60 秒以上超长耗时（`60s+ turns`），且排查后发现并不是模型重新加载（model reload）所致。

## 核心原理 / 背景（Core Concept）
当 `llama-server` 以 `--parallel 1` 运行时，服务端仅维护单个并发槽位（slot）。两个 Agent 交替发起请求时，每次新轮次都会驱逐（evict）另一个 Agent 的 KV Cache；同时，长上下文请求会超出 `--cache-ram` 容量限制，导致缓存无法保留在内存中，迫使下一轮请求重新读取并计算长达 65k tokens 的完整上下文，从而引发 60 秒以上的延迟尖刺。

## 实操步骤（Step-by-Step）

1. **确认症状与根因**：
   - 检查 `llama-server` 启动参数是否使用了 `--parallel 1` 且并发服务超过 1 个 Agent。
   - 确认长对话上下文是否触发了 `--cache-ram` 溢出并导致整段历史上下文（如 65k tokens）被重新 prefill。
2. **为每个 Agent 分配独立槽位（Slot）**：
   - 将服务端并发槽位数（`--parallel`）调整为至少与同时活跃的 Agent 数量一致（**one slot per agent**），避免不同 Agent 之间互相驱逐对方的 KV Cache。
3. **启用 `q8_0` KV Cache 量化**：
   - 将 KV Cache 类型配置为 `q8_0`（如 `--cache-type-k q8_0 --cache-type-v q8_0`，具体参数以当前 `llama-server` 版本及关联 Gist 为准），以降低单个长上下文槽位的显存/内存占用，避免在增加槽位数后再次溢出缓存容量。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **误判为模型重载**：60s+ 的延迟很容易被误以为是服务端重新加载了模型权重，实际上是单槽位互相驱逐 + `--cache-ram` 溢出引发的全量 prompt 重算。
- **槽位与内存预算权衡**：为每个 Agent 分配独立槽位会按槽位数成倍增加 KV Cache 占用，因此必须配合 `q8_0` KV Cache 量化（并合理评估 `--cache-ram` / 显存上限）才能稳定容纳多路长上下文。

## 验证方式（Verification）
- 修改槽位配置并启用 `q8_0` KV Cache 后，让两个 Agent 交替进行长上下文多轮对话，观察服务端日志中是否不再出现全量 prompt token 重读，以及 60s+ 随机长尾延迟是否消失。

## 参考来源（References）
- 原帖：[@mngaonkar](https://x.com/mngaonkar/status/2121864046320464252)
- 调试记录 Gist：[mngaonkar/4bba73df28ad6b0717db963f74fc8225](https://gist.github.com/mngaonkar/4bba73df28ad6b0717db963f74fc8225)
