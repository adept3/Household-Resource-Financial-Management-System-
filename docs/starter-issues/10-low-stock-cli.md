## Who this suits

This is a **good first issue** for a code contributor. It does not change money math, secrets, or backups. Jay or Naveen can take it.

## What to add

`python -m homebase inventory` lists every pantry item. Add a command that lists only low-stock items.

Suggested command: `python -m homebase low-stock`.

- Print one line per low-stock item.
- Exit with status 0 when nothing is low.
- Exit with status 1 when at least one item is low.
- Do not include prices.

## Acceptance criteria

- [ ] The command is documented in `Readme.md` in one or two sentences.
- [ ] A test covers an empty pantry (exit 0) and a low item (exit 1).
- [ ] The output does not contain a dollar amount.
- [ ] `python3 -m pytest` passes.
- [ ] No real household data is used.
- [ ] The pull request says if an AI tool helped.
