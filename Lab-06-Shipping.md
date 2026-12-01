# Lab 06 — Shipping

Turn the app into something you can run: a small API, a minimal UI, Docker packaging, and prompts and models versioned alongside the code.

> **Purpose:** a script you run by hand is a demo. A server with a health check is an app.

| Time | Level | You need first |
| --- | --- | --- |
| About 1 hour | Novice | Lab 05 — the app answers and logs runs |

## The ideas

**The API is thin on purpose.** Four endpoints: `/` serves the UI, `/health` says whether the app is up, `/ask` answers a question, `/stats` summarises the run log. The RAG pipeline does the work; the server just exposes it. A thin API is easier to test, easier to secure, and easier to replace.

**Version the prompt with the code.** The system prompt lives in `station/guard.py`, next to the code that uses it, and it changes in the same commits. A prompt that lives in a chat window or a sticky note is unversioned, unreviewed, and unrecoverable — and Lab 03 exists precisely because prompt changes need regression tests.

**Version the model with the code, too.** `station/__init__.py` names the models (`llama3.2:3b`, `nomic-embed-text`). Swapping the model is a one-line change in a named place, and the evals tell you whether the swap helped. The capstone swaps in `llama3.2:1b` and measures the difference.

**Docker is packaging, not magic.** The Dockerfile puts the app in a `python:3.12-slim` image with a urllib healthcheck (slim has no curl) and runs it with uvicorn. The compose file runs Ollama and the app together, with the app reaching Ollama at `http://ollama:11434` — the service name, not localhost, because inside a container localhost is the container itself.

## Checkpoints

- `uvicorn station.server:app` serves the UI at `/`, and `/health` reports `ok` with 19 chunks indexed.
- `POST /ask` returns an answer, sources, and token counts.
- `docker compose up` (on a machine with Docker) starts both services and the app answers through the container.

The full steps, with the code and the expected output, are in the [lab README](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/labs/06-shipping/README.md).

## Gotchas

- **"Connection refused" inside Docker** almost always means the app is trying to reach Ollama at `localhost:11434`. Inside the app container, localhost is the app container. The compose file sets `OLLAMA_HOST=http://ollama:11434` for exactly this reason.
- **`gunicorn` vs `uvicorn`:** the app is ASGI (FastAPI), so it runs under uvicorn. The sibling repo Deploy on Friday uses gunicorn for a Flask app; the two are not interchangeable, and the lab explains the difference in one paragraph.
- **The model is not in the image.** The app image contains the code, not the 2 GB model. Ollama downloads the model into its own volume on first run. Baking the model into the image would make the image enormous and the model un-updatable.

**Next:** [Capstone](Capstone)
