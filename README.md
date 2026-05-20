# AICortex

> AI-powered second brain and multimodal knowledge copilot built for engineers, researchers, and lifelong learners.

AICortex is a local-first AI knowledge system that allows users to ingest PDFs, notes, images, audio, and code snippets into a unified semantic memory layer powered by Retrieval-Augmented Generation (RAG), vector search, and knowledge graphs.

The goal of AICortex is to create an intelligent personal knowledge operating system — combining the experience of Obsidian with modern AI copilots.

---

# Features

## Current Features
- PDF ingestion pipeline
- Semantic chunking
- Vector embeddings
- Conversational RAG chat
- Local LLM support via Ollama
- FastAPI backend
- Qdrant vector database integration

---

## Planned Features
- Multimodal retrieval (images + audio)
- Knowledge graph visualization
- AI-generated note linking
- Hybrid search + reranking
- Workspace memory persistence
- Research synthesis
- Voice note transcription
- Local-first offline mode
- Agentic workflows

---

# Architecture

```text
                ┌────────────────────┐
                │   Frontend UI      │
                │ Next.js + Tailwind │
                └─────────┬──────────┘
                          │
                          ▼
                ┌────────────────────┐
                │    FastAPI API     │
                │ Chat + Retrieval   │
                └─────────┬──────────┘
                          │
          ┌───────────────┼────────────────┐
          ▼               ▼                ▼

 ┌────────────────┐ ┌──────────────┐ ┌──────────────┐
 │ Ollama LLM     │ │ Qdrant DB    │ │ Neo4j Graph  │
 │ Llama3/Mistral │ │ Vector Store │ │ KnowledgeMap │
 └────────────────┘ └──────────────┘ └──────────────┘

          ▲
          │
 ┌─────────────────────┐
 │ Ingestion Pipeline  │
 │ PDFs/Audio/Images   │
 └─────────────────────┘
