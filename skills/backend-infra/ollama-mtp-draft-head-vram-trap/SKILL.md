---
name: ollama-mtp-draft-head-vram-trap
description: Benchmark and root-cause analysis of why Ollama Modelfile DRAFT with external Qwen3.8-27B MTP GGUF files duplicates embeddings/output heads, causing silent CPU layer offload while ollama ps still reports 100% GPU.
category: backend-infra
quality_score: 91
source_urls:
  - https://x.com/ncaq/status/2121877015485878555
authors:
  - "@ncaq"
date_collected: 2026-11-15
---

# Ollama `DRAFT` 外挂 MTP 显存翻倍与静默降级 CPU 排查指南

## 适用场景（When to Use）
- 在 Ollama 中使用 `Modelfile` 的 `DRAFT` 语法加载 `ggml-org` 单独分发的 `Qwen3.8-27B` MTP 草稿头（`mtp-*.gguf`）进行推测解码加速。
- 发现启用独立 `mtp-*.gguf` 后生成速度不升反降，而 `ollama ps` 仍显示 `100% GPU` 导致难以定位瓶颈。

## 核心原理 / 背景（Core Concept）
在 `llama-server --spec-type draft-mtp` 中，NextN 层接收主模型隐藏状态来预测后续 Token。尽管计算逻辑相同，**两种加载方式的内存布局截然不同**：
1. **合并版（将 NextN 层合并进主模型 BF16 后统一量化，如 Q6_K）**：MTP 上下文直接建立在主模型之上，NextN 层直接共享复用主模型的 Embedding 与 Output Head，无额外冗余显存。
2. **外挂 `DRAFT` 版（通过 Modelfile `DRAFT` 传入独立 `mtp-*.gguf`）**：`llama.cpp` 会将 `mtp-*.gguf` 作为一个独立模型加载。由于该文件自身携带了 Embedding 与 Output Head 的完整副本，即便内容与主模型一致也**不会共享内存**。
   - 在 `mtp-Q8_0` 下，仅 Output Head 等重复数据就会在 GPU 上额外占用约 **1.7 GiB** 显存。
   - 显存吃紧时，`llama.cpp` 的 `fit` 机制会将主模型的 2 层静默卸载到 CPU（63/65 层在 GPU），造成约 30% 的吞吐暴跌。

> 注：`llama.cpp` 中已有共享先例——Gemma 4 的草稿模型可通过主模型上下文直接引用主模型 Embedding；但截至验证时（Ollama 0.40.15 / `llama.cpp b12111`），Qwen3.8 MTP 尚未实现此共享机制。

## 实测对比数据（Benchmark）
测试环境：RTX 5090 32GB，Ollama 0.40.15（`llama.cpp b12111`），`context = 147456`，`draft_num_predict = 4`，同一问题生成 1024 tokens：

| 方案 | 生成速度 | 接收率（Acceptance） | GPU 层数 | VRAM 占用 |
| :--- | :---: | :---: | :---: | :---: |
| 合并版（NextN 层同为 `Q6_K`） | **104 tok/s** | 0.325 | 65/65 | **30.4 GiB** |
| `DRAFT` 外挂 `mtp-Q8_0` | **70 tok/s** | 0.386 | **63/65**（2 层掉到 CPU） | **31.2 GiB** |
| `DRAFT` 外挂 `mtp-Q4_0` | **106 tok/s** | 0.312 | 65/65 | **30.9 GiB** |

接收率严格遵循 NextN 层的量化精度顺序（`Q8_0 > Q6_K > Q4_0`），但显存余量完全决定了实际吞吐。

## 实操建议（Step-by-Step）
1. **优先保留合并量化流程**：在 `llama.cpp` 未支持 Qwen3.8 MTP 共享主模型 Embedding/Output Head 之前，继续将 NextN 层合入主模型 BF16 后统一量化（如 `Q6_K`），可获得最高显存余量与稳定高吞吐。
2. **若必须使用 `DRAFT` 语法**：避免在 32GB 显存、长上下文（~144K）下直接挂载 `mtp-Q8_0`；若改用 `mtp-Q4_0` 以塞进全部 65 层，需密切监控后台其他应用的显存占用。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **`ollama ps` 存在误导性**：当 `llama.cpp` 因 `DRAFT` 显存溢出而将主模型 2 层推到 CPU 时，`ollama ps` 依然报告 `100% GPU`，无法直接通过 Ollama 状态命令察觉局部卸载。
- **`mtp-Q4_0` 的隐性风险**：虽然 `mtp-Q4_0` 能以 106 tok/s 跑满 65/65 层，但可用 VRAM 余量比合并版减少约 **600 MiB**；只要桌面或其他进程稍微占用一点显存，主模型就会静默掉层到 CPU。

## 验证方式（Verification）
- 检查底层 `llama.cpp` 启动日志中的实际 GPU offload 层数（确认是否为 `65/65`，而非仅依赖 `ollama ps` 的 `100% GPU` 显示）。
- 在目标上下文长度（如 `147456`）下运行 1024 token 生成压测，对比合并版与 `DRAFT` 版的实际 `tok/s` 与 `VRAM` 峰值。

## 参考来源（References）
- 原帖：[@ncaq](https://x.com/ncaq/status/2121877015485878555)
