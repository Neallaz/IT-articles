# Thesis Proposal

## Do Retail "Smart Money" Concepts Carry Exploitable Information? A Leakage-Free Empirical Test of ICT/FVG, Liquidity, Order-Flow and Dealer-Gamma Signals

**Author profile:** MSc IT student, backend engineering background, interest in ML and trading
**Target outcomes:** (1) a validated signal or strategy candidate, (2) a conference or workshop paper, (3) an open-source library, (4) a portfolio project for quant/ML roles or a PhD application
**Markets:** crypto perpetuals (primary), FX (secondary), US index futures or ETFs (optional)

---

## 1. Motivation

Popular trading content (the "iceberg" of ICT, FVGs, Fibonacci, liquidity, footprints, heat maps, GEX) claims edge, but the rules are rarely stated precisely enough to falsify, and evidence is mostly screenshots and cherry-picked examples. Some of these ideas map onto real, studied mechanisms (order-flow imbalance, dealer hedging, volatility clustering). Others have little support.

A careful, honest test is useful either way:
- **If a concept works,** you get a feature or strategy you can build on.
- **If it fails,** you get a rigorous negative result on a topic many people care about, with very little published work to compete against.

**What this thesis cannot promise:** profit. The realistic expectation is that most price-pattern rules fail after costs, and that the surviving value is more likely in volatility/regime information and short-horizon order flow than in directional "pattern" rules.

## 2. Research questions

- **RQ1.** Do formally defined ICT-style price-structure patterns (FVG, liquidity sweeps, order blocks, Fibonacci retracements, standard-deviation projections) predict returns or reactions better than matched random controls, after costs?
- **RQ2.** Do order-flow features (OFI, trade delta/CVD, footprint imbalance, book depth) add incremental predictive information beyond price-only features, and at what horizon does it die after fees?
- **RQ3.** Does dealer gamma exposure (GEX/Vex), estimated from options data, predict realized volatility or intraday behavior (more plausible than predicting direction)?
- **RQ4.** Does a combined ML model using all feature families beat the best single family out of sample, and what do ablations and explanation stability say about *why*?

## 3. Hypotheses (stated in advance)

| ID | Null hypothesis (H0) | Why it might be false |
|---|---|---|
| H1 | FVG fill/reaction statistics equal those of matched random price paths | Gaps may reflect real order imbalance |
| H2 | Liquidity sweeps (equal highs/lows taken) do not predict reversal beyond volatility-matched controls | Stop clustering is a real microstructure effect |
| H3 | Fibonacci retracement levels show no excess reaction versus placebo levels | Self-fulfilling at widely watched levels |
| H4 | Order-flow features add no out-of-sample information over price/volume features | Order-flow imbalance has academic support at short horizons |
| H5 | Gamma regime does not predict next-period realized volatility | Dealer hedging is a plausible mechanism |
| H6 | Combined model does not beat best single family after costs | Tests whether anything is additive |

Writing these down **before** running experiments (pre-registration) is part of the contribution.

## 4. Method

### 4.1 Formalization (the hardest and most original part)
Turn each concept into precise code with a **parameter grid**, not one hand-picked version.

- **FVG:** three-candle imbalance rule, with variants for minimum gap size (in ATR multiples), timeframe, and "mitigation" definition (touch, 50%, full fill).
- **Liquidity sweep:** equal-high/low detection tolerance, lookback, and confirmation rule.
- **Fibonacci:** swing detection method (fractal, ZigZag with threshold), levels 0.382/0.5/0.618, plus **placebo levels** (e.g., 0.45, 0.55, 0.7) to test whether Fibonacci numbers are special at all.
- **Standard-deviation projections:** defined from range/vol model, compared with plain volatility bands.
- **Order flow:** OFI (per Cont-Kukanov-Stoikov style), signed volume delta, CVD, footprint bid/ask imbalance, depth imbalance at levels 1 to 10.
- **Gamma:** dealer-positioning assumption stated explicitly (e.g., customers long calls/short puts), computed from option OI and implied vol (BTC/ETH on Deribit).

Report results across **all** variants, not the best one, and correct for the number of variants tried.

### 4.2 Null models and controls
1. **Synthetic control:** run each detector on simulated random-walk/GARCH paths with matched volatility. This shows how often "patterns" appear and "work" by chance.
2. **Placebo rules:** shifted levels, shuffled timestamps, reversed time.
3. **Volatility-matched sampling:** compare each event with non-event bars matched on volatility, time of day and volume.

### 4.3 Evaluation (no leakage)
- Purged and embargoed walk-forward; Combinatorial Purged CV for model comparisons
- Costs: maker/taker fees, spread, slippage model; sensitivity to fee tiers
- Multiple-testing control: Deflated Sharpe Ratio, Probability of Backtest Overfitting, White's Reality Check or Hansen's SPA
- Regime splits (bull / bear / range) and subperiod stability
- Metrics: hit rate with confidence intervals, mean forward return at several horizons, Sharpe, drawdown, turnover, break-even cost

### 4.4 ML combination (RQ4)
- Models: LightGBM baseline, small Transformer or CNN-LSTM for sequences
- Feature families: price-only, +structure (ICT/Fib), +order flow, +gamma
- Ablation, permutation importance, **SHAP stability across time**
- Target: direction at multiple horizons, plus **realized volatility** (often more predictable than direction)

## 5. Data

| Need | Source | Cost | Notes |
|---|---|---|---|
| Crypto OHLCV, trades, funding | Binance public data (data.binance.vision), exchange APIs | Free | aggTrades enable delta/CVD |
| Order book (L2) | Own WebSocket collection (use your backend skills), Tardis free samples | Free to low | Collect from day 1; storage grows fast |
| Options (BTC/ETH) | Deribit API, historical via vendor | Free live; history may be paid | Needed for GEX/Vex; history is the bottleneck |
| FX ticks | Dukascopy | Free | Good for FVG/Fib tests |
| Index futures/ETF | yfinance (daily/intraday limited), vendor if budget allows | Free to paid | Real GEX literature is mostly equity-index options |

**Data risk:** historical options and L2 data are the hardest to get free. Start collection early, and design RQ3 as a "live collected" sub-study if history is unavailable.

## 6. Expected outcomes (honest)

- **Likely:** most pure price-pattern rules (FVG, Fibonacci) show no edge after costs and multiple-testing correction. This is a valid, publishable finding.
- **Plausible:** order-flow features add real but short-lived information that disappears after fees at retail latency.
- **Plausible:** gamma/vol-regime features help predict *volatility*, which supports risk sizing even when direction is not predictable.
- **Possible but not guaranteed:** a small combined model that is robust out of sample.

## 7. Deliverables ("what you obtain")

1. **Open-source library** (`smc-features` or similar): formal, tested definitions of FVG, sweeps, order blocks, Fibonacci, OFI/CVD, gamma. Useful even if signals fail, and strong for a resume.
2. **Reproducible backtest and evaluation pipeline** with CPCV, DSR, PBO, synthetic-control tests.
3. **Paper:** "Do Smart Money Concepts Contain Information? A Rigorous Evaluation." Target a finance-ML workshop (ICAIF-style) or arXiv q-fin.TR first.
4. **A short list of surviving signals/features** (if any) with their cost sensitivity and decay horizon.
5. **Dashboard or API demo** showing live feature computation (backend portfolio piece).

## 8. Chapter outline

1. Introduction and research questions
2. Background: market microstructure, technical analysis literature, dealer hedging, evaluation pitfalls
3. Formalizing the concepts (definitions, parameter grids, pre-registered hypotheses)
4. Data and infrastructure
5. Experimental design: null models, costs, multiple-testing control
6. Results: price-structure patterns (H1 to H3)
7. Results: order flow and gamma (H4, H5)
8. Combined ML model and explanation analysis (H6)
9. Discussion, limitations, practical implications
10. Conclusion and future work

## 9. Timeline (8 months)

| Month | Work |
|---|---|
| 1 | Literature review, write down hypotheses and formal rule definitions, get supervisor sign-off, **start L2/options data collection** |
| 2 | Data pipeline, detectors, unit tests, synthetic-control framework |
| 3 | Price-structure experiments (H1 to H3) |
| 4 | Order-flow experiments (H4) |
| 5 | Gamma/volatility experiments (H5), collect more options history if possible |
| 6 | Combined ML model, ablations, explanation stability (H6) |
| 7 | Robustness checks, regime splits, write-up, polish library |
| 8 | Defense, preprint, open-source release |

## 10. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Rules too vague to formalize | Test several reasonable interpretations; report all |
| Cherry-picking / overfitting | Pre-registered hypotheses, DSR/PBO, reality-check tests |
| Options history unavailable | Make RQ3 a live-collected sub-study, or reduce scope to crypto vol proxies |
| L2 storage and engineering load | Compress (Parquet), collect few symbols, start early |
| Everything fails | Frame the negative result as the contribution; the library and pipeline remain |
| Supervisor skeptical of "retail" topic | Frame it as market-microstructure and evaluation-methodology research, citing the academic technical-analysis literature |

## 11. Literature to read first

**From the verified list in `thesis_references_23.md`:**
- *Spurious Predictability in Financial Machine Learning* (Nikolopoulos, 2026), arXiv:2604.15531
- *When Alpha Disappears: A One-Switch Benchmark for Decision-Time Leakage in Financial Backtests* (Zhang et al., 2026), arXiv:2605.23959
- *The Probability of Backtest Overfitting* (Bailey et al., 2015) and *The Deflated Sharpe Ratio* (Bailey and López de Prado, 2014)
- *Explainable Patterns in Cryptocurrency Microstructure* (Bieganowski and Ślepaczuk, 2026), arXiv:2602.00776
- *Deep limit order book forecasting: a microstructural guide* (Briola et al., 2025), *Quantitative Finance*
- *LOB-Based Deep Learning Models for Stock Price Trend Prediction: A Benchmark Study* (Prata et al., 2023), arXiv:2308.01915

**Classic references named from memory. I have not verified these, so look each one up and confirm title, authors and year before citing:**
- Brock, Lakonishok and LeBaron (1992), technical trading rules and the stock market
- Lo, Mamaysky and Wang (2000), "Foundations of Technical Analysis"
- Cont, Kukanov and Stoikov (2014), the price impact of order book events (order-flow imbalance)
- White (2000), "A Reality Check for Data Snooping"; Hansen (2005), Superior Predictive Ability test
- Baltussen, Da, Lammers and Martens (2021), hedging demand and market intraday momentum
- Ni, Pearson, Poteshman and White (2021), option trading and underlying stock prices
- Barbon and Buraschi, "Gamma Fragility"

There are no peer-reviewed sources in the list above for ICT, FVG or smart-money-concepts rules themselves. Treat any blog or video claiming evidence as unverified, and say so in the literature review.

## 12. First two weeks

1. Pick 3 to 5 of the concepts and write their precise rules with parameter ranges.
2. Set up Binance data download and start a WebSocket collector for the order book (BTC and ETH perpetuals).
3. Build the synthetic-control generator (matched-volatility random paths) and run the FVG detector on it first. This tells you how often "FVG fills" occur by chance, and it's a good result to show your supervisor early.
4. Book a meeting with your supervisor to agree scope, and confirm the hypotheses framing before running real-data tests.
