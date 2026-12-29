# Knowledge-Driven Voice Agent SaaS

An end-to-end **FastAPI + RAG + Voice AI** pipeline that ingests company documents, builds a **FAISS** semantic index, generates structured AI knowledge reports & call scripts, and powers an **ElevenLabs / TTS** voice agent with call logging and summarization.

## Architecture

- `app/extractor.py` — Document ingestion and text extraction
- `app/retriever.py` — FAISS vector indexing and semantic retrieval
- `app/report_generator.py` — Automated AI knowledge report generation
- `app/script_generator.py` — Conversational voice script synthesis
- `app/rag_answer.py` — Context-grounded RAG response generation
- `app/main.py` — FastAPI application & API endpoints
- `call_logs/` & `call_summaries/` — Stored call transcripts and summaries

## Tech Stack

- **Backend:** Python, FastAPI
- **RAG & Embeddings:** FAISS (`faiss-cpu`), Hugging Face / LLM APIs
- **Voice & TTS:** ElevenLabs, gTTS

## Quick Start

```bash
pip install -r requirements.txt
cp .env.example .env   # Add your API keys
uvicorn app.main:app --reload
```

See `curl_test.http` for sample API requests.
