# Roadmap

This list is the order we care about. It is not a promise of dates.

HomeBase should stay small enough for an old laptop with 8 GB of RAM. We finish the private ledger before we add heavy apps.

## Done in the current work

These parts exist in the stacked pull requests. They land on the default branch when those pull requests merge.

1. Double-entry ledger, with cents and balanced journals.
2. Receipt ingest, with checks on dates, quantities, and prices.
3. Bank CSV reconciliation for a simple ISO file.
4. Pantry inventory, including low-stock alerts.
5. Encrypted backups with restic and rclone, including a Google Drive path.

## Next, still small

These fit the current program. They do not need a web server.

1. One more bank CSV format, using fake sample rows only.
2. A command that prints only low-stock pantry items.
3. Clear docs for a new household: install, first ledger, and backup.

## Later

Do these only after the ledger and the docs are solid. Each one should stay optional.

1. A small web UI on the household LAN or Tailscale. It must not be exposed to the public internet.
2. An optional link to Grocy for people who want that pantry app.
3. Optional media and home apps, such as Jellyfin. They stay off by default. They are too heavy for every 8 GB machine.
4. More backup destinations only if they stay free to run and client-side encrypted. Paid storage such as B2 or S3 is not the plan.

## Not planned

- A hosted service that stores many households' data.
- Mobile apps that upload the ledger to a company server.
- Public sign-up.
