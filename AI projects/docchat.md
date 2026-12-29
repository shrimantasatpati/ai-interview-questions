# DocChat

**Tags:** `RAG`

My RAG app worked on my laptop. On the server, chat crashed.
Here's how I got it running on a free 512 MB instance:

The memory bottleneck appeared to be PyTorch. I switched to **ONNX Runtime**, kept the same **MiniLM** model and embedding configuration, and avoided re-indexing existing documents.

DocChat answers questions about your documents with source citations.

## Evaluation (50 test questions)
- **HitRate@3:** 92%
- **Recall@3:** 91%
- **MRR@3:** 80%
- **Faithfulness:** 88.79%
- **Answer Relevancy:** 73.59%

## Tech Stack
React, Django REST Framework, PostgreSQL/pgvector, Hybrid Search, Celery, Redis, Groq.

## Deployment
Vercel, Render, Supabase, Upstash.

## Current Limitation
On the free setup, new document uploads require the local ingestion worker. Chat over already-indexed documents works live.

## Links
- **Live App:** https://lnkd.in/dVxCUEYP
- **GitHub:** https://lnkd.in/dTfqFmRU
- **Demo Account:** Username `NewTest` / Password `12345678`