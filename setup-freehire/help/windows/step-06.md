# Help with FreeHire — Step 6: Check the Docker configuration

**My OS:** Windows (PowerShell)

**Goal:** Confirm the final Docker configuration before starting anything.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Run in your terminal:

```powershell
docker compose -f docker-compose.yml -f compose.local.yml config --services
docker compose -f docker-compose.yml -f compose.local.yml config
```

**Caution:** The second command may display secrets. Do not share its full output.

**Completion check:** Published ports are only 127.0.0.1:8080, :8090 and :15432. No other public port bindings.

## Instructions for my AI

Help me confirm service names and published ports locally. If Compose rejects !override/!reset, update Compose. Avoid exposing Meilisearch, S3, Postgres or the API publicly. The config may contain secrets; ask me only for redacted, relevant port mappings.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
