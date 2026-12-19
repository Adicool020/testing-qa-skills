---
name: api-contract-testing
description: "Test API contracts so clients do not break silently."
---

# Api Contract Testing

Test API contracts so clients do not break silently.

## Workflow

1. Pin request and response schemas, status codes, and error shapes.
2. Test missing, extra, and wrongly typed fields, not only happy paths.
3. Version breaking changes and keep old contracts tested until sunset.
4. Use recorded examples from real clients as contract fixtures.
5. Run contract tests in CI for both provider and consumers.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.
- Document what was actually done, with dates and versions, so results stay reproducible.
