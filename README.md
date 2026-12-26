# Hi, I'm Junyong 👋

[![Velog](https://img.shields.io/badge/Velog-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@dydwns123123/posts)
[![Resume](https://img.shields.io/badge/Resume-000000?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/13MHWSIlJrWt6WH0JgJUuE80x-g109xJd/view?usp=drivesdk)
[![Portfolio](https://img.shields.io/badge/Portfolio-4285F4?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1vP5EaHSUkehRHI629TsvtAm2fuRQDp-9/view?usp=drivesdk)

AI Agent Engineer. I started coding to automate repetitive work. Now I build agents and search that take over work people used to do by hand.

## Projects

🎼 [karajan](https://github.com/yongjunan111/karajan): Multi-agent harness (solo, 2026.03 to now). Splits development work across AI agents as CTO, team leads and members, and accepts a result only when it passes verification. 3 real-model runs accepted. Both single-team runs passed 17/17 external tests. In a two-team run both leads recorded validation they had not run as passed, and the CTO did not accept.

🎯 [bidcompass](https://github.com/yongjunan111/bidcompass): Price-score calculator for Korean public construction bids (solo, 2026.02 to now). In a simulation applying the January 30, 2026 minimum bid rates to 220 past bids from a family company's records, 143 (65%) fell below the minimum, so it recommends amounts that stay above it. Collected and aggregated 32.3M bid results. On 477 past notices, 403 (84.5%) came within 1 point of the actual score. 210 tests.

🤝 [4brain-welfare](https://github.com/yongjunan111/4brain-welfare): Welfare policy search for Seoul youth (3-person team, 2025.12 to 2026.03). I did backend and infra: auth, recommendation API, data ETL, Docker. Integrated the BGE reranker (PR #22), connected the team's hybrid search over MCP (PR #28), added retriever caching (PR #59). Search time 10.9s to 1.3s. Reranker comparison moved Hit@5 from 64.8% to 84.3%. Wrote 28 of 68 PRs, reviewed 36.

💬 [SKN04-FINAL-4Team](https://github.com/yongjunan111/SKN04-FINAL-4Team): CS Agent, an sLLM + RAG chatbot for internal Q&A (team lead, 2024.12 to 2025.02). Chunked 388 public laws by article and clause into Chroma, built query rewriting and routing with LangGraph, generated 4,867 CoT QA pairs for the first fine-tuning round. Compared 7 embedding models and chose KURE-v1. The team went from 4 to 2 and took 1st place in the final presentation at SK Networks Family AI Camp.

## Experiments

🧠 [consciousness-experiment](https://github.com/yongjunan111/consciousness-experiment): Pilot run of "The Consciousness Cluster" using system prompts only, no fine-tuning. 5 prompt conditions, 3 models (Sonnet 4.6, GPT-4.1, GPT-5.4), scored by an LLM judge.

🔬 [hyperprompt-1575](https://github.com/yongjunan111/hyperprompt-1575): Can a model improve its own prompt? Self-modification over 10 generations, 75 runs across GPT-4.1, GPT-5.4 and Sonnet 4.6. Under the C3 condition Sonnet 4.6 gained +0.094 in test accuracy.

## Open Source

🔧 [velog-mcp PR #3](https://github.com/stoneHee99/velog-mcp/pull/3): Fixed broken Korean text, merged upstream.

## Writing

I write about ML papers and dev experiences on [Velog](https://velog.io/@dydwns123123/posts) (in Korean).

"Cookie's Growth Story" is a series explaining foundational ML papers through storytelling:
Perceptrons → Backpropagation → RAG → Hybrid Retrieval → Sentence-BERT → RNN → *more coming*

## Tech Stack

- Built by hand: Python, Django, LangChain, LangGraph, Chroma + BM25 hybrid search, SQL (PostgreSQL), PyTorch (LoRA fine-tuning)
- Designed and verified, implemented with AI tools: MCP, BGE Reranker, DRF, Docker
- Tools: Claude Code CLI, Codex CLI, Git/GitHub
