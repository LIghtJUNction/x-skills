---
name: dgx-spark-inkling-exl3-distributed-inference
description: 在 4 台 NVIDIA DGX Spark（GB10 芯片，共 512 GB 内存）无交换机环形网络上移植并运行 594B 模型（Inkling 2 Small EXL3 4.0 bpw）的分布式推理调优、OOM 修复与基准测试实战。
category: backend-infra
quality_score: 92
source_urls:
  - https://x.com/niklaslenz_ai/status/2121914717337763981
authors:
  - "@niklaslenz_ai"
date_collected: 2026-11-15
---

# 4× NVIDIA DGX Spark 运行 594B EXL3 分布式推理移植与调优

## 适用场景（When to Use）
- 在多台 NVIDIA DGX Spark（GB10 芯片，单节点统一内存有限，总计 512 GB）或类似无交换机直连环形拓扑（switchless ring）上部署超大 MoE/EXL3 模型（如 594B Inkling 2 Small EXL3 4.0 bpw，312 GB experts-only 权重）。
- 遇到多机 NCCL 建连失败、safetensors 加载阶段 CPU 内存溢出（OOM），或整包下载权重导致单机存储爆满时。

## 核心原理 / 背景（Core Concept）
`inkling2-exl3`（上游 commit `8f12aa4e`）原面向 4× RTX PRO 6000 显卡打包。将其移植到 4 台 DGX Spark 上采用 `EP2xTP2`（Expert Parallel 2 × Tensor Parallel 2）结合 `b12x` kernels、FP8 draft 投机解码（`--kv-gb 24`、16 slots）时，必须针对 GB10 硬件与环形互联解决 NCCL 内存机制、加载器文件句柄释放和专家分片按需拉取问题。

## 实操步骤（Step-by-Step）
1. **启用 NCCL `CUMEM` 以打通无交换机环形通信**：
   - 将环境变量 `NCCL_CUMEM_ENABLE` 设为 `1`（而非默认的 `0`），否则 NCCL 在无交换机环形拓扑下无法完成建连。
2. **修复权重加载器的内存泄漏（防 OOM）**：
   - 修改模型加载器，在**每一层（every layer）加载完成后立即关闭 `safetensors` 文件句柄**。如果不关闭，所有张量的 CPU 副本会一直驻留内存，导致 DGX Spark 在加载中途耗尽内存崩溃。
3. **按字节范围分片拉取并校验 Expert 权重**：
   - 完整权重高达 `294 GB`，单机无需全量落盘。每台机器通过 HTTP byte-range 按需下载各自负责的 expert 切片，并与相邻节点交换另一半，单机最终仅存储 `73.7 GB`。
   - 抽取其中一层与完整文件做 `sha256` 逐字节校验，确保分片拉取结果与原文件完全一致（byte-identical）。
4. **服务端补丁适配**：
   - 适配单机单 GPU 场景的 `LOCAL_RANK` 处理。
   - 在流式响应末尾补充 `usage` chunk，确保压测脚本可正常解析吞吐与 token 统计。
   - 将 `enable_thinking: false` 映射到 `reasoning_effort: none`。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **无投机解码与低量化初始性能差异**：早期 3.48 bpw 且关闭投机解码时仅 `22.3 tok/s`；开启 FP8 draft 投机解码（4.0 bpw，每步平均接受 `2.79` tokens）后，单流解码提升至 `49.9–54.9 tok/s`（代码 `48.6 tok/s`，文本 `61.1 tok/s`），8 并发总吞吐 `106.8–123.7 tok/s`，16 并发可达 `165.6 tok/s`。
- **长上下文首字延迟（TTFT）显著**：32K 上下文 prefill 速度 `928 tok/s`（TTFT `38.3 s`）；128K 上下文 prefill 速度 `684 tok/s`（TTFT `207 s`）。
- **“关闭思考”仍可能产生思考输出导致截断**：即便设置 `reasoning_effort: none`，该模型仍会先输出思考过程。当服务端默认单次上限为 `4,096` tokens 时，GPQA Diamond（198 题中有 49 题）与 MMLU-Pro（400 题中有 13 题）会因截断被判错；LiveCodeBench（32,768 token 上限）也有 7/40 触顶。

## 验证方式（Verification）
- **分片完整性校验**：对按 byte-range 拼接的权重层与完整 safetensors 文件执行 `sha256` 比对，确认 byte-identical。
- **性能与质量基线对照（4× DGX Spark, 512 GB, temp=0, EP2xTP2, `--kv-gb 24`）**：
  - 速度：单流 ~`49.9–54.9 tok/s`，16 并发 ~`165.6 tok/s`。
  - 质量基准：MMLU-Pro `68.5%`、GPQA Diamond `58.6%`、IFEval `77.0%`、LiveCodeBench `80.0%`、RULER-lite 8K `77.5%` / 32K `70.0%`。

## 参考来源（References）
- 原帖与实测报告：[@niklaslenz_ai](https://x.com/niklaslenz_ai/status/2121914717337763981)（基于 `@0xSero` 的 `inkling2-exl3` `8f12aa4e`、Local Inference Lab `b12x` kernels、Thinking Machines `Inkling 2 Small`）
