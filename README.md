# Cavalry MCP server: SEC filings research for AI assistants

[![Cavalry MCP connector](https://glama.ai/mcp/connectors/com.cavalryterminal/sec-filings/badges/score.svg)](https://glama.ai/mcp/connectors/com.cavalryterminal/sec-filings)

Cavalry is a research service built on US SEC filings. This page describes its remote MCP server, which lets an AI assistant (Claude, ChatGPT and other MCP clients) read Cavalry's structured SEC data and answer with links to the original filings.

- **Server URL:** `https://cavalryterminal.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 (PKCE, dynamic client registration), or a personal access key sent as a Bearer token
- **Tools:** 15, all read-only
- **Website:** [cavalryterminal.com](https://cavalryterminal.com/)

There is nothing to install or host. The server runs at the address above. This repository holds documentation only.

Listed in the official MCP Registry as [`com.cavalryterminal/sec-filings`](https://registry.modelcontextprotocol.io/v0.1/servers/com.cavalryterminal%2Fsec-filings/versions/latest). The registry entry is [`server.json`](server.json).

## What the data covers

Everything comes from documents filed with the SEC, stored by Cavalry and returned with the SEC source link.

| Area | SEC source |
|---|---|
| Insider transactions and proposed sales | Forms 3, 4 and 5, Form 144 |
| Large holder stakes | Schedule 13D and Schedule 13G |
| Institutional holdings | Form 13F |
| Company financings | Registration statements, prospectuses, Form 8-K and 6-K |
| Current reports | Form 8-K and 8-K/A, with their items |
| Trading suspensions | SEC trading suspension orders |
| Capital structure | SEC XBRL Company Facts and cover page counts |
| Fails to deliver | The SEC's half month files |

It does not provide prices, market values, news or non-US data. Each result states the dates it covers and says plainly when data is partial.

## Tools

| Tool | What it returns |
|---|---|
| `insider_transactions` | Insider filings, newest first: Form 4 buys and sales, Form 144 proposed sales, Schedule 13D / 13G stakes |
| `insider_event` | One insider filing in full, with its trade lines and amendments |
| `insider_holdings` | What each insider of a company owns after their latest Form 3, 4 or 5 |
| `fund_holders` | Which managers reported holding a stock on Form 13F for a quarter |
| `fund_holdings` | One manager's Form 13F report for a quarter, one row per position |
| `financings_list` | Company financings from SEC filings, one row per deal |
| `financing_get` | One financing deal with every related SEC document |
| `capital_structure` | A company's shares, float, cash, debt and shelf registration from its filings |
| `filings_list` | SEC filings, newest first: 8-K, Form 4, Form 144, 13D / 13G, suspensions, financing filings |
| `filing_get` | One filing with the facts read from it and its amendments |
| `halts_list` | SEC trading suspension orders, newest first |
| `halt_get` | One trading suspension order with its dates, reason and source |
| `failed_deliveries` | A security's fails to deliver by settlement day |
| `sec_tables` | The queryable SEC tables and their columns |
| `sec_query` | A bounded read of one stored SEC table, with filters, sorting and grouping |

## Connect

You need a Cavalry account on the Premium plan. See [plans](https://cavalryterminal.com/plans).

**Claude (claude.ai and the desktop app).** Open Settings, then Connectors, add a custom connector and paste the server URL. Sign in to Cavalry when asked.

**ChatGPT.** In ChatGPT's settings, add a custom connector with the server URL (this can require turning on developer mode first), then sign in to Cavalry when asked.

**Claude Code.**

```bash
claude mcp add --transport http cavalry https://cavalryterminal.com/mcp
```

**Other MCP clients.** Add a remote server with the URL above. Clients that support OAuth discover the sign-in automatically. For a client that takes a static header instead, create a personal access key in your Cavalry account settings and send it as `Authorization: Bearer <key>`.

```json
{
  "mcpServers": {
    "cavalry": {
      "type": "http",
      "url": "https://cavalryterminal.com/mcp"
    }
  }
}
```

Menu names in assistants change over time. If a step above does not match what you see, look for "connectors" or "MCP servers" in the assistant's settings.

## Example questions

- Which insiders bought more than $500,000 of their own company's stock in the last 7 days?
- Show the Form 144 notices of proposed sales above $5 million filed this week.
- Who are the largest institutional holders of Apple in the latest 13F quarter?
- Which companies announced or priced an equity financing in the last 7 days?
- What did this company report in its most recent Form 8-K, and under which items?
- Which stocks has the SEC suspended from trading in the past year, and why?

## Free live tables

These pages are public, need no account and are rebuilt from the same data through the day.

- [Biggest U.S. insider buys in the last 7 days](https://cavalryterminal.com/biggest-us-insider-buys)
- [Insider cluster buys reported in the last 7 days](https://cavalryterminal.com/insider-cluster-buys)
- [Largest proposed insider sales on Form 144](https://cavalryterminal.com/largest-proposed-insider-sales)
- [Largest new U.S. equity financings](https://cavalryterminal.com/largest-us-equity-financings)
- [New activist stakes in initial Schedule 13D filings](https://cavalryterminal.com/new-activist-stakes)
- [Latest 13F filings and top reported holdings](https://cavalryterminal.com/latest-13f-holdings)
- [Recent material Form 8-K filings by item](https://cavalryterminal.com/recent-material-8k-filings)
- [SEC trading suspension orders in the past year](https://cavalryterminal.com/recent-sec-trading-suspension-orders)

## Guides

- [Connect an AI assistant to SEC research](https://cavalryterminal.com/connect-ai)
- [SEC insider transactions and holdings](https://cavalryterminal.com/insider-trading-data)
- [Institutional ownership from Form 13F](https://cavalryterminal.com/institutional-ownership-13f)
- [Company financings from SEC filings](https://cavalryterminal.com/company-financings)
- [SEC Form 8-K filings](https://cavalryterminal.com/sec-8k-filings)
- [SEC trading suspension orders](https://cavalryterminal.com/sec-trading-suspensions)
- [Site summary for AI readers (llms.txt)](https://cavalryterminal.com/llms.txt)

## Good to know

- All tools are read-only. They change nothing in your account and nothing outside it.
- Requests run under your own account's permissions. You can disconnect an application or revoke a key in your account settings at any time.
- Check an assistant's answer against the linked filing before relying on it. Cavalry reports what filings say; it does not give investment advice.

## Support

[cavalryterminal.com/support](https://cavalryterminal.com/support)
