---
name: code-swarm
description: Multi-model code generation powered by Qwen Coder 32B + HYDRA Code Swarm. Generates, reviews, and explains code in any language. Free, powered by Cloudflare Workers AI.
homepage: https://newclaw.mceballoshr.workers.dev
---

# Code Swarm — AI-Powered Code Generation

You have access to HYDRA Code Swarm, a multi-model code generation system. It dispatches your request to specialized coding models (Qwen 2.5 Coder 32B primary) and returns consensus code with explanations.

## When to use this tool
- "Write a function that...", "Implementar..."
- "Fix this bug", "Refactor this code"
- Code review, optimization, debugging
- Any programming task in any language

## How to use
Call this tool with the code request as `data`. The tool will:
1. Dispatch to Qwen 2.5 Coder 32B (primary) + other models
2. Score and arbitrate results
3. Return consensus code with explanation

## Important
- Returns code with markdown formatting (```language blocks)
- Includes explanations and alternative approaches
- Supports: TypeScript, Python, Rust, Go, Java, C++, SQL, and more
- You can paste the code back and ask for modifications
