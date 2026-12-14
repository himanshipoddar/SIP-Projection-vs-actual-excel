# SIP Projection vs Actual: 5-Year Excel Model

An Excel model that compares a textbook SIP projection (assumed 12% return) with the real result of a SIP in the Axis Nifty 50 Index Fund (Direct, Growth), Dec 2021 to Nov 2026.

**Download the model:** [SIP-Projection-vs-Actual.xlsx](SIP-Projection-vs-Actual.xlsx.xlsx)


![Dashboard](dashboard.png)

## Key findings

| Metric | Value |
|---|---|
| Monthly SIP | ₹10,000 for 60 months |
| Total invested | ₹6,00,000 |
| Projected corpus at 12% | ₹8,24,864 |
| Actual value (backtest) | ₹7,51,253 |
| Actual XIRR | 8.96% |
| Gap vs projection | ₹73,610 (about 8.9%) |
| Real value of projection (6% inflation) | ₹6,16,386 |
| SIP needed for ₹10 lakh goal | ₹12,123 now vs ₹22,984 after a 2-year delay |

## What the workbook contains

| Sheet | Purpose |
|---|---|
| Inputs | All assumptions in one place (SIP, return, tenure, inflation, goal, delay) |
| SIP Table | Month-by-month projection, cross-checked with FV |
| Scenarios | Corpus at 8%, 12% and 15%, plus inflation-adjusted value |
| Goal | Required SIP using PMT, and the cost of delay |
| XIRR | Backtest on actual NAVs: units bought, final value, XIRR |
| Chart Data / Dashboard | Summary table, KPI cards, charts |

## Method

- **Projection:** SIP invested at the start of each month, monthly rate = annual rate / 12, checked against FV.
- **Real value:** corpus / (1 + inflation)^years.
- **Goal:** PMT with a future value equal to the goal.
- **Backtest:** ₹10,000 invested on the first available NAV date of each month (60 instalments). Units = amount / NAV. Final value = total units x latest NAV. Return calculated with XIRR.
- All formulas link to the Inputs sheet, with no hardcoded numbers.

## Data source

NAV history from AMFI (amfiindia.com), Axis Nifty 50 Index Fund, Direct Plan, Growth. The fund launched in Dec 2021, so the first instalment is on 8 Dec 2021.

## Limitations

- The backtest covers only about 5 years, which is one market cycle.
- The projection ignores exit load, taxes and tracking error.
- The fund is used for illustration only.

## Skills shown

Excel (FV, PMT, XIRR, INDEX, charts, dashboard design), financial modelling, scenario analysis, model checking.

## Disclaimer

For educational purposes only. This is not investment advice. Past returns do not guarantee future returns.

## Author

Himanshi Poddar | himanshipoddar123@gmail.com
