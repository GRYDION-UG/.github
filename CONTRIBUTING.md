# Contributing to GRYDION-UG

Thank you for helping improve how we work across the organization. This repo holds the public org profile and shared GitHub standards — not product code.

For the full reference, see [`docs/github-workflow-standards.md`](docs/github-workflow-standards.md). This document is the short version for day-to-day contributions here.

## What belongs in this repo

| Change | Where to edit |
|--------|---------------|
| Public org description | [`profile/README.md`](profile/README.md) |
| Workflow standards (branching, PRs, issues) | [`docs/github-workflow-standards.md`](docs/github-workflow-standards.md) |
| Repo index and links | [`README.md`](README.md) |
| This guide | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

Product code, dashboards, and simulators belong in their own repositories (`GRYDGUARD`, `GRYDMASTER`, etc.), not here.

## Before you start

1. Open an issue or start a Discussion if the change is non-trivial or might affect multiple repos.
2. For contested workflow rules, discuss first — then open a PR once there is agreement.
3. Do not commit secrets, credentials, or customer data.

## Branch and commit workflow

```bash
git checkout main
git pull origin main
git checkout -b feature/short-description   # or fix/ or docs/
```

- No direct commits to `main`.
- Rebase onto `main` before opening a PR.
- Commit format: `type: short description` — e.g. `docs: clarify issue label conventions`.
- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

## Pull requests

Every PR should include:

- **What** changed (files and sections affected).
- **Why** the change is needed.
- A link to the related issue or Discussion, if one exists.

Use `Closes #<issue-number>` in the PR description when the PR resolves an issue.

- Squash merge is the default.
- At least one approval is required when other contributors are available.
- Delete the branch after merge.

## Issues vs Discussions

| Use **Issues** for | Use **Discussions** for |
|--------------------|-------------------------|
| Bugs and fixes | Design questions not yet decided |
| Features with clear acceptance criteria | Org-wide process proposals |
| Tasks with a single owner | Recording a decision and its reasoning |

Once a Discussion produces actionable work, open an issue and link back to the thread.

## Code review

- Correctness first, style second.
- Say so explicitly if you cannot review the substance of a change.
- Use suggestions for debatable points; block only on real problems.

## Questions

Open a Discussion in this repo or reach out to the team maintainer. Propose amendments to these guidelines the same way you would any other change — as a PR.
