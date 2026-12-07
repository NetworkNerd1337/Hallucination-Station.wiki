# Hallucination Station

Build an LLM app that earns your trust.

This wiki is the map: where to start, what each lab covers, and a few reference pages. The full overview, prerequisites and setup notes are in the [README](https://github.com/NetworkNerd1337/Hallucination-Station#readme).

[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat)](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/LICENSE) [![CI](https://img.shields.io/github/actions/workflow/status/NetworkNerd1337/Hallucination-Station/ci.yml?branch=main&label=CI&style=flat)](https://github.com/NetworkNerd1337/Hallucination-Station/actions)

## Pick a path

| If you are… | Start here |
| --- | --- |
| New to LLMs entirely | [Lab 00: Setup](Lab-00-Setup) (do it first, then [Lab 01: First Model](Lab-01-First-Model)) |
| A developer who has called an API before | [Lab 02: RAG](Lab-02-RAG), then [Lab 03: Evals](Lab-03-Evals) |
| Worried about what the app will do wrong | [Lab 04: Prompt Injection](Lab-04-Prompt-Injection) |
| Want to understand the app before touching anything | [The Reference App](The-Reference-App) |
| Building your own copy of the labs | [Lab 00: Setup](Lab-00-Setup) |
| Looking something up | [Glossary](Glossary) or [Troubleshooting](Troubleshooting) |
| Want the whole journey in order | [Reading Order](Reading-Order) |

## The labs

One app, progressively built and hardened. Every lab after Lab 01 builds the same reference app.

| Lab | What you do | What you learn |
| --- | --- | --- |
| [00: Setup](Lab-00-Setup) | Install Ollama, Python, pull the model; verify your machine | The toolchain, and how to prove it works |
| [01: First Model](Lab-01-First-Model) | Call a local model from Python; prompts, temperature, streaming | What a local model can and cannot do |
| [02: RAG](Lab-02-RAG) | Chunk a real corpus, embed it, retrieve, answer with sources | Retrieval-augmented generation |
| [03: Evals](Lab-03-Evals) | Score answers for groundedness; a fixed question set | Evaluating without a human in the loop |
| [04: Prompt Injection](Lab-04-Prompt-Injection) | Poison a document, watch the app leak, then defend it | Guardrails and instruction hierarchy |
| [05: Cost & Observability](Lab-05-Cost-and-Observability) | Count tokens, log runs, measure latency and speed | What a local model actually costs |
| [06: Shipping](Lab-06-Shipping) | API, minimal UI, Docker, versioned prompts and models | Turning the app into something you can run |
| [Capstone](Capstone) | Build the complete app, break it three ways, detect and recover | Everything, end to end |

## The workflow

One loop, every lab: ask it, read what it actually said, check it against the sources, fix the prompt or the data, and prove the fix with the evals.

```mermaid
flowchart LR
    classDef code fill:#1A1A1A,stroke:#4ADE80,stroke-width:2px,color:#E5E5E5
    classDef gate fill:#1A1A1A,stroke:#C9A86A,stroke-width:2px,color:#E5E5E5
    classDef live fill:#0F2A4A,stroke:#38BDF8,stroke-width:2px,color:#E5E5E5
    classDef you fill:#14532D,stroke:#22C55E,stroke-width:2px,color:#E5E5E5
    YOU[You: ask a question]:::you --> ASK[App retrieves chunks]:::code
    ASK --> MODEL[Model answers from the chunks]:::live
    MODEL --> CHECK[Eval checks the answer]:::gate
    CHECK --> FIX[Fix the prompt or the data]:::gate
    FIX --> YOU
```

See [The Reference App](The-Reference-App) for the app itself: its pieces, its endpoints, and what "healthy" looks like.

## Answers

**Spoiler warning.** This repo has no answer key, so there is no file to avoid. The scripts in each lab folder are the working code the labs run, `station/` is the app under test (`station/answer.py` is the app's retrieve and answer step, not a solution), and `labs/capstone/verify.sh` reports pass or fail.

Reading ahead in a lab's README can still give away its steps, so work through the labs in order.

Try each lab on your own first. Using these when you are truly stuck is fine.

## The series

This is one of six labs in the Cloud Ops Series. Same formula every time: one thing, built up lab by lab, on your laptop, for $0. Pick any of them, start at Lab 00, and go in order inside that repo. You don't need to have done the others first.

- [Breaking Prod](https://github.com/NetworkNerd1337/Breaking-Prod): network automation with Python, Netmiko and Ansible
- [Deploy on Friday](https://github.com/NetworkNerd1337/Deploy-on-Friday): CI/CD, shipping a Flask app through a real pipeline
- [State of Confusion](https://github.com/NetworkNerd1337/State-of-Confusion): Terraform and infrastructure as code, against LocalStack
- **Hallucination Station** (this repo): LLM apps on local models (RAG, evals, prompt injection)
- [Assume Breach](https://github.com/NetworkNerd1337/Assume-Breach): blue-team detection with Wazuh, Atomic Red Team and Sigma
- [CrashLoopBackOff](https://github.com/NetworkNerd1337/CrashLoopBackOff): Kubernetes, broken on purpose

More series live on the [Learning Labs](https://ryanthomashuff.com/learning-labs/) page.
