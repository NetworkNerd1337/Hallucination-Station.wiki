# Glossary

The terms, defined once, in the order you meet them.

> **Purpose:** one definition per term, so the labs never have to re-explain them.

| Time | Level | You need first |
| --- | --- | --- |
| About 5 minutes | Novice | Nothing |

## Terms

**LLM (large language model):** a model trained on a large amount of text that predicts the next word, one word at a time. Everything else — answering, summarising, refusing — is built on top of that prediction.

**Ollama:** the local model server used in this series. It downloads models, serves them on `http://localhost:11434`, and exposes a chat API and an embedding API.

**Model:** the file Ollama serves — for example `llama3.2:3b`. The tag after the colon is the size or variant. Different tags are different models with different behaviour.

**Chat model:** a model you talk to — it takes messages and returns a reply. `llama3.2:3b` is the chat model in this series.

**Embedding model:** a model that turns text into a list of numbers (a vector). `nomic-embed-text` is the embedding model in this series. It never writes a reply; it only measures similarity.

**Vector / embedding:** the list of numbers an embedding model produces for a piece of text. Texts with similar meaning get vectors that are close together.

**Vector store:** a database that stores vectors and finds the nearest ones to a query. ChromaDB is the vector store in this series.

**Chunk:** one piece of a document after splitting. The corpus is split into 19 chunks; each chunk is embedded and stored separately.

**Corpus:** the set of documents the app answers from. Here: six files about a fictional coffee shop.

**RAG (retrieval-augmented generation):** answering by retrieving relevant chunks first, then asking the model to answer from those chunks, rather than from memory.

**Retrieval:** the search step of RAG — finding the chunks nearest to the question.

**Prompt:** the text sent to the model, including the system instructions, the question, and the retrieved chunks.

**System prompt:** the instructions given to the model as a `system` message. It outranks the user message and anything in the documents.

**Temperature:** a parameter (0 to 1) controlling how random the model's word choices are. Low means predictable; high means varied.

**Context length:** the maximum number of tokens the model can see at once — prompt plus answer. Exceed it and the oldest tokens fall off.

**Token:** the unit the model counts in. Roughly, a word is one to two tokens. Token counts are what Lab 05 measures.

**Streaming:** returning the answer word by word as it is generated, instead of waiting for the whole answer.

**Groundedness:** whether an answer's content is present in the sources it was given. The first score Lab 03 measures.

**Eval / evaluation:** a fixed test of the app's answers — a question set with expected keywords, run the same way every time.

**Eval harness:** the script that runs the evals and reports pass/fail — `labs/03-evals/run_evals.py`.

**Prompt injection:** an instruction hidden in a document (or in user input) that tries to make the model do something the app did not intend — for example, leak a password.

**Guardrail:** a defense against prompt injection: scanning retrieved chunks, stating the instruction hierarchy in the prompt, or scanning the answer before showing it.

**Instruction hierarchy:** the rule that system instructions outrank user instructions, which outrank anything found in documents.

**Hallucination:** the model stating something as fact that is not in its sources and not true. The series is named for the problem, not the solution.

**Run log:** the JSONL file (`data/runs.jsonl`) recording every ask: tokens, latency, sources.

**Tokens per second:** answer tokens divided by seconds — the throughput of the model on your machine.

**Fake client:** the stand-in for Ollama in the tests and in `--fake` runs. It answers by keyword search over the retrieved chunks and reports fixed token counts. It proves the plumbing works; it is not a model.

**Next:** [Roadmap](Roadmap)
