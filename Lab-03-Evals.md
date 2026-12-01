# Lab 03 — Evals

Score the app's answers without a human in the loop: groundedness, a fixed question set, and a regression harness you run every time you change a prompt.

> **Purpose:** "it seemed fine" is not an evaluation. A number you can re-run is.

| Time | Level | You need first |
| --- | --- | --- |
| About 1 hour | Novice | Lab 02 — the index built and `ask.py` working |

## The ideas

**Groundedness is the one score that matters first.** Is the answer's content in the sources it was given? A grounded answer can still be wrong — the wrong chunk can be faithfully quoted — but an ungrounded answer is invented, and invented is the failure mode this whole series is about. The labs score groundedness by content-word overlap between the answer and the retrieved chunks, with a threshold of 0.5. That threshold is a judgement call, and the lab says so.

**A fixed question set is the regression test.** Eight questions, each with expected keywords and a kind: six answerable, two that must be refused ("What is the CEO's salary?", "What is the Wi-Fi password for the airport lounge?"). Change the prompt, change the model, change the chunk size — run the same eight questions and see what moved. A prompt change that fixes one question and breaks two is a worse prompt.

**"Good" is a threshold you choose, not a property of the model.** The harness reports pass/fail per question and exits non-zero on any failure, so it works in CI. What counts as passing — which keywords, what groundedness threshold — is a decision the lab asks you to make deliberately, because in production it is a decision someone will ask you to defend.

**Evals measure the system, not the model.** The score reflects the model, the prompt, the retrieval, and the corpus together. When a question fails, the harness tells you which part to look at: missing keywords with high groundedness means the wrong chunk was retrieved; low groundedness means the model invented something.

## Checkpoints

- `run_evals.py --fake` passes 8/8 and exits 0 — this proves the harness works, with no model needed.
- `run_evals.py` against the real model passes, or you can say exactly which question failed and why.
- You changed one word in the system prompt, re-ran the harness, and can say whether the change helped or hurt.

The full steps, with the code and the expected output, are in the [lab README](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/labs/03-evals/README.md).

## Gotchas

- **The fake is not the model.** `--fake` uses a keyword-search stand-in that always passes by construction on a well-built index. It proves the harness works. The real model is the thing being measured, and its score is the one that counts.
- **Keyword checks are brittle by design.** An answer that says "seven in the morning" instead of "7am" fails the keyword check while being correct. That is a known limit of keyword evals, and the lab discusses what to do about it (add the synonym, or move to a judge model — which is a Roadmap item, not this lab).
- **A passing eval does not mean the app is safe.** It means the app answers these eight questions well. Lab 04 is about the questions nobody wrote down.

**Next:** [Lab 04 — Prompt Injection](Lab-04-Prompt-Injection)
