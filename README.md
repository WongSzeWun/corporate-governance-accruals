# corporate-governance-accruals
Empirical analysis of director tenure, accounting accruals, and stock returns in R
# Director Tenure and Board Refreshment: Accrual Magnitude and Stock Returns

**Live Report:** [https://WongSzeWun.github.io/corporate-governance-accruals/](https://WongSzeWun.github.io/corporate-governance-accruals/)

## Research Questions
1. Are average board tenure and director departure rates associated with the magnitude of subsequent total accruals?
2. Are board tenure and director departures associated with subsequent 3-, 6-, and 12-month raw returns and market-adjusted excess returns (measured starting one month after board formation)?
3. Does director departure intensity moderate the relationship between centered board tenure and either accrual magnitude or 12-month market-adjusted excess returns?

## Data Sources 
This analysis draws on annual board-level director records, annual corporate financial statement items, monthly equity and market return series, and historical company-to-security link mappings covering fiscal years 2007–2024 (with accounting figures starting in 2006 to compute accruals), restricted to non-financial, non-utility firms. *Note: Raw datasets and restricted data files are not included in this repository.*

## Methodology
- **Governance & Name Standardization:** Computes mean board tenure from appointment years and tracks director departures and arrivals across consecutive board meetings (300–430 days apart), standardizing director names (first initial and surname) to avoid false departures from name formatting differences.
- **Accrual & Return Measures:** Measures absolute total accruals as a percentage of average total assets, alongside 3-, 6-, and 12-month compounded raw returns and market-adjusted excess returns (accounting for delisting returns and a one-month lag after board formation).
- **Econometric Models & Sensitivity Checks:** Estimates linear regressions with firm size, leverage, return on assets, board size, and formation-year fixed effects using firm-clustered standard errors, supplemented by joint Wald tests, interaction models with centered tenure and departures, winsorization checks, entry-rate specifications, cash-flow accrual comparisons, and fixed-sample / delisting sensitivity tests.

## Key Findings
- **Accruals (H1 & H3):** Across 12,500 firm-years (1,495 firms), the baseline association between mean tenure and absolute accrual magnitude is negative (-0.024 percentage points per year, $p = 0.094$) and statistically indistinguishable from zero at the 5% level, while the joint test of tenure and departures is also not significant at the 5% level ($p = 0.111$). However, in the interaction model (H3), higher director departures steepen the negative slope of centered tenure on the accrual gap (interaction estimate of -0.017 percentage points, $p = 0.043$), and a cash-flow accrual proxy shows a stronger negative tenure slope.
- **Stock Returns (H2 & H3):** Over 12 months (14,115 firm-years across 1,624 firms), a 10-percentage-point increase in director departures is associated with higher subsequent raw returns (+0.914 percentage points, $p = 0.007$) and market-adjusted excess returns (+0.713 percentage points, $p = 0.031$), with a significant joint test ($p = 0.036$) and consistent direction across sensitivity checks, whereas 3- and 6-month departure confidence intervals include zero and no significant interaction is found for 12-month excess returns ($p = 0.660$)
