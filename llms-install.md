# Installing the GoExtrovert MCP Server

Use these instructions when a user asks to connect GoExtrovert to an MCP-compatible AI client.

## Server specification

- **Name:** `goextrovert`
- **URL:** `https://mcp.goextrovert.com`
- **Transport:** Streamable HTTP (`http` / `streamable_http`)
- **Authentication:** OAuth 2.0 with Dynamic Client Registration via browser sign-in
- **API keys / custom headers:** None

## Rules

- Do not clone this repository, install packages, build local code, or run `npx`/`uvx`. GoExtrovert is a hosted remote MCP server.
- Do not ask the user for a LinkedIn password, browser cookies, or a GoExtrovert REST API key. REST API keys do not authenticate MCP.
- When editing a JSON configuration file that already exists, merge the `goextrovert` entry into the existing servers map without removing or altering other servers.
- After adding the server configuration, stop and tell the user to complete the browser OAuth flow and click **Allow**.
- Do not test the connection by counting preloaded tools; clients may load GoExtrovert tools on demand. Verify by running a read-only call (such as reading the user's profile or listing active campaigns) after OAuth succeeds.

## Client setup

Detect which client you are running in and apply the matching method.

### Claude Code

Run in the user's shell:

```bash
claude mcp add --transport http --scope user goextrovert https://mcp.goextrovert.com
```

Then tell the user to run `/mcp` inside Claude Code, select `goextrovert`, choose **Authenticate**, and complete sign-in in the browser.

### Codex CLI

Run in the user's shell:

```bash
codex mcp add goextrovert --url https://mcp.goextrovert.com
codex mcp login goextrovert
```

If `codex mcp login goextrovert` opens or prints a browser link, instruct the user to approve access, then verify with `codex mcp list`.

### Gemini CLI

Run in the user's shell:

```bash
gemini mcp add --transport http --scope user goextrovert https://mcp.goextrovert.com
```

Then tell the user to run `/mcp auth goextrovert` inside `gemini` and complete sign-in in the browser.

### Cursor / Grok Build

Add or merge into `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "goextrovert": {
      "url": "https://mcp.goextrovert.com"
    }
  }
}
```

For the `grok` CLI, run:

```bash
grok mcp add --transport http goextrovert https://mcp.goextrovert.com
```

Tell the user to restart the app (if using the desktop client), enable `goextrovert` in the MCP server list (or run `/mcps` in `grok`), and complete browser OAuth sign-in.

### Antigravity

CLI:

```bash
agy mcp add --type http goextrovert https://mcp.goextrovert.com
```

App or IDE: add or merge into `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "goextrovert": {
      "serverUrl": "https://mcp.goextrovert.com"
    }
  }
}
```

Tell the user to authenticate `goextrovert` in `/mcp` or MCP settings and paste the authorization code if prompted.

### OpenCode

```bash
opencode mcp add goextrovert --global --url https://mcp.goextrovert.com
opencode mcp auth goextrovert
```

### Kimi Code

Add or merge into `~/.kimi-code/mcp.json` using the same `mcpServers` format as Cursor (`"url": "https://mcp.goextrovert.com"`), then tell the user to run `/mcp-config login goextrovert` inside `kimi`.

### Muse Code

Add or merge into `mcp_servers` in `~/.config/muse/settings.json`:

```json
{
  "schema_version": 1,
  "mcp_servers": {
    "goextrovert": {
      "transport": "streamable_http",
      "url": "https://mcp.goextrovert.com",
      "enabled": true,
      "mode": "optional"
    }
  }
}
```

Then run `muse mcp login goextrovert`.

### Other MCP clients

Add a remote Streamable HTTP MCP server at `https://mcp.goextrovert.com` with OAuth authentication and no custom headers or API keys.

## Post-auth verification

If the client requires a new session to load newly added MCP servers, tell the user to open a new chat first. Once authorized, verify the connection with a read-only request:

```text
Show me my active GoExtrovert campaigns.
```
