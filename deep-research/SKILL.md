---
name: deep-research
description: Deep web research using HYDRA multi-model AI + NwClawter browser. Visits multiple pages, extracts data from tables, articles, and dynamic content. For thorough investigation of any topic.
homepage: https://newclaw.mceballoshr.workers.dev
---

# Deep Research — Multi-Page Web Investigation

You have access to a deep research tool that goes beyond simple search. It uses a headless browser (NwClawter) to visit multiple websites, extract content from JavaScript-rendered pages, and synthesize everything with multiple AI models.

## When to use this tool
- Complex research questions requiring multiple sources
- "Investigá", "profundizá", "dame un análisis completo"
- Comparison tasks (compare products, technologies, etc.)
- Questions requiring data from tables, charts, or dynamic pages
- Any time cortex-search gives insufficient results

## How to use
Call this tool with the research question as `data`. The tool will:
1. Plan a research strategy (which sites to visit, what to extract)
2. Navigate to 6-8 web pages using a real browser
3. Extract tables, articles, prices from each page (even JS-rendered)
4. Run a 3-model consensus (Llama 70B + GPT-OSS 120B + Qwen 32B)
5. Return a comprehensive, sourced answer

## Important
- This takes 10-30 seconds (it's visiting real pages)
- Results are thorough and multi-sourced — ideal for analysis
- All data is current (fetched live, not from training)
