## Who this suits

This is a **code** task. It is open to anyone. It needs a security review before merge because it reads amounts of money. It is not a good first issue.

## What to add

The generic bank CSV profile accepts ISO dates (`YYYY-MM-DD`). Add one more profile for a common US export that uses `MM/DD/YYYY`.

Use a fake sample file in the tests. Do not use a real bank download.

Keep signed-amount matching, the date window, and the rejected-row report.

## Acceptance criteria

- [ ] The new profile is selected by name. The default profile stays ISO.
- [ ] Tests use a small fake CSV checked into the repository.
- [ ] A bad date is reported as a rejected row and is not imported.
- [ ] A negative amount can match a purchase. A positive amount does not match that purchase.
- [ ] `python3 -m pytest` passes.
- [ ] No real account numbers or real transactions are in the sample.
- [ ] The pull request says if an AI tool helped, and a security reviewer is requested.
