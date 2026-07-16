# GitHub Workflow Standards

**Status:** Draft for review
**Scope:** All repositories under the company GitHub organization
**Last updated:** 2026-07-16

This document defines how we use GitHub Issues, Discussions, repositories, and branches. The goal is consistency across projects, not bureaucracy. If a rule below gets in the way of shipping, flag it and we will adjust it.

---

## 1. Repository Structure

### 1.1 Naming
- Repository names use lowercase, hyphen-separated words. Example: `grydguard-dashboard`, not `GrydGuard_Dashboard`.
- One repository per deployable product or clearly separable service. Avoid dumping unrelated tools into one "misc" repo.

### 1.2 Required files
Every repository must have:
- `README.md`: what the project is, how to run it locally, how to deploy it.
- `LICENSE`: even if private, so the terms are unambiguous if that changes later.
- `.gitignore`: appropriate to the stack (Node, Python, etc).
- `CONTRIBUTING.md`: short version of this document, tailored to the repo if needed.

### 1.3 Visibility
- Default to private repositories.
- A repo is only made public after explicit sign off, since public repos carry IP and security implications.

### 1.4 Access
- Access is granted by team, not by individual, wherever GitHub team permissions allow it. Individual grants are the exception, not the rule.

---

## 2. Branching Strategy

We use a simple trunk-based model. It is easier to enforce than GitFlow and fits a small team.

### 2.1 Branches
- `main`: always deployable. Nothing broken lives here.
- `feature/<short-description>`: new work. Example: `feature/voltage-optimizer-ui`.
- `fix/<short-description>`: bug fixes. Example: `fix/mlflow-docker-timeout`.
- `hotfix/<short-description>`: urgent production fixes, branched directly from `main`, merged back into `main` immediately after review.

### 2.2 Rules
- No direct commits to `main`. All changes go through a pull request.
- Branches are deleted after merge. A stale branch list is a sign nobody is cleaning up.
- Keep branches short lived. If a feature branch is open for more than two weeks, either merge behind a flag or split the work into smaller pieces.
- Rebase onto `main` before opening a pull request, so review happens on a clean diff.

### 2.3 Commit messages
- Format: `type: short description`, using types `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
- Example: `fix: correct sign error in reactive power calculation`.
- Keep the first line under 72 characters. Add detail in the body if needed.

---

## 3. Pull Requests

- Every pull request needs at least one reviewer approval before merge, except for solo repos where the author is the only contributor. In that case, self merge is fine, but the PR description should still explain the change for the historical record.
- PR description should state what changed and why, not just what. Link the related issue.
- Squash merge is the default, so `main` history stays readable. Use a regular merge only when preserving individual commits genuinely matters, for example a multi-step migration.
- CI must pass before merge. If there is no CI configured yet for a repo, that is itself an issue to open, not a reason to skip the check.

---

## 4. GitHub Issues

Issues are for tracked, actionable work: bugs, features, tasks. They are not for open ended conversation. That belongs in Discussions (section 5).

### 4.1 When to open an issue
- A bug that needs fixing.
- A feature or change that needs building.
- A task with a clear owner and a clear "done" state.

### 4.2 Structure
- Title: short and specific. "Dashboard crashes on load with empty dataset", not "Bug".
- Body: what happened, expected behavior, steps to reproduce (for bugs), or acceptance criteria (for features).
- Labels: at minimum, a type label (`bug`, `feature`, `task`, `question`) and, where relevant, a priority label (`p0`, `p1`, `p2`).
- Assignee: every open issue that is actively being worked on should have exactly one assignee. Unassigned issues are backlog, not in progress.

### 4.3 Closing
- Close via the PR that resolves it, using `Closes #<issue-number>` in the PR description, so the link is automatic.
- If an issue is closed without a fix, for example because it is a duplicate or no longer relevant, say why in a comment before closing.

---

## 5. GitHub Discussions

Discussions are for anything that is not yet a concrete, assignable task: design questions, architecture proposals, "should we do X", retrospectives, decisions that need input from more than one person.

### 5.1 When to use Discussions instead of Issues
- You are not yet sure the thing should be built. Discuss first, then open an issue once there is a decision.
- The topic affects more than one repo or the team as a whole.
- You want a record of a decision and the reasoning behind it, for future reference.

### 5.2 Categories
- **Ideas:** early proposals, not yet decided.
- **Q&A:** questions about how something works, with a marked accepted answer.
- **Decisions:** closed loop discussions where the outcome is recorded at the top once settled. Do not delete the debate, since the reasoning is often as useful as the conclusion.

### 5.3 Converting to an issue
Once a discussion produces a concrete, actionable outcome, open an issue and link back to the discussion. Do not let actionable work sit in a discussion thread indefinitely.

---

## 6. Code Review Standards

- Review for correctness first, style second. Style disagreements that are not covered by a linter should not block a merge, raise them separately.
- If you cannot review the substance of a change (for example, it is outside your area), say so instead of rubber stamping it.
- Leave comments as questions or suggestions where the point is debatable. Reserve directive language ("change this") for things that are actually blocking.

---

## 7. Open Questions

These are not yet decided and should go through Discussions before being added above:
- Whether we adopt conventional commits strictly enough to auto generate changelogs.
- CI provider standardization across repos (some are on Replit, some may move elsewhere).
- Whether private repos ever get a public mirror for portfolio or marketing purposes.

---

*This document is itself a candidate for a GitHub Discussion if any section is contested. Propose changes as a PR against `docs/github-workflow-standards.md` in the `.github` org repository.*
