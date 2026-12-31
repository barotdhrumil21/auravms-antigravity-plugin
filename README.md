# AuraVMS — Procurement, RFQs & Purchase Orders — Google Antigravity Plugin

Create and manage supplier RFQs, compare vendor quotes with L1/L2/L3 price and lead-time ranking, send throttled supplier reminders, and place purchase orders with human confirmation.

## Install in Google Antigravity

```bash
agy plugin install https://github.com/barotdhrumil21/auravms-antigravity-plugin.git
```

## Authentication

This plugin connects to the hosted Streamable HTTP MCP server at `https://mcp.auravms.com/mcp` using **OAuth 2.1 + PKCE**. On your first tool call, Antigravity opens your browser so you can sign in and click **Allow** — no API keys or local secrets required.

## Suggested Prompts

- "List our active suppliers and open RFQs"
- "Compare vendor quotes on our latest RFQ by L1/L2/L3 price and lead time"
- "Create a draft RFQ for 500 units of anodized aluminum enclosures"

## Links

- Documentation: https://www.auravms.com/agents
- Website: https://www.auravms.com
- License: [MIT](LICENSE)
