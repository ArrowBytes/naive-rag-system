# Game Theory RAG System

**Retrieval-augmented generation built from scratch: grounded answers to game-theory questions.**

![Python](https://img.shields.io/badge/Python_3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

---

## Overview

A minimal **RAG** pipeline written without frameworks, so every step is visible. Documents are chunked, embedded with OpenAI, stored in **ChromaDB**, and the most relevant chunks are given to the LLM as context, which keeps answers short, accurate and on-topic.

## Features

- **Ingestion:** loads every `.txt` file in `datafolder/`.
- **Chunking:** 1,000-character windows with 20-character overlap.
- **Vector store:** `text-embedding-3-small` embeddings in a persistent ChromaDB collection, rebuilt on start-up to stay in sync with the data.
- **Retrieval:** top-2 most similar chunks per question.
- **Generation:** a "Game Theory expert" system prompt; answers capped at three sentences.
- **Interactive CLI:** ask questions in a loop; type `exit` to quit.

## How it works

```
datafolder/*.txt ─► chunk ─► embed ─► ChromaDB
                                         │
question ─► embed ─► top-2 chunks ◄──────┘
                          │
                          ▼
     system prompt + retrieved context + question ─► LLM ─► answer
```

## Knowledge base

15 documents: Prisoner's Dilemma, zero-sum games, coordination games, Bayesian games, extensive-form games, evolutionary game theory, mechanism design, auction theory, Shapley value, stable matching, computational game theory, and the history and applications of game theory.

Swap the files in `datafolder/` and the system prompt in `app.py` to use the pipeline for any other domain.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| Vector store | ChromaDB |
| Embeddings & LLM | OpenAI API |
| Config | python-dotenv |

## Getting started

### Prerequisites

- Python 3.10+
- An [OpenAI API key](https://platform.openai.com/api-keys)

### Installation

```bash
git clone https://github.com/ArrowBytes/naive-rag-system.git
cd naive-rag-system
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                # add your OpenAI key
python app.py
```

## Project structure

```
app.py          ingestion, chunking, embedding, retrieval and the CLI loop
datafolder/     knowledge base (.txt)
```

## Roadmap

- Sentence- or token-aware chunking
- Skip re-embedding unchanged documents
- Re-ranking and source citations in answers
- An evaluation set to measure answer quality

---

<sub>Built by <a href="https://github.com/ArrowBytes">Pramath Ram</a> · <a href="https://linkedin.com/in/pramathram">LinkedIn</a> · <a href="mailto:rampramath@gmail.com">Email</a></sub>
