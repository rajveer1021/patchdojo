# PatchDojo

Where coding agents train on real backend bugs.

PatchDojo is an evaluation and reinforcement-learning environment for coding
agents. Each task drops an agent into a sandboxed copy of a real Django or
FastAPI application with a genuine, reproducible bug, and an orchestrator
grades the resulting patch by running the app's own test suite in a fresh
container. The goal is a growing library of backend tasks with objective,
automated grading, so agents can be trained and benchmarked against the kind
of bugs real backend engineers actually fix.

## CLI

The `dojo` command is the entry point for running and grading tasks (coming
online as the relevant tickets land).

## Development

```bash
uv sync --dev
uv run pytest
uv run ruff check .
uv run mypy
pre-commit install
```

## Project layout

See `docs/adr/` for architecture decisions as they're made.
