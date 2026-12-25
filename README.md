# hammerthis.ai for Cursor

Engineering simulation from your editor. This plugin connects Cursor (Grok Build) to
your [hammerthis.ai](https://hammerthis.ai) account through the hammerthis.ai MCP
connector: describe a model in words and have it built, meshed, checked and solved on
hammerthis.ai cloud solvers, then read the results back with units.

**One-click install:** [Add hammerthis.ai to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=hammerthis&config=eyJ1cmwiOiJodHRwczovL21jcC5oYW1tZXJ0aGlzLmFpL21jcCJ9)

Or add the server by hand to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "hammerthis": { "url": "https://mcp.hammerthis.ai/mcp" }
  }
}
```

Cursor signs you in with OAuth (PKCE, dynamic client registration) the first time a tool is
used. No key to paste. Disconnect any time in the hammerthis.ai desktop under
**Account → Integrations → Connected apps**. An API key from the same page works too:
`"headers": { "Authorization": "Bearer htk_…" }`.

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

## Contents of this plugin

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
