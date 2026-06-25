# Retail Comparable Company Analysis

A relative-value comparison of six U.S. warehouse-club and big-box retailers — **Costco, Walmart, Target, Kroger, BJ's Wholesale, and PriceSmart** — built from three years of each company's reported financials.

The project sources income statements and balance sheets from SEC filings, standardizes them into one format, and layers margin, return, leverage, and valuation metrics on top to benchmark relative performance and explain why peers with similar business models trade at very different multiples.

## Files

- **`Retail Comps Database.xlsx`** — the model. Three years of standardized income statement and balance sheet per company, with margins, returns, and a valuation comps tab (P/E, EV/EBIT, ROE, leverage, turnover). Historical figures are entered as reported; all ratios and comparisons are live formulas.
- **`Retail_Comps_Analysis.md`** — a one-page written summary of what the numbers show.

## Key findings

- **The club model earns differently.** Costco's 3.8% operating margin looks thin next to Target's 4.9%, but warehouse clubs keep almost no profit in product markup — they run on membership fees and volume, turning inventory ~13x a year. A low gross margin is a feature, not a weakness.
- **Valuation tracks growth durability, not current margins.** Costco (40x EV/EBIT) and Walmart (34x) command large premiums for predictable, durable growth. Target trades cheapest (15x) precisely because its sales are declining (−1.7%).
- **Headline ratios can mislead.** Kroger's 38x P/E and 4.2x debt-to-equity look alarming but are artifacts — a depressed earnings year on merger-related charges, and an equity base shrunk by buybacks rather than ballooning debt. On normalized earnings the business is considerably cheaper.

## Method and sources

Financials are drawn from company 10-K filings (FY2023–FY2026), standardized via stockanalysis.com / Fiscal.ai and S&P Global Market Intelligence. Valuation multiples use indicative share prices as of June 2026, set as editable inputs in the model.

Fiscal years are not calendar-aligned (the clubs close in August, the rest in January/February), so growth comparisons are directional. This is an educational analytical project, not investment advice.
