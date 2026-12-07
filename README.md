# PVBiz for Claude Code

Ask Claude about your PVBiz solar fleet in plain language: which plants are offline, how much a plant generated last month, what an alert's root cause was, what a plant saved. The plugin connects Claude Code to the PVBiz MCP server (`https://mcp.pvbiz.co.za/mcp`) and adds a skill that helps Claude read the figures correctly.

Everything is **read-only**: Claude can look at your data but cannot change plants, alerts, settings or reports.

## Before you start

- A PVBiz account in an organisation where an Organisation Admin has turned on **AI & API access** (Team, then AI & API access).
- Claude Code.

## Install

```bash
claude plugin marketplace add pvbiz-za/pvbiz-claude-plugin
claude plugin install pvbiz@pvbiz
```

Then in Claude Code run `/mcp`, choose **pvbiz**, and pick **Authenticate**. Your browser opens the PVBiz sign-in and consent screens. Sign in with your PVBiz account, approve access, and you are connected.

If you already added the server by hand (`claude mcp add ... pvbiz`), remove that entry first (`claude mcp remove pvbiz`) so the tools are not listed twice.

## Try it

- "Which of my plants are offline right now?"
- "How much solar did my plants produce last month?"
- "Show the open critical alerts and their root causes."
- "What did my plant save in October?"

## Without a browser (scripts, CI)

The plugin uses browser sign-in. For headless use, create an API key in PVBiz (Account, then AI tools & API keys) and add the server directly instead of the plugin:

```bash
claude mcp add --transport http pvbiz https://mcp.pvbiz.co.za/mcp \
  --header "Authorization: Bearer $PVBIZ_API_KEY"
```

Keep the key in an environment variable or secret store. Never commit it or paste it into a chat.

## Turn it off

- Just you: `claude plugin disable pvbiz@pvbiz`, or revoke the connection in PVBiz (Account, then AI tools & API keys).
- Your whole organisation: an Organisation Admin turns off AI & API access. Every connection stops at once.

## Security and your data

- Sign-in uses OAuth 2.1 in your browser. Claude never sees your PVBiz password.
- Each connection is tied to one organisation and can only see what your PVBiz role can see.
- Your Organisation Admin decides whether AI access is on, and can see every call in the access log (Team, then AI & API access).
- You can revoke any connection or API key at any time (Account, then AI tools & API keys).

See the [Security](https://app.pvbiz.co.za/legal/security), [Privacy](https://app.pvbiz.co.za/legal/privacy) and [Data processing](https://app.pvbiz.co.za/legal/data-processing) pages.

## Support

Setup guide for every AI tool: https://www.pvbiz.co.za/ai/

support@pvbiz.co.za

## Licence

MIT. See [LICENSE](LICENSE).
