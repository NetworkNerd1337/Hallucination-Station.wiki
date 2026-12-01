# Lab 00 — Setup

Install Ollama, Python, and the models, and prove your machine is ready before you build anything.

> **Purpose:** never debug a lab before you have proven the tools work.

| Time | Level | You need first |
| --- | --- | --- |
| About 30 minutes, plus the model download | Novice | Nothing |

## What you install, and why

| Tool | What it does here |
| --- | --- |
| Ollama | Runs the local models — chat and embeddings — on `http://localhost:11434` |
| `llama3.2:3b` | The chat model. 2.0 GB download, ~6 GB RAM when loaded |
| `nomic-embed-text` | The embedding model. 274 MB, 768-dimensional vectors |
| Python 3.11+ | Everything in the repo is Python; the labs assume 3.11 or newer |
| Git | Cloning the repo |

Ollama is the only tool that is new to most learners. The rest you may already have; the check script tells you what is missing instead of making you guess.

## The hardware floor, honestly

A 3B model needs **8 GB of RAM** as a floor — the model plus the OS plus the app — and a few gigabytes of disk for the model files. CPU-only works; the cost is speed, not possibility. If your machine has 8 GB and nothing else running, the model will run. If it has 4 GB, it will not, and no setting fixes that. The check script verifies the RAM and the disk space and says so plainly.

## The check script

`check-env.sh` in the lab directory runs ten checks: Python version, Ollama installed, Ollama answering on `:11434`, the chat model present, the embedding model present, enough RAM, enough disk, Git, the corpus files, and the `station/` package importing. Fix anything it reports as FAIL and run it again until all ten pass.

The full steps, with the install commands and the expected output, are in the [lab README](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/labs/00-setup/README.md).

## Gotchas

- **"Ollama is installed but nothing answers on :11434"** usually means the service is not running. `ollama serve` starts it in the foreground; on Linux the install script sets up a systemd service, so check `systemctl status ollama` first.
- **The model download is slow** because it is 2 GB. It is a one-time download; after that the model lives on your disk and the labs never download it again.
- **"I have a GPU, do I need it?"** No. Every lab is designed CPU-first, and every "Check your work" has a GPU-free path. A GPU makes answers faster; it changes nothing else.
- **Disk space:** the two models together are about 2.3 GB, plus the Python packages. If the check script reports FAIL on disk, free space before continuing — a half-downloaded model is the most confusing failure in the series.

**Next:** [Lab 01 — First Model](Lab-01-First-Model)
