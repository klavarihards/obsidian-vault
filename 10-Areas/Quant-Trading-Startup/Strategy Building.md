---
tags: [trading]
area: quant-trading-startup
---
# Strategy Ideas
Parent: [[CodingAlpha]]

# Project Ideas

  

### Option 1 — Live pulsating volatility surface

  

**What it is:** A script that pulls real options data every hour, recalculates the full IV surface, and logs how it evolves over time. You'd build up a historical record of the surface and can visualize how it shifts before and after market events.

  

**Why it's valuable:** This is genuinely what options desks monitor. You'd see in real time how the skew steepens before earnings, how term structure shifts during volatility spikes, and how the surface normalizes after events.

  

**Feasibility:** High. You already built the surface. Adding a cron job to log it hourly and a visualization layer is straightforward.

  

**Google Cloud tools used:** VM + cron + Cloud Storage to save snapshots.

  

---

  

### Option 2 — Monte Carlo pricer

  

**What it is:** After we cover Monte Carlo, deploy a pricer that runs simulations on demand for any option — gives you a price and confidence interval without relying on Black-Scholes assumptions.

  

**Why it's valuable:** Teaches you why Black-Scholes breaks down for exotic options, and gives you a tool that handles non-standard payoffs.

  

**Feasibility:** High. Computationally intensive but perfect for cloud.

  

**Google Cloud tools used:** VM + potentially Cloud Functions for on-demand pricing.

  

---

  

### Option 3 — Crypto exchange arbitrage scanner

  

**What it is:** A bot that continuously monitors price differences for the same asset across multiple exchanges (Binance, Coinbase, Kraken) and alerts when a tradeable spread appears.

  

**Why it's valuable:** Teaches you real market microstructure, API integration, and latency-sensitive programming. Also genuinely profitable if you move fast enough — though at small scale the fees often eat the spread.

  

**Feasibility:** Medium. Free exchange APIs exist but execution speed matters enormously.

  

**Google Cloud tools used:** VM + Cloud Scheduler + alerting.

  

---

  

### Option 4 — Momentum factor strategy

  

**What it is:** The cross-sectional momentum model from our roadmap — rank 100 stocks by 6-12 month returns, long top decile, short bottom decile, rebalance monthly.

  

**Why it's valuable:** Proper implementation of a documented academic factor. More robust than mean reversion and less sensitive to regime. Runs monthly so perfect for low-frequency cloud deployment.

  

**Feasibility:** High. Similar infrastructure to the pairs trading bot we already built.

  

**Google Cloud tools used:** VM + cron + Capital.com or Alpaca API for execution.

  

______________________________________________________________________________________

  

**Idea 1 — Earnings sentiment to options signal**

  

Use Google's Natural Language API to analyze earnings call transcripts in real time. Score the sentiment, compare it to implied volatility before and after the call, and see whether sentiment predicts the post-earnings IV crush or spike. Store everything in BigQuery, visualize in Looker Studio. This is actually close to what hedge funds pay millions for in alternative data.

  

**Idea 2 — Options flow anomaly detector**

  

Pull options chain data every 15 minutes across 50 large cap stocks. Store in BigQuery. Build a query that detects unusual volume spikes relative to open interest — the kind of thing that precedes takeover announcements or earnings surprises. Alert via email when something unusual fires. This is what Unusual Whales does, built by you.

  

**Idea 3 — Macro regime classifier**

  

Pull FRED macroeconomic data (yield curve, credit spreads, PMI, unemployment) into BigQuery on a schedule. Train a Vertex AI classification model to identify which macro regime the economy is currently in — expansion, slowdown, recession, recovery. Output the current regime probability daily. Use it to switch between your mean reversion and momentum strategies automatically.

  

**Idea 4 — Cross-asset correlation tracker**

  

Every day, calculate rolling correlations between 20 assets — equities, bonds, commodities, crypto, FX. Store the full correlation matrix history in BigQuery. Build a Looker Studio dashboard showing how correlations shift over time. When correlations spike toward 1.0 (everything moving together) it signals a risk-off event — a genuine early warning system.

  

**Idea 5 — Volatility surface archive and anomaly detection**

  

Pull the full SPY volatility surface every hour during market hours. Store each snapshot in BigQuery. Build a model that learns the "normal" shape of the surface and alerts when something anomalous appears — a sudden skew spike, a term structure inversion, an unusual kink at a specific strike. These anomalies often precede large market moves.

  

**Idea 6 — News to price impact pipeline**

  

Use Cloud Functions triggered by a news RSS feed. When a news article mentions a stock in your universe, run it through Natural Language API for sentiment and relevance scoring. If sentiment is extreme and the stock's options IV hasn't moved yet, flag it as a potential trade. Entirely event-driven, no VM needed.

-
