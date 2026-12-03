# Private Fund Selection Dashboard

**Live dashboard:** https://forevermartinchiang.github.io/Private-Fund-Selection_Dashboard/

An interactive dashboard for an investment committee deciding which private funds should enter 2026 due diligence. The underlying data is a private fund dataset extracted from Huofuniu. As a group, we built and compared several fund selection and ranking methods, then turned the results into this dashboard.

## Question

Each method picks a top-20% list inside every fund strategy. **Precision@Top20** is the share of that list that lands in its strategy's top 20% the following year. Methods are tested out of sample on 2023–2025 (walk-forward).

## Methods compared

- **Subjective scorecard** (baseline): 50% return, 25% volatility, 25% drawdown, scored within each strategy
- **M1 momentum**
- **C1 risk screen**
- **Decision tree**
- **Multiple linear regression (MLR)**
- Two naive references that use no return information (pick the most volatile / least volatile funds), plus a random pick

## Main findings

- On the composite score, the subjective rule applied within each strategy picks best: 38.0% against 20.1% for a random pick.
- On raw next-year return, simply picking last year's most volatile funds beats every method (41.9%), so a return-only yardstick mostly measures risk appetite.
- Recommendation: judge funds on the composite score with return and downside shown beside it. Use the per-strategy subjective list as the core shortlist, except for bond funds, where M1 leads on both yardsticks. Use M1 and decision-tree picks elsewhere as a return-seeking satellite.

## Dashboard features

- Switch between yardsticks (composite score, return, return per risk) and year windows
- Method lab, per-strategy breakdown and the 2025 shortlist
- 95% confidence intervals for method differences
- English / Chinese and light / dark modes
- A single self-contained `index.html`, hosted on GitHub Pages
