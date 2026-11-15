---
name: non-reproducible-prod-bug-debugging
description: A practical 5-gap checklist and 3-step investigation protocol for diagnosing production bugs that pass all local, unit, and staging tests.
category: productivity-ops
quality_score: 78
source_urls:
  - https://x.com/KoladeBuilds/status/2121656917307301889
authors:
  - "@KoladeBuilds"
date_collected: 2026-11-15
---

# Debugging Non-Reproducible Production Bugs (5-Gap Framework)

## 适用场景（When to Use）
- Local tests are green and staging behaves normally, yet real users in production intermittently hit an "impossible" failure.
- Staring at the code is no longer yielding clues because the failure depends on production-only conditions.

## 核心原理 / 背景（Core Concept）
Almost every non-reproducible bug lives in one of **five gaps** between your local/staging environment and production. Instead of asking *"which line of code is wrong?"*, ask *"which production gap is triggering this?"*:
1. **Real / dirty data**: Odd rows written by years-old migrations that violate current schema/code assumptions (e.g., unexpected apostrophes, duplicate country codes in phone numbers).
2. **Concurrency**: Two requests arriving simultaneously and interleaving in ways tests never exercise (e.g., user retrying while the first request is still open).
3. **Real latency**: Calls assumed to be instant taking ~900ms+, tripping forgotten timeouts.
4. **Caches**: Stale truth living in a cache layer that local/staging does not hit the same way.
5. **Scale**: Logic comfortable at 100 records buckling at 1,000,000 records.

## 实操步骤（Step-by-Step）
1. **Improve Observability Before Guessing**
   - Add logging that captures the **exact input** that produced the bad outcome, not just the thrown error.
   - Log **request timing** and **which cache** (if any) served the response.
   - Often the bug becomes immediately obvious once the real production input is visible.
2. **Write Down a One-Sentence Hypothesis Before Testing**
   - Example: *"I think this happens when a user retries while the first request is still open."*
   - Test to prove or falsify that specific statement; this prevents multi-hour investigation drift where you forget what you were trying to verify.
3. **Close the Observability Gap Alongside the Bug Fix**
   - Do not just patch the symptom. Fix the visibility gap that allowed the bug to hide (e.g., if you could not tell which cache served a request, add that metadata permanently).

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **Code-reading tunnel vision**: Reading the same code harder cannot reveal unexpected production data shapes, cache states, or concurrent request timing.
- **Error-only logging**: Logging an exception stack trace without the triggering input, latency, and cache source leaves you blind on the next occurrence.

## 验证方式（Verification）
- Confirm the added logs capture input shape, timing, and cache source in production without leaking sensitive PII.
- Reproduce the failure using the captured production input/timing pattern in a regression test, then verify both the fix and the permanent observability improvement.

## 参考来源（References）
- [@KoladeBuilds post](https://x.com/KoladeBuilds/status/2121656917307301889)
