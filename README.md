# rsky-team/.github

Org-shared **community health files** for **rsky-team** repositories — default
PR and issue templates that apply to repos which don't define their own.

> Reusable CI/release **workflows** live in
> [`rsky-team/.github-private`](https://github.com/rsky-team/.github-private)
> (kept private). This repo holds the templates and conventions.

## Contents

| Path | Purpose |
|---|---|
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Default PR template — Conventional-Commit title, test/coverage checklist. |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Bug-report and feature-request issue forms, plus `config.yml`. |

## Propagation caveat

Default community health files only propagate org-wide from a **public** `.github`
repo. If this repo stays **private**, these templates do **not** apply to other
repos automatically — copy them into each repo, or make this repo public.

## Conventions (rsky-team)

- **Conventional Commits** + squash-merge: the PR title becomes the commit and
  drives the release (`fix:` → patch, `feat:` → minor, `!` / `BREAKING CHANGE:`
  → major).
- **Tests:** unit for the domain layer, functional for endpoints.
- **CI/release** are wired via reusable workflows in `.github-private` — see its
  README for caller snippets and the `.ci/` compose convention.
