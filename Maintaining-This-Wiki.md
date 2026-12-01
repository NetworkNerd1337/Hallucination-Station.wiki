# Maintaining This Wiki

How this wiki is built and published, for anyone who needs to change it.

> **Purpose:** the mechanics, so the wiki never rots because nobody knows how it works.

| Time | Level | You need first |
| --- | --- | --- |
| About 10 minutes | Novice | A checkout of the repo |

## The pattern

This wiki follows the same pattern as the rest of the lab series, and for the same reason: the wiki is a mirror, not a second source of truth.

- **Source of truth:** `docs/wiki/` in the main repository. Every page is a Markdown file there.
- **Publishing:** `.github/workflows/wiki.yml` runs on every push to `main` that touches `docs/wiki/**` (or the workflow itself), and on manual dispatch. It clones the wiki's git repository, rsyncs the pages in, commits only if something changed, and pushes.
- **The wiki editor is read-only in practice.** Any edit made in the GitHub wiki editor is overwritten on the next publish. To change a page, edit the file in `docs/wiki/` and open a pull request.

## The first-page prerequisite

A GitHub wiki's git repository does not exist until the first page is created in the Wiki tab. If the publish workflow fails at the clone step, that is why: create any first page in the Wiki tab, then re-run the workflow. The workflow fails with a clear error message saying exactly this.

## Page furniture

Every content page follows the same shape, so the wiki reads as one document:

- A one-line purpose, as a blockquote at the top.
- A Time | Level | You need first table.
- A closing **Next:** link, forming one chain: Home → Reference App → Lab 00 → … → Lab 06 → Capstone → Roadmap → Maintaining This Wiki → Home.
- Lab pages teach purpose, concepts, checkpoints, and gotchas, and link to the full lab README on GitHub. They do not duplicate the steps.
- The terminal palette — charcoal `#1A1A1A`, terminal green `#4ADE80`, bronze/amber `#C9A86A`, blue `#38BDF8` — is expressed through Mermaid `classDef` colours and shields.io badges. GitHub wikis have no custom CSS, so there is no other way to theme them.

## The sidebar and footer

`_Sidebar.md` lists the labs and the reference pages. `_Footer.md` is one line: the project name, the free-and-not-for-sale note, and the reminder that pages live in `docs/wiki/`. Both are published like any other page.

## Checking your work

- Every internal link target must exist as a file in `docs/wiki/`. A programmatic check (walk the links, confirm the targets) is part of the repo's validation — run it after adding or renaming a page.
- After a push to `main`, check that the Publish Wiki workflow run completed successfully, and open the live wiki Home page to confirm the change landed.

**Next:** [Home](Home)
