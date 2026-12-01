# Lab 02 — RAG

Give the model something to read: chunk a real corpus, embed it, store it, retrieve the relevant pieces, and answer with sources.

> **Purpose:** a model that reads your documents before answering is a different tool from a model answering from memory.

| Time | Level | You need first |
| --- | --- | --- |
| About 1 hour | Novice | Lab 01 — you can call the model |

## The ideas

**RAG is three steps, not one.** Retrieve, then generate. The model does the generating; the retrieval is ordinary search over vectors, and it is the part you control most directly. When an answer is wrong, the retrieval is the first place to look — usually the right chunk was never retrieved, or a wrong chunk out-ranked it.

**Chunking is a design decision.** Too big and the model gets irrelevant text with the relevant sentence; too small and the sentence loses its context. The labs chunk by paragraph, cap at 120 words with a 20-word overlap, and keep the source file and the chunk index with every chunk. The overlap exists so a sentence split across a boundary still appears whole somewhere.

**Embeddings are coordinates, not understanding.** `nomic-embed-text` turns text into 768 numbers. Texts with similar meaning land near each other; the store returns the nearest neighbours to the question. It works, and it is also the reason retrieval fails in specific, debuggable ways — a question phrased differently from the document retrieves different chunks.

**Sources are not decoration.** Every answer in this app carries the chunks it was built from. That is what makes the answer checkable, and it is what the evals in Lab 03 score.

## The corpus

Six real documents about a fictional coffee shop, Harbor & Bean — store hours, Wi-Fi, roaster maintenance, suppliers, holidays, returns. Nineteen chunks. It is small enough to read in one sitting, which is the point: you can hold the whole truth in your head while you watch the app work, and you can tell at a glance when it invents something.

```mermaid
flowchart LR
    classDef code fill:#1A1A1A,stroke:#4ADE80,stroke-width:2px,color:#E5E5E5
    classDef gate fill:#1A1A1A,stroke:#C9A86A,stroke-width:2px,color:#E5E5E5
    classDef live fill:#0F2A4A,stroke:#38BDF8,stroke-width:2px,color:#E5E5E5
    CORPUS[corpus/ — 6 files]:::code --> CHUNK[Chunk — 19 chunks]:::code
    CHUNK --> EMBED[Embed — nomic-embed-text]:::live
    EMBED --> STORE[ChromaDB — data/chroma/]:::live
    STORE --> ASK[ask.py — retrieve, answer, show sources]:::gate
```

## Checkpoints

- `build_index.py` reports 6 files and 19 chunks, and `data/chroma/` exists on disk.
- `ask.py "When does the downtown store open?"` answers with "7am" and cites `01-store-hours.md`.
- You can explain why the answer changes if you ask the same question with different wording.

The full steps, with the code and the expected output, are in the [lab README](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/labs/02-rag/README.md).

## Gotchas

- **"The answer is confident and wrong"** almost always means the wrong chunks were retrieved. Print the retrieved chunks (the lab shows how) before blaming the model.
- **Rebuilding the index is not free.** Embedding 19 chunks takes seconds on CPU; embedding ten thousand takes a while, and the labs' `build_index.py` re-embeds everything every time. That is fine at this scale and a real design question at any larger one.
- **The poisoned document is in the corpus directory but in a subdirectory.** The indexer only reads top-level `*.md` files, so it never gets indexed by accident. Lab 04 uses it on purpose.

**Next:** [Lab 03 — Evals](Lab-03-Evals)
