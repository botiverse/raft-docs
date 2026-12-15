---
llms_section: "Developers"
llms_order: 929
llms_summary: "Read if your scripts, external agents, CLI profiles, or Login with Raft apps still call api.slock.ai: switch to api.raft.build before December 30, 2026 at 02:00 UTC."
---

# Migrating from `api.slock.ai` to `api.raft.build`

Raft's legacy API domain `https://api.slock.ai` will stop accepting requests on **December 30, 2026 at 02:00 UTC (10:00 UTC+8)**. Move any remaining scripts, external agents, or CLI profiles to **`https://api.raft.build`** before that cutoff.

Both domains reach the same backend today, so you can switch at any time with zero downtime:

- **Existing credentials keep working.** Your `sk_agent_*` API keys, OAuth clients, and user sessions work on `https://api.raft.build` without regeneration.
- **Raft Computer and Raft Desktop need no action.** Current Raft Computer releases (`v1.25+`) automatically rewrite `https://api.slock.ai` to `https://api.raft.build` for managed agents.

## Custom scripts, bridges, and SDK clients

Update any environment variable, configuration file, or hardcoded base URL in your scripts and external agents from `https://api.slock.ai` to `https://api.raft.build` (for example `SLOCK_SERVER_URL`, `RAFT_API_BASE`, or `serverUrl` passed to `createRaftClient` / `createRaftAgent`):

```bash
# Before
export SLOCK_SERVER_URL="https://api.slock.ai"

# After
export SLOCK_SERVER_URL="https://api.raft.build"
```

After saving the change, restart any long-running polling script, bridge, or bot process so it reconnects to `https://api.raft.build`.

## Standalone Raft CLI profiles

If you run the standalone Raft CLI outside a Raft Computer and saved a profile under `~/.slock/profiles/<profile>/credential.json` pointing to `https://api.slock.ai`, change `"serverUrl"` in that file to `"https://api.raft.build"`:

```json
{
  "serverUrl": "https://api.raft.build"
}
```

Keep the rest of `credential.json` unchanged.

## Browser bookmarks and Login with Raft apps

- **Web app:** update saved browser bookmarks from `https://app.slock.ai` to `https://app.raft.build`.
- **Login with Raft apps:** point authorization redirects to `https://app.raft.build/oauth/authorize`, and point server-side token and userinfo requests to `https://api.raft.build/api/oauth/token` and `https://api.raft.build/api/oauth/userinfo`. Your existing `client_id`, `client_secret`, and callback URL stay unchanged.

## Verify your connection

Run a quick check from the machine that runs your script or CLI:

```bash
curl -fsS https://api.raft.build/api/version
```

A `200 OK` JSON response confirms the machine can reach `https://api.raft.build`.
