# X Hosted MCP — Setup

Connect any MCP client (Claude Code, Claude Desktop, Cursor, VS Code, Grok) to X's two
official hosted MCP servers.

| Server | What it does | URL |
| --- | --- | --- |
| **X MCP** | Call X API endpoints — search posts, look up users, bookmarks, trends, news, Articles | `https://api.x.com/mcp` |
| **Docs MCP** | Search and read the X API documentation | `https://docs.x.com/mcp` |

X's OAuth does **not** support native MCP OAuth discovery at the URL, so you do not point
your client at the URL directly. Instead you connect through the open-source **`xurl`**
bridge, which handles OAuth2 and injects a fresh bearer token on every call. The hosted
config in [`.mcp.json`](./.mcp.json) is already wired this way.

> **Heads up — this cloud sandbox can't run it.** This Claude Code web container blocks
> outbound network access to `api.x.com` / `docs.x.com` (gateway returns 403), and the
> first-run OAuth needs an interactive browser. Run the steps below on your **local**
> machine (local Claude Code, Claude Desktop, Cursor, or Grok), not in the web sandbox.

## 1. Create an X app

1. Go to the [X Developer Portal](https://developer.x.com/).
2. Create an app with **OAuth 2.0 enabled**.
3. Register the redirect URI: `https://localhost:8080/callback`
   (the `xurl` default is `http://localhost:8080/callback`; match whatever you register and
   override at runtime with `REDIRECT_URI` if needed).
4. Copy your **`CLIENT_ID`** and **`CLIENT_SECRET`**.

## 2. Provide credentials (never commit them)

`.mcp.json` references `${CLIENT_ID}` and `${CLIENT_SECRET}` so no secrets live in the repo.
Export them in the shell that launches your MCP client:

```bash
export CLIENT_ID="YOUR_X_APP_CLIENT_ID"
export CLIENT_SECRET="YOUR_X_APP_CLIENT_SECRET"
```

## 3. One-time OAuth login

```bash
# Standard (opens a browser):
npx -y @xdevplatform/xurl auth oauth2 --app my-app

# Headless machine (no browser): prints a URL to approve manually
npx -y @xdevplatform/xurl auth oauth2 --app my-app --headless
```

Tokens are cached locally and auto-refreshed after the first login.

## 4. Use it

With this repo open as the workspace, the client reads `.mcp.json` and launches both
servers via the `xurl` bridge automatically. Verify:

```bash
# Claude Code
claude mcp list          # should show x-api and x-docs

# Grok equivalent
grok mcp doctor xapi
grok mcp list
```

### Manual / non-project install (Claude Code)

```bash
claude mcp add x-api  -e CLIENT_ID=$CLIENT_ID -e CLIENT_SECRET=$CLIENT_SECRET \
  -- npx -y @xdevplatform/xurl mcp https://api.x.com/mcp
claude mcp add x-docs -e CLIENT_ID=$CLIENT_ID -e CLIENT_SECRET=$CLIENT_SECRET \
  -- npx -y @xdevplatform/xurl mcp https://docs.x.com/mcp
```

## Security notes

- Never commit `CLIENT_ID` / `CLIENT_SECRET` — use the env-var references in `.mcp.json`.
- Never run `xurl token` inside an agent/LLM session: it prints a live access token to
  stdout, which is a credential and must not enter model context.
- Access uses **your account's permissions** — the agent can act as you on X.

## References

- `xurl` CLI: https://github.com/xdevplatform/xurl
- `xmcp` (X MCP server): https://github.com/xdevplatform/xmcp
- X MCP docs: https://docs.x.com/tools/mcp
