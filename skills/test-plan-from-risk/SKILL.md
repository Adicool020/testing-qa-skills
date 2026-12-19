---
name: test-plan-from-risk
description: "Plan testing around risk, not around covering every screen equally."
---

# Test Plan From Risk

Plan testing around risk, not around covering every screen equally.

## Workflow

1. List what can break and what each failure costs users or the business.
2. Rank areas by likelihood times impact; test the top risks first.
3. Map each top risk to at least one concrete test with an expected result.
4. Name what you will not test and why, so gaps are decisions, not surprises.
5. Update the plan when requirements or incidents change the risk picture.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.
- Document what was actually done, with dates and versions, so results stay reproducible.
