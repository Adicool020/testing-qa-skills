---
name: bug-reproduction-minimal
description: "Reduce a bug to the smallest reliable reproduction."
---

# Bug Reproduction Minimal

Reduce a bug to the smallest reliable reproduction.

## Workflow

1. Record exact version, environment, account type, and starting state.
2. Cut steps one at a time while the failure still occurs.
3. Try the opposite case to find the boundary where it starts working.
4. Capture logs, timestamps, and a short screen recording of the final repro.
5. State expected versus actual in one sentence each.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.
- Document what was actually done, with dates and versions, so results stay reproducible.
