# AI Ball in Cursor

Connect Cursor's agent to AI Ball's remote MCP server so it can read football data and match
analysis: which matches are on, home / draw / away probabilities, head-to-head and form, and the
public record of past readings.

- Server: `https://aiball.samagent.ai/mcp` (Streamable HTTP)
- Four tools work without an account: `list_matches`, `get_match_analysis`, `get_match_context`,
  `get_open_record`.
- Two tools need an AI Ball sign-in (OAuth): `get_upcoming_analysis`, `get_my_account`.

## Option A — one-click link

Open this link on a machine with Cursor installed and confirm the prompt:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=aiball&config=eyJ1cmwiOiJodHRwczovL2FpYmFsbC5zYW1hZ2VudC5haS9tY3AifQ%3D%3D
```

The `config` value is the base64 of `{"url":"https://aiball.samagent.ai/mcp"}` (URL-encoded). You can
regenerate it with:

```bash
printf '{"url":"https://aiball.samagent.ai/mcp"}' | base64
```

## Option B — edit mcp.json

1. Open `~/.cursor/mcp.json` to use AI Ball in every project, or create `.cursor/mcp.json` in a
   project to use it there only.
2. Add the `aiball` entry, keeping any servers already in the file:

   ```json
   {
     "mcpServers": {
       "aiball": {
         "url": "https://aiball.samagent.ai/mcp"
       }
     }
   }
   ```

3. Save, then open Cursor Settings → MCP (Tools & MCP in newer builds) and check that `aiball` is
   enabled and lists six tools. Restart Cursor if it does not show up.

Hosted Cloud Agents do not read `~/.cursor/mcp.json`; use the project file for those.

## Signing in (optional)

Cursor supports OAuth for MCP servers (authorization code with PKCE, registering as a public client).
The four public tools need no sign-in. To use the two signed-in tools, use the server's sign-in /
connect action in Cursor's MCP settings and sign in to AI Ball in the browser that opens.

## Check that it works

Ask the agent:

```text
Use the aiball tools: call list_matches for today and tell me how many matches AI Ball covers.
```

An empty list is still a working connection — some days have no covered fixtures, and readings
appear about two hours before kick-off.

The public record, for checking past results: https://aiball.samagent.ai/en/record?src=gh

## Sources

- Cursor MCP configuration (mcp.json locations, remote `url` entries, OAuth): https://cursor.com/docs/context/mcp
  (at the time of writing this redirects to https://docs.grok.com/build/agents-window/mcp, which
  documents the same `.cursor/mcp.json` format).
- Install link format `cursor://anysphere.cursor-deeplink/mcp/install?name=…&config=<base64>`:
  Cursor's MCP install-link documentation; the current docs page above does not show it, so if the
  link does not open, use Option B.
