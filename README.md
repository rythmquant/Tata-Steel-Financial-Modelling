# Tata Steel: Financial Modelling & Valuation

An Excel-based equity valuation of **Tata Steel Limited** (NSE: TATASTEEL | BSE: 500470) built from 10 years of consolidated financials. The model covers historical analysis, forecasting, cost of capital, intrinsic and relative valuation, and market risk.

> **Status:** In progress. See the checklist below.

---

## Objective
To estimate the intrinsic value of Tata Steel and compare it with its market price, using a structured and transparent set of methods that can be audited sheet by sheet.

## Why Tata Steel
- Large, listed, cyclical manufacturer with a long financial history
- Debt-heavy balance sheet with global operations, so the cost of capital and capex assumptions matter
- Several listed peers (JSW Steel, SAIL, Jindal Steel & Power) available for benchmarking

---

## Model Structure

| # | Sheet | What it does | Status |
|---|---|---|---|
| 1 | One Page Company Profile | Key financials, ratios, shareholding, capital structure, business overview | ☐ |
| 2 | Historical Financial Statements | 10-year P&L, balance sheet, cash flow (FY17 to FY26) | ☐ |
| 3 | Common Size Statements | Every line as % of sales / total assets | ☐ |
| 4 | Ratio Analysis | Growth, profitability, returns, efficiency, leverage, cash conversion | ☐ |
| 5 | Forecasting | Sales, EBITDA and EPS projections for FY27 to FY31 | ☐ |
| 6 | WACC | Cost of equity, cost of debt, capital structure weights | ☐ |
| 7 | Beta Regression | 5-year monthly returns regressed against Nifty 50 | ☐ |
| 8 | Intrinsic Growth | Reinvestment rate × ROIC | ☐ |
| 9 | DCF Valuation | FCFF, terminal value, equity value per share, sensitivity table | ☐ |
| 10 | Relative Valuation | Peer multiples: EV/Sales, EV/EBITDA, P/E | ☐ |
| 11 | Football Field | DCF, comps and 52-week range on one chart | ☐ |
| 12 | VaR (Historical) | Percentile-based monthly Value at Risk | ☐ |
| 13 | VaR (Monte Carlo) | Simulated return distribution and VaR | ☐ |
| 14 | DuPont Analysis | ROE and ROA decomposition | ☐ |
| 15 | Altman Z-Score | Financial distress indicator | ☐ |

---

## Methodology

**Free cash flow to firm (FCFF)**
```
FCFF = EBIT × (1 − tax rate) − Reinvestment
Reinvestment = Net capex + Change in working capital
```

**Cost of equity (CAPM)**
```
Cost of equity = Risk-free rate + Beta × Equity risk premium
```

**Beta**
```
Levered beta = SLOPE(stock monthly returns, Nifty 50 monthly returns)
Unlevered beta = Levered beta / (1 + (1 − tax) × Debt/Equity)
Re-levered beta = Unlevered beta × (1 + (1 − tax) × Target Debt/Equity)
```

**WACC**
```
WACC = E/(D+E) × Cost of equity + D/(D+E) × Cost of debt × (1 − tax)
```

**Terminal value and equity value**
```
Terminal value = FCFF(n+1) / (WACC − g)
Enterprise value = PV of FCFF + PV of terminal value
Equity value = Enterprise value + Cash − Debt − Minority interest
Value per share = Equity value / Shares outstanding
```

**Value at Risk**
- Historical: percentile of monthly return distribution
- Monte Carlo: simulated returns from mean and standard deviation of historical returns

---

## Key Findings
*To be updated after the model is complete.*

| Metric | Result |
|---|---|
| DCF value per share | To be updated |
| Current market price | To be updated |
| WACC | To be updated |
| Terminal growth rate | To be updated |
| Comps-implied value range | To be updated |
| Monthly VaR (95%) | To be updated |

---

## Assumptions and Limitations
- Figures are from consolidated statements in INR Crore.
- Forecasts depend on historical trends and are sensitive to WACC and terminal growth, so the sensitivity table should be read alongside the point estimate.
- Steel is cyclical, so a single-scenario forecast cannot capture commodity price swings.
- Peer multiples depend on the peers chosen and the date of the data.
- Historical prices and EPS are adjusted for stock splits by the data source.

---

## Data Sources
- [Screener.in](https://www.screener.in): financial statements, ratios, shareholding
- [Yahoo Finance](https://finance.yahoo.com): monthly price and volume (TATASTEEL.NS, ^NSEI)
- Tata Steel Annual Report FY26: business details, remuneration, segment data
- Exchange filings (NSE / BSE): shareholding pattern, announcements

---

## Repository Structure
```
tata-steel-valuation-model/
├── README.md
├── model/          Excel workbook
├── report/         PDF report
├── data/           Raw data exports
└── screenshots/    Images of key sheets
```

## How to Use
1. Download the Excel file from `/model`.
2. Raw data sits in the `Data` and `Prices` sheets. Update these to refresh the model.
3. Change the assumptions (growth, WACC inputs, terminal growth) on the DCF and WACC sheets and watch the value per share update.

## Tools
Microsoft Excel (formulas, data tables, charts, Monte Carlo using `NORM.INV(RAND(), …)`).

---

## Disclaimer
This project is for educational purposes only. It is not investment advice or a recommendation to buy or sell any security.

## Author
**Your Name**
[LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)

