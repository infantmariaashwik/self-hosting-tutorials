# Help with FreeHire — Step 4: Create your private settings

**My OS:** Windows (PowerShell)

**Goal:** Generate a fresh settings file here, then move it into the FreeHire folder. Keep its exact name: .env.

I am following a source-reviewed, not end-to-end tested, independent FreeHire installation guide. Upstream: https://github.com/strelov1/freehire

**Completion check:** The .env file is inside freehire and contains two different random secrets.

## Instructions for my AI

The webpage can generate the file locally using the browser's secure random number generator; it must never send the secrets to a service. If that fails, create a plain-text .env file manually. Use two different 32-byte random hexadecimal secrets, not the literal placeholders. Generate each by running this twice:

$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
[BitConverter]::ToString($bytes).Replace('-', '').ToLowerInvariant()
$rng.Dispose()

Template (keep the real keys secret):
JWT_SECRET=REPLACE_WITH_RANDOM_64_HEX
MEILI_MASTER_KEY=REPLACE_WITH_DIFFERENT_RANDOM_64_HEX
FRONTEND_ORIGIN=http://localhost:8090
WEB_ORIGIN=http://localhost:8090
LLM_BASE_URL=
LLM_API_KEY=
LLM_MODEL=
ASSISTANT_MODEL=

Unset any inherited LLM settings. Explain hidden-dot files and filename extensions if necessary. Do not ask for my actual .env contents.

Ask me only for relevant details and redacted errors; explain one action at a time, wait for my result, verify current upstream docs as needed, and keep everything local. Do not reveal credentials, bypass access controls, or suggest deleting data. Start by asking what I have done so far on this step.
