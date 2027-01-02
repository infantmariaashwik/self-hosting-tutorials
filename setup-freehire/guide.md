# Your personal FreeHire — beginner-friendly setup (RC2.1 preview)

Community source: https://github.com/infantmariaashwik/freehire-personal-community (no GitHub account needed for installation).

A free community guide for personal, non-commercial job searching, built on
[FreeHire's original open-source software](https://github.com/strelov1/freehire).
No programming knowledge is required. Each user runs their own private
installation; this is not a shared job service or an official FreeHire product.

**Validation:** Apple Silicon M1 Mac RC1 was tested with native Docker, job
imports, persistence and both Claude Code and Claude Desktop integrations.
RC2 was downloaded and built on M1, and both services started after a source-permissions correction. RC2.1 automates this correction and retains disk checks; the complete corrected installation has not been rerun. Windows, Intel Mac and Linux support is preview, not certified. Codex/ChatGPT instructions are optional and
not personally tested.

## 1. Prepare your computer

Install Docker and start its engine:
- [Mac Intel or Apple Silicon Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/)
- [Windows Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) with Linux containers/WSL2.
- [Linux Docker Engine](https://docs.docker.com/engine/install/) with Compose v2.

Install [Git](https://git-scm.com/downloads) if absent. Basic job browsing
does not require host Python, Node.js or Go. Plan for about 8 GB available
Docker memory and preferably 30 GB free space on the install drive and in Docker's
storage. Actual needs vary.

Open Terminal (Mac/Linux) or PowerShell (Windows) and run:

```
docker version
docker compose version
git --version
```

If you are stuck, copy the error with credentials removed to your AI assistant:

> I'm a beginner installing FreeHire Personal RC2.1. Ask my OS and processor.
> Help me install and verify Docker Compose v2 and Git one step at a time.
> Check disk availability and Docker readiness. Never reset data or request
> passwords, tokens or secrets.

## 2. Download the small installer ZIP

From the companion guide, download freehire-personal-setup-rc2.1.zip.
Extract the entire ZIP into Downloads. You should see a folder
freehire-personal-setup containing setup.sh, setup.ps1 and files/.
Do not separate the scripts from the files. Review the script before running.
It downloads the exact upstream Git commit
419eb961ff8a874ae0e2bbae03335e9831080bb0 and applies the personal overlay.
No jobs or private credentials are in the ZIP.

## 3. Install

Mac Intel, Apple Silicon or Linux:
```bash
cd "$HOME/Downloads/freehire-personal-setup"
bash setup.sh
```

Windows: open PowerShell in your user account:
```powershell
cd "$HOME\Downloads\freehire-personal-setup"
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1
```

The execution-policy option applies only to this PowerShell invocation; review
the script first. The default destination is your home folder's
freehire-personal-portable directory. If default ports are busy, you may add
--web-port 8100 --manager-port 8101 to the Bash setup command, or
-WebPort 8100 -ManagerPort 8101 to the PowerShell command. Use the resulting
addresses throughout later steps.

Wait for the build and initialization. New installations can take many minutes
depending on the computer and internet. The installer will check free space;
it refuses below 10 GiB and warns below 30 GiB. If Docker Desktop's VM runs low,
free space or resize its storage using the proper Docker settings—do not delete
volumes. If the engine stops responding, restart Docker Desktop normally.

Default URLs:
- http://localhost:8090 — FreeHire (search and browse)
- http://localhost:8091 — Sync Manager (saved searches and schedules)

If setup extracted the source but installation failed, retry the installer
from that existing folder, not setup.sh again. The new project is
freehire-personal and refuses to replace credentials if old project data exists.
Never overwrite an existing stack, .env.personal or stored Docker data.

## 4. Select jobs of interest

The web tutorial contains four illustrated walkthroughs of the actual manager
interface, using fictional examples. Open the Sync Manager in a separate tab
and follow along. The illustrations are not interactive controls.

Open the Sync Manager. Click **+ Add search**, choose keywords for the role,
select countries (multiple can be selected) or use Specific cities for Paris-only.
Combined-mode locations match either the countries or the cities, not both.
Open **More filters** for salary, work mode, seniority, category, experience,
employment type, language and other supported filters. Start with a manageable
500–1,000-result cap and a recent posting window. Click Estimate matches and
Save search (or Save paused if you want to keep it inactive).
An active scheduled search performs its initial bounded import automatically.

If you see more than 10,000 estimated matches, narrow your actual interests
with genuine filters or set separate searches for different interests. Do not
partition searches simply to circumvent the API's search cap or mirror the
catalogue. Estimated matches, distinct fetched listings and new stored jobs
may differ. Keyword search is not exact-title matching.

In Update schedule select a common frequency or individual frequencies by
priority. In individual mode, open More on each search card to change its
frequency. Change global/per-search frequency (including Manual only), pause, edit, reorder, and run
manual updates any time. Routine updates check recent listings and upsert
them rather than starting from scratch. A bounded periodic reconciliation
refreshes selected searches; rotating availability checks only apply explicit
closures, so listings may still be stale. The application only runs while
Docker/your computer is running. Previously imported jobs are kept when a
search is paused or removed.

Browse local jobs and verify employer application pages yourself. The FreeHire
homepage's global promotional job tally may not reflect your own database;
check the manager's local number. No guarantee of complete job coverage.

## 5. Optional: use your AI assistant

You do not need an AI assistant to use FreeHire. Two Mac integrations were
tested: Claude Desktop and Claude Code via VS Code. Codex and ChatGPT are
optional, unverified. Local FreeHire uses authenticated MCP. Copy the actual
local endpoint shown on your own /mcp page (default
http://localhost:8090/api/v1/mcp). Do not use the official hosted connector's
one-click buttons if you want to query the private local copy.

- Claude Desktop: Settings > Desktop app > Extensions > Local MCP servers >
  Edit config. A local mcp-remote HTTP-to-stdio bridge was tested with
  browser authentication. No custom extension required. See the [official
  desktop local MCP instructions](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop).
- Claude Code: adding the local HTTP server via VS Code, refreshing and
  authenticating worked on Mac. See [official MCP docs](https://code.claude.com/docs/en/mcp).
- Codex CLI: if installed locally, ask your assistant to follow the current
  [Codex MCP docs](https://developers.openai.com/codex/mcp); not personally tested.
- ChatGPT: remote cloud clients cannot automatically reach localhost. An
  eligible, officially supported [secure MCP tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)
  may be needed. Access and authentication are not confirmed. Skip if unavailable;
  do not expose the private server publicly.

Copy this prompt into your chosen assistant rather than learning JSON:

> I installed FreeHire locally with Docker. My personal MCP endpoint is
> http://localhost:8090/api/v1/mcp (I will substitute the actual endpoint if
> different). Ask which OS and AI application/version I use. I have no
> programming experience. Check official current instructions and prerequisites.
> Guide me one step at a time. Back up my configuration and preserve existing
> servers. Do not ask for passwords, tokens, API keys or my full configuration.
> Keep my local server private with authentication intact. Help me complete
> browser consent and verify with a read-only job search. If my client cannot
> reach localhost safely, explain the limitation and let me skip it.

After connecting, try:

> Using my local FreeHire MCP server, find five AI Engineer jobs in Paris.
> Include company, salary when available and application link.
> Do not save jobs or submit applications.

You may sign in to a local FreeHire account. By default no email sender is
configured: the email confirmation banner can report unavailable delivery.
Do not bypass identity verification; normal browsing and tested MCP auth
worked, but email-recovery and other account features may not. AI providers
may process tool data and uploads remotely and have usage limits or costs.
Review matches and do not automate applications without your own review.

## 6. Maintain and troubleshoot

Go to the installed source folder (not the Downloads setup folder):
- Mac/Linux: `cd "$HOME/freehire-personal-portable"`
- Windows: `cd "$HOME\freehire-personal-portable"`

Common commands (all preserve data):
```
docker compose --project-name freehire-personal --env-file .env.personal -f compose.portable.yml ps -a
docker compose --project-name freehire-personal --env-file .env.personal -f compose.portable.yml stop
docker compose --project-name freehire-personal --env-file .env.personal -f compose.portable.yml up -d --no-build
docker compose --project-name freehire-personal --env-file .env.personal -f compose.portable.yml logs --tail 80 setup app personal-sync web
```

If source preparation succeeded but the build failed, use the same source
folder and rerun `bash install.sh` (Windows:
`powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`).
Use the original saved configuration; if ports were explicitly configured,
do not change them during retry. Local account settings and jobs persist.
Do not run down -v, prune volumes, or factory reset. Export preferences from
Sync Manager Settings; this exports only searches and schedule, not your jobs
or history. Preserve original CVs and .env.personal. Complete backups of
PostgreSQL and Docker volumes require a private, consistent backup plan, and
restore has not been certified. Do not share secrets or back up to a public repo.

You can ask your AI assistant to read this entire guide and help you, one step
at a time, with your actual device and chosen role. Share only redacted logs.

## Credit and usage

The upstream software is MIT-licensed. Hosted API terms are separate:
[API reference](https://freehire.me/docs/api) and [Terms](https://freehire.me/terms).
Run this only for your own personal, non-commercial job search. An offered
product or service showing upstream postings requires an appropriate API data
plan, including free shared services. No job data is redistributed by this
package; do not mirror the catalogue, bypass rate limits or republish postings.
No paid FreeHire subscription is required for the personal-use API, but your
computer, internet, Docker licensing and optional AI providers have their own
requirements and possible costs. Listings come from external sources and can
be late, inaccurate, duplicated or closed.

RC2.1 preview · 2 January 2027 · Independent guide.
