# ai-interview-questions

## Contents
- [12 Production AI Engineering Concepts (PDF)](12-production-ai-engineering-concepts.pdf)
- [12 Agentic AI Engineering Projects](12-agentic-ai-engineering-projects.md)
- [15 AI Security Projects for 2027](15-ai-security-projects-2027.md)
- [AI Engineering Roadmap](ai-engineering-roadmap.md)
- [Interview 1](interview-1.md)
- [Google Interview Experience](google-interview-experience.md)
- [2026 in AI Timeline & 2027 Prediction](2026-in-ai-timeline-and-2027-prediction.md)
- [RAG Interview Questions](rag-interview-questions.md)
- [AI research internships, jobs](AI%20research%20internships,%20jobs/)
- [AI Businesses](AI%20Businesses/)

## Reference Projects
- **[ARYA (romin16/arya)](https://github.com/romin16/arya)** — Local-first Python voice & chat assistant demonstrating **LangGraph + FastAPI (SSE streaming)**, multi-server **FastMCP** loopback architecture (Windows desktop/Spotify + Google Workspace OAuth), **PostgreSQL (`pgvector` + `pgcrypto`)** checkpointing with 5 hybrid-retrieval memory stores & tombstones, a **PII tokenization vault**, human-in-the-loop approval + outcome verifier, and optional **Langfuse** observability.
- **[Enterprise RAG Assistant (romin16/enterprise-rag-assistant)](https://github.com/romin16/enterprise-rag-assistant)** — Multi-tenant (`X-Tenant-ID`) grounded QA over messy PDFs/10-Ks featuring table-aware `pdfplumber` parsing, parent-child chunks, hybrid search (**pgvector HNSW** + Postgres full-text + RRF + cross-encoder reranking), `BAAI/bge-small-en-v1.5`, swappable LLM backend (Ollama/Groq/OpenAI), FastAPI + Streamlit, Arize Phoenix tracing, prompt-injection/PII/citation guardrails, and Promptfoo + Recall@K/MRR evals.
- **[Campaign Budget Agent (romin16/campaign-budget-agent)](https://github.com/romin16/campaign-budget-agent)** — Hybrid campaign-planning agent combining deterministic budget allocation, SQLite evidence aggregation, guardrails, and `gpt-4o-mini` tool use/rationale generation (top 19% of 4,459 in HackerRank Orchestrate Dec 2026).
- **[Kaam (romin16/kaam)](https://github.com/romin16/kaam)** — Multilingual voice-to-task web app (Hindi, Marathi, English, code-mixed; Sarvam Year-End Hackathon) using **Saaras v4 STT → `sarvam-105b` planner → deterministic validator → approval (payload hash) → executor → read-back verifier → Bulbul v3 TTS**.
