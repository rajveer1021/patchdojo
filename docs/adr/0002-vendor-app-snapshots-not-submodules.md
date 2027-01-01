# 2. Vendor app snapshots instead of git submodules

Status: Accepted
Date: 2027-01-02

## Context

Each PatchDojo task is built on top of a real open-source app with a bug
planted in it. We need a way to bring that app's source into this repo at a
known point in its history. Git submodules are the obvious built-in mechanism
for "a repo inside a repo at a pinned commit," so they're worth ruling out
explicitly rather than silently.

## Decision

We vendor a plain copy of the upstream source at a pinned commit into
`apps/<app>/`, alongside an `UPSTREAM.md` recording the original URL, commit,
and any deviations we made, instead of using a git submodule.

## Consequences

**Reproducibility.** A submodule is a pointer to a commit in someone else's
repository. If that repository is deleted, force-pushed over, made private,
or rebased, the pointer breaks and the task becomes unbuildable with no
warning until someone tries to `git submodule update`. A vendored copy is
just files committed to our own history — it survives regardless of what
happens upstream. For a training/eval dataset meant to be reproducible
indefinitely, that durability matters more than staying in sync with upstream.

**No sync mechanics.** PatchDojo plants bugs in and modifies the vendored
source directly (deviations, stripped files — see `UPSTREAM.md` per task).
A submodule's whole point is to track upstream's ongoing history; fighting
that by diverging from it on purpose just fights the tool. A plain vendored
copy has no such tension — it's already "ours" once it's in the tree.

**Costs accepted.** We lose `git log`/blame continuity with upstream's own
history, and pulling in upstream fixes later is a manual re-vendor, not a
`git submodule update`. For a one-time task snapshot that's meant to stay
frozen anyway, this is the right trade: we don't want the task's bug/fix
definition to shift underneath us when upstream changes.

**Repo size.** Vendoring means the app's source (minus anything deliberately
stripped, like unrelated frontend submodules) lives in our git history
forever, rather than being fetched on demand. Acceptable for small apps
(the <10k LOC requirement), which is itself a reason PD-001's app-selection
criteria cap size.
