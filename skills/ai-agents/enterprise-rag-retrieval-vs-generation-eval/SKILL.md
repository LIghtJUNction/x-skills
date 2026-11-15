---
name: enterprise-rag-retrieval-vs-generation-eval
description: 企业级 RAG 交付实战经验：为什么“跑通检索链路”不等于做好知识库——数据版本/权限治理、条款级分块边界、BM25+向量混合检索，以及必须把 Retrieval 与 Generation 拆开评测。
category: ai-agents
quality_score: 82
source_urls:
  - https://x.com/UPing123zzz/status/2121882179156517105
authors:
  - "@UPing123zzz"
date_collected: 2026-11-15
---

# 企业级 RAG 交付经验：拆分“检索错误”与“生成错误”

## 适用场景（When to Use）
- 企业知识库上线后频繁出现“回答看似合理但遗漏关键例外条件”或“引用了过期报价/无权限文档”，而团队却在盲目反复改 Prompt。

## 核心工程经验（Field Lessons）

1. **必须拆开评测 Retrieval 与 Generation**
   - 当用户询问最新产品报价却答错时，不能第一反应就去改 Prompt：
     - 若检索阶段找回的就是去年报价文件 → 属于**检索/数据版本问题**，Prompt 写得再严谨也无济于事。
     - 若最新报价已正确进入 Context 但模型编造数字 → 才属于**生成阶段问题**。
   - 必须分别建立指标：检索是否找对资料、是否遗漏关键证据、排序位置如何、最终回答是否忠实于证据。
2. **数据摄取与版本/权限同步是地基**
   - 企业文档来源混杂（PDF、Word、Excel、网页、业务库）且存在多历史版本。上线后必须解决文档更新时的索引同步机制，以及员工权限变更后的检索隔离。
3. **Chunking 边界不能破坏语义完整性**
   - 例如合同条款前半段写付款条件、后半段写例外情况；若机械按长度切开，模型只检索到前半段就会生成“表面合理但漏掉关键限制”的错误答案。
4. **纯向量检索 ≠ 精准匹配**
   - 两个产品型号可能仅差一个字符，两份合同可能 95% 内容相同但核心含义相反。必须结合 **BM25 + Hybrid Search + Reranking**，以及版本与权限元数据过滤。
5. **架构克制原则**
   - 数据规模小、需求简单时，一套 **PostgreSQL + 全文检索 + 向量能力（pgvector）** 往往已经足够，切忌为了堆砌组件而引入复杂多阶段检索或分布式向量库。

## 参考来源（References）
- 原帖实战思考：[@UPing123zzz](https://x.com/UPing123zzz/status/2121882179156517105)
