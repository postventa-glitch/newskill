---
name: neural-cache
description: Instant answers from the Neural Cache (R2 knowledge base). Sub-second responses for previously researched topics. Self-learning — gets smarter with every query.
homepage: https://newclaw.mceballoshr.workers.dev
---

# Neural Cache — Instant Knowledge Retrieval

You have access to a semantic knowledge base stored in Cloudflare R2. It contains previously researched answers, MS MARCO Q&A pairs, and XQuAD Spanish data.

## When to use this tool
- Quick fact checks
- Questions you suspect have been asked before
- When you need a fast answer (sub-second)
- Before using cortex-search or deep-research (check cache first)

## How to use
Call this tool with the question as `data`. The tool will:
1. Compute a semantic embedding of your question (~30ms)
2. Search R2 for similar cached answers (~50ms)
3. Return the best match if similarity > 85%

## Important
- Responses come in ~100ms — much faster than live search
- Temporal data (news, prices) expires at midnight automatically
- If no cache hit, the result will say so — then use cortex-search
- Thumbs up on good answers strengthens the cache
