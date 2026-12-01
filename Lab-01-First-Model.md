# Lab 01 — First Model

Call a local model from Python, and learn what the parameters actually do before you build anything on top of them.

> **Purpose:** a model is a function you call, not magic — and the parameters are the controls you will use for the rest of the series.

| Time | Level | You need first |
| --- | --- | --- |
| About 45 minutes | Novice | Lab 00 — the model pulled and Ollama running |

## The ideas

**A chat call is a list of messages.** Each message has a role — `system`, `user`, `assistant` — and the model reads the whole list. The system message is where the app's instructions live; the user message is the question. Everything in this series is a variation on that shape.

**Temperature controls randomness, not intelligence.** At 0 the model picks the most likely next word every time — same prompt, same answer. At 0.7 it samples, so the same prompt gives different answers. For a question-answering app you want temperature low (0.2 in the labs): you are asking for facts, not poetry.

**Context length is the model's working memory.** It is the maximum number of tokens the model can see at once — prompt plus answer. Exceed it and the oldest tokens fall off silently. Retrieval exists largely because of this limit: you cannot paste a whole library into the prompt, so you paste the four chunks that matter.

**Streaming is a user-experience choice, not a model choice.** The same call with `stream=True` returns the answer word by word. The final text is identical; the user just sees it sooner. Lab 01 shows both, and the app in Lab 06 uses streaming in the UI for exactly that reason.

## What a local model can and cannot do well

It can: answer from text you give it, summarise, rephrase, follow a clear format, and refuse when the text does not contain the answer — if you tell it to.

It cannot: know things it was not trained on, do arithmetic reliably, or tell you when it is guessing. Every later lab exists because of that last one: retrieval gives it the facts, evals catch the guessing, and guardrails stop it acting on instructions it finds in documents.

## Checkpoints

- `first_chat.py` gets a real answer from `llama3.2:3b` on your machine.
- `stream_chat.py` prints the same answer token by token.
- You can explain, in one sentence, what changing the temperature from 0.2 to 0.9 does to the answer.

The full steps, with the code and the expected output, are in the [lab README](https://github.com/NetworkNerd1337/Hallucination-Station/blob/main/labs/01-first-model/README.md).

## Gotchas

- **"Connection refused on :11434"** means Ollama is not running — go back to Lab 00's troubleshooting before debugging your code.
- **The first answer is slow.** The model loads into RAM on the first call after a restart, which can take tens of seconds on CPU. The second call is the real speed.
- **Temperature 0 is not a guarantee.** A model at temperature 0 is deterministic for the same prompt on the same model version, but a different model version or a different prompt gives a different answer. Determinism is a property of the setup, not of the model.

**Next:** [Lab 02 — RAG](Lab-02-RAG)
