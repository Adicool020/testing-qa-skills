---
name: release-readiness-gate
description: "Decide release readiness with evidence, not optimism."
---

# Release Readiness Gate

Decide release readiness with evidence, not optimism.

## Workflow

1. List entry criteria: tests passed, migrations rehearsed, rollback ready.
2. Verify monitoring and alerts exist for the new behavior.
3. Confirm support notes and known issues are written before launch.
4. Run a smoke test on the exact build being released.
5. Record who approved, what was waived, and why.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.
- Document what was actually done, with dates and versions, so results stay reproducible.
