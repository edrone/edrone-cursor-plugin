# edrone plugin for Cursor

[edrone](https://edrone.me/) is a marketing automation and CRM platform for online stores. This plugin connects Cursor to your edrone account, so you can explore your store's marketing and sales data in plain language and manage your account from the chat.

## What is in the plugin

- **MCP server** `edrone` at `https://mcp.edrone.me/mcp` (see `mcp.json`).
- **Skill `get-started`**: checks the connection and shows what your account data can answer.
- **Skill `marketing-performance-review`**: a structured review of a period across revenue, channels, campaigns, automations, audience and products.

## What you can ask

- Campaigns: newsletters and automations (abandoned cart, welcome, win-back and more) with sent volumes, open and click rates, conversions and attributed revenue.
- Revenue and impact: revenue by channel, by feature and over time, and edrone's share of your store revenue.
- Customers and audiences: subscriber growth, RFM segments, top customers and customer product interactions.
- Products and orders: best sellers, product performance, order counts and order details.
- Onsite, traffic and billing: onsite widget performance, store traffic and conversion funnel, subscriptions, SMS and WhatsApp credits and billing details.
- How edrone works: answers from the edrone Help Center, with a link to the article.

Example prompts:

- Which newsletters performed best last month?
- How much revenue did edrone generate last quarter, by channel?
- Run a marketing performance review for the last 30 days.

## Requirements

An active edrone account. The plugin works only with your own edrone account.

## Configuration

There is nothing to configure and no API key to paste.

1. Install the plugin.
2. The first time Cursor uses the edrone server, it opens the edrone sign-in page in your browser. Sign in with your edrone account and approve the connection in the edrone panel.
3. Ask a question about your store, or ask Cursor to get started with edrone.

Sign-in uses OAuth 2.1. You see and change only the data of the store you are authorized for, with your own roles in the edrone panel. An account administrator can review connected assistants in edrone and revoke or block access at any time.

## What the plugin changes

Most tools only read data. Nothing in your account is changed unless you ask for it.

## Support and policies

- Setup guide: https://docs.edrone.me/guides/mcp/
- Help Center: https://help.edrone.me/en/
- Privacy policy: https://edrone.me/privacy-policy/
- Terms of service: https://edrone.me/terms/

## License

MIT. See `LICENSE`.
