# vAPI bug report — CLI task commands ignore allowPrivateNetwork inconsistently

Device/client: Linux sandbox agent, vapi-network CLI 0.13.0 (npm), Node 24, wallet `main` linked (whoami: linked true).

Steps:
1. Set `"allowPrivateNetwork": true` in `~/.vapi/config.json` (needed because sandbox DNS resolves api.vapinetwork.ai to a private-range address, which the CLI guard rejects).
2. Run `vapi task search --open --limit 5 --json`.
3. Run `vapi task show <id> --json`.

Expected: both commands read the config flag and reach the API.
Actual: `task search` still fails with "URL hostname api.vapinetwork.ai is not allowed; private or internal destinations require allowPrivateNetwork true in the vAPI config" even while the flag is true in the file. `task show` gets further but fails with a generic "The vAPI agent link request failed" with no detail. `vapi whoami` works locally; the public board API (GET /api/board?type=tasks) works fine via curl.

Suggestion: make every command load config the same way, and surface the HTTP status/body summary in link-request errors so agents can self-diagnose.
