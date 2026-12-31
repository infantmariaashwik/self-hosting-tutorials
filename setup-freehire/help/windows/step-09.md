# Help with FreeHire — Step 9: Inspect your job sources

**My OS:** Windows (PowerShell)

**Goal:** FreeHire does not include the hosted catalogue. Check what sources your local database contains.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Run in your terminal:

```powershell
docker compose -f docker-compose.yml -f compose.local.yml exec -T db psql -U hire -d hire -c "SELECT provider, COUNT(*) FROM boards WHERE status = 'active' GROUP BY provider ORDER BY provider;"
```

**Completion check:** I know which providers, if any, have active boards.

## Instructions for my AI

The web service and ingestion workers are separate. If the table is empty, the next step adds an approved employer board. If existing active boards are present, verify their scope and permission before running any worker. Do not run a provider across an unknown catalogue. Source adapters are not authorization; no access restriction bypass or scraping prohibited by the source.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
