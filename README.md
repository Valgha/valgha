<h1 align="center">Hi, I'm Vishal Khatawate</h1>

<h3 align="center">AI/ML Engineer · I ship LLM systems to production: voice agents, RAG, LLM infrastructure</h3>

<p align="center">
  <a href="mailto:vhkhatawate@gmail.com"><img src="https://img.shields.io/badge/Email-vhkhatawate%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/vishal-khatawate/"><img src="https://img.shields.io/badge/LinkedIn-Vishal%20Khatawate-0A66C2?style=for-the-badge&logo=linkedin"/></a>
  <a href="https://valgha.github.io/"><img src="https://img.shields.io/badge/Portfolio-222?style=for-the-badge&logo=githubpages"/></a>
</p>

---

**Now:** Forward Deployed AI Engineer at **NuPlay.ai** (via Bespoke Technology), taking LLM-powered voice agents
and workflow automation from prototype to enterprise production.

- Cut LLM inference cost **35%** and raised cache efficiency **40% → 78%**
- Fixed a silent-data-loss rate-limit bug in a CRM integration, scaling lead processing **5K → 60K leads/day (12×)**
- Led the first tri-party AI voice-agent workflow (caller ↔ LLM ↔ third-party APIs) at **80%+ production containment**

**Before:** AI/ML Developer at **Vocab.AI**: CUDA-accelerated NLP intent models (88%+ accuracy), an LLM pipeline
scoring 1,500+ customer-service transcripts/day, computer-vision search ranking (+12%).

---

## Featured projects

Each one is tested (mypy `--strict`, CI on every push), Dockerized, and **benchmarked**, so the README reports measured numbers and how to reproduce them.

| Project | What it is | Measured result |
|---|---|---|
| [**llm-gateway**](https://github.com/Valgha/llm-gateway) · [live demo](https://llm-gateway-vvfv.onrender.com/docs) | OpenAI-compatible gateway: two-tier semantic cache, multi-provider fallback with circuit breakers, Redis Lua token-bucket rate limiting, Prometheus/Grafana cost metrics | **82%** of requests served from cache with **zero wrong answers**; p50 latency 655 → 67 ms |
| [**ragbench**](https://github.com/Valgha/ragbench) · [live demo](https://ragbench-uk62.onrender.com) | Hybrid RAG (BM25 + dense + RRF, optional cross-encoder rerank) with machine-checked citations and a BEIR evaluation harness that gates CI | Hybrid **0.733 nDCG@10** on SciFact at 21 ms, beating BM25 (0.683) and dense (0.720) |
| [**voiceforge**](https://github.com/Valgha/voiceforge) | Real-time voice agent: streaming VAD → STT → LangGraph tool-calling agent → sentence-streamed TTS over WebSockets, with barge-in | **25%** faster time-to-first-audio than a sequential pipeline; barge-in in **<5 ms** |
| [**quantforge**](https://github.com/Valgha/quantforge) · [live dashboard](https://valgha.github.io/quantforge/) | Multi-asset portfolio optimization & risk engine: Ledoit-Wolf covariance, HRP / risk parity / mean-variance, walk-forward backtests with costs, block-bootstrap Monte Carlo CVaR, crisis stress tests; rebuilt after every US close | Risk-based allocators cut max drawdown from **-31% to -17–20%** vs 60/40 over 2008–2026; max-Sharpe trades **7.5×** more than risk parity |
| [**MCPxconnect**](https://github.com/Valgha/MCPxconnect) | MCP connection layer with security depth checks | |
| [**jobflow**](https://github.com/Valgha/jobflow) | n8n-style visual workflow automation for job applications | |

<details>
<summary>Earlier projects</summary>

| Project | Description |
|---|---|
| [Financial Document Reader](https://github.com/Valgha/Financial-Document-Reader) | Entity extraction from PDF/DOCX/scans with rule-based NER + RAG (Streamlit) |
| [Image Caption Generation](https://github.com/Valgha/Image-Caption-Generation-for-specially-abled-people) | CNN-LSTM image descriptions for visually impaired users |
| [Stock Market Prediction](https://github.com/Valgha/Stock-market-prediction-) | Time-series forecasting with scikit-learn |

</details>

---

## Stack

**Languages:** Python · SQL · TypeScript
**LLMs & agents:** OpenAI / Anthropic APIs · LangChain · LangGraph · RAG · prompt & LLM evaluation · speech (STT/TTS)
**ML:** PyTorch · CUDA · Hugging Face Transformers · OpenCV · scikit-learn
**Backend & infra:** FastAPI · Flask · Redis · Docker · GitHub Actions · Prometheus/Grafana · GCP · AWS · Azure

## Achievements

- 🥇 Microsoft Azure AI Fundamentals Challenge: Trophy Winner
- ☁️ Google Cloud Ready Facilitator Program: 15 skill badges
- 🏅 National Hackathon Semi-Finalist (TCE)

<p align="center"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Valgha&layout=compact&hide_border=true" height="150"/></p>
