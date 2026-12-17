---
name: equlion-analysis
description: Use when the user asks about a company's forecast, future financial statements, revenue or profit outlook, DCF valuation, fair share price, credit rating, credit score or probability of default, wants to compare companies on those, or wants to forecast their own or a private company with Equlion. Explains which Equlion tool to call, how to read its units and periods, and how to present the figures.
---

# Analysing companies with Equlion

Equlion forecasts companies' financial statements (balance sheet, income statement, cash flow), values them with a
DCF model and scores their credit. Its tools come from the `equlion` MCP server.

## Which tool

| The user wants | Call |
|---|---|
| a listed company's outlook, valuation, rating, PD | `search_companies` → `get_company_forecast` |
| its statement lines (balance sheet, income statement, cash flow) | `get_company_statements` |
| the macro path behind a forecast (GDP, inflation, FX, rates, oil) | `get_macro_assumptions` |
| two to five companies side by side | `compare_companies` |
| their own companies on Equlion | `list_my_companies` → `get_my_forecast` |
| their saved companies / watchlists | `list_watchlists` |
| a forecast of a company that is not listed, from figures they give | `run_forecast` |

- Always find the id with `search_companies` first (name or ticker; add `country` when a name is ambiguous). Use the
  returned `company` id as is.
- Frequency: `A` annual (5-year horizon, the default), `Q` quarterly or `M` monthly (12 periods). Use Q or M only when
  the user asks for quarters or months and the company lists that frequency.
- `get_company_statements` returns filed periods, the base period and forecast periods. Ask for `history` when the
  user wants more past years.
- Every tool needs the user's Equlion account (free sign-up at equlion.com). The first call makes Claude show a
  Connect button; after the user signs in, call the tool again. The account tools (`list_my_companies`,
  `list_watchlists`, `get_my_forecast`, `run_forecast`) work on the user's own companies.
- `get_my_forecast` and `run_forecast` run the forecast engine and take a few seconds (the first run of the day can
  take up to half a minute). Nothing is saved to the account.

## Reading the numbers

- Amounts are in the company's reporting `currency` and in its `amount_unit` (`thousands`, `millions`, `billions`
  or `none`). Say the unit every time: "revenue 391.0 billion USD", never a bare 391.
- Ratios (margins, ROA, ROE, growth, `probability_of_default`) are **percentages**: a PD of 0.36 means 0.36 %, not 36 %.
  `credit_score` runs to 850 (850 − 5.5 × PD%).
- `base_period` is the last filed period; periods after it are forecasts. Mark which figures are forecasts.
- Figures are in the company's own accounting standard (`accounting_basis`: US GAAP or IFRS).
- A `null` line means the company does not report it; do not treat it as zero.
- `compare_companies` warns when currencies or units differ: do not add or rank raw amounts across currencies; compare
  ratios instead, or say the currencies differ.

## Forecasting a company from the user's figures (`run_forecast`)

1. Collect at least the last one to five period ends (YYYY-MM, oldest first) and, per period, the statement lines the
   user has. Line ids are the `line` ids `get_company_statements` returns, e.g. `revenue`, `cost_of_sales`,
   `operating_expenses`, `profit_for_the_period`, `cash_and_cash_equivalents`, `trade_receivables`, `inventories`,
   `property_plant_equipment`, `total_assets`, `trade_payables`, `short_term_borrowings`, `long_term_borrowings`,
   `equity`. If unsure of a line id, look at one listed company's statements first.
2. Ask for the country, currency, the unit the figures are in and, if not December, the fiscal year-end month.
3. Send one value per period for every line; leave out lines the user does not have (they count as zero). Never
   invent figures.
4. If the tool refuses a line or the lengths, fix the input as its message says and call it again.

## Presenting

- Lead with the answer (e.g. revenue path, rating, fair price vs market price), then a compact table.
- Cite the company's equlion.com page (`url`) when there is one.
- Say once that these are Equlion model estimates, not investment advice. Do not turn them into buy or sell advice.
- Answer in the user's language.
