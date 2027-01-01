# AI Ball in Manus

Add AI Ball's remote MCP server to Manus as a custom MCP server so Manus can read football data and
match analysis: which matches are on, home / draw / away probabilities, head-to-head and form, and
the public record of past readings.

- Server URL: `https://aiball.samagent.ai/api/mcp/public` (HTTPS, Streamable HTTP)
- Four tools, no account or sign-in needed, read-only: `list_matches`, `get_match_analysis`,
  `get_match_context`, `get_open_record`.

## Steps

1. In Manus, open **Settings → Integrations → Custom MCP Servers** and click **Add Server**.
   (Some Manus versions label this **Settings → Connectors → Add connectors → Custom MCP → Add
   custom MCP**; newer builds may show **Connectors → Create → Add MCP by URL**. They lead to the same
   form.)
2. Fill in:
   - **Server name:** `AI Ball`
   - **Server URL:** `https://aiball.samagent.ai/api/mcp/public`
   - **Transport** (if the form asks): HTTP / Streamable HTTP — not SSE
   - **Authentication:** leave empty
3. Save. Manus checks that it can reach the server and fetch the tool list; you should see the AI Ball
   tools.
4. In a task, make sure the AI Ball server is enabled, then ask:

   ```text
   Use AI Ball: list today's covered football matches.
   ```

   An empty list still means the connection works — some days have no covered fixtures, and
   readings appear about two hours before kick-off.

If saving fails with "could not connect", check that the URL ends in `/api/mcp/public` and the transport is not
set to SSE.

## If custom MCP is not available on your account

Manus can still read the public record pages by browsing:
https://aiball.samagent.ai/en/record?src=gh and https://aiball.samagent.ai/en/matches?src=gh

## Sources

- Manus custom MCP servers: https://manus.im/docs/integrations/custom-mcp
- Manus connectors overview: https://manus.im/features/connectors
