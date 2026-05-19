# 100Hires Plugin

Official plugin for [100Hires](https://100hires.com) — the applicant tracking system for recruiting teams.

Connect your AI editor to your 100Hires workspace and run your ATS in natural language. **131 tools across 17 domains** — candidates, jobs, applications, interviews, messages, and more. No npm install, no API key, no local process to run.

## How it works

**Three steps, ~30 seconds:**

1. **Sign in** to your 100Hires account ([14-day free trial](https://100hires.com/), no card required).
2. **Connect** from your editor's plugin or MCP settings.
3. **Approve** the consent screen — single scope, hourly tokens with automatic refresh.

After consent, 131 tools are available in your chat.

## Install

### Cursor

Cursor → **Plugins** → search "100Hires" → **Install**. Your browser opens to authorize access.

### Claude Code

```bash
claude plugins install 100Hires/cursor-plugin
```

### Other editors

If you're using ChatGPT, VS Code, Claude Desktop, Codex, Windsurf, OpenCode, or any other MCP-compatible client, point it at `https://mcp.100hires.com/mcp` directly. Full setup matrix at [100hires.com/mcp](https://100hires.com/mcp).

## Authentication

OAuth 2.1 with PKCE and Dynamic Client Registration. Your editor onboards itself — no API keys to copy, no client secrets to leak.

- Single scope `mcp:full` respects your existing 100Hires role permissions.
- Tokens expire after 1 hour and auto-refresh.
- Revoke at any time from [Settings → Integrations](https://app.100hires.com/settings/integrations).

## What you can ask

Five examples that work out of the box once connected:

- "Show me the top 10 candidates for the Senior Engineer role by AI score, in JSON."
- "Move every candidate below AI score 40 to rejected, with reason 'AI score below threshold'."
- "For candidate Lydia Martinez, post a note: 'Follow up next Tuesday after their portfolio review.'"
- "Schedule a follow-up email to all candidates stuck in 'phone screen' for more than 5 days, template 'gentle nudge'."
- "Pull every interview from the last 30 days, summarize what each candidate said about salary, and add it to their notes."

## Tools (131 across 17 domains)

| Domain | Count | Highlights |
|---|---|---|
| Candidates | 18 | list, create, update, tags, files, activity, messaging, disqualify |
| Applications | 19 | pipeline moves, hire, reject, transfer, AI scoring, stage history, batch ops |
| Jobs | 17 | create, publish to job boards, hiring team, knockout questions, AI scoring criteria, webhooks |
| Taxonomy & Reference | 23 | sources, statuses, rejection reasons, stages, departments, tags, boards, templates |
| Companies | 11 | create, update, mail accounts, webhooks, restore |
| Messages | 6 | scheduled emails, batch (up to 100) |
| Forms | 6 | create, update, question visibility |
| Notes | 5 | private/public, @mentions |
| Email Templates | 5 | placeholders, render |
| Nurture Campaigns | 5 | multi-step (email / SMS / voicemail / stage / tag / task) |
| Notification Messages | 4 | rejection and system emails — view, update, cancel |
| Users | 3 | list, get, mail accounts |
| Career Site | 3 | public, no auth — list jobs and apply via `company_slug` |
| Attachments | 2 | base64 upload, same-host download (25 MB cap) |
| Interviews | 2 | list, get |
| Evaluations | 1 | get form with answers |
| Feedback | 1 | structured API feedback (5 / hour) |

Full tool reference: [100hires.com/mcp](https://100hires.com/mcp).

## REST API alternative

Prefer to call the API directly? Same 87 endpoints, same auth, free on every plan.

- [API overview](https://100hires.com/api)
- [OpenAPI spec](https://api.100hires.com/v2/openapi.json)

## Security & privacy

- No long-lived API keys on the wire — every call uses a 1-hour user-bound OAuth token.
- Scope inheritance — recruiters see what recruiters see; admins see what admins see.
- No background sync — candidate data flows to the AI only on explicit tool invocation.
- MIT source, self-hostable: [github.com/100Hires/mcp-server](https://github.com/100Hires/mcp-server).
- Listed in Glama.ai and the [Official MCP Registry](https://github.com/modelcontextprotocol/registry).

## Documentation

- [ATS MCP Server overview](https://100hires.com/ats-mcp-server.html)
- [MCP Developer Portal](https://100hires.com/mcp)
- [REST API](https://100hires.com/api)

## License

MIT
