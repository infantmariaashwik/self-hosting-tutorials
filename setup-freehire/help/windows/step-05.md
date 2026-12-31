# Help with FreeHire — Step 5: Keep FreeHire local

**My OS:** Windows (PowerShell)

**Goal:** Download the private Docker configuration and put it in the same FreeHire folder as .env.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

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

The tutorial provides the file `compose.local.yml`.

**Completion check:** compose.local.yml exists beside docker-compose.yml.

## Instructions for my AI

Explain why ports are only available on the host's loopback interface. The DB uses dev credentials and this is not production ready. The reviewed upstream services and port bindings must match. Never run the original Compose file alone. If service names or host ports changed in my checkout, stop and help adapt safely.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
