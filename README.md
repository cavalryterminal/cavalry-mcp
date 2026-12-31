# Cavalry MCP server: SEC filings research for AI assistants
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-cavalryterminal-cavalry-mcp-70f9f0dc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-cavalryterminal-cavalry-mcp-70f9f0dc)


<a href="https://cavalryterminal.com/"><img src="https://cavalryterminal.com/static/cavalry-logo-red-dark-big-1024.png" alt="Cavalry" width="96"></a>

Cavalry is a research service built on US SEC filings and politicians' trade reports. This page describes its remote MCP server, which lets an AI assistant (Claude, ChatGPT and other MCP clients) read Cavalry's structured SEC data and answer with links to the original filings.

- **Server URL:** `https://cavalryterminal.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth with PKCE and automatic client registration, or a personal access key sent as a Bearer token
- **Tools:** 23, all read-only
- **Price:** Free: 14 of 23 tools. Premium: all 23 tools.
- **Website:** [cavalryterminal.com](https://cavalryterminal.com/)

There is nothing to install or host. The server runs at the address above. This repository holds documentation only.

Listed in the official MCP Registry as [`com.cavalryterminal/sec-filings`](https://registry.modelcontextprotocol.io/v0.1/servers/com.cavalryterminal%2Fsec-filings/versions/latest). The registry entry is [`server.json`](server.json).

## What the data covers

Cavalry reads public records from SEC EDGAR, the Clerk of the U.S. House and the U.S. Office of Government Ethics. Source links appear where available.

| Area | Source |
|---|---|
| Insider transactions and proposed sales | Forms 3, 4 and 5, Form 144 |
| Large holder stakes | Schedule 13D and Schedule 13G |
| Institutional holdings | Form 13F |
| Company financings | Registration statements, prospectuses, Form 8-K and 6-K |
| Current reports | Form 8-K and 8-K/A, with their items |
| Trading suspensions | SEC trading suspension orders |
| Financial statements and company comparison | Forms 10-K and 10-Q |
| Capital structure | SEC XBRL Company Facts and cover page counts |
| Fails to deliver | The SEC's half month files |
| Politicians' trades | Reports from the House Clerk and the Office of Government Ethics (no Senate) |

The connector covers U.S. records. It has no live market prices or Senate disclosures. Check the dates and coverage in each result.

## Tools

| Tool | What it returns | Plan |
|---|---|---|
| `insider_transactions` | Insider filings, newest first: Form 4 buys and sales, Form 144 proposed sales, Schedule 13D / 13G stakes | Free and Premium |
| `insider_event` | One insider filing in full, with its trade lines and amendments | Free and Premium |
| `insider_holdings` | Each insider’s last reported holdings from Forms 3, 4 or 5 | Premium |
| `fund_holders` | Which managers reported holding a stock on Form 13F for a quarter | Premium |
| `fund_holdings` | One manager's Form 13F report for a quarter, one row per position | Premium |
| `financings_list` | Company financings from SEC filings, one row per deal | Premium |
| `financing_get` | One financing deal with every related SEC document | Premium |
| `financial_statements` | A company's income statement, balance sheet and cash flow by quarter or year | Free and Premium |
| `company_compare` | Two to ten companies side by side on filed figures | Free and Premium |
| `capital_structure` | A company's shares, float, cash, debt and shelf registration from its filings | Premium |
| `filings_list` | SEC filings, newest first: 8-K, Form 4, Form 144, 13D / 13G, suspensions, financing filings | Free and Premium |
| `filing_get` | One filing with the facts read from it and its amendments | Free and Premium |
| `halts_list` | SEC trading suspension orders, newest first | Free and Premium |
| `halt_get` | One trading suspension order with its dates, reason and source | Free and Premium |
| `failed_deliveries` | A security's fails to deliver by settlement day | Free and Premium |
| `sec_tables` | The queryable SEC tables and their columns | Premium |
| `sec_query` | A bounded read of one stored SEC table, with filters, sorting and grouping | Premium |
| `politician_trades` | Trades reported by House members and senior executive branch officials, with the stated amount range | Free and Premium |
| `politician_filing` | One disclosure report with its trades | Free and Premium |
| `cluster_buys` | Companies where three or more insiders bought within ten days | Premium |
| `people` | Finds an insider, investment manager or official by name | Free and Premium |
| `person_profile` | One person's public record | Free and Premium |
| `company_profile` | One company's recent filings and holders | Free and Premium |

## Connect

Sign in to Cavalry or create a free account, then approve the connection. Free includes insider and politician trades, filings, trading suspensions, fails to deliver and financials, with up to 25 tool answers with data per day. A single question can use several tools. Some views within Free tools require Premium. Premium includes all 23 tools and removes the daily answer cap. See [plans](https://cavalryterminal.com/plans).

**Claude or ChatGPT.** Open [Connect an AI assistant](https://cavalryterminal.com/connect-ai) and choose your assistant. For manual setup in a compatible client, add a remote connector and paste the server URL above.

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

- What did Ford report for revenue and cash last quarter?
- Which stocks did House members buy in the last 30 days?
- Which insiders bought more than $500,000 of their own company's stock in the last 7 days?
- Show the Form 144 notices of proposed sales above $5 million filed this week.
- Who are the largest institutional holders of Apple in the latest 13F quarter? (Premium)
- Which companies announced or priced an equity financing in the last 7 days? (Premium)
- What did this company report in its most recent Form 8-K, and under which items?
- Which stocks has the SEC suspended from trading in the past year, and why?

## Free live tables

These sample tables are public and need no account.

- [Biggest U.S. insider buys in the last 7 days](https://cavalryterminal.com/biggest-us-insider-buys)
- [Insider cluster buys reported in the last 7 days](https://cavalryterminal.com/insider-cluster-buys)
- [Latest politician trades](https://cavalryterminal.com/latest-politician-trades)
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

[Support](https://cavalryterminal.com/support) · [Privacy](https://cavalryterminal.com/privacy) · [Terms](https://cavalryterminal.com/terms)

[![Cavalry MCP connector](https://glama.ai/mcp/connectors/com.cavalryterminal/sec-filings/badges/score.svg)](https://glama.ai/mcp/connectors/com.cavalryterminal/sec-filings)
