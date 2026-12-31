# Help with FreeHire — Step 8: Open the local app

**My OS:** Windows (PowerShell)

**Goal:** Open the app in the browser on the same computer that runs Docker. Then check the API.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

Official resources:
- [Open FreeHire](http://localhost:8090/)

Check API health:

```powershell
Invoke-RestMethod http://localhost:8080/health
```

**Completion check:** The page opens and the API health check succeeds.

## Instructions for my AI

A successful health check means the API is running, not that jobs exist. If the page fails to load, check the merged loopback bindings, service state and logs. A local web UI can still show an empty database or require auth for personal features.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
