# Hallucination Station

Build LLM apps that actually work — on your laptop, with a local model, no cloud bill, and no excuses.

Hallucination Station is a set of hands-on labs for **novice to intermediate** learners. You build one small document-question-answering app ("ask your docs") against a local model, piece by piece, lab by lab — retrieval, evaluation, prompt-injection defenses, cost tracking, and shipping — until the app is complete and you have broken it on purpose and recovered it. Every lab runs against real tools. Nothing here is simulated, and nothing here costs money.

Part of the Breaking Prod lab venture. Each series stands alone — pick any one, in any order. [Breaking Prod](https://github.com/NetworkNerd1337/Breaking-Prod) (network automation) automated a network, [Deploy on Friday](https://github.com/NetworkNerd1337/Deploy-on-Friday) (CI/CD) automated shipping, and [State of Confusion](https://github.com/NetworkNerd1337/State-of-Confusion) (Terraform) automated the cloud; this one builds the app that ships into all of it.

[![Labs](https://img.shields.io/badge/labs-8-brightgreen?style=flat)](Contents) [![Cost](https://img.shields.io/badge/cost-%240-brightgreen?style=flat)](Contents) [![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat)](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/LICENSE) [![CI](https://img.shields.io/github/actions/workflow/status/NetworkNerd1337/Hallucination-Station/ci.yml?branch=main&label=CI&style=flat)](https://github.com/NetworkNerd1337/Hallucination-Station/actions)

## Who this is for

- Anyone who has played with a chatbot and wants to know what is actually happening underneath it.
- Developers who have been told to "just add AI" and want to build something they can defend in a review.
- Anyone curious about LLMs who would rather learn by building a real app than by reading about one.

You do not need a cloud account, a GPU, or any paid service. You need a laptop with 8 GB of RAM and a few gigabytes of free disk.

## Pick a path

| If you are… | Start here |
| --- | --- |
| New to LLMs entirely | [Lab 00 — Setup](Lab-00-Setup) (do it first, then [Lab 01 — First Model](Lab-01-First-Model)) |
| A developer who has called an API before | [Lab 02 — RAG](Lab-02-RAG), then [Lab 03 — Evals](Lab-03-Evals) |
| Worried about what the app will do wrong | [Lab 04 — Prompt Injection](Lab-04-Prompt-Injection) |
| Want to understand the app before touching anything | [The Reference App](The-Reference-App) |
| Building your own copy of the labs | [Lab 00 — Setup](Lab-00-Setup) |
| Looking something up | [Glossary](Glossary) or [Troubleshooting](Troubleshooting) |
| Want the whole journey in order | [Reading Order](Reading-Order) |

## The labs

One app, progressively built and hardened. Every lab after Lab 01 builds the same reference app.

| Lab | What you do | What you learn |
| --- | --- | --- |
| [00 — Setup](Lab-00-Setup) | Install Ollama, Python, pull the model; verify your machine | The toolchain, and how to prove it works |
| [01 — First Model](Lab-01-First-Model) | Call a local model from Python; prompts, temperature, streaming | What a local model can and cannot do |
| [02 — RAG](Lab-02-RAG) | Chunk a real corpus, embed it, retrieve, answer with sources | Retrieval-augmented generation |
| [03 — Evals](Lab-03-Evals) | Score answers for groundedness; a fixed question set | Evaluating without a human in the loop |
| [04 — Prompt Injection](Lab-04-Prompt-Injection) | Poison a document, watch the app leak, then defend it | Guardrails and instruction hierarchy |
| [05 — Cost & Observability](Lab-05-Cost-and-Observability) | Count tokens, log runs, measure latency and speed | What a local model actually costs |
| [06 — Shipping](Lab-06-Shipping) | API, minimal UI, Docker, versioned prompts and models | Turning the app into something you can run |
| [Capstone](Capstone) | Build the complete app, break it three ways, detect and recover | Everything, end to end |

## The workflow

One loop, every lab: ask it, read what it actually said, check it against the sources, fix the prompt or the data, and prove the fix with the evals.

```mermaid
flowchart LR
    classDef code fill:#1A1A1A,stroke:#4ADE80,stroke-width:2px,color:#E5E5E5
    classDef gate fill:#1A1A1A,stroke:#C9A86A,stroke-width:2px,color:#E5E5E5
    classDef live fill:#0F2A4A,stroke:#38BDF8,stroke-width:2px,color:#E5E5E5
    classDef you fill:#14532D,stroke:#22C55E,stroke-width:2px,color:#E5E5E5
    YOU[You — ask a question]:::you --> ASK[App retrieves chunks]:::code
    ASK --> MODEL[Model answers from the chunks]:::live
    MODEL --> CHECK[Eval checks the answer]:::gate
    CHECK --> FIX[Fix the prompt or the data]:::gate
    FIX --> YOU
```

See [The Reference App](The-Reference-App) for the app itself: its pieces, its endpoints, and what "healthy" looks like.

## Current state

| Item | State |
| --- | --- |
| Labs | v1 shipped — Labs 00–06 and the capstone, all eight |
| Reference app | Local LLM stack on your laptop — Ollama, llama3.2:3b, nomic-embed-text, ChromaDB |
| CI | Passing on `main` |
| Wiki | This wiki — pages live in `docs/wiki/`, published on push to `main` |

## Free, and not for sale

This project exists because the knowledge to build with LLMs should not be locked behind a paywall, a certification, or an API bill. Nothing here is sold. If it helps you, the best way to pay it back is to share it with someone who needs it, or to open an issue when something is wrong.

## Where this wiki comes from

These pages live in the repository under `docs/wiki/`, and a workflow (`.github/workflows/wiki.yml`) publishes them here on every push to `main`. That means edits made in the wiki editor are overwritten — to fix a page, edit the file in `docs/wiki/` and open a pull request. See [Maintaining This Wiki](Maintaining-This-Wiki).

**Next:** [The Reference App](The-Reference-App)
