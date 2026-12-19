---
name: flaky-test-triage
description: "Diagnose flaky tests instead of rerunning until green."
---

# Flaky Test Triage

Diagnose flaky tests instead of rerunning until green.

## Workflow

1. Record failure rate and whether failures cluster by time, order, or machine.
2. Check for shared state, real clocks, network calls, and race conditions.
3. Reproduce locally in a loop before changing anything.
4. Quarantine with an owner and expiry date, never silently.
5. Fix the root cause or delete the test; a coin flip is not coverage.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.
- Document what was actually done, with dates and versions, so results stay reproducible.
