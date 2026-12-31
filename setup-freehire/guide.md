# Set up FreeHire with your AI

A beginner-friendly companion for a private, local FreeHire installation. This is an independent, source-reviewed tutorial, not official support or an end-to-end tested deployment. FreeHire changes frequently; confirm the current checkout and official docs. The hosted job catalogue is not included. Basic search needs no paid AI. External job sources, Docker Desktop terms and optional AI providers may have their own conditions or costs.

## For the AI assistant

Ask me which operating system and version I use, whether Docker is installed, and whether I have a supported 64-bit machine, internet and enough free storage. Use the relevant OS section. Help one action at a time; wait for my actual confirmation or redacted output. Check official documentation if commands differ. Do not ask for secrets or expose local ports, delete volumes, bypass source restrictions or use AI API keys without my informed consent. Keep all CV customization and applications under my control. Do not pretend to have tested the stack.

Upstream: https://github.com/strelov1/freehire

## Setup steps

### Step 1: Install Docker

**Windows:** Follow the official Windows installer, enable WSL 2 if asked, then open Docker Desktop.
- [Install Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/)

**macOS:** Choose the correct installer for Intel or Apple silicon, then open Docker Desktop. Apple silicon deployment is not yet verified (upstream Typst binary is x86-64).
- [Install Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/)

**Linux:** Select your Linux distribution in the official guide and install the Docker Engine and Compose plugin.
- [Install Docker Engine + Compose](https://docs.docker.com/engine/install/)

**Done when:** Docker is installed and running.

### Step 2: Install Git & check tools

**Windows:** Install Git for Windows, then open a fresh PowerShell window.
- [Install Git](https://git-scm.com/downloads/win)

**macOS:** Open Terminal. macOS may offer to install Apple's command-line developer tools when you run Git.
- [Install Git](https://git-scm.com/downloads/mac)

**Linux:** Install Git using your distribution's package manager, then open Terminal.
- [Install Git](https://git-scm.com/downloads/linux)

Run in your terminal:

```bash
docker --version
docker compose version
git --version
docker info
```

**Done when:** All four commands respond. Compose is at least 2.24.4.

### Step 3: Download FreeHire

Download the official open-source project and enter its folder.

Run in your terminal:

```bash
git clone https://github.com/strelov1/freehire.git
cd freehire
git rev-parse HEAD
```

**Done when:** I am in the freehire folder and have saved the displayed commit ID.

### Step 4: Create your private settings

Generate a fresh settings file here, then move it into the FreeHire folder. Keep its exact name: .env.

If the website is unavailable, create a plain-text .env file and generate two different random secrets with these commands (run your OS command twice). Do not share real secrets.

**Windows** (PowerShell):

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
[BitConverter]::ToString($bytes).Replace('-', '').ToLowerInvariant()
$rng.Dispose()
```

**macOS/Linux:** `openssl rand -hex 32`

Template (replace both placeholders):

```dotenv
JWT_SECRET=REPLACE_WITH_RANDOM_64_HEX
MEILI_MASTER_KEY=REPLACE_WITH_DIFFERENT_RANDOM_64_HEX
FRONTEND_ORIGIN=http://localhost:8090
WEB_ORIGIN=http://localhost:8090
LLM_BASE_URL=
LLM_API_KEY=
LLM_MODEL=
ASSISTANT_MODEL=
```

**Done when:** The .env file is inside freehire and contains two different random secrets.

### Step 5: Keep FreeHire local

Download the private Docker configuration and put it in the same FreeHire folder as .env.

File contents (optional manual copy):

```yaml
services:
  db:
    ports: !override
      - "127.0.0.1:15432:5432"
  meilisearch:
    ports: !reset []
  s3:
    ports: !reset []
  app:
    ports: !override
      - "127.0.0.1:8080:8080"
  web:
    ports: !override
      - "127.0.0.1:8090:8080"
```

**Done when:** compose.local.yml exists beside docker-compose.yml.

### Step 6: Check the Docker configuration

Confirm the final Docker configuration before starting anything.

Run in your terminal:

```bash
docker compose -f docker-compose.yml -f compose.local.yml config --services
docker compose -f docker-compose.yml -f compose.local.yml config
```

**Caution:** The second command may display secrets. Do not share its full output.

**Done when:** Published ports are only 127.0.0.1:8080, :8090 and :15432. No other public port bindings.

### Step 7: Start FreeHire

Build and run the local services. The first download and build can take a while.

Run in your terminal:

```bash
docker compose -f docker-compose.yml -f compose.local.yml up -d --build
docker compose -f docker-compose.yml -f compose.local.yml ps -a
```

**Done when:** The web and app services are running. The S3 initialization task may exit successfully.

### Step 8: Open the local app

Open the app in the browser on the same computer that runs Docker. Then check the API.

- [Open FreeHire](http://localhost:8090/)

Check API health:

**Windows:**

```powershell
Invoke-RestMethod http://localhost:8080/health
```

**macOS/Linux:**

```bash
curl -fsS http://localhost:8080/health
```

**Done when:** The page opens and the API health check succeeds.

### Step 9: Inspect your job sources

FreeHire does not include the hosted catalogue. Check what sources your local database contains.

Run in your terminal:

```bash
docker compose -f docker-compose.yml -f compose.local.yml exec -T db psql -U hire -d hire -c "SELECT provider, COUNT(*) FROM boards WHERE status = 'active' GROUP BY provider ORDER BY provider;"
```

**Important:** The web service and ingestion workers are separate. If the table is empty, the next step adds an approved employer board. If existing active boards are present, verify their scope and permission before running any worker. Do not run a provider across an unknown catalogue. Source adapters are not authorization; no access restriction bypass or scraping prohibited by the source.

**Done when:** I know which providers, if any, have active boards.

### Step 10: Add one approved employer

Start with a single employer whose job feed you are permitted to collect. This advanced step uses Go to register a Lever board.

- [Install Go](https://go.dev/doc/install)
- [Lever postings API](https://github.com/lever/postings-api)

After installing Go (match go.mod):

**Windows:**

```powershell
$env:DATABASE_URL = "postgres://hire:hire@127.0.0.1:15432/hire?sslmode=disable"
go run ./cmd/add-board --help
```

**macOS/Linux:**

```bash
export DATABASE_URL="postgres://hire:hire@127.0.0.1:15432/hire?sslmode=disable"
go run ./cmd/add-board --help
```

Only after confirming help, permissions and replacing both placeholders:

```bash
go run ./cmd/add-board --provider=lever --board=YOUR_BOARD_TOKEN --company="YOUR_COMPANY_NAME" --apply
```

**Important:** First ask me which employer's official careers page/feed I identified and whether I have permission. If I already have a suitable, verified Lever board, don't add a duplicate. Confirm go.mod and current add-board --help before writing. Run from repository root with DATABASE_URL set in the same shell. Explain how to find the board token from an official employer career page; do not invent tokens. Review upstream https://github.com/strelov1/freehire#adding-a-source. Re-run the prior catalogue query. Stop if scope is unclear, the source disallows collection, or help differs.

**Done when:** The permitted board is registered and the active Lever catalogue contains only boards I am allowed to collect.

### Step 11: Collect and index jobs

Only after confirming the approved Lever catalogue, run the collection worker, then build the search index.

Run in your terminal:

```bash
docker compose -f docker-compose.yml -f compose.local.yml exec -T app /app/ingest lever
docker compose -f docker-compose.yml -f compose.local.yml exec -T app /app/reindex
```

**Caution:** If a source refuses access (403/429), stop. Do not bypass restrictions.

**Important:** Review the actual worker outputs and check job counts. The reviewed Dockerfile includes /app/ingest and /app/reindex; verify current worker commands for the checkout. The worker may collect ALL active boards for that provider. A zero result may mean no vacancies; don't force collection or manufacture jobs. Compare any result with the original employer page. Schedule ingestion only after a successful manual test and with permitted frequency.

**Done when:** Collection completes and at least one authorised job appears in local search.

### Step 12: Search jobs & use your own AI

Find jobs in the local web interface. For matching or CV edits, use your own AI separately: copy the relevant listing and a redacted CV.

- [Open FreeHire](http://localhost:8090/)

**Done when:** I can search local listings. I understand how to use my AI independently.

## Useful links

- [Upstream FreeHire repository](https://github.com/strelov1/freehire)
- [Source adapters and permissions](https://github.com/strelov1/freehire/blob/main/docs/sources.md)
- [Optional MCP](https://github.com/strelov1/freehire-mcp)
- For full troubleshooting and maintenance, consult the tutorial's detailed reference.
