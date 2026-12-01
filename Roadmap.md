# Roadmap

Where Hallucination Station could go next. Everything here is **planned**, not promised — an idea is listed when it is worth building, and built when someone has the time to build it properly.

> **Purpose:** the future of the series, in the open, so you can see what is coming and what is not.

| Time | Level | You need first |
| --- | --- | --- |
| About 5 minutes | Novice | Nothing |

## Planned

- **Agents and tools — planned.** Give the model tools to call — a calculator, a search function, a calendar — and teach it when to use them and when to answer from the documents instead. The hard part is not calling the tool; it is knowing the answer came from the tool and not from the model's memory.
- **Fine-tuning on a tiny dataset — planned.** Take the eval question set, turn it into training data, and fine-tune a small model on it. The lesson is what fine-tuning can and cannot fix: it teaches style and format, not facts, and the evals are the proof.
- **Multi-model comparison — planned.** Run the same eight eval questions against two or three models and compare the scores, the speed, and the RAM. The capstone already swaps in `llama3.2:1b`; this turns the swap into a proper comparison with a scoreboard.
- **Production deployment track — planned.** What changes when the app leaves the laptop: authentication, rate limiting, a real database for the run log, monitoring the evals on a schedule, and what to do when the eval score drops in production.
- **Voice input — planned.** Speak the question, hear the answer. The interesting part is not the speech-to-text; it is that spoken questions are phrased differently from typed ones, and the retrieval has to cope with that.

## Deliberately not planned

- **A hosted version of the app.** The whole point is that it runs on your laptop with no account and no bill. A hosted version would be a different project.
- **A bigger corpus.** The six-file corpus is small on purpose — you can hold it in your head. A bigger corpus teaches scale, not concepts, and scale is a different lab.

## The series

Hallucination Station is the fourth lab in the series. The others are [Breaking Prod](https://github.com/NetworkNerd1337/Breaking-Prod) (network automation), [Deploy on Friday](https://github.com/NetworkNerd1337/Deploy-on-Friday) (CI/CD), and [State of Confusion](https://github.com/NetworkNerd1337/State-of-Confusion) (Terraform).

**Next:** [Maintaining This Wiki](Maintaining-This-Wiki)
