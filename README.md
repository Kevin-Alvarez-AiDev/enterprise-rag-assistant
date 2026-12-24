# Enterprise RAG Assistant

A lightweight, production-style **Retrieval-Augmented Generation (RAG)** API built with **FastAPI**, **ChromaDB**, and the **OpenRouter API**. Designed to ingest internal documents (`.pdf`, `.md`, `.txt`), index them into a local vector store, and answer questions with **inline source citations** and strict anti-hallucination guardrails.

---

## Architecture

```mermaid
flowchart LR
    A[PDF / MD / TXT Upload] --> B[Chunking Engine]
    B --> C[(ChromaDB Vector Store)]
    D[User Question] --> C
    C --> E[Top-K Context Chunks]
    E --> F[LLM via OpenRouter<br/>+ Guardrail Prompt]
    F --> G[Cited Answer + Sources]
