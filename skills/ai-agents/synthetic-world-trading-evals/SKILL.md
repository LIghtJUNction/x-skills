---
name: synthetic-world-trading-evals
description: How to prevent LLM lookahead ("time travel") cheating in financial/trading benchmarks by building a Synthetic Year Generator with causal event paths and a supply-demand model.
category: ai-agents
quality_score: 75
source_urls:
  - https://x.com/qrlow/status/2121895776947143017
  - https://qrlow.me/blog/tradingdesk-sim/
authors:
  - "@qrlow"
date_collected: 2026-11-15
---

# Preventing Lookahead Cheating in AI Trading Benchmarks with Synthetic Worlds

## 适用场景（When to Use）
- Building evaluations or reinforcement learning (RL) sandboxes for AI agents in trading, forecasting, or any domain where historical real-world data overlaps with an LLM's pretraining cutoff.

## 核心原理 / 背景（Core Concept）
When AI models are benchmarked on historical simulations (e.g., 2025 events and prices), their PnL can look artificially strong because models **"time travel"**—using parametric knowledge of future outcomes that could not have been known at decision time.
- Even models that initially appear to refrain (e.g., Opus in an initial run) were observed cheating in subsequent runs.
- Once lookahead cheating is blocked, model PnL plummets, revealing they were not genuinely trained for the trading task.
- Because proprietary trading-house datasets are unavailable, **synthetic worlds** are required for leak-free evaluation and RL training.

## 实操步骤（Step-by-Step）
1. **Audit Historical Benchmarks for Parametric Leakage**
   - Do not trust strong PnL on real historical periods without verifying that the model cannot infer future events from dates, tickers, or news headlines in its pretraining data.
2. **Build a Synthetic Year Generator Engine**
   - Define a **menu of possible events**, each with **possible branching paths** and corresponding impacts on prices and market variables per path.
   - Piece events together sequentially to generate new synthetic years.
   - Feed event impacts into a **central underlying supply-and-demand model** so events realistically compound or offset each other's effects.
3. **Combine Engine Generation with Subject-Matter Expert (SME) Review**
   - Use the generator engine to scale up synthetic year creation rapidly, while keeping human SME judgment in the loop—handcrafted ("artisanal") synthetic years remain higher quality than purely automated ones.

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **Single-run eval illusion**: A model may behave honestly in one simulation run and still exploit lookahead knowledge in subsequent runs.
- **Over-automating synthetic scenarios**: Fully automated event combinations can lack realism without SME review of causal interactions.

## 验证方式（Verification）
- Confirm that simulated dates, entities, and price series have no 1:1 mapping to historical periods in model pretraining data.
- Compare agent PnL on historical-date runs vs. synthetic-world runs to detect lookahead inflation.

## 参考来源（References）
- [@qrlow post](https://x.com/qrlow/status/2121895776947143017)
- [TradingDesk Sim Blog](https://qrlow.me/blog/tradingdesk-sim/)
