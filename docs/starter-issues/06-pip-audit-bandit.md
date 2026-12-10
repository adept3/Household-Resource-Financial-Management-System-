## Who this suits

This is a **security** task for a security-focused contributor (Naveen). It is not a good first issue. It changes CI.

## What to add

Add `pip-audit` and `bandit` to the GitHub Actions workflow.

The ledger has no runtime Python dependencies. `pip-audit` should still run so a future dependency is checked. `bandit` should scan the `homebase` package.

Do not fail the build on a finding until the existing code is clean, or fix the findings in the same pull request. Say which choice you made.

## Acceptance criteria

- [ ] CI runs `pip-audit` and `bandit`.
- [ ] The workflow stays green on the current code.
- [ ] A short note in `CONTRIBUTING.md` or `SECURITY.md` says what the two tools check.
- [ ] No real financial data or secrets are added.
- [ ] The pull request says if an AI tool helped, and a security reviewer is requested.
