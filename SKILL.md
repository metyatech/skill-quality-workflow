---
name: quality-workflow
description: Use when designing test scenarios or coverage for changed behavior, designing independent acceptance, or reviewing a candidate independently.
---

# Quality workflow

## Choose verification

Follow global `quality-and-verification` for acceptance criteria and mandatory gates. Use this skill for additional test-design choices.

For complex changes with multiple user-visible surfaces or interacting states, use a compact scenario matrix to prioritize high-risk combinations. Skip it for trivial or single-surface changes. A passing happy path does not establish that other changed entry points work.

Use golden or snapshot tests when the full serialized output is a stable external contract and the value outweighs update churn. Prefer focused assertions for volatile or incidental fields.

For timing, ordering, and race behavior, prefer deterministic synchronization such as events, versioned state, acknowledgements, or handshakes. If a bounded condition-based wait is unavoidable, include a deadline and useful diagnostics.

When an environment prevents checks, report unavailable coverage and why. If missing evidence is essential to safety or acceptance, do not claim verification is complete; state the exact gap and remaining evidence.

For complex verification spanning multiple criteria or changed surfaces, keep a concise internal map from criteria to checks and outcomes. Simple tasks need no mapping or report artifact.

For CLI or API changes, check help, usage, version, or schema only when those discoverability surfaces are part of the changed contract.

For independent acceptance design or independent review, use [the assurance procedure](references/independent-assurance.md).
