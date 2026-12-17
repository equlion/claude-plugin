# Equlion for Claude

[Equlion](https://equlion.com) forecasts companies' financial statements (balance sheet, income statement, cash
flow), values them with a DCF model and scores their credit. This repository connects Equlion to Claude:

- **Connector (MCP server):** `https://mcp.equlion.com/mcp`
- **Plugin:** the connector plus a skill that teaches Claude to read Equlion's units and periods correctly.

## Use it in Claude

**Connector only (claude.ai, Claude desktop and mobile):** Settings → Connectors → Add custom connector →
`https://mcp.equlion.com/mcp`.

**Plugin (Claude Code, Cowork):**

```
/plugin marketplace add equlion/claude-plugin
/plugin install equlion@equlion
```

Then ask, for example:

- "What is Equlion's five-year forecast for Apple?"
- "Compare the credit scores of Akbank, Garanti and Yapı Kredi."
- "Which macro assumptions are behind Siemens' forecast?"
- "Show the forecast of my company on Equlion."
- "Forecast this company from these three years of statements."

The first question asks you to connect your Equlion account (see below).

## Tools

Listed companies:

| Tool | What it returns |
|---|---|
| `search_companies` | listed companies by name or ticker, with their id, country, sector, currency and frequencies |
| `get_company_forecast` | revenue, margins, net income, ROA/ROE, credit rating and score, probability of default, DCF valuation and share prices for the base and forecast periods |
| `get_company_statements` | balance sheet, income statement and cash flow lines: filed, base and forecast periods |
| `get_macro_assumptions` | the GDP, inflation, exchange rate, interest rate and oil path of the forecast |
| `compare_companies` | the same indicators for two to five companies side by side |

Your own companies:

| Tool | What it returns |
|---|---|
| `list_my_companies` | the companies on your account and their saved analyses |
| `list_watchlists` | your saved companies and watchlists |
| `get_my_forecast` | the forecast of one of your companies from its saved inputs |
| `run_forecast` | a forecast from statement figures you give, e.g. for a private company |

Every tool needs your Equlion account (free sign-up at [equlion.com](https://equlion.com)). All tools only read. Forecasts you run through Claude are not saved to your account.

## Connecting your account

The first time Claude calls an Equlion tool it shows a **Connect** button. It opens a page on `mcp.equlion.com` where
you sign in with your Equlion e-mail and password and allow Claude to:

- see your companies, their saved inputs and forecasts, and your watchlists;
- run the Equlion forecast engine for you (nothing is saved).

If you signed up with Google, set a password first with "Forgot password" on equlion.com. You can disconnect at any
time in Claude's connector settings. Your plan's limits on equlion.com apply.

## Units

Amounts are in the company's reporting currency and in the unit shown (`amount_unit`: thousands, millions, billions
or none). Ratios, including the probability of default, are percentages. Periods after `base_period` are forecasts.

Equlion forecasts are model estimates built from public filings. They are not investment advice.

## Privacy and support

- Privacy policy: <https://equlion.com/privacy>
- Terms of use: <https://equlion.com/terms-of-use>
- Support: info@equlion.com

## License

MIT. See [LICENSE](LICENSE). The Equlion name and logo are not covered by it.
