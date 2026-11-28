# Security policy

HomeBase is a volunteer project. John Hunter ([adept3](https://github.com/adept3)) is the maintainer. Naveen ([Naveen4798](https://github.com/Naveen4798)) helps with security review.

## Supported versions

There are no numbered releases yet. The maintained line is the default branch of this repository. Security fixes go there.

Older copies, personal forks, and unmerged branches are not supported.

## Report a vulnerability in private

Do not open a public GitHub issue for a security problem. A public issue can show an attacker how to use the bug.

Use GitHub private vulnerability reporting:

[Open a private security advisory](https://github.com/adept3/Household-Resource-Financial-Management-System-/security/advisories/new)

If that page is not available yet, contact the maintainer through GitHub at [https://github.com/adept3](https://github.com/adept3). Do not include a live exploit in a public place. Do not include real bank data or passwords.

## What is in scope

Please report problems in these areas:

- Ledger integrity. Examples: a journal that does not balance, or a receipt that is saved when it should be rejected.
- Secrets handling. Examples: a password in a command line, a log, a git commit, or a file that other users can read.
- Backups. Examples: a restore that overwrites the live database, or a restic password that is leaked.
- Receipt ingest and validation. Examples: a crafted receipt that breaks the database or bypasses checks.
- The optional Docker Compose file. Examples: a privileged container, a hard-coded password, or a read-write Docker socket.

Out of scope: the third-party apps listed in the Compose file (their own projects handle those bugs), and social-engineering attacks against a person.

## What happens next

This is a best-effort volunteer project. There is no paid on-call rota and no guaranteed fix time.

We aim to:

1. Acknowledge a private report within 7 days.
2. Confirm or reject the report after we can reproduce it.
3. Work on a fix in a private branch when the report is valid.
4. Credit you in the release notes if you want credit.

These times are goals, not a contract. A delay does not mean we ignored you.

## Threat model

HomeBase is for one household.

- The ledger file stays on a computer the household controls.
- People use it on that computer, or over a private network (a home LAN or Tailscale).
- The program does not open a port for the public internet.
- Do not put the ledger, restic, rclone, or the optional Compose services on the public internet.
- The trust boundary is the household. We do not try to defend against a person who already has a shell on the server.
- Backups are encrypted by restic before they are uploaded. Losing the restic password means losing the backups. That is a user responsibility, not a silent recovery feature.

If your setup exposes services to the public internet, it is outside this threat model.
