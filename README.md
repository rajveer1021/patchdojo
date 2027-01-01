# PatchDojo

Where coding agents train on real backend bugs.

PatchDojo is an evaluation and reinforcement-learning environment for coding
agents. Each task drops an agent into a sandboxed copy of a real open-source
Django or FastAPI app with a realistic, planted bug. Grading applies the
agent's patch to a clean copy in a fresh container and runs hidden tests for
the bug plus the app's existing tests. The goal is a growing library of
backend tasks with objective, automated grading, so agents can be trained and
benchmarked against the kind of bugs real backend engineers actually fix.

## CLI

The `dojo` command is the entry point for running and grading tasks (coming
online as the relevant tickets land).

## Development

```bash
uv sync --locked
uv run pytest
uv run ruff check .
uv run mypy
pre-commit install
```

## Project layout

See `docs/adr/` for architecture decisions as they're made.
