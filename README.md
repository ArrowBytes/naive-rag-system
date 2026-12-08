# 🎲 Game Theory RAG System

A **Retrieval-Augmented Generation (RAG)** pipeline built from scratch in Python that answers game-theory questions using a curated knowledge base instead of relying on the model's memory alone.

Documents are split into chunks, embedded with OpenAI, stored in **ChromaDB**, and the most relevant chunks are passed to the LLM as context, so answers are short, grounded and on-topic.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-vector%20store-FF6446)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?logo=openai&logoColor=white)

---

## How it works

```
datafolder/*.txt ──► chunk (1,000 chars, 20 overlap) ──► embed (text-embedding-3-small) ──► ChromaDB
                                                                                              │
user question ──► embed ──► top-2 most similar chunks ◄───────────────────────────────────────┘
                                   │
                                   ▼
             prompt = "You are a Game Theory expert" + retrieved context + question
                                   │
                                   ▼
                           LLM answer (≤ 3 sentences)
```

1. **Ingest:** every `.txt` file in `datafolder/` is loaded.
2. **Chunk:** documents are split into overlapping 1,000-character chunks so context isn't lost at the boundaries.
3. **Embed & store:** each chunk is embedded with `text-embedding-3-small` and upserted into a persistent ChromaDB collection. The collection is rebuilt on start-up so it always matches the data folder.
4. **Retrieve:** the question is embedded and the two closest chunks are returned.
5. **Generate:** the chunks are injected into a system prompt and the chat model writes a concise, expert-style answer.

## Knowledge base

15 documents covering the core of game theory:

Prisoner's Dilemma · Zero-sum games · Coordination games · Bayesian games · Extensive-form games · Evolutionary game theory · Mechanism design · Auction theory · Shapley value · Stable matching · Computational game theory · History and applications of game theory

To use the pipeline for another domain, replace the files in `datafolder/` and adjust the system prompt in `app.py`.

## Getting started

```bash
git clone https://github.com/ArrowBytes/NaiveRAGSystem.git
cd NaiveRAGSystem

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env               # then add your OpenAI API key
python app.py
```

The script indexes the documents, then opens an interactive prompt. Type a question such as *"What is a Nash equilibrium in the Prisoner's Dilemma?"*, or `exit` to quit.

## Tech stack

- **Python 3.10+**
- **ChromaDB**: persistent vector database for semantic retrieval
- **OpenAI API**: `text-embedding-3-small` for embeddings, a GPT chat model for answers
- **python-dotenv**: loads the API key from `.env`

## Why "naive"?

This is a deliberately minimal RAG implementation, written without frameworks such as LangChain so that every step is visible. Natural next steps:

- Sentence- or token-aware chunking instead of fixed character windows
- Skip re-embedding unchanged documents on start-up
- Re-ranking retrieved chunks and returning source citations
- Evaluating answer quality on a set of test questions
