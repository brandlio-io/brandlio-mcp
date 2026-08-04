# Client setup

Brandlio MCP works with any client that speaks the Model Context Protocol. The connector URL is always the same:

```
https://mcp.brandlio.io/api/mcp
```

Most clients use **OAuth** — you'll complete a one‑time browser sign‑in the first time you connect. For clients that can't run an interactive OAuth flow, use a **Personal Access Token** (see [authentication](authentication.md)).

**Before you start:** create a Brandlio account at [brandlio.io](https://www.brandlio.io) and connect at least one platform from the dashboard. Otherwise the tools will report "not connected".

- [Claude (web & desktop)](#claude-web--desktop)
- [Claude Code](#claude-code)
- [Cursor](#cursor)
- [VS Code (GitHub Copilot)](#vs-code-github-copilot)
- [Windsurf](#windsurf)
- [ChatGPT](#chatgpt)
- [Gemini](#gemini)
- [Generic / other clients](#generic--other-clients)

---

## Claude (web & desktop)

1. Open **Settings → Connectors**.
2. Click **Add custom connector**.
3. Paste `https://mcp.brandlio.io/api/mcp`.
4. Click **Connect** and complete the browser sign‑in.
5. Start a new conversation — Brandlio's tools are now available.

---

## Claude Code

Add the server from your terminal:

```bash
claude mcp add --transport http brandlio https://mcp.brandlio.io/api/mcp
```

Then, inside Claude Code, run:

```text
/mcp
```

and choose **Authenticate** to complete the OAuth flow in your browser.

---

## Cursor

Add Brandlio to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (per‑project), or use **Settings → MCP → Add new MCP server**:

```json
{
  "mcpServers": {
    "brandlio": {
      "url": "https://mcp.brandlio.io/api/mcp"
    }
  }
}
```

Reopen the MCP settings and complete the OAuth prompt. A green indicator confirms the connection.

---

## VS Code (GitHub Copilot)

Create `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "brandlio": {
      "type": "http",
      "url": "https://mcp.brandlio.io/api/mcp"
    }
  }
}
```

Open the **MCP: List Servers** command, start the Brandlio server, and complete authentication. Brandlio's tools then appear in Copilot Chat's **Agent** mode.

---

## Windsurf

Add Brandlio as a remote MCP server in Windsurf's MCP configuration:

```json
{
  "mcpServers": {
    "brandlio": {
      "serverUrl": "https://mcp.brandlio.io/api/mcp"
    }
  }
}
```

Refresh the server list and complete the OAuth sign‑in when prompted.

> If your Windsurf version doesn't support interactive OAuth for remote servers, use a Personal Access Token in [URL mode](authentication.md#url-mode).

---

## ChatGPT

Add Brandlio as a **connector / custom MCP server** from ChatGPT's settings (requires a plan and workspace that support MCP connectors). Use:

```
https://mcp.brandlio.io/api/mcp
```

and complete the sign‑in. Once added, enable it for a conversation and ask away.

---

## Gemini

Add Brandlio as an MCP server in your Gemini client configuration using the same URL:

```
https://mcp.brandlio.io/api/mcp
```

Gemini is a natural fit for the Google stack (Ads, Merchant Center, Search Console, GA4, YouTube) plus every other connected platform.

---

## Generic / other clients

Any MCP client can connect over streamable HTTP:

- **Endpoint:** `https://mcp.brandlio.io/api/mcp`
- **Transport:** streamable HTTP
- **Auth:** OAuth 2.1 (PKCE) **or** `Authorization: Bearer blio_pat_…`

For clients that accept only a URL and no custom headers, use PAT URL mode:

```
https://mcp.brandlio.io/api/mcp/t/blio_pat_xxxxxxxxxxxxxxxx
```

See [authentication](authentication.md) for the full details, discovery endpoints, and security guidance.

---

## Verify your connection

Once connected, ask the assistant something simple to confirm data is flowing:

```text
List my connected accounts.
Check my Google Ads auth status.
What brands are in my Brandlio workspace?
```

If a platform reports "not connected", open your Brandlio dashboard and connect it, then try again.
