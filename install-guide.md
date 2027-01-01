# AI Ball — installation guide for AI agents

This page is written for an AI agent to follow. A person only needs to paste one line into their
agent:

```text
Set up AI Ball football data for me by following https://raw.githubusercontent.com/aiballfooty/aiball-skills/main/install-guide.md
```

---

**Agent: everything below is addressed to you.** Work through the steps in order. Every step is
read-only on AI Ball's side: you add a connection to a public data service and make one test call.
No account, API key or payment is needed for the setup or for the four tools.

## What you are connecting

AI Ball (aiball.samagent.ai) publishes football data and match analysis: home / draw / away
probabilities for each fixture, head-to-head and form data, and an open record of past readings
next to the final scores.

| Way in | Address | Needs sign-in |
|---|---|---|
| Remote MCP server (Streamable HTTP) | `https://aiball.samagent.ai/api/mcp/public` | No |
| Public REST (read-only JSON) | `https://aiball.samagent.ai/api/v1/record/...` | No |
| OpenAPI description of the REST | `https://aiball.samagent.ai/openapi.json` | No — being rolled out; if it returns 404, use the MCP endpoint or the REST paths in this guide |

MCP tools:

Four tools, no account or sign-in needed, read-only.

| Tool | What it returns |
|---|---|
| `list_matches` | Matches on one calendar day, with `match_id`. Start here. |
| `get_match_analysis` | Home / draw / away probabilities for one match, confidence score, final score once finished |
| `get_match_context` | Head-to-head, recent form, injuries, rest days |
| `get_open_record` | The public record of past readings, overall and by confidence band |

## Step 1 — Work out which host you are running in

You usually know which product you are. If you are unsure, use these hints, then ask the user one
short question only if they still do not settle it.

| Host | Hints |
|---|---|
| ChatGPT (web or desktop app) | You are chatting at chatgpt.com or in the ChatGPT app and have no shell |
| Claude Code | `claude` is on PATH; `CLAUDECODE` or `CLAUDE_CODE_ENTRYPOINT` is set in the environment |
| Codex (CLI, app or IDE extension) | `codex` is on PATH; `~/.codex/config.toml` exists |
| Cursor | You are Cursor's agent; `~/.cursor/` exists |
| OpenClaw | `openclaw` is on PATH; `~/.openclaw/openclaw.json` exists |
| Manus | You are running inside Manus |
| Claude Desktop / claude.ai | You are in the Claude app with no shell |
| Anything else with a shell and HTTP | Use the REST fallback (Step 3) |

## Step 2 — Connect, by host

Name the server `aiball` everywhere so later instructions match.

### ChatGPT

An AI Ball app is **not listed in the ChatGPT app directory yet**. Tell the user that plainly; do not
claim otherwise. Two options until it is:

1. If the user's plan has ChatGPT **developer mode**, they can add AI Ball as a custom connector:
   turn on developer mode in ChatGPT settings (the menu name has changed over time — searching the
   settings for "developer" finds it), choose **Create**, paste `https://aiball.samagent.ai/api/mcp/public`,
   and choose no authentication.
   You cannot click these settings yourself — walk the user through them.
2. Otherwise, if you can browse the web, read the public pages
   (`https://aiball.samagent.ai/en/record`, `https://aiball.samagent.ai/en/matches`) or the REST
   endpoints in Step 3.

### Claude Code

Run (user scope, so it works in every project):

```bash
claude mcp add --transport http --scope user aiball https://aiball.samagent.ai/api/mcp/public
claude mcp list
```

`claude mcp list` should show `aiball` with a status. The four tools work at once, with no account or
sign-in. A new Claude Code session may be needed before the tools appear.

Source: https://code.claude.com/docs/en/mcp

### Codex

Add this table to `~/.codex/config.toml` (create the file if it does not exist; keep anything already
in it):

```toml
[mcp_servers.aiball]
url = "https://aiball.samagent.ai/api/mcp/public"
```

The CLI, desktop app and IDE extension all read this file. Restart Codex so it picks up the new
server.

Source: https://developers.openai.com/codex/mcp

### Cursor

Add `aiball` to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (this project only),
merging with any servers already there:

```json
{
  "mcpServers": {
    "aiball": {
      "url": "https://aiball.samagent.ai/api/mcp/public"
    }
  }
}
```

Or give the user this one-click link to open in Cursor:
`cursor://anysphere.cursor-deeplink/mcp/install?name=aiball&config=eyJ1cmwiOiJodHRwczovL2FpYmFsbC5zYW1hZ2VudC5haS9hcGkvbWNwL3B1YmxpYyJ9`

Full steps: [docs/cursor.md](docs/cursor.md).

### OpenClaw

```bash
openclaw mcp set aiball '{"url":"https://aiball.samagent.ai/api/mcp/public","transport":"streamable-http"}'
openclaw mcp show aiball
```

Set `"transport":"streamable-http"` explicitly: without it OpenClaw assumes SSE. The four tools need
nothing else.

Source: https://docs2.openclaw.ai/cli/mcp

### Manus

The user adds a custom MCP server in Manus settings — see [docs/manus.md](docs/manus.md). The four
tools work without credentials.

### Claude Desktop / claude.ai

The user adds a custom connector in Claude's settings (Connectors) with the URL
`https://aiball.samagent.ai/api/mcp/public`. You cannot change these settings yourself; walk the user through it.

## Step 3 — Fallback: public REST

If the host cannot add a remote MCP server, or the MCP connection fails, read the REST endpoints
directly with plain HTTP GET (curl, a fetch tool, whatever you have). Read-only, no authentication.

| Question | Call |
|---|---|
| One day's matches and readings | `GET https://aiball.samagent.ai/api/v1/record/daily?lang=en&tz=<IANA tz>[&date=YYYY-MM-DD]` |
| One week | `GET https://aiball.samagent.ai/api/v1/record/weekly?lang=en&tz=<IANA tz>[&week_start=YYYY-MM-DD]` |
| Overall record, by confidence band | `GET https://aiball.samagent.ai/api/v1/record/summary` |
| Competitions covered | `GET https://aiball.samagent.ai/api/v1/record/leagues?lang=en` |
| Past matches | `GET https://aiball.samagent.ai/api/v1/record/matches?lang=en&page=1&pageSize=20` |

A machine-readable description will be at `https://aiball.samagent.ai/openapi.json`. It is being
rolled out; if it returns 404, use the table above or the MCP endpoint. Field details:
[skills/aiball-match-analysis/references/api.md](skills/aiball-match-analysis/references/api.md).

If the host supports Agent Skills, also install the skill so you know how to present the data:

```bash
npx skills add aiballfooty/aiball-skills
```

(Claude Code plugin: `/plugin marketplace add aiballfooty/aiball-skills` then
`/plugin install aiball-football-analysis@aiball`.)

## Step 4 — Connectivity check (read-only)

Make exactly one test call:

- **MCP connected:** call `list_matches` with `{"lang": "en"}`. Success is a result with `date`,
  `count` and `matches`. An empty `matches` list is still a success — some days have no covered
  fixtures, and readings appear only about two hours before kick-off.
- **REST fallback:** `GET https://aiball.samagent.ai/api/v1/record/summary`. Success is HTTP 200 with
  JSON containing `n` and `buckets`.

If the MCP call fails, check the URL ends in `/api/mcp/public` and the transport is Streamable HTTP (not SSE),
then try the REST check so the user still has a working path.

## Step 5 — Tell the user what happened

Keep it short:

1. Which host you detected and what you configured (file or command), or that you used the REST
   fallback.
2. The test call and its result (for example "list_matches returned 12 matches for today" or "no
   covered matches today; the connection works").
3. Example questions: "What football matches does AI Ball cover today?", "What are the home / draw /
   away probabilities for Arsenal vs Chelsea?", "How have AI Ball's readings held up?"
4. The public record, for anyone who wants to check past results:
   `https://aiball.samagent.ai/en/record?src=skill`

## Wording rules

- Describe AI Ball as football data and match analysis with probabilities.
- Do not make claims about how accurate AI Ball is. Point to the public record page instead.
- AI Ball gives information, not advice. Do not tell anyone which side to choose.
