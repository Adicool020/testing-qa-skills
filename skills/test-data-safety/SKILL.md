---
name: test-data-safety
description: "Use test data that cannot hurt real people."
---

# Test Data Safety

Use test data that cannot hurt real people.

## Workflow

1. Generate synthetic names, emails, and documents; never copy production rows.
2. Seed data through scripts so any tester can rebuild the same state.
3. Mask or rotate any credential that ever touched a test environment.
4. Give test accounts obvious names and delete them after use.
5. Check exports and screenshots for personal data before sharing.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.
- Document what was actually done, with dates and versions, so results stay reproducible.
