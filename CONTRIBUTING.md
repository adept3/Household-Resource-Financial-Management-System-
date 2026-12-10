# Contributing to HomeBase

Thank you for helping. This page uses short sentences. Read it once before you open a pull request.

John Hunter (GitHub: [adept3](https://github.com/adept3)) is the maintainer. Naveen (GitHub: [Naveen4798](https://github.com/Naveen4798)) reviews security. A friend named Jay also wants to help. Jay's GitHub name is not in this file yet. We will add it when we know it.

## Project goals

HomeBase is a private ledger for one household.

- It stays light. It uses Python 3 and SQLite. The program itself does not need extra Python packages.
- It stays on your computer. It does not send your money data to a cloud app.
- It should run on old hardware. A 2012 MacBook with 8 GB of RAM and Ubuntu Server is the kind of machine we have in mind.
- Security comes first. A small and correct ledger is better than a large and risky one.

Please read [docs/ROADMAP.md](docs/ROADMAP.md) before you add a big feature. Some ideas are for later on purpose.

## Set up your computer

You need Python 3.10 or newer and git.

1. Clone the repository.
   ```bash
   git clone https://github.com/adept3/Household-Resource-Financial-Management-System-.git
   cd Household-Resource-Financial-Management-System-
   ```
2. Install the test tool. This is the only pip install you need for development.
   ```bash
   python3 -m pip install -r requirements-dev.txt
   ```
3. Run the demo. It uses a temporary database. It does not touch a real ledger.
   ```bash
   python3 -m homebase demo
   ```

Copy `.env.example` to `.env` only if you need local settings. Then run `chmod 600 .env`. Do not commit `.env`.

## Run the tests

Run this command from the repository root:

```bash
python3 -m pytest
```

Every test should pass before you open a pull request. GitHub Actions runs the same tests.

## Branches and pull requests

1. Create a new branch from the default branch. Use a short name, like `docs/glossary`.
2. Make your change.
3. Run `python3 -m pytest`.
4. Commit your work. See the commit style below.
5. Push the branch and open a pull request.
6. Fill in the pull request template.

Every pull request needs one approving review before it is merged.

Some changes also need a security review. Ask for one when the change touches any of these:

- money math (cents, journal lines, tax, discounts)
- auth (who is allowed to do something)
- secrets (passwords, tokens, `.env`, key files)
- backups (`homebase/backup.py`, restic, rclone, restore)

Naveen is the security reviewer. Until his GitHub account is a collaborator, John does that review.

Do not merge your own pull request.

## Commit style

Use a short subject line in the imperative mood. That means a command, like "Add a glossary" and not "Added a glossary".

The subject should say what changed. The body should say why, if the subject is not enough.

Example:

```text
Add a US date format for bank CSV files

Some bank exports use month/day/year. A second profile lets people import
those files without changing the default ISO parser.
```

One idea per commit is easier to review.

## Use AI coding assistants with care

You may use an AI coding assistant. You are still the author of the change.

- You must understand every line you submit.
- You must run the tests yourself.
- You must not paste real financial data into an AI tool.
- You must not paste passwords, tokens, bank files, or a real `.env` file into an AI tool.
- Use fake sample data only. The demo receipts in the repository are fine examples.
- Say in the pull request description that AI helped, and name the tool if you can.

A reviewer can ask you to explain any line. "The AI wrote it" is not enough.

## Good first issues

A good first issue is a small task with clear steps. It does not change money math, secrets, or backups.

Look for the label `good first issue`. Read the acceptance criteria. Ask questions in the issue if a step is unclear.

The first ten tasks are written in [docs/starter-issues](docs/starter-issues/README.md). File them as GitHub issues after Issues is turned on for this repository. Until then, comment on the contributor pull request if you want to start one.

Comment on the issue before you start, so two people do not do the same work. We do not assign issues until we know your GitHub name.

## Docs style guide

Many readers speak English as a second language. Write for them.

- Use plain English.
- Use short sentences.
- Use numbered steps when the reader must do something in order.
- Put one action in each step.
- Explain a new term the first time you use it. Example: "A ledger is the book that records money in and money out."
- Test the steps on a fresh machine, or say which steps you could not test.
- Do not tell the reader to paste a real password into a chat or an issue.

[docs/backups.md](docs/backups.md) is an example of this style.
