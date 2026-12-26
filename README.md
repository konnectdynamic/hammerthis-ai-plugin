# hammerthis.ai MCP server

Engineering simulation from any MCP client. The hammerthis.ai MCP server connects your AI
(Cursor, Claude Code, Claude Desktop, claude.ai, VS Code, ChatGPT and others) to your
[hammerthis.ai](https://hammerthis.ai) account: describe a model in words and have it built,
meshed, checked and solved on hammerthis.ai cloud solvers, then read the results back with units.

- Endpoint: `https://mcp.hammerthis.ai/mcp` (Streamable HTTP)
- Sign-in: OAuth 2.1 with PKCE and dynamic client registration. No key to paste. An API key from
  **Account → Integrations → API keys** works too, sent as `Authorization: Bearer htk_…`.
- Official MCP Registry entry: `ai.hammerthis/hammerthis`
- Docs and walkthrough video: <https://hammerthis.ai/connect>

This repository also holds the Cursor plugin (skill, rule and manifests) described at the end.

## Cursor

**One-click install:** [Add hammerthis.ai to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=hammerthis&config=eyJ1cmwiOiJodHRwczovL21jcC5oYW1tZXJ0aGlzLmFpL21jcCJ9)

Or add the server by hand to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "hammerthis": { "url": "https://mcp.hammerthis.ai/mcp" }
  }
}
```

Cursor signs you in with OAuth the first time a tool is used.

## Claude Code

```bash
claude mcp add --transport http hammerthis https://mcp.hammerthis.ai/mcp
```

Then run `/mcp` inside Claude Code and choose **Authenticate** for hammerthis. To use an API key
instead, add `--header "Authorization: Bearer htk_…"`.

## Claude Desktop and claude.ai

Settings → Connectors → **Add custom connector**, URL `https://mcp.hammerthis.ai/mcp`, then
**Connect**. Your browser opens the hammerthis.ai consent screen; approve the listed permissions.
hammerthis.ai is also listed in the Anthropic connector directory.

## VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` (or the user-level `mcp.json`):

```json
{
  "servers": {
    "hammerthis": { "type": "http", "url": "https://mcp.hammerthis.ai/mcp" }
  }
}
```

VS Code starts the OAuth sign-in when the server is first used.

## Any other MCP client

Use the endpoint above with Streamable HTTP. OAuth metadata is served at
`https://mcp.hammerthis.ai/.well-known/oauth-authorization-server` and the protected-resource
document at `/.well-known/oauth-protected-resource`. Clients that cannot do OAuth can send an API
key as a bearer header.

Disconnect any client at any time in the hammerthis.ai desktop under
**Account → Integrations → Connected apps**.

## What the tools do

- **Read**: list projects and jobs, read a project, search the template library, check a job,
  read result summaries, metadata and one rendered image per result, in display units; ask
  Hardy, the hammerthis.ai assistant, about a project or result.
- **Write**: create a project; add or edit parts, supports, loads, load cases and mesh
  controls; mesh and run the preflight check; set up fatigue-life and crack-growth studies.
- **Delete**: the `model_delete*` tools, `model_docDelete`, `model_clearLoads`,
  `fatigue_deleteHistory`, `fracture_deleteCrack` and `project_delete`.
- **Stop**: `job_stop` cancels a running solve.
- **Submit solves** (count against your account's usage): `project_solve`, `fatigue_run`,
  `fracture_run`.

No tool sends messages or e-mail, publishes anything, makes a payment, downloads a raw
result file, or changes who has access to your account, plan or billing.

## How it stays safe

Every tool that deletes, submits a solve or stops a job is marked destructive and is refused
by the server until you have agreed in the conversation (it is then called again with
`confirm: true`). Raw result files never leave hammerthis.ai; the editor sees summaries and
rendered images only. All 55 tools carry `readOnlyHint` / `destructiveHint` annotations.

## Contents of this repository (the Cursor plugin)

| Path | What |
| --- | --- |
| `mcp.json` (and `.mcp.json`) | the remote MCP server, Streamable HTTP with OAuth |
| `skills/get-started/SKILL.md` | the usual build → mesh → preflight → solve → results flow |
| `rules/hammerthis.mdc` | units, approval and credit rules for the agent |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest |
| `plugin.json` | [Agent Plugins](https://agent-plugins.org) 1.1.0 manifest |

Requirements: a hammerthis.ai account with connector access (sign up at
[hammerthis.ai](https://hammerthis.ai); 7-day trial). Solves and Hardy questions count against
that account's usage.

- Documentation and walkthrough video: <https://hammerthis.ai/connect>
- Privacy: <https://hammerthis.ai/privacy> · Terms: <https://hammerthis.ai/terms>
- Support: hello@hammerthis.ai

The manifests, skill, rule and documentation in this repository are MIT licensed. The
hammerthis.ai and HammerThis names and the logo in `assets/` are trademarks of Konnect
Dynamic LLC and are excluded from that licence (see LICENSE). hammerthis.ai itself is a
proprietary service of Konnect Dynamic LLC.
