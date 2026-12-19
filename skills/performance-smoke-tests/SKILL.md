---
name: performance-smoke-tests
description: "Catch performance regressions with small, repeatable smoke tests."
---

# Performance Smoke Tests

Catch performance regressions with small, repeatable smoke tests.

## Workflow

1. Pick two or three key actions and measure them the same way each run.
2. Use realistic data volume; empty databases hide slow queries.
3. Record median and worst case, not a single lucky run.
4. Set a budget per action and fail the build when it is exceeded.
5. Profile before optimizing; fix the measured bottleneck, not guesses.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.
- Document what was actually done, with dates and versions, so results stay reproducible.
