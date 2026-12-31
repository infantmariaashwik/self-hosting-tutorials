# Help with FreeHire — Step 10: Add one approved employer

**My OS:** Windows (PowerShell)

**Goal:** Start with a single employer whose job feed you are permitted to collect. This advanced step uses Go to register a Lever board.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Official resources:
- [Install Go](https://go.dev/doc/install)
- [Lever postings API](https://github.com/lever/postings-api)

After installing Go (match go.mod):

```powershell
$env:DATABASE_URL = "postgres://hire:hire@127.0.0.1:15432/hire?sslmode=disable"
go run ./cmd/add-board --help
```

Only after confirming help, permissions and replacing both placeholders:

```powershell
go run ./cmd/add-board --provider=lever --board=YOUR_BOARD_TOKEN --company="YOUR_COMPANY_NAME" --apply
```

**Completion check:** The permitted board is registered and the active Lever catalogue contains only boards I am allowed to collect.

## Instructions for my AI

First ask me which employer's official careers page/feed I identified and whether I have permission. If I already have a suitable, verified Lever board, don't add a duplicate. Confirm go.mod and current add-board --help before writing. Run from repository root with DATABASE_URL set in the same shell. Explain how to find the board token from an official employer career page; do not invent tokens. Review upstream https://github.com/strelov1/freehire#adding-a-source. Re-run the prior catalogue query. Stop if scope is unclear, the source disallows collection, or help differs.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
