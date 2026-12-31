# Help with FreeHire — Step 11: Collect and index jobs

**My OS:** Windows (PowerShell)

**Goal:** Only after confirming the approved Lever catalogue, run the collection worker, then build the search index.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Run in your terminal:

```powershell
docker compose -f docker-compose.yml -f compose.local.yml exec -T app /app/ingest lever
docker compose -f docker-compose.yml -f compose.local.yml exec -T app /app/reindex
```

**Caution:** If a source refuses access (403/429), stop. Do not bypass restrictions.

**Completion check:** Collection completes and at least one authorised job appears in local search.

## Instructions for my AI

Review the actual worker outputs and check job counts. The reviewed Dockerfile includes /app/ingest and /app/reindex; verify current worker commands for the checkout. The worker may collect ALL active boards for that provider. A zero result may mean no vacancies; don't force collection or manufacture jobs. Compare any result with the original employer page. Schedule ingestion only after a successful manual test and with permitted frequency.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
