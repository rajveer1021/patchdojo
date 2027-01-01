# Upstream

- **Source:** https://github.com/c4ffein/realworld-django-ninja
- **Pinned commit:** `33b88f12b9d1b67bf26c330d5d293478fc97d797` (2026-11-20)
- **License:** MIT (copyright RealWorld 2021, c4ffein 2024) — see `LICENSE`

This is a snapshot, not a submodule or fork. See ADR 0002 for why.

## What was removed from the upstream tree

- `.gitmodules` and the three submodules it pulls in (`fronts/react-redux-realworld-example-app`,
  `fronts/vue3-realworld-example-app`, `realworld`) — frontend clients and the
  RealWorld spec repo, neither needed to run this app's own test suite.
- `.github/` — upstream's own CI workflows, meaningless nested inside this
  vendored subtree.
- `docker-compose.yml` — spins up Postgres; this task runs on SQLite only
  (see deviation below), so it doesn't apply here.
- `CLAUDE.md` — an agent-instruction file. Leaving it in a task snapshot would
  give some coding agents a hint (`make verify`) that others solving the same
  task wouldn't get. See ADR 0003.

## Deviations from upstream

- **`psycopg2==2.9.6` → `psycopg2-binary==2.9.9`.** `helpers/exceptions.py`
  imports `psycopg2.errors` at module level even though the app runs on
  SQLite here, so the dependency can't simply be dropped. Upstream pins
  `psycopg2==2.9.6`, which requires a C compiler and `libpq-dev` to build
  from source, and failed to build in this environment.
  `psycopg2-binary` ships prebuilt wheels (bundles libpq, no compiler
  needed) — but not at `2.9.6`: that release predates Python 3.12
  (Mar 2023 vs. Oct 2023) and has **no `cp312` wheel at all**, on any
  platform, so pinning `psycopg2-binary==2.9.6` would have failed to
  install in the `python:3.12-slim-bookworm` image too, not just
  locally. `2.9.9` is the first `psycopg2-binary` release with a
  `cp312` wheel (confirmed via PyPI's file listing for each version),
  so that's what's pinned instead. Both are import-compatible with
  upstream's usage (just `psycopg2.errors.UniqueViolation`).

## Running the tests

Fast settings (recommended — in-memory SQLite, weak password hasher):

```
DEBUG=True DATABASE_URL="file:memdb1?mode=memory&cache=shared" USE_FAST_HASHER=True python manage.py test apps
```

Default settings (file-based SQLite, real password hasher, ~30x slower):

```
DEBUG=True python manage.py test apps
```

**Known flake (upstream, not introduced by vendoring):** `test_get_articles_with_limit`
and the two parameterized variants of `test_get_comments_list_on_article_with_comments`
occasionally fail when run as part of the *full* `apps` suite, under both the
fast and default settings, while always passing in isolation. This looks like
a missing deterministic tiebreaker on an `order_by` query (likely timestamp
ties resolved by arbitrary row order) rather than anything related to our
SQLite/psycopg2-binary changes — it reproduced identically under default
(non-memory) settings too. Flagged here so it isn't mistaken for something
this task's bug/fix introduced; **avoid picking these three as pass-to-pass
tests** until this is root-caused.
