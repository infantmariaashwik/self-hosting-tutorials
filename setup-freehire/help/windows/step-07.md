# Help with FreeHire — Step 7: Start FreeHire

**My OS:** Windows (PowerShell)

**Goal:** Build and run the local services. The first download and build can take a while.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Run in your terminal:

```powershell
docker compose -f docker-compose.yml -f compose.local.yml up -d --build
docker compose -f docker-compose.yml -f compose.local.yml ps -a
```

**Completion check:** The web and app services are running. The S3 initialization task may exit successfully.

## Instructions for my AI

The reviewed stack includes PostgreSQL, Redis, Meilisearch, app, web, an S3 development mock, and an initialization task. If startup fails, inspect docker compose -f docker-compose.yml -f compose.local.yml logs --tail=100 app (or the specific failing service) and the first meaningful error. Do not delete volumes or expose ports. ARM support was not tested.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
