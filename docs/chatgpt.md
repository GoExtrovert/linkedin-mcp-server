# Connect GoExtrovert to ChatGPT

Manage LinkedIn prospecting, comment drafts, and DM follow-ups from ChatGPT through the [GoExtrovert ChatGPT LinkedIn integration](https://www.goextrovert.com/ai-agents/chatgpt-linkedin). GoExtrovert handles campaign execution and account pacing in the cloud while you steer it from ChatGPT on web, desktop, or mobile.

- **ChatGPT Store:** [Install GoExtrovert in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af475babb308191aea0159cb970e01a)
- **Server URL (custom connector):** `https://mcp.goextrovert.com`
- **Transport:** Streamable HTTP with OAuth 2.0

## Install from the ChatGPT Store

1. Open the [GoExtrovert ChatGPT listing](https://chatgpt.com/plugins/plugin_asdk_app_6af475babb308191aea0159cb970e01a).
2. Click **Install plugin**, then click **Connect**.
3. Complete OAuth sign-in to GoExtrovert in the browser and click **Allow**.
4. Start a new chat, type `@`, and select the GoExtrovert plugin (listed as `Extrovert` in ChatGPT).

Tool updates reach the ChatGPT app automatically without manual refreshes.

## Custom MCP connector setup

If your workspace connects remote MCP servers manually:

1. Open your ChatGPT plugin or connector settings (`chatgpt.com/plugins`) and add a new MCP connector.
2. Enter `https://mcp.goextrovert.com` as the server URL and choose OAuth sign-in.
3. Complete browser authorization and enable the connector in a new chat.

On ChatGPT Business, Enterprise, and Edu workspaces, an admin or owner may need to enable custom plugins first. Write actions (approving comments, sending DMs, updating campaigns) are available on Business, Enterprise, and Edu plans; ChatGPT Pro supports read-only checks.

## Verify the connection

Start a new chat, mention the plugin with `@`, and send:

```text
Check my GoExtrovert connection. Look at my account, tell me what is ready or waiting for me, and suggest the next step.
```

## Example prompts

- `Show me my active GoExtrovert campaigns.`
- `Show me pending LinkedIn comments waiting for approval. Do not approve anything yet.`
- `Draft a short reply to the latest DM conversation in my saved voice without sending it.`

## Troubleshooting

If ChatGPT does not invoke GoExtrovert tools, start a fresh chat, type `@` to select the plugin explicitly, and confirm browser OAuth succeeded. Full reference: [GoExtrovert MCP Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp).
