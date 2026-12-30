# CLAUDE.md: silkhive

_Last verified: 2026-12-06._

silkhive is a near-empty repo (a README, the MIT LICENSE and a `notes` plan) for a website built on a purchased theme. The product and owning unit are reserve (Commander cmd-reserve); the repo does not say otherwise.

## Build, test, run, ship

- There is no build, test or run command yet. There is no `package.json`, `Dockerfile`, `pyproject.toml` or `.gitlab-ci.yml`. Do not invent one.
- No CI and no deploy path exist. Nothing lands in Argo CD or a namespace. Once CI exists, CI builds: never build locally. Until then the MR pipeline is empty, so say so on the MR and ship it with `hyperharness ship --no-wait`.
- The `notes` plan says the theme goes to GitHub Pages, but the remote is git.developerdojo.org and no Pages config is in the repo. Treat the Pages target as unset until a decision is recorded.

## Layout and traps

- `README.md`: one heading only. Expand it when the site has a real purpose.
- `notes`: the working plan (theme pick, Pages upload, page selection, nav bar, market research, copy, photos). It is a task list, not documentation. Keep it as the plan until its items are done.
- `LICENSE`: MIT, copyright 2021 Tao Fruit. Do not change it.
- The theme is not in the repo yet. Do not add theme files or photos without a decision on the item.
- Git history is short: a merge of an `instruction.md` PR (#1) and an initial commit.

## Decisions

- No ADRs exist (no `docs/adr`). Record the first binding decision as an ADR when one is made.

## Standards

- Fleet standards: `~/.claude/CLAUDE.md`. Ownership statement: `src/hyperharness/prompts/ownership.md` in hypervoid/hyperharness. Do not copy either here.
- No secrets, client material or employer material in this repo. Names only.
