# Help with FreeHire — Step 1: Install Docker

**My OS:** macOS (Terminal)

**Goal:** Choose the correct installer for Intel or Apple silicon, then open Docker Desktop. Apple silicon deployment is not yet verified (upstream Typst binary is x86-64).

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Official resources:
- [Install Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/)

**Completion check:** Docker is installed and running.

## Instructions for my AI

Use the official installation instructions for my exact OS/version and architecture. Docker Desktop is free for personal use subject to its terms. On Windows check WSL 2 and supported virtualization requirements. On Linux, do not change Docker socket permissions; explain Docker group privileges if relevant. Verify the engine with docker info. On Apple silicon explain the unverified ARM build before proceeding.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
