---
name: sglang-hicache-eviction-heap
description: 复盘 SGLang HiCache 主机内存驱逐性能优化：在单次设备驱逐遍历（drive_host_eviction）中复用主机叶节点堆，消除 O(victims × host_leaves) 重建开销，使短会话场景驱逐耗时降低 3.5 倍。
category: backend-infra
quality_score: 92
source_urls:
  - https://x.com/laky_fx/status/2121837655138701786
  - http://github.com/sgl-project/sglang/pull/47126
authors:
  - "@laky_fx"
date_collected: 2026-11-15
---

# SGLang HiCache 主机 KV 缓存驱逐堆复用优化（3.5× 加速复盘）

## 适用场景（When to Use）
- 排查或优化大模型推理引擎（如 SGLang HiCache）在 `write_back` 模式下、多并发短会话场景的 KV Cache 驱逐延迟与吞吐瓶颈。
- 在缓存密集型系统中遇到驱逐性能退化时，定位瓶颈究竟在**内存带宽/拷贝**还是在**每次驱逐重复重建数据结构**。

## 核心原理 / 背景（Core Concept）
### 根因定位
在 SGLang HiCache 的 `write_back` 策略下，当主机端（Host）KV 缓存池已满时，设备端（Device）每驱逐一个 victim，都需要先在主机端腾出空间。

优化前，**每一次**为单个 victim 腾出主机空间都会重新遍历所有可驱逐的主机叶节点（evictable host leaves）并重建一个堆（Heap）。因此，单次设备驱逐遍历（eviction walk）的时间复杂度高达：
`O(victims × host_leaves)`
在并发会话数较多的服务器上，重建堆本身就成了驱逐阶段的主要耗时瓶颈。

### 修复方案（PR #47126）
- 在整轮设备驱逐遍历（`drive_host_eviction`）期间**保持主机叶节点堆（host-leaf heap）存活**，不再按 victim 逐次销毁重建。
- 当新的叶节点变为可驱逐状态时，直接将其 `push` 进当前复用的堆中。
- **正确性依据**：在单次驱逐遍历内部，节点的驱逐优先级不会发生变化，因此每次 `pop` 的结果与每次都全量重建堆完全一致。

### 实测基准数据
测试环境：MiniMax-M3.1-Flash，4× GB300，TP4，Host 缓存池为 Device 缓存池的 1.6 倍，每波 2000 个短会话（首轮 512 tokens）：
- **平均驱逐时间**：`164 ms → 47 ms`（**3.5× 加速**）
- **系统吞吐量**：`34.1 → 50.8 req/s`（**+49%**）
- **缓存命中率**：两组对照完全一致

## 实操步骤（Step-by-Step）
1. **确认是否命中同类瓶颈**：
   - 在怀疑主机内存带宽之前，先对 `drive_host_eviction`（或缓存管理器的驱逐调度函数）进行 Profiling，检查是否存在内层循环重复建堆或全量扫描。
2. **检查驱逐优先级不变性**：
   - 确认在单轮驱逐事务（walk）内，既有可驱逐节点的相对优先级不会发生改变。
3. **升级或应用堆复用逻辑**：
   - 使用包含 `sgl-project/sglang#47126` 的版本，或在自定义缓存驱逐器中将堆的生命周期提升至整轮 `walk` 级别，仅对新解锁的可驱逐叶节点执行增量入堆。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **长会话场景无明显收益**：在长会话压测（每波 48 个会话，首轮 96K tokens）中，驱逐耗时仅从 `71.6 ms → 71.0 ms`，因为此类负载的耗时瓶颈不在驱逐遍历。
- **特定参数下仍会逐次重建**：开启 `--enable-session-radix-cache` 时，堆目前仍会在每次调用时重建，无法享受此优化。
- **基准测试时效说明**：上述数据采集于另一个缓存 PR 合入之前，合入后在最新 `main` 分支上的复测仍在进行中。

## 验证方式（Verification）
- 在多并发短请求负载下对 `drive_host_eviction` 进行性能剖析，对比优化前后的平均驱逐耗时（ms）、请求吞吐（req/s）与 KV 缓存命中率（Hit Rate 应保持不变）。

## 参考来源（References）
- 原帖复盘：[@laky_fx](https://x.com/laky_fx/status/2121837655138701786)
- 上游 PR：[sgl-project/sglang#47126](http://github.com/sgl-project/sglang/pull/47126)
