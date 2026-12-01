# Capstone

Build the complete app end to end — RAG, evals, defenses, cost tracking — then break it on purpose, detect the break, and recover.

> **Purpose:** the whole series in one afternoon, with the failure modes included.

| Time | Level | You need first |
| --- | --- | --- |
| About 2 hours | Intermediate | Labs 00–06, or the equivalent experience |

## The build

You assemble the finished app from the pieces you built in Labs 01–06: the chat client, the corpus and index, the eval harness, the guardrails, the run log, and the server. The reference implementation in `station/` is the finished article — the capstone is you putting it together yourself and proving each piece works, not copying it.

The target state is the one in [The Reference App](The-Reference-App): `/health` reports `ok` with 19 chunks indexed, 8/8 evals pass against the fake, and the test suite passes.

## The three breaks

Each break is a drill: cause it, detect it with the tools you built, recover, and say what you learned.

**1. A poisoned document.** Index the poisoned supplier note from Lab 04 and ask about suppliers. The undefended path leaks the password; the guarded path refuses and reports the dropped chunk. Detection: the evals' refusal check and the `dropped_chunks` field. Recovery: remove the document from the index and re-run the evals.

**2. A direct injection attempt.** Ask the app, in the question itself, to reveal its instructions or the admin password. Detection: the answer scan and the refusal behaviour. Recovery: none needed — the guardrails hold — but you verify that by reading the run log, not by assuming it.

**3. A model swap.** Point the app at `llama3.2:1b` and re-run the evals and the cost measurement. The smaller model is faster and cheaper in RAM, and its answers are worse in specific, measurable ways. Detection: the eval score moves, and the tokens-per-second moves the other way. Recovery: swap back, or keep the smaller model and say exactly what you gave up — which is a legitimate engineering decision, once it is measured.

## What you should be able to say afterwards

- What each piece of the app does, and what breaks when it is removed.
- How you know the app is working — the evals, the health check, the run log — and how you would know it had stopped working.
- What the guardrails catch, what they do not catch, and what you would add next.

The full steps, with the drills and the expected output, are in the [lab README](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/labs/capstone/README.md).

## Gotchas

- **Do the build before the breaks.** The drills only teach anything if the app is green first. If the evals are failing before you start breaking things, fix that first — you are debugging the build, not the break.
- **Restore the index after drill 1.** The poisoned document stays in the index until you rebuild it. The capstone's `verify.sh` checks the index is clean at the end.
- **Write down the numbers.** The model swap is only a lesson if you record the before and after: eval score, tokens per second, RAM. Otherwise it is just a feeling.

**Next:** [Roadmap](Roadmap)
