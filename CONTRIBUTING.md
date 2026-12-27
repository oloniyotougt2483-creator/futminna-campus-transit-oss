# Contributing

## Getting started
1. Open or pick an issue before starting work.
2. Fork the repository and create a branch from `main`.

## Branch naming
Format: `type/issue-number-short-description`

| Type | Use | Example |
|---|---|---|
| feat | New feature | `feat/12-live-location` |
| fix | Bug fix | `fix/18-eta-error` |
| docs | Documentation | `docs/21-api-guide` |
| chore | Maintenance | `chore/25-update-deps` |

## Conventional Commits
Format: `type(scope): description`

- `feat(api): add shuttle location endpoint`
- `fix(mobile): correct arrival time display`
- `docs: explain local setup`

Types: feat, fix, docs, style, refactor, test, chore, ci. Mark breaking changes with `!`, for example `feat(api)!: rename stop fields`.

## Pull request criteria
A pull request is merged when it:
- links to an issue
- does one thing only
- uses Conventional Commit messages
- passes all automated checks and includes tests for new behaviour
- updates documentation where needed
- contains no passwords, API keys or personal data
- is approved by at least one maintainer

By contributing you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
