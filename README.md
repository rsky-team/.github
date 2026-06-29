# rsky-team/.github

Org-shared GitHub Actions for **rsky-team** repositories — reusable
(`workflow_call`) workflows so each repo's CI/release plumbing is a few lines
instead of a copy-pasted file.

Consumers pin a version tag (e.g. `@v1`); maintainers move that tag to roll out
updates to every repo at once.

## Workflows

| Workflow | What it does |
|---|---|
| [`ci.yml`](.github/workflows/ci.yml) | Lint (pre-commit), unit + functional tests (pytest, parallel via xdist), and a combined coverage gate. Optional docker-compose-backed dependencies. |
| [`release.yml`](.github/workflows/release.yml) | [python-semantic-release](https://python-semantic-release.readthedocs.io/): reads Conventional Commits, computes the next SemVer, tags, and cuts a GitHub Release. |
| [`pr-title.yml`](.github/workflows/pr-title.yml) | Fails the PR check unless the title is a valid Conventional Commit (the squash-merge title is the release input). |

## Usage

### CI

```yaml
# <repo>/.github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [main]
jobs:
  ci:
    uses: rsky-team/.github/.github/workflows/ci.yml@v1
    with:
      coverage-threshold: 90
      with-compose: true        # for repos whose functional tests need services
```

A pure library (no functional layer, no services):

```yaml
jobs:
  ci:
    uses: rsky-team/.github/.github/workflows/ci.yml@v1
    with:
      coverage-threshold: 100
      run-functional-tests: false
```

#### `ci.yml` inputs

| Input | Default | Purpose |
|---|---|---|
| `coverage-threshold` | `90` | combined coverage % gate |
| `run-functional-tests` | `true` | set `false` for repos with no functional layer |
| `unit-path` | `tests/unit` | unit suite location |
| `functional-path` | `tests/functional` | functional suite location |
| `pytest-args` | `-n auto --dist loadfile` | parallelism; set `""` to run serially |
| `with-compose` | `false` | bring up the `.ci/` compose stack for functional tests |
| `compose-file` | `.ci/docker-compose.yaml` | CI compose file |
| `compose-services` | `""` (all) | services to start; empty starts everything in the CI compose |
| `env-file` | `.ci/ci.env` | env exported to compose + the test process (loaded if present) |

Coverage *source* is not an input — it comes from each repo's
`[tool.coverage.run] source`.

### Release

```yaml
# <repo>/.github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
concurrency:
  group: release-${{ github.ref_name }}
  cancel-in-progress: false
jobs:
  release:
    uses: rsky-team/.github/.github/workflows/release.yml@v1
    permissions:
      contents: write
```

Per-repo release behavior lives in each repo's `[tool.semantic_release]` config.
Bumps: `fix:` → patch, `feat:` → minor, `feat!:` / `fix!:` / `BREAKING CHANGE:`
→ major.

### PR title

```yaml
# <repo>/.github/workflows/pr-title.yml
name: PR Title
on:
  pull_request:
    types: [opened, edited, reopened]
jobs:
  lint-title:
    uses: rsky-team/.github/.github/workflows/pr-title.yml@v1
    permissions:
      pull-requests: read
```

## The `.ci/` convention

Repos whose functional tests need services (Postgres, etc.) put a CI-only stack
under `.ci/`:

- **`.ci/docker-compose.yaml`** — `include:`s the repo's main compose and keeps
  the app container out (functional tests run the app in-process). Contains only
  the dependencies tests connect to.
- **`.ci/ci.env`** — env for the test process; loaded only if present.

Because the CI compose already omits the app, `with-compose: true` is enough —
no service list needed.

## Adoption prerequisites

A consuming repo needs: a committed **`uv.lock`**, a **`.pre-commit-config.yaml`**,
`[tool.coverage.run] source` set, the referenced test dirs, and (for releases) a
`[tool.semantic_release]` block.

## Versioning

- Consumers pin a major tag: `@v1`.
- Maintainers ship updates by moving the tag:
  ```bash
  git tag -f v1 -m "Reusable workflows v1" && git push -f origin v1
  ```
- Breaking changes to a workflow's interface → cut `v2` and let repos migrate.

## Access

These reusable workflows are callable from private repos in the org (Settings →
Actions → General → *Accessible from repositories in the organization* is
enabled).
