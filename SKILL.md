---
name: quality-workflow
description: Use when writing tests, choosing verification for changed behavior, fixing defects, or configuring CI checks and commit hooks. Do not use for general development or linting setup.
---

# Quality workflow

## Choose verification

Identify changed contracts and material risks, then choose the smallest existing checks that can detect likely defects. Prefer focused tests or builds during the inner loop. Run broader suites when shared components, dependencies, runtime behavior, broad workflows, uncertainty, or repository-required gates justify them. A non-behavioral documentation edit needs only relevant lightweight checks; do not test wording or paraphrases.

Use this planning boundary:

```ts
type VerificationChoice = {
  changedContracts: readonly string[];
  materialRisks: readonly string[];
  existingChecks: readonly string[];
  selectedChecks: readonly string[];
  omittedChecksAndReason: readonly string[];
  essentialGap: boolean;
};
```

```mermaid
flowchart TD
 A[Identify changed contract and risk] --> B[What can realistically fail?]
 B --> C[Choose smallest check that detects those failures]
 C --> D{Boundary, state, concurrency, or high consequence affected?}
 D -- Yes --> E[Add relevant integration/runtime/failure coverage]
 D -- No --> F[Keep focused checks]
 E --> G{Essential verification unavailable?}
 F --> G
 G -- Yes --> H[Report gap; request decision if safety/acceptance depends on it]
 G -- No --> I[Report actual evidence and residual uncertainty]
 H --> I
```

Match coverage to the changed contract. Include normal, boundary, invalid-input, failure, or state-transition cases when relevant; cover retry, concurrency, interruption, and recovery when affected behavior or risk warrants it. A passing happy path does not establish that other changed entry points work. For complex changes with multiple user-visible surfaces or interacting states, use a compact scenario matrix to prioritize high-risk combinations; skip it for trivial or single-surface changes.

For bug fixes, add a regression test with an independent oracle when feasible. When a failure reveals a real gap in earlier detection, strengthen the earliest reliable check that would catch recurrence. Add alerts, documentation, specifications, or other process changes only when the defect and its prevention need them.

When a change crosses a real network, database, process, UI, or external-service boundary, exercise that boundary with an integration, contract, or end-to-end check when feasible and proportionate. Unit tests alone do not establish that a boundary defect is fixed. Do not require these checks for changes that do not touch such a boundary.

Use golden or snapshot tests when the full serialized output is a stable external contract and the value outweighs update churn. Prefer focused assertions for volatile or incidental fields.

Make nondeterministic failures reproducible instead of hiding them with arbitrary sleeps or retries. For timing, ordering, and race issues, prefer events, versioned state, acknowledgements, or handshakes. Use bounded condition-based waits only when needed, with a deadline and useful diagnostics.

## Environment and evidence

Run the relevant available subset when an environment limits verification. Record skipped coverage and why. Report optional gaps without blocking unrelated completion. If unavailable evidence is essential to safety or acceptance, do not claim complete verification; state the exact remaining evidence and request a decision when one is needed.

Keep a concise internal mapping from changed contracts and acceptance criteria to checks and outcomes. The final response normally summarizes the outcome, checks actually run, and residual uncertainty; use a larger matrix or report only when the task warrants it. Never claim a check passed if it was not run.

For GUI changes, verify affected journeys and layouts in the supported runtime in proportion to their risk; do not require manual end-to-end testing for every UI edit. For CLI or API changes, check help, usage, version, or schema surfaces when they are part of the changed contract.

For CI or hook changes, follow repository policy and add only checks with distinct value. Keep hooks lightweight and staged-file scoped, and keep CI non-mutating while preserving required gates and their failure behavior. Add lockfile integrity checks only when a repository lockfile and real drift risk justify them; prefer package-manager verification already in use.

Keep useful diagnostic context in logs without secrets or personal data, and remove temporary debug instrumentation before finishing.
