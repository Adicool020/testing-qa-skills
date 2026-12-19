# testing-qa-skills

Practical testing and QA skills: risk-based plans, minimal reproductions, regression design, and release gates. Written from hands-on practice; honest scope, no inflated claims.

## Skills

| Skill | What it covers |
|---|---|
| [test-plan-from-risk](skills/test-plan-from-risk/SKILL.md) | Plan testing around risk, not around covering every screen equally. |
| [bug-reproduction-minimal](skills/bug-reproduction-minimal/SKILL.md) | Reduce a bug to the smallest reliable reproduction. |
| [regression-suite-design](skills/regression-suite-design/SKILL.md) | Build a regression suite that catches real breakage fast. |
| [flaky-test-triage](skills/flaky-test-triage/SKILL.md) | Diagnose flaky tests instead of rerunning until green. |
| [api-contract-testing](skills/api-contract-testing/SKILL.md) | Test API contracts so clients do not break silently. |
| [accessibility-manual-checks](skills/accessibility-manual-checks/SKILL.md) | Run manual accessibility checks automated tools cannot do. |
| [performance-smoke-tests](skills/performance-smoke-tests/SKILL.md) | Catch performance regressions with small, repeatable smoke tests. |
| [test-data-safety](skills/test-data-safety/SKILL.md) | Use test data that cannot hurt real people. |
| [release-readiness-gate](skills/release-readiness-gate/SKILL.md) | Decide release readiness with evidence, not optimism. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Test only systems you own or are authorized to test, and use synthetic data instead of real personal records.

## License

MIT. See [LICENSE](LICENSE).
