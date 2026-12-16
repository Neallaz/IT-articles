# Reading List for Building the Multi-Source Trading Model

**Scope:** price-structure concepts (ICT/FVG/liquidity sweeps/Fibonacci), order flow and LOB, dealer gamma, volatility and regimes, crypto market structure, ML fusion and attribution, and evaluation rigor.
**Compiled:** 2026-12-16. Organized as a reading path: earlier stages feed later ones.

## How much to trust each entry (read this first)

My automated research agents repeatedly hit the usage limit, so verification is uneven. Every entry carries one of three marks:

| Mark | Meaning |
|---|---|
| ✅ **Opened** | I (or an agent) opened the page and confirmed title, authors, year, and the findings described. |
| 🔎 **Listing confirmed** | The title and journal/volume/pages appeared in a RePEc, SSRN, NBER, arXiv or publisher listing in search results. I did **not** open the paper. Authors and findings are from the paper's well-known record, so treat the one-line take-away as "what this paper is known for," and skim the abstract before citing. |
| ⚠️ **Not verified** | Named from memory or seen only as a title. Look it up and confirm before you cite or rely on it. |

Nothing here guarantees you will have "the top knowledge." What it gives you is the standard references plus the newest evidence I could find, in a sensible order. The field moves fast, so re-check recent arXiv and SSRN listings before you finish writing.

---

## Stage 0: The 10 papers to read first (if you only have two weeks)

1. ✅ Yu et al. (2026), *Can AI Make Money in Crypto? Measuring the Gap from Backtests to Real Markets* (practical reality check)
2. 🔎 Bailey & López de Prado, *The Deflated Sharpe Ratio* and Bailey et al., *The Probability of Backtest Overfitting* (evaluation core)
3. ✅ Nikolopoulos (2026), *Spurious Predictability in Financial Machine Learning*
4. ✅ Osler (2003), *Currency Orders and Exchange Rate Dynamics* (the academic basis of "stop hunts")
5. ✅ Taylor (2026), *Evaluating the Predictive Validity of ICT's AMD Model* (the only ICT-related test I could open)
6. 🔎 Cont, Kukanov & Stoikov (2014), *The Price Impact of Order Book Events* (order-flow imbalance)
7. ✅ Briola et al. (2025), *Deep limit order book forecasting: a microstructural guide*
8. 🔎 Baltussen et al. (2021), *Hedging demand and market intraday momentum* (gamma, the most credible version)
9. ✅ Saly-Kaufmann et al. (2026), *How do standard time series forecasting benchmarks translate to finance?*
10. 🔎 Gu, Kelly & Xiu (2020), *Empirical Asset Pricing via Machine Learning* (how to evaluate and attribute ML return models)

---

## Stage 1: Evaluation and honesty (read before building anything)

**Why first:** every concept in the iceberg gets tested through the evaluation pipeline. Get this wrong and every later result is noise.

| Mark | Reference | Link | Use it for |
|---|---|---|---|
| 🔎 | Bailey, Borwein, López de Prado & Zhu (2015), *The Probability of Backtest Overfitting*, J. Computational Finance | [SSRN](https://papers.ssrn.com/abstract=2326253) | PBO and CSCV: how likely your best backtest is overfit |
| 🔎 | Bailey & López de Prado (2014), *The Deflated Sharpe Ratio*, J. Portfolio Management 40(5) | [SSRN](https://papers.ssrn.com/abstract=2460551) | Correct your Sharpe for the number of trials |
| 🔎 | White (2000), *A Reality Check for Data Snooping*, Econometrica 68(5) | [Econometric Society](https://www.econometricsociety.org/publications/econometrica/2000/09/01/reality-check-data-snooping), [PDF copy](https://users.ssc.wisc.edu/~bhansen/718/White2000.pdf) | Bootstrap test for "is the best of many rules really better than the benchmark?" |
| 🔎 | Harvey, Liu & Zhu (2016), *...and the Cross-Section of Expected Returns*, RFS 29(1):5-68 | [NBER](https://www.nber.org/papers/w20592), [SSRN](https://papers.ssrn.com/abstract=2513152) | Multiple-testing thresholds (a higher t-stat bar for new signals) |
| 🔎 | Bajgrowicz & Scaillet (2012), *Technical trading revisited: False discoveries, persistence tests, and transaction costs*, JFE 106(3):473-491 | [RePEc](https://econpapers.repec.org/RePEc:eee:jfinec:v:106:y:2012:i:3:p:473-491) | Direct template for testing technical rules with false-discovery control |
| 🔎 | Wiecki, Campbell, Lent & Stauth (2016), *All that Glitters Is Not Gold: Comparing Backtest and Out-of-Sample Performance on a Large Cohort of Trading Algorithms* | [EconBiz record](https://www.econbiz.de/Record/all-that-glitters-is-not-gold-comparing-backtest-and-out-of-sample-performance-on-a-large-cohort-of-trading-algorithms/10011930668), [summary](https://quantpedia.com/quantopians-academic-paper-about-in-vs-out-of-sample-performance-of-trading-alg/) | Evidence from hundreds of live algorithms that backtest Sharpe predicts little |
| 🔎 | López de Prado (2018), *The 10 Reasons Most Machine Learning Funds Fail* | [GARP white paper](https://www.garp.org/white-paper/the-10-reasons-most-machine-learning-funds-fail) | Short checklist of the usual mistakes |
| ⚠️ | López de Prado (2018), *Advances in Financial Machine Learning*, Wiley | — | Purged/embargoed CV, triple-barrier labels, meta-labeling, CPCV. Check publisher page for the edition. |
| ⚠️ | López de Prado (2020), *Machine Learning for Asset Managers*, Cambridge Elements | — | Shorter companion on feature importance and denoising |
| ⚠️ | Hansen (2005), *A Test for Superior Predictive Ability*, JBES | — | Improved version of White's test (search results did not show a clean record) |
| ⚠️ | Arian, Norouzi & Seco (2024), *Backtest overfitting in the machine learning era*, Knowledge-Based Systems | — | Compares CV methods on synthetic data with known truth |
| ⚠️ | *A review of machine learning experiments in equity investment decision-making: why most published research findings do not live up to their promise in real life* | [PMC8019690](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8019690/) | Title seen only; looks like a direct fit for the "does it survive in real life" question |
| ✅ | Nikolopoulos (2026), *Spurious Predictability in Financial Machine Learning* | [arXiv:2604.15531](https://arxiv.org/pdf/2604.15531.pdf) | Falsification audit: run your whole workflow on data with no real signal |
| ✅ | Zhang et al. (2026), *When Alpha Disappears: A One-Switch Benchmark for Decision-Time Leakage in Financial Backtests* | [arXiv:2605.23959](https://arxiv.org/pdf/2605.23959) | Finds centered rolling features and same-day-open execution drive most inflation |
| ✅ | Yin et al. (2026), *Implementation Risk in Portfolio Backtesting* | [arXiv:2603.20319](https://arxiv.org/abs/2603.20319) | Backtest engines agree at zero cost and diverge with costs |
| ✅ | Li (2026), *The Impossible Trinity of Time-Series Validation* | [arXiv:2609.29530](https://arxiv.org/abs/2609.29530) | Why purging and CPCV involve unavoidable trade-offs |
| ✅ | Sheppert (2026), *The GT-Score*; Pham et al. (2026), *AlgoXpert Alpha Research Framework*; Deep et al. (2025), *Interpretable Hypothesis-Driven Trading* | [2602.00080](https://arxiv.org/abs/2602.00080), [2603.09219](https://arxiv.org/abs/2603.09219), [2512.12924](https://arxiv.org/abs/2512.12924) | Walk-forward protocols to borrow |
| ✅ | Nicolini et al. (2024), *Hopfield Networks for Asset Allocation* | [arXiv:2407.17645](https://arxiv.org/abs/2407.17645) | Worked example of CPCV with skfolio |

---

## Stage 2: Price-structure concepts (ICT, FVG, liquidity sweeps, Fibonacci, support/resistance)

**Why:** this is where the iceberg's retail concepts meet the academic record. Read the classics for **how to test** them and for the one real mechanism (clustered orders).

### The mechanism: why price levels might matter
| Mark | Reference | Link | Use it for |
|---|---|---|---|
| ✅ | Osler (2003), *Currency Orders and Exchange Rate Dynamics: An Explanation for the Predictive Success of Technical Analysis*, J. Finance 58(5):1791-1819 | [IDEAS](https://ideas.repec.org/a/bla/jfinan/v58y2003i5p1791-1819.html), [NY Fed WP](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr125.pdf) | The academic basis of "stop hunts": take-profits cluster at round numbers (reversals), stops just beyond (momentum after the break). Encode asymmetric behavior around levels. |
| ✅ | Osler (2000), *Support for Resistance*, FRBNY Economic Policy Review 6(2) | [NY Fed](https://www.newyorkfed.org/research/epr/00v06n2/0007osle.html) | Levels published by FX firms predicted intraday trend interruptions. Template for "bounce vs break" events. |
| ✅ | Menkhoff & Taylor (2007), *The Obstinate Passion of Foreign Exchange Professionals*, J. Economic Literature 45(4) | [WRAP](https://wrap.warwick.ac.uk/30672/) | Abstract only. Chart concepts likely proxy for positioning and flow. |
| ✅ | Jung & Lee (2026), *Do Round Numbers Hold Prices? Occupation Densities and Depth-Conditioned Hazards in the Limit Order Book* | [arXiv:2610.34787](https://arxiv.org/pdf/2610.34787) | Modern LOB test (Nasdaq, 5 stocks, 2025): round levels attract depth but, after adjusting for depth, mostly do **not** hold price longer. Limited to 5 stocks, descriptive. |

### How to test technical rules properly
| Mark | Reference | Link | Use it for |
|---|---|---|---|
| ✅ | Brock, Lakonishok & LeBaron (1992), *Simple Technical Trading Rules and the Stochastic Properties of Stock Returns*, J. Finance 47(5) | [IDEAS](https://ideas.repec.org/a/bla/jfinan/v47y1992i5p1731-64.html) | Bootstrap against null models (random walk, AR(1), GARCH) |
| ✅ | Lo, Mamaysky & Wang (2000), *Foundations of Technical Analysis*, J. Finance 55(4) | [NBER](https://www.nber.org/papers/w7613), [MIT](https://web.mit.edu/Alo/www/Papers/techanal.html) | Algorithmic pattern detection (kernel regression). Model for coding FVG/swing structure as detectors. |
| ✅ | Park & Irwin (2007), *What Do We Know About the Profitability of Technical Analysis?*, J. Economic Surveys 21(4) | [IDEAS](https://ideas.repec.org/a/bla/jecsur/v21y2007i4p786-826.html) | Survey: 56 of 95 modern studies positive, but many with data snooping and weak cost treatment |
| ✅ | Neely, Rapach, Tu & Zhou (2014), *Forecasting the Equity Risk Premium: The Role of Technical Indicators*, Management Science 60(7) | [RePEc](https://econpapers.repec.org/RePEc:inm:ormnsc:v:60:y:2014:i:7:p:1772-1791), [WP](https://files.stlouisfed.org/files/htdocs/wp/2010/2010-008.pdf) | Add technical features to a baseline, evaluate with out-of-sample R² |

### ICT / smart-money tests and Fibonacci (small and weak literature)
| Mark | Reference | Link | What it found |
|---|---|---|---|
| ✅ | Taylor (2026), *Evaluating the Predictive Validity of ICT's Accumulation-Manipulation-Distribution (AMD) Model on CME E-Mini NASDAQ-100 Futures* | [arXiv:2610.35887](https://arxiv.org/pdf/2610.35887) | NQ 15-min, Jan 2022 to Jul 2026. The signal mostly tracked the daily trend, not reversals. Only **6** valid mechanical trades resulted, so no formal inference. No true out-of-sample holdout. **Useful as a cautionary example of how thin the evidence is.** |
| ⚠️ | "Smart Money or Costly Folklore? A Systematic Evaluation of ICT/Smart-Money-Concepts Trading Rules in G10 FX" (reported as SSRN 7430998) | — | I could not open or locate this one, so I cannot confirm authors, date or findings. Search SSRN for the exact title. |
| ✅ | Gurrib, Nourani & Bhaskaran (2022), *Energy crypto currencies and leading U.S. energy stock prices: are Fibonacci retracements profitable?*, Financial Innovation 8 | [PMC8752186](https://pmc.ncbi.nlm.nih.gov/articles/PMC8752186) | Qualified yes, but about 14 months of data and low Sharpe |
| ✅ | Promen (2018), BSc thesis, University of Tartu, *Trading Trends Using Fibonacci Correction Levels...S&P 500* | [CORE](https://core.ac.uk/download/154745858.pdf) | Fibonacci filter on candlesticks, Sharpe 0.14 |

**Gap-fill / "CME gap" claims:** the only sources I found were crypto media and TradingView posts (claims of 93-95% fill rates). I did not open them, and none was academic. Do not cite those figures. Reproduce them yourself with a fixed definition of "fill" and a fixed horizon.

### Liquidation cascades (the crypto version of a "liquidity grab")
All ⚠️ (titles from search results; I could not open them):
- Lim, *Two-Regime Liquidity Recovery After a Perpetual Futures Liquidation Cascade: Evidence from Hyperliquid and the October 10, 2025 Event* ([SSRN 6636998](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6636998))
- Lim, *Anatomy of a Crypto Cascade: Minute-Level Evidence from the October 2025 Crash* ([SSRN 6579278](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6579278))
- Ali, *Anatomy of the Oct 10-11, 2025 Crypto Liquidation Cascade* ([SSRN 5611392](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5611392))
- *Where does the criticality live? Early-warning signals are event-heterogeneous across seven crypto-perpetual liquidation cascades* ([arXiv:2607.27070](https://arxiv.org/abs/2607.27070))
- *Measuring the engine of a liquidation cascade* ([arXiv:2608.03616](https://arxiv.org/html/2608.03616v1)); *Risk-Based Auto-Deleveraging* ([arXiv:2603.15963](https://arxiv.org/pdf/2603.15963))

---

## Stage 3: Order flow and limit order book (footprints, delta, heat maps, Lv2)

| Mark | Reference | Link | Use it for |
|---|---|---|---|
| 🔎 | Cont, Kukanov & Stoikov (2014), *The Price Impact of Order Book Events*, J. Financial Econometrics 12(1):47-88 (RePEc lists both 2013 and 2014) | [arXiv:1011.6402](https://arxiv.org/abs/1011.6402), [IDEAS](https://ideas.repec.org/a/oup/jfinec/v12y2013i1p47-88.html) | Defines **order-flow imbalance (OFI)** and its link to short-horizon price change. The core feature for your order-flow family. |
| 🔎 | Kolm, Turiel & Westray (2023), *Deep order flow imbalance: Extracting alpha at multiple horizons from the limit order book*, Mathematical Finance 33(4):1044-1081 | [SSRN](https://papers.ssrn.com/abstract=3900141), [IDEAS](https://ideas.repec.org/a/bla/mathfi/v33y2023i4p1044-1081.html) | Using OFI as deep-model input across horizons |
| 🔎 | Sirignano & Cont (2019), *Universal features of price formation in financial markets: perspectives from deep learning*, Quantitative Finance 19(9):1449-1459 | [arXiv:1803.06917](https://arxiv.org/abs/1803.06917v1), [RePEc](https://econpapers.repec.org/RePEc:taf:quantf:v:19:y:2019:i:9:p:1449-1459) | One model across many stocks. Relevant to cross-asset generalization. |
| 🔎 | Easley, López de Prado & O'Hara (2012), *Flow Toxicity and Liquidity in a High-frequency World*, RFS 25(5):1457-1493 | [SSRN](https://papers.ssrn.com/abstract=1695596), [IDEAS](https://ideas.repec.org/a/oup/rfinst/v25y2012i5p1457-1493.html) | VPIN: volume-bucketed order-flow toxicity. Closest academic relative of delta/footprint ideas. Read the critique too (Andersen & Bondarenko, ⚠️ not verified). |
| ✅ | Briola, Bartolucci & Aste (2025), *Deep limit order book forecasting: a microstructural guide*, Quantitative Finance 25(7):1101-1131 | [PMC12315853](https://pmc.ncbi.nlm.nih.gov/articles/PMC12315853/) | DeepLOB on 15 NASDAQ stocks, performance linked to tick size and liquidity, plus the LOBFrame framework |
| ✅ | Prata et al. (2023), *LOB-Based Deep Learning Models for Stock Price Trend Prediction: A Benchmark Study (LOBCAST)* | [arXiv:2308.01915](https://arxiv.org/pdf/2308.01915.pdf) | Most models degrade sharply on unseen LOBSTER data relative to FI-2010. Essential before trusting any LOB result. |
| ✅ | Zhang, Zohren & Roberts, *DeepLOB* | [arXiv:1808.03668](https://arxiv.org/pdf/1808.03668) | Baseline architecture |
| ✅ | Berti & Kasneci (2025), *TLOB* | [arXiv:2502.15757](https://arxiv.org/pdf/2502.15757v3) | Transformer with dual attention; benchmarks on crypto as well |
| ✅ | Schaurecker et al. (2026), *Event History Over Scale: Compact Transformers for Low-Latency LOB Forecasting*, NeurIPS 2026 Workshop | [arXiv:2610.02917](https://arxiv.org/pdf/2610.02917) | Small models on raw event histories beat larger ones on snapshots |
| ✅ | Bieganowski & Ślepaczuk (2026), *Explainable Patterns in Cryptocurrency Microstructure* | [arXiv:2602.00776](https://arxiv.org/html/2602.00776) | Similar microstructure drivers across five coins (gradient-boosted trees, SHAP, 1-second Binance data) |
| ✅ | Thumm & Chen (2026), *Market Impact Estimation via Causal Foundation Models*, ICAIF '26 | [arXiv:2610.12537](https://arxiv.org/pdf/2610.12537) | Square-root law is a hard baseline to beat |
| ⚠️ | Kyle (1985), *Continuous Auctions and Insider Trading*, Econometrica | — | Theory of informed trading and price impact |
| ⚠️ | Gould et al. (2013), *Limit order books*, Quantitative Finance | — | Survey of LOB empirics and models |
| ⚠️ | Bouchaud, Bonart, Donier & Gould (2018), *Trades, Quotes and Prices*, Cambridge UP | — | Book-length reference |

**Heat maps and spoofing:** I did not complete a search on how reliable displayed liquidity is (cancelled or spoofed orders). Treat heat-map features as unproven and test how often displayed depth gets pulled before it trades.

**Tools:** `hftbacktest` ([GitHub](https://github.com/nkaz001/hftbacktest), [docs](https://hftbacktest.readthedocs.io/), [PyPI](https://pypi.org/project/hftbacktest/1.8.4)): exists and versions are published; I did not open the repo to confirm the license or last-commit date. ⚠️

---

## Stage 4: Options and dealer gamma (GEX, Vex, walls, flips)

| Mark | Reference | Link | Use it for |
|---|---|---|---|
| 🔎 | Baltussen, Da, Lammers & Martens (2021), *Hedging demand and market intraday momentum*, JFE 142(1):377-403 | [PDF](https://www3.nd.edu/~zda/intramom.pdf), [RePEc](https://econpapers.repec.org/RePEc:eee:jfinec:v:142:y:2021:i:1:p:377-403) | Gamma-related hedging as a driver of late-day momentum. The most direct academic support for the gamma idea. |
| 🔎 | Garleanu, Pedersen & Poteshman (2009), *Demand-Based Option Pricing*, RFS 22(10):4259-4299 | [NBER](https://www.nber.org/papers/w11843), [RePEc](https://econpapers.repec.org/RePEc:oup:rfinst:v:22:y:2009:i:10:p:4259-4299) | Why dealers' inventory affects option prices. Theory behind assuming a dealer-positioning sign. |
| 🔎 | Ni, Pearson, Poteshman & White (2021), *Does Option Trading Have a Pervasive Impact on Underlying Stock Prices?*, RFS 34(4):1952-1986 | [PDF copy](https://ou.edu/dam/price/Finance/CFS/paper/pearsonPoteshmanWhite.pdf), [RePEc](https://econpapers.repec.org/RePEc:oup:rfinst:v:34:y:2021:i:4:p:1952-1986.) | Option hedging effects on stock prices |
| ✅ | Regan & Xie (2026), *Temporal Obfuscation Testing for LLM Structural Reasoning: From Single-Day Dealer Constraints to Persistent Market Regimes*, JRFM 19(6):382 | [MDPI](https://www.mdpi.com/1911-8074/19/6/382) | A naive GEX strategy's Sharpe fell from 1.8 to 0.1 across 2020-2025. The authors frame GEX as risk monitoring, not alpha. |
| ✅ (vendor) | Maurer (2026), *Dealer Gamma Exposure and Overnight Gap Risk: Incremental Information in Low-Volatility Regimes*, OptionMetrics | [page](https://optionmetrics.com/research/dealer-gamma-exposure-and-overnight-gap-risk-incremental-information-in-low-volatility-regimes/) | Gamma carries information about overnight gap size only in calm regimes. Vendor-published (OptionMetrics sells options data); read the full paper. |
| ⚠️ | Barbon & Buraschi, *Gamma Fragility* | — | Gamma imbalances and intraday instability |
| ⚠️ | Adams, Fontaine & Ornthanalai, *The Battle of the Gamma* | — | Check the exact title and venue |
| ⚠️ | Dim, Eraker & Vilkov (2024), *0DTEs: Trading, Gamma Risk and Volatility Propagation* | — | Modern 0DTE evidence |
| ⚠️ | Bollen & Whaley (2004), *Does net buying pressure affect the shape of implied volatility functions?*, J. Finance | — | Classic demand-pressure paper |

**Gaps:** I did not find a verified paper on Bitcoin/Ethereum (Deribit) dealer gamma, or a clean replication showing whether GEX adds anything beyond VIX. I also did not complete the search on where retail can buy historical options data. Check Deribit, CBOE DataShop, OptionMetrics and Tardis pricing pages directly. Expect options history to be the main bottleneck for this family.

---

## Stage 5: Volatility, regimes and crypto market structure

| Mark | Reference | Link | Use it for |
|---|---|---|---|
| 🔎 | Corsi (2009), *A Simple Approximate Long-Memory Model of Realized Volatility*, J. Financial Econometrics 7(2):174-196 | [SSRN](https://papers.ssrn.com/abstract=1365738), [IDEAS](https://ideas.repec.org/a/oup/jfinec/v7y2009i2p174-196.html) | HAR-RV: the baseline every volatility model must beat |
| 🔎 | Makarov & Schoar (2020), *Trading and arbitrage in cryptocurrency markets*, JFE 135(2):293-319 | [MIT DSpace](https://dspace.mit.edu/handle/1721.1/130495), [RePEc](https://econpapers.repec.org/RePEc:eee:jfinec:v:135:y:2020:i:2:p:293-319) | Fragmentation and persistent cross-exchange price gaps |
| 🔎 | Liu & Tsyvinski (2021), *Risks and Returns of Cryptocurrency*, RFS 34(6):2689-2727 | [NBER](https://nber.org/papers/w24877) | Crypto return factors (momentum, attention) |
| ✅ | Shu, Yu & Mulvey (2024), *Downside Risk Reduction Using Regime-Switching Signals: A Statistical Jump Model Approach* | [arXiv:2402.05272](https://arxiv.org/abs/2402.05272) | Strong walk-forward protocol (1990-2023, rolling refit, delayed trades) |
| ✅ | Shu, Yu & Mulvey (2024), *Dynamic Asset Allocation with Asset-Specific Regime Forecasts* | [arXiv:2406.09578](https://arxiv.org/abs/2406.09578) | Regime forecasting with 5 bp costs, refit every 6 months |
| ✅ | Boukardagha (2026), *Explainable Regime Aware Investing* | [arXiv:2603.04441](https://arxiv.org/abs/2603.04441) | Strictly causal rolling HMM inference (split and costs unconfirmed) |
| ✅ | He et al. (2022, v7 Sept 2026), *Fundamentals of Perpetual Futures* | [arXiv:2212.06888](https://arxiv.org/abs/2212.06888) | No-arbitrage framework for perpetuals and funding |
| ✅ | Zhivkov (2026), *The Two-Tiered Structure of Cryptocurrency Funding Rate Markets*, Mathematics 14(2):346 | [MDPI](https://www.mdpi.com/2227-7390/14/2/346) | Cross-exchange arbitrage mostly unprofitable after costs (8-day window, a stated limitation) |
| ✅ | Goel et al. (2025), *Foundation Time-Series AI Model for Realized Volatility Forecasting* | [arXiv:2505.11163](https://arxiv.org/abs/2505.11163) | Fine-tuned TimesFM vs HAR/ARFIMA |
| ✅ | Brini et al. (2026), *Forecasting Realized Volatility with Time Series Foundation Models* | [arXiv:2607.05291](https://arxiv.org/pdf/2607.05291) | Only the smallest zero-shot model narrowly beat Log-HAR |
| ⚠️ | Hamilton (1989), Econometrica (regime switching); Bollerslev, Patton & Quaedvlieg (2016), *Exploiting the errors*, J. Econometrics; Easley, O'Hara, Yang & Zhang, *Microstructure and Market Dynamics in Crypto Markets* | — | Classic regime model; HAR with measurement-error correction; crypto microstructure facts |

---

## Stage 6: Model building, fusion and attribution

| Mark | Reference | Link | Use it for |
|---|---|---|---|
| 🔎 | Gu, Kelly & Xiu (2020), *Empirical Asset Pricing via Machine Learning*, RFS 33(5):2223-2273 | [NBER](https://www.nber.org/papers/w25398) | The benchmark for evaluating ML return models and ranking predictors |
| ✅ | Kelly, Malamud & Zhou (2024), *The Virtue of Complexity in Return Prediction*, J. Finance 79(1):459-503 | [SFI](https://www.sfi.ch/en/publications/the-virtue-of-complexity-in-return-prediction) | Argument that heavily parameterized models can help |
| 🔎 | Grinsztajn, Oyallon & Varoquaux (2022), *Why do tree-based models still outperform deep learning on typical tabular data?*, NeurIPS Datasets and Benchmarks | [arXiv:2207.08815](https://arxiv.org/abs/2207.08815), [NeurIPS](https://neurips.cc/virtual/2022/poster/55627) | Justifies starting with LightGBM before any neural fusion |
| 🔎 | Lim, Arık, Loeff & Pfister (2021), *Temporal Fusion Transformers for interpretable multi-horizon time series forecasting*, Int. J. Forecasting 37(4):1748-1764 | [arXiv:1912.09363](https://arxiv.org/abs/1912.09363v3), [RePEc](https://econpapers.repec.org/RePEc:eee:intfor:v:37:y:2021:i:4:p:1748-1764) | Multi-horizon model with interpretable variable selection |
| 🔎 | Yang et al. (2020), *Qlib: An AI-oriented Quantitative Investment Platform* | [arXiv:2009.11189](https://arxiv.org/abs/2009.11189) | Reference pipeline design (data, models, backtest) |
| ✅ | Saly-Kaufmann, Wood, Calliess & Zohren (2026), *How do standard time series forecasting benchmarks translate to finance?* | [arXiv:2603.01820](https://arxiv.org/pdf/2603.01820) | 16 deep models vs AR(1) on 15 years of futures. Generic Transformers often lose. |
| ✅ | Saidd (2026), *A Controlled Comparison of Deep Learning Architectures for Multi-Horizon Financial Forecasting: Evidence from 918 Experiments* | [arXiv:2603.16886](https://arxiv.org/pdf/2603.16886) | Equal-budget tuning, multiple seeds, statistical tests |
| ✅ | Liang, Zohren & Cucuringu (2026), *From Economic Explanation to Performance Improvement in Machine-Learning Portfolios* | [arXiv:2610.15144](https://arxiv.org/abs/2610.15144) | Feature attribution tied to portfolio performance |
| ✅ | Lin et al. (2025), *SHAP Stability in Credit Risk Management* | [arXiv:2508.01851](https://arxiv.org/abs/2508.01851) | Method for explanation stability (credit, not returns) |
| ✅ | Noguer i Alonso et al. (2026), *Pretrained Time-Series Foundation Models for Financial Return Forecasting*; Upadhyay et al. (2026), preregistered index-futures evaluation | [arXiv:2606.27100](https://arxiv.org/abs/2606.27100), [arXiv:2611.12141](https://arxiv.org/pdf/2611.12141) | Gains over a no-change forecast are small or absent |
| ⚠️ | Kelly & Xiu (2023), *Financial Machine Learning*; Chen, Pelger & Zhu (2024), *Deep Learning in Asset Pricing*; Nagel (2021), *Machine Learning in Asset Pricing*; Lundberg & Lee (2017), *SHAP* (NeurIPS) | — | Survey, deep asset pricing, textbook, SHAP |

**Libraries:** `skfolio` ([PyPI](https://pypi.org/project/skfolio/), [CombinatorialPurgedCV source](https://skfolio.org/_modules/skfolio/model_selection/_combinatorial.html)): confirmed it exists and has a combinatorial purged CV module. License and maintenance not checked. ⚠️ I did not verify Qlib's repo, NautilusTrader, vectorbt, FinRL, LightGBM or MLflow pages.

---

## Stage 7: Does it survive in real life?

| Mark | Reference | Link | Finding |
|---|---|---|---|
| ✅ | Yu et al. (2026), *Can AI Make Money in Crypto? Measuring the Gap from Backtests to Real Markets* | [arXiv:2609.34510](https://arxiv.org/pdf/2609.34510) | 32 methods on OKX: backtest, paper trading, live. Median ML return fell from +36% to -9.8% in paper trading. Of 4 live methods, 1 was profitable (+3.72%), none beat buy-and-hold (+11.63%). |
| ✅ | Benhenda (2026), *Look-Ahead-Bench*; Qian et al. (2026), *LLMs Don't Know What They Know*; Chen et al. (2025), *StockBench* | [2601.13770](https://arxiv.org/pdf/2601.13770), [2611.06808](https://arxiv.org/pdf/2611.06808), [2510.02209](https://arxiv.org/abs/2510.02209v1) | If you add an LLM news signal: leakage and weak live results |
| ✅ | Bysik et al. (2026), *Machine Learning-Based Bitcoin Trading Under Transaction Costs: Evidence From Walk-Forward Forecasting* | [arXiv:2606.00060](https://arxiv.org/html/2606.00060v1) | Walk-forward with costs reference |
| ✅ | Neri (2021), *Domain Specific Concept Drift Detectors for Predicting Financial Time Series* | [RePEc](https://ideas.repec.org/p/arx/papers/2103.14079.html) | Drift detection on SPY/KBE; relevant to retraining |

---

## Stage 8: Theses to skim for structure and evaluation style

All opened and confirmed unless marked otherwise.

| Level | Thesis | Link | Why |
|---|---|---|---|
| MSc | Bereczki (2026), *Deep Reinforcement Learning for Quantitative Trading*, ELTE/Corvinus | [PDF](https://www.math.elte.hu/thesisupload/thesisfiles/2026msc_actfinmat2y-tu7p07.pdf) | PPO on 5-minute Bitcoin; edge largely disappears under realistic costs |
| MSc | Berto (2024/25), *Robust Data Selection and Overfitting for Intraday Trading with Machine Learning*, Padova | [link](https://thesis.unipd.it/handle/20.500.12608/101977) | In-sample profits vanish out of sample on 1-minute forex |
| MSc | Engelstoft & Lind (2025), *Forecasting Market Regimes for Dynamic Asset Allocation...*, CBS | [link](https://research.cbs.dk/en/studentProjects/forecasting-market-regimes-for-dynamic-asset-allocation-a-hybrid-/) | Jump models + XGBoost, delayed-execution robustness |
| MSc | Hurjui (2022), *The Effect of Market Sentiment on Cryptocurrency Prices*, Erasmus | [PDF](https://thesis.eur.nl/pub/61895/Hurjui-R-466956.pdf) | Sentiment tests with Granger methods |
| MSc | Merk (2024), *Rethinking Models and Evaluations for Financial Time Series Forecasting* | [PDF](https://didiermerk.github.io/assets/files/MSc_Thesis_DidierMerk.pdf) | Zero-shot Chronos, calibration problems |
| MSc | Yaro (2024), *Volatility forecasting with component GARCH enhanced machine learning models*, HEC Montréal | [PDF](https://biblos.hec.ca/biblio/memoires/yaro_yissan_m2024.pdf) | HAR/GARCH vs ML baselines |
| BSc | Ilieva (2026), *Regime-Switching Reinforcement Learning for Portfolio Allocation in Pairs Trading*, TU Delft | [PDF](https://repository.tudelft.nl/file/File_8d8e5521-b6f1-455b-ba11-6f9abad66508?preview=1) | HMM regimes feeding PPO |
| BSc | Promen (2018), Tartu | [CORE](https://core.ac.uk/download/154745858.pdf) | Fibonacci test (see Stage 2) |

**No thesis found on ICT / smart money concepts / fair value gaps.** My searches of thesis repositories were not exhaustive (the agent assigned to that was cut off), so "none found" is not proof that none exists. Try Google Scholar with "support and resistance," "stop-loss clustering," and "price imbalance."

---

## Which reading feeds which part of the build

| Model component | Read |
|---|---|
| Evaluation pipeline (CPCV, DSR, PBO, reality check) | Stage 1 |
| Price-structure detectors and null tests | Stage 2 (Lo et al., Brock et al., Osler, Bajgrowicz & Scaillet) |
| Order-flow and LOB features | Stage 3 (Cont et al., Kolm et al., Briola et al., LOBCAST) |
| Gamma and options features | Stage 4 (Baltussen et al., Garleanu et al.) |
| Volatility target and regime features | Stage 5 (Corsi, Shu/Mulvey) |
| Model choice, fusion, attribution | Stage 6 (Grinsztajn, Gu-Kelly-Xiu, TFT) |
| Expectations and live testing | Stage 7 |

## What is still unverified, and the quickest way to close it

1. Open every 🔎 and ⚠️ item's abstract before citing it (about 5 minutes each). Prioritize Cont et al., Kolm et al., Easley et al., Corsi, Baltussen et al., White, and López de Prado's book.
2. Find the "Smart Money or Costly Folklore" paper by exact title on SSRN. If it exists and is sound, it is the single most relevant paper for your thesis.
3. Look for a Deribit or Bitcoin-options gamma paper and an options-data price list.
4. Check licenses and last-commit dates for `hftbacktest`, `skfolio`, Qlib and NautilusTrader on their GitHub pages before depending on them.
