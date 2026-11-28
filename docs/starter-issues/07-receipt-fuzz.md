## Who this suits

This is a **security** task for a security-focused contributor (Naveen).

## What to add

Add tests that throw bad receipt input at `ingest_receipt`. Use fake data only.

Cover at least: missing keys, a date that is not `YYYY-MM-DD`, quantity `0` and `-1`, a negative price, a very long string, and a string that contains a null byte or other control characters.

The database must stay unchanged when validation fails.

You may use pytest and the standard library. Do not add a required runtime dependency. A test-only fuzz tool is fine if CI can install it from `requirements-dev.txt`.

## Acceptance criteria

- [ ] New tests use fake receipts only.
- [ ] Each bad case expects a validation error.
- [ ] A test shows the transaction count does not change when input is rejected.
- [ ] `python3 -m pytest` passes.
- [ ] A security reviewer is requested.
- [ ] The pull request says if an AI tool helped.
