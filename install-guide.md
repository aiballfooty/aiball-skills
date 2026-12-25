# AI Ball — installation guide for AI agents

This page is written for an AI agent to follow. A person only needs to paste one line into their
agent:

```text
Set up AI Ball football data for me by following https://raw.githubusercontent.com/aiballfooty/aiball-skills/main/install-guide.md
```

---

**Agent: everything below is addressed to you.** Work through the steps in order. Every step is
read-only on AI Ball's side: you add a connection to a public data service and make one test call.
No account, API key or payment is needed for the setup or for the four public tools.

## What you are connecting

AI Ball (aiball.samagent.ai) publishes football data and match analysis: home / draw / away
probabilities for each fixture, head-to-head and form data, and an open record of past readings
next to the final scores.

| Way in | Address | Needs sign-in |
|---|---|---|
| Remote MCP server (Streamable HTTP) | `https://aiball.samagent.ai/mcp` | No, for 4 tools; yes (OAuth 2.1) for 2 |
| Public REST (read-only JSON) | `https://aiball.samagent.ai/api/v1/record/...` | No |
| OpenAPI description of the REST | `https://aiball.samagent.ai/openapi.json` | No — being rolled out; if it returns 404, use the MCP endpoint or the REST paths in this guide |

MCP tools:

| Tool | Sign-in | What it returns |
|---|---|---|
| `list_matches` | no | Matches on one calendar day, with `match_id`. Start here. |
| `get_match_analysis` | no | Home / draw / away probabilities for one match, confidence score, final score once finished |
| `get_match_context` | no | Head-to-head, recent form, injuries, rest days |
| `get_open_record` | no | The public record of past readings, overall and by confidence band |
| `get_upcoming_analysis` | yes | Pre-match reading for a match the user's AI Ball membership covers |
| `get_my_account` | yes | The user's AI Ball membership level and remaining daily tool calls |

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
   settings for "developer" finds it), choose **Create**, paste `https://aiball.samagent.ai/mcp`,
   and pick OAuth (only needed for the two signed-in tools; the four public tools work without it).
   You cannot click these settings yourself — walk the user through them.
2. Otherwise, if you can browse the web, read the public pages
   (`https://aiball.samagent.ai/en/record`, `https://aiball.samagent.ai/en/matches`) or the REST
   endpoints in Step 3.

### Claude Code

Run (user scope, so it works in every project):

```bash
claude mcp add --transport http --scope user aiball https://aiball.samagent.ai/mcp
claude mcp list
```

`claude mcp list` should show `aiball` with a status. The four public tools work at once. For the two
signed-in tools, the user runs `/mcp` inside Claude Code (or `claude mcp login aiball` in a shell) and
signs in to AI Ball in the browser. A new Claude Code session may be needed before the tools appear.

Source: https://code.claude.com/docs/en/mcp

### Codex

Add this table to `~/.codex/config.toml` (create the file if it does not exist; keep anything already
in it):

```toml
[mcp_servers.aiball]
url = "https://aiball.samagent.ai/mcp"
```

The CLI, desktop app and IDE extension all read this file. For the two signed-in tools, run
`codex mcp login aiball` (add `--no-browser` on a machine without a browser, then paste the redirect
URL back). Restart Codex so it picks up the new server.

Source: https://developers.openai.com/codex/mcp

### Cursor

Add `aiball` to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (this project only),
merging with any servers already there:

```json
{
  "mcpServers": {
    "aiball": {
      "url": "https://aiball.samagent.ai/mcp"
    }
  }
}
```

Or give the user this one-click link to open in Cursor:
`cursor://anysphere.cursor-deeplink/mcp/install?name=aiball&config=eyJ1cmwiOiJodHRwczovL2FpYmFsbC5zYW1hZ2VudC5haS9tY3AifQ%3D%3D`

Full steps, including sign-in: [docs/cursor.md](docs/cursor.md).

### OpenClaw

```bash
openclaw mcp set aiball '{"url":"https://aiball.samagent.ai/mcp","transport":"streamable-http"}'
openclaw mcp show aiball
```

Set `"transport":"streamable-http"` explicitly: without it OpenClaw assumes SSE. The four public tools
need nothing else. Newer OpenClaw releases also support OAuth sign-in (`"auth":"oauth"` plus
`openclaw mcp login aiball`); if the installed version has no `mcp login` command, use the public
tools only.

Source: https://docs2.openclaw.ai/cli/mcp

### Manus

The user adds a custom MCP server in Manus settings — see [docs/manus.md](docs/manus.md). The four
public tools work without credentials. Whether Manus completes AI Ball's OAuth sign-in for custom
servers is not confirmed, so the two signed-in tools may not be available there.

### Claude Desktop / claude.ai

The user adds a custom connector in Claude's settings (Connectors) with the URL
`https://aiball.samagent.ai/mcp`. You cannot change these settings yourself; walk the user through it.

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
- **Optional, signed-in tools:** after the user signs in, `get_my_account` returns their membership
  level. Before sign-in it returns a "Sign in to AI Ball to use this tool" error — that is expected,
  not a failure of the setup.

If the MCP call fails, check the URL ends in `/mcp` and the transport is Streamable HTTP (not SSE),
then try the REST check so the user still has a working path.

## Step 5 — Tell the user what happened

Keep it short:

1. Which host you detected and what you configured (file or command), or that you used the REST
   fallback.
2. The test call and its result (for example "list_matches returned 12 matches for today" or "no
   covered matches today; the connection works").
3. Whether the two signed-in tools are available, and how to sign in if they want them.
4. Example questions: "What football matches does AI Ball cover today?", "What are the home / draw /
   away probabilities for Arsenal vs Chelsea?", "How have AI Ball's readings held up?"
5. The public record, for anyone who wants to check past results:
   `https://aiball.samagent.ai/en/record?src=skill`

## Wording rules

- Describe AI Ball as football data and match analysis with probabilities.
- Do not make claims about how accurate AI Ball is. Point to the public record page instead.
- AI Ball gives information, not advice. Do not tell anyone which side to choose.
