# 1. Record architecture decisions

Status: Accepted
Date: 2027-01-01

## Context

PatchDojo will accumulate a series of non-obvious technical decisions (queueing,
sandboxing, grading, orchestration) as it grows. Without a record, the reasoning
behind those decisions gets lost and later contributors re-litigate settled
questions.

## Decision

We will use Architecture Decision Records (ADRs), stored as Markdown files in
`docs/adr/`, numbered sequentially. Each ADR has three sections: Context,
Decision, and Consequences. A new ADR is added whenever a ticket or PR makes a
decision that would be costly to reverse or non-obvious to a future reader.

## Consequences

Decisions and their rationale are versioned alongside the code and visible in
PR history. Contributors write a short ADR as part of the PR that makes the
decision, instead of relying on tribal knowledge or chat history.
