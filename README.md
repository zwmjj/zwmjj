# Kuan Ling

Systematic quantitative researcher. I run a self-funded multi-asset book of
fourteen strategies and publish the research method behind it, including the
parts that did not work.

MFin (Quantitative Finance), University of Cambridge, Sep 2025 – Sep 2026
(degree conferred January 2027). Previously three years of quantitative
equity research at Wuyue Capital, Shenzhen: alpha signals, then transaction
costs and execution.

[Website](https://zwmjj.github.io) · [kling325@outlook.com](mailto:kling325@outlook.com)

## Start here

**[kuant-research](https://github.com/zwmjj/kuant-research)**: fourteen
studies on public data. Inputs are committed with the code, so every study
re-runs offline, and a run fails if any metric moves by more than 1e-3.

- **[Optimisation can destroy capital at a positive Sharpe.](https://github.com/zwmjj/kuant-research/blob/main/research/07_optimization_diminishing/README.md)**
  On a four-signal book, max-Sharpe weights had the best Sharpe (+0.25) with
  a −16% CAGR and a −94% drawdown.
- **[Momentum changes sign between the U.S. and China.](https://github.com/zwmjj/kuant-research/blob/main/research/11_cross_market_robustness/README.md)**
  Twelve-month momentum scored −0.26 in the U.S. and +0.36 in China A-shares;
  five-month mean reversion held in both. Separate studies cover
  [A-share style indices](https://github.com/zwmjj/kuant-research/tree/main/research/10_cn_factors), including the CSI 300 and CSI 500, and
  [Hong Kong large caps](https://github.com/zwmjj/kuant-research/tree/main/research/14_hk_factors).

## Signal research

| Repository | Question | What I found |
|---|---|---|
| [alt-data-research](https://github.com/zwmjj/alt-data-research) | Do SEC filings and 13F holdings carry alpha? | In-sample ICIR of 0.80, but the component signs were fitted on the same sample. No claim of significance. |
| [funding-rate-arb](https://github.com/zwmjj/funding-rate-arb) | Does crypto funding carry survive fees? | 9–11% a year gross of capital cost over 2020–2026. No trade triggered from January 2025 to April 2026, when the data ends. |
| [ofi-signal-research](https://github.com/zwmjj/ofi-signal-research) | Does order-flow imbalance predict minute returns? | The best variant turned out to contain no volume information. The volume-based ones showed almost nothing. |

## Code

| Repository | Contents |
|---|---|
| [kuant-core](https://github.com/zwmjj/kuant-core) | Python library for US equities and China A-shares: event-driven backtester, factors, cost models, walk-forward validation, risk |
| [kuant-strategies](https://github.com/zwmjj/kuant-strategies) | Strategy modules built on kuant-core |
| [kuant-api](https://github.com/zwmjj/kuant-api) | FastAPI research backend |
| [kuant-web](https://github.com/zwmjj/kuant-web) | Next.js research dashboard; some panels use simulated data and say so |

## Corrections

In August 2026 I audited these repositories and found errors in my own
published results, including a look-ahead and a data join that dropped 44% of
its rows. The [fixes and the numbers they moved](https://github.com/zwmjj/kuant-research#2026-08-methodology-audit--published-figures-moved)
are documented in each repository.

Performance figures in these repositories are simulated or paper-traded.
Live results are not published.
