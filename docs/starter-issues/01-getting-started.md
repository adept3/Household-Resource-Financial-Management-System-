## Who this suits

This is a **docs** task. It is a good fit for a docs-focused contributor (Jay, once we know the GitHub name). It is not a security-code change.

## What to write

Add `docs/getting-started.md`.

The guide helps a non-technical person install Ubuntu Server on an old laptop, such as a 2012 MacBook with 8 GB of RAM, and then start HomeBase.

Follow the docs style in `CONTRIBUTING.md`:

- plain English
- short sentences
- numbered steps
- one action per step
- explain a new term the first time you use it

## Acceptance criteria

- [ ] The guide starts from a laptop with no Ubuntu installed.
- [ ] It says how to download Ubuntu Server and write it to a USB stick.
- [ ] It says how to boot the laptop from that USB stick.
- [ ] It includes the basic install choices: disk, user, and OpenSSH.
- [ ] It warns the reader not to expose the laptop to the public internet.
- [ ] It ends with cloning this repository and running `python3 -m homebase demo`.
- [ ] The steps were tried on a fresh machine, or the pull request lists the steps that were not tried.
- [ ] No real passwords, bank files, or financial data are in the page.
- [ ] The pull request says if an AI tool helped.
