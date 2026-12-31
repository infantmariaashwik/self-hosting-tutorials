# Help with FreeHire — Step 3: Download FreeHire

**My OS:** Windows (PowerShell)

**Goal:** Download the official open-source project and enter its folder.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Run in your terminal:

```powershell
git clone https://github.com/strelov1/freehire.git
cd freehire
git rev-parse HEAD
```

**Completion check:** I am in the freehire folder and have saved the displayed commit ID.

## Instructions for my AI

Verify that the cloned checkout has docker-compose.yml, .env.example and Dockerfile. Keep the commit ID; upstream changes may invalidate parts of this tutorial. Do not reclone over an existing directory.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
