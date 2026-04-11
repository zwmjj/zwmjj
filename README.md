<h1 align="center">Quantitative Research &amp; Alpha Signal Discovery</h1>
<p align="center">
  <em>Multi-market systematic research · alternative-data NLP · production quant infrastructure</em>
</p>

---

## Headline result

> **Combined three independent SEC-derived alpha signals** (10-K
> Loughran-McDonald sentiment, 13F institutional flow, 8-K event
> sentiment) **into a long-short factor with ICIR 0.80, t-stat 2.11,
> and L/S Sharpe +0.75 over 84 months on the S&P 100 (2018-2025).
> Outperforms every traditional price-based factor (mom12, mom1-rev,
> lowvol) on the same window — all three of which had negative L/S
> Sharpes, with low-vol losing 65% cumulative.**

→ See [`alt-data-research`](https://github.com/zwmjj/alt-data-research)
for the full research book, backtest, and 19 reference figures.

## The 6-repo ecosystem

Everything below is MIT-licensed, open source, and reproducible from a
fresh clone. Total ~55,000 lines of Python + TypeScript.

<table>
<tr>
  <th>Repo</th>
  <th>What's in it</th>
  <th>LOC</th>
</tr>
<tr>
  <td><a href="https://github.com/zwmjj/alt-data-research"><strong>alt-data-research</strong></a> ⭐⭐</td>
  <td>SEC NLP + 13F alt-data alpha — 8,613 filings, Loughran-McDonald scoring, walk-forward validation. <strong>Headline: combined factor ICIR 0.80, t = 2.11, Sharpe 0.75.</strong></td>
  <td>~2.5k</td>
</tr>
<tr>
  <td><a href="https://github.com/zwmjj/kuant-research"><strong>kuant-research</strong></a> ⭐</td>
  <td>14 reproducible empirical studies with committed <code>expected_output.json</code> and a reproducibility gate on every re-run. Covers execution-cost analysis, regime timing, optimization diminishing returns, cross-market robustness, industry rotation, A-share factors, HK equities, and 7 more.</td>
  <td>~3k</td>
</tr>
<tr>
  <td><a href="https://github.com/zwmjj/kuant-core"><strong>kuant-core</strong></a> ⭐</td>
  <td>Production quantitative research library. Event-driven backtester, 28+ factor library (momentum, value, quality, vol, interaction, orthogonalization, A-share), 5 cost models, walk-forward CV with Deflated Sharpe Ratio, Fama-French 5 attribution with Newey-West, portfolio optimization, risk toolkit, multi-market (CRSP + Compustat + akshare + baostock).</td>
  <td>~20k</td>
</tr>
<tr>
  <td><a href="https://github.com/zwmjj/kuant-strategies"><strong>kuant-strategies</strong></a></td>
  <td>25 quantitative trading strategies built on <code>kuant-core</code>. Covers momentum, mean-reversion, cross-asset, crypto, options, ML (LightGBM / XGBoost / TimesFM), and alternative data.</td>
  <td>~17k</td>
</tr>
<tr>
  <td><a href="https://github.com/zwmjj/kuant-api"><strong>kuant-api</strong></a></td>
  <td>FastAPI research backend. 20 routers covering backtesting, factor research, strategy runs, risk analytics, SOP audit, in-browser Monaco code IDE, multi-agent system control, real-time WebSocket push. JWT auth, env-var secret store, no hardcoded credentials.</td>
  <td>~5k</td>
</tr>
<tr>
  <td><a href="https://github.com/zwmjj/kuant-web"><strong>kuant-web</strong></a></td>
  <td>Next.js 16 + Tailwind + Recharts research dashboard. 20 panels for interactive factor research, backtester with instant charts, live monitoring, multi-agent control, audit dashboard, research report viewer, and a Monaco-based strategy IDE.</td>
  <td>~7k</td>
</tr>
</table>

## What each repo demonstrates

| Repo | Capability signal |
|---|---|
| `alt-data-research`  | NLP + alternative data, statistical rigor, honest negative findings |
| `kuant-research`    | Reproducibility discipline, research-publishing mindset |
| `kuant-core`        | Library engineering, clean public API, multi-market data plumbing |
| `kuant-strategies`  | Breadth — 25 strategies × 7 categories × 4 asset classes |
| `kuant-api`         | Production backend, secrets hygiene, REST + WebSocket |
| `kuant-web`         | Full-stack depth, Next.js 16, Recharts, dark mode UI |

## Current work

- **Paper trading** a 17-strategy cross-asset book on Alpaca, rebalanced
  daily via GitHub Actions with RTH guards, spread gating, and
  marketable-limit IOC orders
- **Alt-data factor** (alt-data-research) recently integrated into the
  paper book at 17% weight after passing 9/10 Phase 1-4 SOP audit
  gates + a walk-forward validation showing +0.18 Sharpe lift vs
  baseline (2.106 → 2.286)

## Stack

**Research** — Python 3.13, numpy, pandas, scipy, statsmodels,
scikit-learn, pysentiment2 (Loughran-McDonald), transformers
(FinBERT), matplotlib, quantstats

**Data** — WRDS (CRSP + Compustat), SEC EDGAR, Kenneth French data
library, akshare (A-share), baostock (A-share monthly), yfinance,
FRED (pandas-datareader), Alpaca

**Backend** — FastAPI, Pydantic v2, SQLAlchemy, WebSockets, JWT

**Frontend** — Next.js 16 (App Router, Turbopack), TypeScript strict,
Tailwind CSS, Recharts, Monaco Editor

**Execution** — Alpaca paper trading, GitHub Actions cron, python-docx
/ reportlab for research reports

---

*Targeting quantitative researcher / quant developer roles at
systematic hedge funds. London primary.*
