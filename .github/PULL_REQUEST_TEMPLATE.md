## Summary

<!-- What does this PR do, and why? -->

## Release impact

The release is decided by this PR's **title** (it becomes the squash commit) —
nothing in this template affects it:

- `fix:` → patch · `feat:` → minor · `feat!:` / `fix!:` / `BREAKING CHANGE:` → major
- `chore` / `docs` / `ci` / `refactor` / `test` / `style` → no release

A PR-title check enforces a valid Conventional Commit before merge.

## Checklist

- [ ] PR title is a valid Conventional Commit
- [ ] Tests added/updated (unit for domain, functional for endpoints)
- [ ] Lint / pre-commit hooks pass
- [ ] Coverage stays at or above the repo's gate
- [ ] Docs updated if behavior changed

## Related issues

<!-- e.g. Closes #123 -->
