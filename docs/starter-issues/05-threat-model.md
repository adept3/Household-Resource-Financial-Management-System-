## Who this suits

This is a **security** task for a security-focused contributor (Naveen).

## What to write

Review `SECURITY.md` and write `docs/threat-model.md`.

The model is one household. The computer is on a home LAN or Tailscale. The ledger is not on the public internet.

Name what we protect (the ledger file, secrets, backups). Name what we do not try to stop (a person who already has a shell on the server).

## Acceptance criteria

- [ ] The doc lists assets, trusted people, and the network boundary in plain English.
- [ ] It matches the behavior of the current code. It does not claim a web login or a public API.
- [ ] It states that backups are encrypted before upload, and that the restic password is the user's to keep.
- [ ] Open questions are listed as questions, not as silent assumptions.
- [ ] A security reviewer is requested on the pull request.
- [ ] No real financial data or secrets are in the page.
- [ ] The pull request says if an AI tool helped.
