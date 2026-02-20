# AREP Lab 5 — RAG with OpenAI, LangChain & Pinecone | David Velasquez

## Summary:

A Retrieval-Augmented Generator (RAG) built with LangChain that:
1. Loads a web document (blog post about LLM agents)
2. Splits it into chunks
3. Creates embeddings with OpenAI (`text-embedding-3-small`)
4. Stores them in Pinecone (serverless vector database)
5. Retrieves relevant chunks given a question
6. Uses GPT to generate an answer grounded in the retrieved context

## Architecture

```
User Question
      │
      ▼
┌─────────────┐     ┌──────────────┐
│  Retriever  │────▶│   Pinecone   │
│ (similarity │◀────│ Vector Store │
│   search)   │     └──────────────┘
└─────┬───────┘
      │ relevant chunks
      ▼
┌─────────────┐
│   Prompt    │  "Answer based on this context: ..."
│  Template   │
└─────┬───────┘
      ▼
┌─────────────┐
│  OpenAI LLM │  (gpt-4.1-mini)
└─────┬───────┘
      ▼
    Answer
```

## Prerequisites

- Python 3.9+
- OpenAI API key — https://platform.openai.com/api-keys
- Pinecone API key — https://app.pinecone.io

## Setup

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your API keys:

```bash
cp .env.example .env
```

## Run

Open `rag_tutorial.ipynb` in Jupyter or VS Code and run all cells. The notebook will ask for your API keys interactively if they are not set as environment variables.

## Author

David Velasquez — ECI, AREP 2026-1
