# GoExtrovert LinkedIn MCP Server

Connect Claude, ChatGPT, Cursor, Codex, Gemini, Grok Bot, or any MCP client to [GoExtrovert's LinkedIn MCP server](https://www.goextrovert.com/ai-agents/linkedin-mcp-server) to find B2B prospects, manage outreach campaigns, review comment drafts, and reply to DMs in plain language.

GoExtrovert runs your warm LinkedIn outreach in the cloud on an isolated, paced session. Your AI assistant connects to GoExtrovert over MCP (`https://mcp.goextrovert.com`) so you can search B2B buyers, review comment drafts, answer DMs, and control campaigns without browser extensions or local scripts clicking inside LinkedIn.

This repository contains setup guides, configuration examples, and manifests for GoExtrovert's hosted remote MCP server. No local server installation or API key is required.

## Quickstart

- **Endpoint:** `https://mcp.goextrovert.com`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.0 with Dynamic Client Registration (browser sign-in)
- **ChatGPT Store:** [Install GoExtrovert in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af475babb308191aea0159cb970e01a)
- **Agent-driven setup:** Paste this repository URL into your coding agent and point it to [`llms-install.md`](./llms-install.md)

### CLI one-liners

**Claude Code**

```bash
claude mcp add --transport http --scope user goextrovert https://mcp.goextrovert.com
```

Then run `claude`, enter `/mcp`, select `goextrovert`, and choose **Authenticate**.

Or install as a Claude Code plugin:

```text
/plugin marketplace add goextrovert/linkedin-mcp-server
/plugin install goextrovert@goextrovert
```

**Codex CLI**

```bash
codex mcp add goextrovert --url https://mcp.goextrovert.com
codex mcp login goextrovert
```

**Gemini CLI**

```bash
gemini mcp add --transport http --scope user goextrovert https://mcp.goextrovert.com
```

Then run `gemini` and enter `/mcp auth goextrovert`.

### First message after connecting

Start a new chat and run a read-only check:

```text
Check my GoExtrovert connection. Look at my account, tell me in a few lines what is ready or waiting for me, and suggest the most useful next step.
```

## Supported AI Assistants

| Assistant | Setup guide | Product page |
|---|---|---|
| Claude (Web, Desktop, Claude Code) | [docs/claude.md](./docs/claude.md) | [Claude + LinkedIn](https://www.goextrovert.com/ai-agents/claude-linkedin-connector) |
| ChatGPT (Store & custom connector) | [docs/chatgpt.md](./docs/chatgpt.md) | [ChatGPT + LinkedIn](https://www.goextrovert.com/ai-agents/chatgpt-linkedin) |
| Cursor (Grok Build) | [docs/cursor.md](./docs/cursor.md) | [LinkedIn MCP Server](https://www.goextrovert.com/ai-agents/linkedin-mcp-server) |
| Gemini & Gemini CLI | [docs/gemini.md](./docs/gemini.md) | [Gemini + LinkedIn](https://www.goextrovert.com/ai-agents/gemini-linkedin) |
| Codex (CLI, Desktop, IDE) | [docs/codex.md](./docs/codex.md) | [LinkedIn MCP Server](https://www.goextrovert.com/ai-agents/linkedin-mcp-server) |
| Grok Bot | [docs/grok.md](./docs/grok.md) | [Grok Bot + LinkedIn](https://www.goextrovert.com/ai-agents/grok-bot-linkedin) |
| Meta Muse | [Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp) | [Meta Muse + LinkedIn](https://www.goextrovert.com/ai-agents/muse-linkedin) |
| OpenAI Dots | [Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp) | [OpenAI Dots + LinkedIn](https://www.goextrovert.com/ai-agents/dots-linkedin) |
| Antigravity (App, CLI, IDE) | [antigravity/README.md](./antigravity/README.md) | [LinkedIn MCP Server](https://www.goextrovert.com/ai-agents/linkedin-mcp-server) |
| Any remote MCP client (Perplexity, GitHub Copilot, OpenCode, Kimi Code, Mistral Vibe, Muse Code) | [Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp) | [LinkedIn MCP Server](https://www.goextrovert.com/ai-agents/linkedin-mcp-server) |

## What you can do

- **Find prospects with Lead Finder:** Search 400M+ professional profiles and 70M+ companies across 39 filters (job title, seniority, company size, location, industry, technologies, and more). Preview matches before importing into a campaign.
- **Run and manage campaigns:** View, create, start, stop, duplicate, share, or transfer campaigns. Manage prospect lists, monitored topics, Intent Signals campaigns, and saved voices (talking points, selling points, DM snippets, and comment examples).
- **Read profiles and recent activity:** Inspect LinkedIn profiles, recent posts, and recent comments for connected accounts or any public LinkedIn profile URL.
- **Review and approve comments:** List pending comment drafts across all active campaigns, edit or rewrite drafts in your saved voice, choose comment, reaction, or both, and approve individual drafts or top matches from your feed.
- **Handle LinkedIn DMs:** List conversations, read threads, draft or refine replies in your voice, and queue or send messages.

GoExtrovert runs actions inside your account's daily limits, working hours, permissions, and credit balance. Your AI assistant never receives your LinkedIn password or browser cookies, and MCP tools cannot change billing or add or remove teammates.

## Example prompts

```text
Show me my active GoExtrovert campaigns and saved voices.
```

```text
Find VPs of Sales at US SaaS companies with 50 to 200 employees that use HubSpot. Preview the matches before importing anyone.
```

```text
Show me the comments waiting for approval across all my campaigns. Do not approve anything yet.
```

```text
Draft a short reply to the latest DM from Anna in my saved voice. Show me the draft before sending.
```

```text
Create a nurturing campaign for senior product managers in New York using my default voice.
```

## Links and documentation

- [LinkedIn MCP Server Overview](https://www.goextrovert.com/ai-agents/linkedin-mcp-server)
- [Full MCP Setup & Troubleshooting Guide](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp)
- [Privacy Policy](https://www.goextrovert.com/privacy)
- [Terms of Service](https://www.goextrovert.com/terms)
- Support: `support@goextrovert.com`

## License

MIT. See [LICENSE](./LICENSE).
