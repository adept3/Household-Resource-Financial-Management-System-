## Who this suits

This is a **security** and **docs** task for a security-focused contributor (Naveen).

## What to write

Add `docs/server-hardening.md`.

Write a checklist for the Ubuntu Server laptop. Use numbered steps and one action per step. Explain each term the first time.

Include:

- UFW (a host firewall)
- SSH keys, and turning off password login
- `unattended-upgrades` for security updates
- LUKS (disk encryption) and when to choose it (at install time)

State that HomeBase itself does not open a public port. The checklist is for the computer around it.

## Acceptance criteria

- [ ] Each of the four topics has steps a reader can follow.
- [ ] The page says not to open the ledger or the backup services to the public internet.
- [ ] Commands were tried, or the pull request lists commands that were not tried.
- [ ] No real keys, passwords, or IP addresses from a home network are in the page.
- [ ] A security reviewer is requested.
- [ ] The pull request says if an AI tool helped.
