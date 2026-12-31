# Help with FreeHire — Step 2: Install Git & check tools

**My OS:** macOS (Terminal)

**Goal:** Open Terminal. macOS may offer to install Apple's command-line developer tools when you run Git.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Official resources:
- [Install Git](https://git-scm.com/downloads/mac)

Run in Terminal:

```bash
docker --version
docker compose version
git --version
docker info
```

**Completion check:** All four commands respond. Compose is at least 2.24.4.

## Instructions for my AI

Ask for the actual version outputs, not secrets. Help me resolve Docker daemon, WSL, package, permissions or Compose version errors before moving on. The !override and !reset tags used later need modern Compose. An optional Docker smoke test is docker run --rm hello-world.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
