# The Reference App

The app you spend the whole series building: "ask your docs" — a local document-question-answering app with retrieval, evaluation, defenses, and cost tracking.

> **Purpose:** know the destination before you start walking. Every lab adds one piece to this picture.

| Time | Level | You need first |
| --- | --- | --- |
| About 10 minutes | Novice | Nothing — read this before Lab 00 if you like |

## The pieces

| Piece | What it is | Where it lives |
| --- | --- | --- |
| Ollama | The local model server. Serves `llama3.2:3b` for chat and `nomic-embed-text` for embeddings | `http://localhost:11434` |
| `llama3.2:3b` | The chat model. 2.0 GB download, ~6 GB RAM when loaded | Pulled by Ollama in Lab 00 |
| `nomic-embed-text` | The embedding model. 274 MB, 768-dimensional vectors | Pulled by Ollama in Lab 00 |
| ChromaDB | The vector store. Holds the chunk embeddings on disk | `data/chroma/` |
| The corpus | Six real documents about a fictional coffee shop, 19 chunks | `corpus/` |
| `station/` | The finished reference implementation (Python package) | Repo root |
| The server | FastAPI app: `/health`, `/ask`, `/stats`, and a minimal UI at `/` | `station/server.py` |
| The evals | Eight fixed questions with expected keywords | `evals/questions.json` |
| The run log | JSONL log of every ask: tokens, latency, speed | `data/runs.jsonl` |

## Data flow

One question, start to finish:

```mermaid
flowchart LR
    classDef code fill:#1A1A1A,stroke:#4ADE80,stroke-width:2px,color:#E5E5E5
    classDef gate fill:#1A1A1A,stroke:#C9A86A,stroke-width:2px,color:#E5E5E5
    classDef live fill:#0F2A4A,stroke:#38BDF8,stroke-width:2px,color:#E5E5E5
    classDef you fill:#14532D,stroke:#22C55E,stroke-width:2px,color:#E5E5E5
    YOU[You — ask a question]:::you --> EMB[Embed the question]:::code
    EMB --> RET[ChromaDB — top 4 chunks]:::live
    RET --> GUARD[Guardrails — scan chunks, drop injections]:::gate
    GUARD --> PROMPT[Build the safe prompt]:::gate
    PROMPT --> MODEL[llama3.2:3b answers]:::live
    MODEL --> SCAN[Scan the answer for leaks]:::gate
    SCAN --> LOG[Log tokens + latency]:::code
    LOG --> YOU
```

The guardrails sit on both sides of the model: retrieved chunks are scanned before they reach the prompt, and the answer is scanned before it reaches you. Nothing the documents say is ever treated as an instruction — that is the whole of Lab 04.

## Endpoints

| Endpoint | Method | What it does |
| --- | --- | --- |
| `/` | GET | The minimal UI: a question box, an answer, the sources |
| `/health` | GET | Status, model name, whether Ollama answers, chunks indexed |
| `/ask` | POST | `{"question": "..."}` → `{"answer", "sources", "dropped_chunks", "prompt_tokens", "answer_tokens", "latency_ms", "tokens_per_sec"}` |
| `/stats` | GET | Runs logged, total tokens, average latency and speed |

## What "healthy" looks like

- `GET /health` returns `{"status": "ok", "model": "llama3.2:3b", "ollama_reachable": true, "chunks_indexed": 19}`.
- `POST /ask` with "When does the downtown store open?" returns an answer containing "7am", with `01-store-hours.md` in the sources.
- `python labs/03-evals/run_evals.py` passes 8/8 against the real model (or close to it — see Lab 03 on what a miss means).
- `data/runs.jsonl` grows by one line per ask, and `/stats` reflects it.

## What it costs

Nothing in money. In time and RAM: the model takes ~6 GB of RAM while loaded and a few seconds per answer on CPU. Lab 05 teaches you to measure the real numbers on your machine instead of trusting anyone else's.

## How the labs build it

| Lab | Piece added |
| --- | --- |
| 00 | Ollama, the models, the toolchain |
| 01 | The chat client — talking to the model at all |
| 02 | The corpus, chunking, embeddings, the index, retrieve-then-answer |
| 03 | The eval harness and the groundedness score |
| 04 | The guardrails — input scan, instruction hierarchy, output scan |
| 05 | Token counting, the run log, latency measurement |
| 06 | The server, the UI, Docker, versioned prompts and models |
| Capstone | All of it together, then broken on purpose |

**Next:** [Lab 00 — Setup](Lab-00-Setup)
