# Tata-Steel-Valuation-Model

An end-to-end equity valuation project using Excel and financial modelling techniques to analyse Tata Steel Limited. Includes historical financial analysis, forecasting, cost of capital estimation, DCF and relative valuation, and market risk measurement.

![Excel](https://img.shields.io/badge/Excel-Financial%20Modelling-217346?logo=microsoftexcel&logoColor=white)
![Valuation](https://img.shields.io/badge/Valuation-DCF%20%7C%20Comps-1f6feb)
![Risk](https://img.shields.io/badge/Risk-VaR%20%7C%20Monte%20Carlo-8957e5)
![Finance](https://img.shields.io/badge/Finance-Equity%20Research-0a7ea4)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Project](https://img.shields.io/badge/Project-Academic%20%7C%20Portfolio-4c1)

---

## 1. Project Overview

This project builds a complete valuation model for **Tata Steel Limited** (NSE: TATASTEEL | BSE: 500470) using ten years of consolidated financial statements.

The objective is to move from raw financial data to a defensible estimate of intrinsic value through ratio analysis, forecasting, cost of capital estimation, discounted cash flow valuation, peer benchmarking and risk measurement.

Rather than relying on a single method, the model triangulates value using DCF, trading multiples and the 52-week market range, and presents them together in a football field chart.

---

## 2. Business Problems

Investors and analysts evaluating a steel manufacturer face several questions:

- How have profitability, returns and leverage changed over a full commodity cycle?
- What growth and margins can reasonably be assumed for the next five years?
- What discount rate is appropriate for a cyclical, debt-heavy business with global operations?
- What is the intrinsic value per share, and how sensitive is it to WACC and terminal growth?
- How does the market price compare with peers on EV/EBITDA and P/E?
- How large could monthly losses be in a bad market?
- How financially stable is the company?

---

## 3. Company Snapshot

| | |
|---|---|
| Company | Tata Steel Limited |
| Exchange | NSE: TATASTEEL, BSE: 500470 |
| Sector | Steel / Metals |
| Financial year end | 31 March |
| Statements used | Consolidated |
| Currency and units | INR, Crore |
| Peers | JSW Steel, SAIL, Jindal Steel & Power |

---

## 4. Model Architecture

| # | Sheet | Purpose | Status |
|---|---|---|---|
| 1 | One Page Company Profile | Key financials, ratios, shareholding, capital structure, business overview | ☐ |
| 2 | Historical Financial Statements | 10-year P&L, balance sheet and cash flow | ☐ |
| 3 | Common Size Statements | Each line as a percentage of sales and total assets | ☐ |
| 4 | Ratio Analysis | Growth, profitability, returns, efficiency, leverage | ☐ |
| 5 | Forecasting | FY27 to FY31 sales, EBITDA and EPS | ☐ |
| 6 | WACC | Cost of equity, cost of debt, capital structure | ☐ |
| 7 | Beta Regression | 5-year monthly returns against Nifty 50 | ☐ |
| 8 | Intrinsic Growth | Reinvestment rate and ROIC | ☐ |
| 9 | DCF Valuation | FCFF, terminal value, value per share, sensitivity | ☐ |
| 10 | Relative Valuation | EV/Sales, EV/EBITDA and P/E of peers | ☐ |
| 11 | Football Field | Valuation ranges on one chart | ☐ |
| 12 | VaR (Historical) | Percentile-based Value at Risk | ☐ |
| 13 | VaR (Monte Carlo) | Simulated return distribution | ☐ |
| 14 | DuPont Analysis | ROE and ROA decomposition | ☐ |
| 15 | Altman Z-Score | Financial distress indicator | ☐ |

---

## 5. Methodology

**Free cash flow to firm**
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
Levered beta   = SLOPE(stock monthly returns, Nifty 50 monthly returns)
Unlevered beta = Levered beta / (1 + (1 − tax) × D/E)
Relevered beta = Unlevered beta × (1 + (1 − tax) × Target D/E)
```

**WACC**
```
WACC = E/(D+E) × Cost of equity + D/(D+E) × Cost of debt × (1 − tax)
```

**Valuation**
```
Terminal value   = FCFF(n+1) / (WACC − g)
Enterprise value = PV of FCFF + PV of terminal value
Equity value     = Enterprise value + Cash − Debt − Minority interest
Value per share  = Equity value / Shares outstanding
```

**Risk**
- Historical VaR from the percentile of monthly returns
- Monte Carlo VaR from simulated returns using the historical mean and standard deviation

**Other analysis**
- DuPont: ROE = Net margin × Asset turnover × Equity multiplier
- Altman Z-score for financial stability

---

## 6. Tools and Techniques

- Microsoft Excel: formulas, data tables, charts
- Regression (`SLOPE`) for beta
- Sensitivity analysis using data tables
- Monte Carlo simulation using `NORM.INV(RAND(), mean, std)`
- Comparable company analysis
- Football field charting

---

## 7. Data Sources

- [Screener.in](https://www.screener.in): financial statements, ratios, shareholding
- [Yahoo Finance](https://finance.yahoo.com): monthly prices and volume (TATASTEEL.NS, ^NSEI)
- Tata Steel Annual Report FY26: business details, remuneration, segments
- NSE and BSE filings: shareholding pattern, announcements

---

## 8. Repository Structure

```
Tata-Steel-Valuation-Model/
├── README.md
├── model/          Excel workbook
├── report/         PDF report
├── data/           Raw data exports
└── screenshots/    Images of key sheets
```

---

## 9. How to Use

1. Download the workbook from `/model`.
2. Raw inputs sit in the `Data` and `Prices` sheets. Replace them to refresh the model.
3. Change the assumptions on the WACC and DCF sheets and the value per share updates automatically.

---

## 10. Assumptions and Limitations

- All figures are consolidated, in INR Crore.
- The valuation is sensitive to WACC and terminal growth, so the sensitivity table should be read with the point estimate.
- Steel is cyclical, and a single-scenario forecast cannot capture commodity price swings.
- Peer multiples depend on the peer set and the date of data.
- Prices and EPS are adjusted for stock splits by the data provider.

---

## 11. Roadmap

- [ ] Complete all 15 sheets
- [ ] Add bear, base and bull scenarios
- [ ] Add an LBO analysis
- [ ] Publish the PDF report

---

## 12. Disclaimer

This project is for educational purposes only. It is not investment advice or a recommendation to buy or sell any security.

---

## 13. Author

**Rythm Gupta**

[LinkedIn](https://www.linkedin.com/in/rythm-gupta-6a4a71203) | [GitHub](https://github.com/rythmquant)
