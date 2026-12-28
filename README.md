<p align="center"><img src="icon.png" width="120" height="120" alt="Parimkiirlaen.ee logo"></p>

[![Parimkiirlaen.ee MCP connector](https://glama.ai/mcp/connectors/ee.parimkiirlaen/mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/ee.parimkiirlaen/mcp-server)

# Parimkiirlaen.ee MCP Server

You drew €1,000 from a credit line at 36% a year. How long until it is paid off at €60 a month? What if you only pay the 5% minimum?

Parimkiirlaen.ee gives your AI assistant the terms of the Estonian credit lines (krediidikonto, laenulimiit) in its comparison: how each is repaid, what drawing money costs and whether the agreement has an end date. Every figure has the lender's source and the date it was checked. A calculator then shows how many months a used balance takes to repay.

Answers are in Estonian. No account or API key is required. This repository contains connection settings and documentation for the hosted service.

- **Server URL:** `https://parimkiirlaen.ee/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **Registry name:** `ee.parimkiirlaen/mcp-server`
- **Documentation:** [parimkiirlaen.ee/mcp-server](https://parimkiirlaen.ee/mcp-server/) (in Estonian)

**What you can find out**

- Which credit lines cover an amount and a repayment period, and which are not confirmed.
- Whether an agreement is open-ended, and what the lender publishes about the minimum payment.
- How many months a used balance takes to repay, with a fixed payment or a percentage of the balance.
- Why a payment never clears the debt.

**Try it**

1. Millised Parimkiirlaen.ee krediidikontod lubavad võtta 500 € kolmeks kuuks?
2. Võtsin krediidikontolt 1000 €, intress on 36% aastas. Mitme kuuga saan selle Parimkiirlaen.ee arvutuse järgi tagasi, kui maksan 60 € kuus?
3. Kui kaua kestab 2000 € tagasimaksmine Parimkiirlaen.ee järgi, kui intress on 36% aastas ja maksan iga kuu 5% kasutatud summast, aga vähemalt 20 €?

**What the results do not tell you**

The comparison covers selected lenders, not the whole market, and credit lines only. One-off loans are not included. A match means that the amount and period are within the limits the lender publishes. It is not an approval and does not say whether you can afford the debt.

A minimum payment does not show when the debt ends. That takes the balance, the interest rate and the smallest payment in euros.

## Tools

| Tool | What it does |
|---|---|
| `list_credit_lines` | Lists the credit lines with limit, term, minimum payment, interest, interest-free period and draw fee. With an amount or a term it also says which published limits cover it. |
| `get_credit_line_terms` | Shows everything confirmed about one credit line: fees, annual percentage rate of charge (KKM), the lender's example, registration and sources. |
| `estimate_payoff` | Calculates how many months a used balance takes to repay and what it costs. Says when the payment does not cover the interest or the debt never ends. |

All three tools only read and calculate.

### Reading a response

- `fit` is `confirmed`, `not_confirmed` or `not_checked`. Do not present a product with `not_confirmed` as a match.
- A value is `null` when the lender does not publish it or it is not confirmed; the reason is given with it. A missing term does not mean that the agreement is open-ended.
- Figures older than 60 days are marked as ageing. Figures older than 90 days are left out.
- `estimate_payoff` assumes no new draws, a fixed rate, payments on time and a monthly rate of 1/12 of the yearly rate. A lender that counts days can publish slightly different figures.
- `notes` holds the assumptions behind the answer. Read them before you use the figures.

## Connect

In your MCP client, add a remote server using the URL above. Choose Streamable HTTP and no authentication. Start a new conversation and ask the assistant which credit lines are in the Parimkiirlaen.ee comparison.

Copy the server URL exactly as shown. Use HTTPS, leave out www and do not add a trailing slash after /mcp. The documentation page is for your browser. Paste the server URL into your MCP client.

### Claude Code

```bash
claude mcp add --transport http parimkiirlaen https://parimkiirlaen.ee/mcp
```

### Codex CLI

```bash
codex mcp add parimkiirlaen --url https://parimkiirlaen.ee/mcp
```

### Project file

Claude Code also reads [`.mcp.json`](.mcp.json) from the project folder:

```json
{
  "mcpServers": {
    "parimkiirlaen": {
      "type": "http",
      "url": "https://parimkiirlaen.ee/mcp"
    }
  }
}
```

The server was tested with the official MCP SDK client and Codex. Other clients that support Streamable HTTP can use the same URL.

### Plugin

This repository also has the files of a Claude Code plugin with the server settings and a short skill:

```
/plugin marketplace add meelis545/parimkiirlaen-mcp
/plugin install parimkiirlaen@parimkiirlaen
```

## Troubleshooting

| Response | Meaning |
|---|---|
| 301 or 404 | The URL has a trailing slash, `www` or a typo. Use `https://parimkiirlaen.ee/mcp`. |
| 403 | A browser app called the server from an origin that is not allowed, or the website's security service blocked your network. |
| 405 | The address was opened in a browser. The server only answers `POST`. |
| 406 | The client must accept both `application/json` and `text/event-stream`. |
| 429 | A limit was reached: about 60 requests a minute per address, or the daily limit of the service. Wait for the time in `Retry-After`. |
| `isError` with a code | An argument is invalid. The message says which one and what to use instead. |

## Who runs it and how it is paid

Parimkiirlaen.ee is run by Credit Season OÜ, which is not a lender. It compares selected lenders it has a cooperation agreement with and may earn referral fees from them. The fees affect who is included. They do not change the order, the figures or the calculation. Products are listed alphabetically by lender, and the answers contain no referral links.

## Privacy and support

The tools only need amounts, periods, rates and payments. Leave out names, personal codes and account details, and keep them out of public GitHub issues too.

The server does not store the figures or the questions. It keeps daily totals of calls per tool, result type and response time range. Cloudflare hosts the server and uses the IP address for a one-minute rate limit. Details are in the [data section of the documentation](https://parimkiirlaen.ee/mcp-server/#privaatsus).

If a term or a figure looks wrong, send the lender's name or the inputs you used to [credit@creditseason.com](mailto:credit@creditseason.com).
