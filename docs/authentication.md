# Authentication

Brandlio MCP is a **remote** MCP server. Identity travels with each request as a Bearer token — there are no per‑user secret URLs to leak. You can authenticate two ways:

1. [**OAuth 2.1**](#oauth-21-recommended) — recommended for interactive clients.
2. [**Personal Access Tokens (PATs)**](#personal-access-tokens) — for automation and clients that can't run a browser flow.

The server endpoint is:

```
https://mcp.brandlio.io/api/mcp
```

---

## OAuth 2.1 (recommended)

Brandlio implements OAuth 2.1 with **PKCE** and dynamic client registration via **Client ID Metadata Documents**. In practice this means: you add the connector URL, your client bounces you to a Brandlio sign‑in page in the browser, you approve once, and the client stores a short‑lived access token it can refresh automatically.

**How to connect**

1. Add `https://mcp.brandlio.io/api/mcp` as a custom/remote MCP server in your client.
2. When prompted, complete the browser sign‑in (email/password or Google).
3. You're connected. Tokens refresh automatically; you won't need to repeat this often.

You must have a Brandlio account and have connected at least one platform in the dashboard for tools to return data. See [client setup](clients.md) for per‑client steps.

### Discovery endpoints

Standards‑compliant clients discover everything they need automatically from these well‑known endpoints:

| Endpoint | Purpose |
|---|---|
| `GET /.well-known/oauth-protected-resource/api/mcp` | Protected Resource Metadata (RFC 9728) |
| `GET /.well-known/oauth-authorization-server` | Authorization Server Metadata (RFC 8414) |
| `GET /.well-known/openid-configuration` | OpenID discovery compatibility |
| `GET /oauth/authorize` | Authorization endpoint (redirects to sign‑in if needed) |
| `POST /oauth/token` | Token endpoint (`authorization_code`, `refresh_token`) |

On a `401`, the server returns a `WWW-Authenticate: Bearer resource_metadata="…"` header pointing at its protected‑resource metadata, so compliant clients can begin the flow with no manual configuration.

---

## Personal Access Tokens

For headless automation, cron jobs, or clients that don't support interactive OAuth, use a Personal Access Token. Tokens are prefixed `blio_pat_…`.

There are two ways to present a PAT:

### Header mode (preferred)
Send the token as a Bearer header to the standard endpoint:

```
POST https://mcp.brandlio.io/api/mcp
Authorization: Bearer blio_pat_xxxxxxxxxxxxxxxx
```

### URL mode
For clients that only accept a plain URL (no custom headers), embed the token in the path:

```
https://mcp.brandlio.io/api/mcp/t/blio_pat_xxxxxxxxxxxxxxxx
```

> [!WARNING]
> URL‑mode tokens have a **higher exposure surface** — they can end up in logs, browser history, and proxies. Prefer header mode wherever your client supports it, and rotate URL‑mode tokens regularly.

### PAT properties
- **Brand scoping.** A PAT can be issued for a single brand. When scoped, every brand‑aware tool behaves as if only that brand exists; other brands are reported as "not found" rather than "forbidden", so their existence isn't leaked.
- **Rate limiting.** PAT requests are rate‑limited. When you hit the limit the server returns `429` with a `Retry-After` header.
- **Audit logging.** Every PAT use is recorded (header vs URL source) for security review.
- **Revocation & expiry.** PATs can be revoked or set to expire; a revoked or expired token stops working immediately.

---

## Security

- **No shared URL secrets for OAuth.** Identity comes from a Bearer token obtained through a proper OAuth 2.1 + PKCE flow, not a guessable URL.
- **Least privilege.** Connect only the platforms you need; brand‑scoped PATs further narrow a token to one brand.
- **Encrypted at rest.** Platform credentials stored by Brandlio are encrypted.
- **Confirmed writes.** Consequential actions (creating campaigns, editing budgets, pausing entities, adding negatives) are surfaced by the assistant for your approval before they execute.
- **Rate‑limited & audited.** PAT traffic is throttled and logged.
- **Revoke any time.** Disconnect a platform from the Brandlio dashboard, or revoke access from the platform's own security settings, and Brandlio loses access on the next request.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `invalid_token` / `401` | Re‑run the OAuth flow, or check that your PAT is correct and not revoked/expired. |
| `rate_limited` / `429` | Wait for the `Retry-After` window; reduce request frequency. |
| A tool returns "not connected" | Open your Brandlio dashboard and connect (or reconnect) that platform. |
| Client won't start OAuth | Confirm the client supports remote/custom MCP servers and can open a browser; otherwise use a PAT. |
