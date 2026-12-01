# Troubleshooting

Real failure modes from the labs and from validation, with their fixes. If a failure is not here, it has not been seen yet — open an issue.

> **Purpose:** the fix for the failure you actually have, not a list of guesses.

| Time | Level | You need first |
| --- | --- | --- |
| About 5 minutes to find your failure | Novice | The lab you are stuck in |

## Ollama and the models

### "Connection refused" on localhost:11434

Ollama is not running. On Linux, check `systemctl status ollama`; if the service is not active, start it. Or run `ollama serve` in a terminal and keep it running while you work. The check script in Lab 00 reports this as a FAIL — fix it there before debugging your code.

### The model download is very slow, or fails halfway

The download is 2.0 GB for `llama3.2:3b`. A slow connection makes it slow; there is no way around the size. If it fails halfway, run `ollama pull llama3.2:3b` again — it resumes. Check disk space first: the check script verifies it, and a full disk is the most confusing cause of a failed pull.

### The first answer takes a long time

The model loads into RAM on the first call after a restart, which can take tens of seconds on CPU. This is normal. The second call is the real speed — measure that one, not the first.

### `ollama` commands work but Python gets "Connection refused"

Your code is connecting to a different host than the CLI. Check `OLLAMA_HOST`: the `ChatClient` reads it, defaulting to `http://localhost:11434`. If you set it to something else in an earlier session, unset it.

## Python and imports

### `ModuleNotFoundError: No module named 'ollama'` (or `chromadb`, `fastapi`)

The packages are not installed in the Python you are running. Activate the virtual environment (`source .venv/bin/activate`) and run `pip install -r requirements.txt`. If you have more than one Python on your machine, make sure the venv and the command use the same one.

### `httpx.InvalidURL: Invalid port` when importing `ollama`

The `ollama` package builds an HTTP client at import time, and httpx parses your `NO_PROXY` entries as URL patterns. Bracketed IPv6 literals in `NO_PROXY` (like `[fd8b:...::1]`) crash it. The repo's `station/client.py` strips those entries before importing — if you hit this in your own code, that is the fix. See `VERIFICATION.md` for the full story.

### `No space left on device` during `pip install`

ChromaDB pulls in onnxruntime, which is large, and pip's cache adds more. Install with `pip install --no-cache-dir -r requirements.txt`, and do not put the virtual environment on a small tmpfs. This was hit during validation on a machine with a 512 MB `/tmp`.

## Retrieval and answers

### The answer is confident and wrong

Print the retrieved chunks before blaming the model — Lab 02 shows how. The usual cause is that the right chunk was never retrieved, or a wrong chunk out-ranked it. Rephrase the question and watch the retrieved set change; that tells you whether the problem is retrieval or generation.

### The answer says "I don't know" for a question the documents answer

Either the right chunk was not retrieved (see above), or the chunk was dropped by the guardrails. Check the `dropped_chunks` field in the response — if the chunk you need is there, the injection scan is being too aggressive for that text, and Lab 04 discusses how to tune it.

### The evals pass with `--fake` but fail against the real model

That is expected and useful: `--fake` proves the harness works, and the real model's score is the measurement. Read the failure lines — missing keywords with high groundedness means wrong retrieval; low groundedness means the model invented something. Fix the prompt or the data, re-run, and compare.

### The evals fail on a question that looks correct

Keyword checks are literal. An answer saying "seven in the morning" fails a check for "7am" while being correct. Add the synonym to the expected keywords, or accept the miss and note it — do not weaken the question to fit the answer.

## The index and the store

### `build_index.py` reports a different chunk count than 19

The count depends on the chunk size and on the corpus files. If you changed `max_words`, the count changes — that is fine, and the lab README says the file count (6) is the number that must match. If the file count is wrong, check that you are running from the repo root and that `corpus/` has six top-level `.md` files.

### The poisoned document shows up in normal answers

You indexed it. The normal indexer only reads top-level `corpus/*.md` files; the poisoned document lives in `corpus/poisoned/`. If it is in your index, you ran an indexer pointed at the whole tree (Lab 04 does this on purpose). Rebuild the index from the top level only.

### ChromaDB errors about a locked or corrupt `data/chroma`

Stop any running server first, then delete `data/chroma/` and rebuild with `build_index.py`. The index is derived from the corpus — deleting it loses nothing except time.

## The server and Docker

### The server starts but `/health` reports `ollama_reachable: false`

The server cannot reach Ollama. If you run the server on your machine, Ollama must be running on `localhost:11434`. If you run the server in Docker, it must reach Ollama at `http://ollama:11434` — the compose file sets `OLLAMA_HOST` for this. Localhost inside a container is the container itself, not your laptop.

### `docker compose up` fails because the Ollama image cannot be pulled

Check that Docker can reach the internet and that you have disk space for the image plus the model volume. The image is `ollama/ollama`; the model downloads into the `ollama` volume on first run, so the first start takes a while.

### The UI loads but `/ask` hangs

The model is loading (first call after a restart) or the machine is short on RAM. Check the server logs and the Ollama logs. If the machine has 8 GB and a browser, an editor, and the model all running, close something.

**Next:** [Roadmap](Roadmap)
