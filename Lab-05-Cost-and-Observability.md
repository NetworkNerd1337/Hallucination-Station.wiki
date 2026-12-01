# Lab 05 — Cost & Observability

Count the tokens, measure the time, and keep a log — because a local model is free in money and expensive in everything else.

> **Purpose:** you cannot manage what you do not measure, and "local" does not mean "free".

| Time | Level | You need first |
| --- | --- | --- |
| About 45 minutes | Novice | Lab 02 — the app answers questions |

## The ideas

**Local models have a cost: time, RAM, and tokens per second.** There is no API bill, but there is a machine doing work. A question that takes 8 seconds on CPU costs the user 8 seconds, and a prompt that is twice as long costs roughly twice as long. Token counting is how you see that cost before the user feels it.

**Ollama tells you the token counts.** Every response carries `prompt_eval_count` and `eval_count` — the tokens in and the tokens out — and `total_duration`. Lab 05 reads those fields directly. No tokenizer library is needed, and the lab explains why that matters: counting with a different tokenizer than the model uses gives you a different number.

**Tokens per second is the number to watch.** It is the throughput of your machine for this model: answer tokens divided by seconds. On CPU with a 3B model, expect tens of tokens per second, not hundreds. If it drops, something changed — the model is competing for RAM, the prompt got longer, or the machine is doing something else.

**A run log is the cheapest observability there is.** Every ask appends one JSON line to `data/runs.jsonl`: the question, the answer, the sources, the token counts, the latency. It is the record you reach for when someone says "the app was slow yesterday" or "it gave a weird answer on Tuesday". The server in Lab 06 serves it back as `/stats`.

## Checkpoints

- `measure.py` runs the eight eval questions and prints per-question tokens and speed, plus a summary.
- `data/runs.jsonl` exists and has one line per ask, and you can read it.
- You know your machine's tokens-per-second for this model, and you know what would make it worse.

The full steps, with the code and the expected output, are in the [lab README](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/labs/05-cost-and-observability/README.md).

## Gotchas

- **Prompt tokens dwarf answer tokens.** The retrieved chunks are most of the prompt. Adding more chunks (n_results 4 → 8) roughly doubles the prompt cost for a small gain in recall. That is a real tradeoff, and the run log is how you see it.
- **The fake's numbers are fake.** `--fake` reports a fixed 400 ms per call. It proves the logging works. Your machine's numbers will be different, and they are the ones that matter.
- **Latency on the first call lies.** The model loads into RAM on first use after a restart, so the first ask is slow and the rest are representative. Measure the steady state, not the cold start.

**Next:** [Lab 06 — Shipping](Lab-06-Shipping)
