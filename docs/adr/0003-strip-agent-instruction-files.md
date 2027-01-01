# 3. Strip agent-instruction files from vendored task snapshots

Status: Accepted
Date: 2027-01-02

## Context

Upstream repos we vendor for tasks sometimes ship files meant to instruct AI
coding agents working in that repo — `CLAUDE.md`, `AGENTS.md`, `.cursorrules`,
and similar. `realworld-django-ninja`, the app vendored for PD-001, has a
`CLAUDE.md` that tells an agent to run `make verify` (lint, type-check, fast
tests) before finishing.

PatchDojo's whole premise is that every agent attempting a given task sees
the same repo and is graded the same way. A file that tells *some* agents
(the ones that read `CLAUDE.md`-style conventions) which command reveals
whether their fix works, while other agents get no such hint, breaks that
premise — it's an unearned, inconsistently-distributed hint rather than
something the task is designed to test.

## Decision

When vendoring an app snapshot into `apps/<task-id-or-app>/`, strip any
agent-instruction file (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and
equivalents) before it's committed. Record the removal in that app's
`UPSTREAM.md` alongside the other deviations from upstream.

## Consequences

Every agent attempting a task sees exactly the same repo contents — no
agent gets a free pointer to the verification command or any other
upstream-author guidance not available to the rest. This is a fairness
decision, not a size or hygiene one, so it's recorded as its own ADR rather
than folded into the general vendoring notes.

The cost is small: we lose whatever genuinely useful project context such
files might have contained (e.g. "run `make verify`" is also just useful
documentation). If that context matters for the task, it should be restated
in `task.yaml` or the issue description, which every agent reads.
