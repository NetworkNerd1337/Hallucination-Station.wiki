# Contributing

How to improve the labs, fix a page, or add a lab.

> **Purpose:** the rules for changing this repo, so contributions stay consistent with what is already here.

| Time | Level | You need first |
| --- | --- | --- |
| About 10 minutes to read | Novice | A checkout of the repo |

## The rules that matter

- **No placeholders.** No unfinished markers, filler text, or "coming soon" anywhere — in code, in lab READMEs, or in the wiki. If something is not done, it is not merged.
- **No AI attribution.** Do not add any credit line naming an AI assistant, in files or in commit messages. The repo reads as its author's project.
- **Verify before you claim.** If you write that a version exists, a command works, or a number is true, check it against the live source first and note the check in `VERIFICATION.md`. Do not assert versions or model names from memory.
- **Label example output as an example.** Anything not observed live is labelled. The labs never present a guessed output as a real run.
- **Every lab README teaches.** Steps alone are not enough — each lab explains the concept, the checkpoints, and the gotchas.
- **The fake stays a fake.** The test double in `station/fake.py` is for plumbing and for `--fake` runs. Do not make it smarter than a keyword search, and do not let a test pass only because the fake is clever.

## How to change a lab

1. Edit the lab README and any code it uses, in the same change.
2. Run the full validation: `python -m py_compile` on all `.py` files, `pytest station/tests`, `bash -n` on all `.sh` files, `yaml.safe_load` on all YAML.
3. If you changed the corpus or the chunking, re-run the evals with `--fake` and record the result.
4. If you changed a fact (a version, a model name, a size), update `VERIFICATION.md` with the source and the date.

## How to change the wiki

Wiki pages live in `docs/wiki/` and are published to the GitHub wiki on every push to `main` by `.github/workflows/wiki.yml`. **Do not edit pages in the wiki editor** — the next push overwrites them. Edit the file in `docs/wiki/` and open a pull request. See [Maintaining This Wiki](Maintaining-This-Wiki) for the mechanics.

Every content page has a one-line purpose, a Time | Level | You need first table, and a closing **Next:** link that keeps the chain intact: Home → Reference App → Lab 00 → … → Lab 06 → Capstone → Roadmap → Maintaining This Wiki → Home. If you add a page, put it in the chain and update `_Sidebar.md`.

## Reporting a problem

Open an issue with the lab, the command, the output, and what you expected. "It didn't work" is not enough to fix anything; the output is the diagnosis.

**Next:** [Roadmap](Roadmap)
