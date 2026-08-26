---
name: echoes-connect
description: Connect Claude Code to the Echoes MCP server and fix Echoes connection problems. Use when Echoes tools are missing or unauthenticated, or when the user wants to add, re-authenticate, or revoke an Echoes connection.
---

# Connect to Echoes

## 1. Install and authenticate

```
/plugin marketplace add echoes-ai/skills
/plugin install echoes-ai
```

Restart Claude Code, then run `/mcp`, pick **echoes**, and authenticate. A browser opens
the Echoes consent page, where the user **selects which workspaces this connection may
read**. That selection is the connection's permanent scope — nothing else is reachable
until they re-authorize.

Confirm it worked: `list_workspaces` returns the workspaces they picked.

## 2. Session stopped working

| Symptom | Fix |
| --- | --- |
| Tools worked, now unauthorized | Refreshes automatically; if not, re-run `/mcp` |
| Unauthorized after weeks away | Re-authenticate via `/mcp` |
| Consent page errored on submit | Start over from `/mcp` |
| No `echoes` server in `/mcp` | Re-check step 1 |

## 3. Revoke

From the Echoes web app's MCP connections screen: https://app.echoes.io. Revoking kills the connection
immediately; the tools stop working until a fresh `/mcp` authentication.

## 4. Scope

Read-only. No tool writes, deletes, or changes anything in Echoes, and nothing outside the
consented workspaces is reachable.
