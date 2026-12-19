---
name: regression-suite-design
description: "Build a regression suite that catches real breakage fast."
---

# Regression Suite Design

Build a regression suite that catches real breakage fast.

## Workflow

1. Start from past bugs: every fixed bug earns one regression test.
2. Cover critical user journeys end to end, details at unit level.
3. Keep the suite fast enough to run on every change; split slow tests out.
4. Delete or fix tests that fail without a product change.
5. Review coverage by risk area, not by line percentage alone.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.
- Document what was actually done, with dates and versions, so results stay reproducible.
