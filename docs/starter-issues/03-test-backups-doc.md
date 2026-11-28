## Who this suits

This is a **docs** task. A docs-focused contributor can do the test and the rewrites. Ask for a security review before merge, because the page tells people how to store a backup password.

## What to do

Follow `docs/backups.md` on a fresh virtual machine. Use a new Google account or a test folder if you can. Do not use a real household ledger.

When a step is unclear, fix the page. Use short sentences and one action per step.

## Acceptance criteria

- [ ] The test started from a fresh Ubuntu Server VM with `restic` and `rclone` not yet configured.
- [ ] Every step that failed or felt unclear is listed in the pull request.
- [ ] Those steps are rewritten in `docs/backups.md`.
- [ ] The restic password in the test was thrown away. It is not in the pull request.
- [ ] The page still says that losing the restic password means the backups cannot be opened.
- [ ] The pull request says if an AI tool helped.
