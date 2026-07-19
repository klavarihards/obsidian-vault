
# Quant Finance Learning Roadmap

  

**Goal:** Build data literacy, statistical thinking, and AI collaboration skills — applied to financial markets — for professional advancement at SSE Riga and beyond.

****

I'm a Latvian student starting SSE Riga in September. I'm building quant finance skills — Python data analysis, statistics, and ML applied to markets. I'm currently studying Options and Ive learned about greeks and volatility surface and im now building monte carlo pricers. I will need your help in coding strategies, debugging errors, backtesting models. I start by building models in Google Colab and backtest them there on historic data; if they look promising, I implement them into live paper trading through capital.com using automated VM instances on Google Cloud. I will need you to stress-test every strategy and make sure the backtests are valid and strategy - legit. 
  

---

  

## Phase 1 — Data foundations (Weeks 1–2)


The goal here is not to build a strategy. It's to understand what market data actually is and how to work with it in Python.


- [x]  Complete Kaggle Pandas course → kaggle.com/learn (free, ~6 hrs)

- [x]  Understand OHLCV data — what each column means and why it exists

- [x]  Learn adjusted vs unadjusted prices — critical for backtesting accuracy

- [x]  Build notebook: load & explore market data (yfinance + pandas + matplotlib in Colab)

- [x]  Understand returns vs prices — why analysts use % returns, not raw price

  

**Key resources**

  

- Kaggle Learn: kaggle.com/learn

- Investopedia for any term you don't know

- StatQuest on YouTube for statistics intuition

  

---

  

## Phase 2 — Statistical thinking (Weeks 3–4)

  

Numbers without interpretation are useless. This phase teaches you to know what a result actually means.

  

- [x]  Calculate mean, variance, standard deviation on a real stock's returns

- [x]  Calculate correlation between two assets (e.g. EUR/USD vs oil)

- [x]  Build rolling window calculations (20-day rolling mean and volatility)

- [ ]  Watch StatQuest statistics playlist — distributions, hypothesis testing, p-values

- [ ]  Understand when a result is "real" vs noise — the core statistical question

  

**Key resources**

  

- StatQuest with Josh Starmer (YouTube)

- Khan Academy Statistics (for pure fundamentals)

  

---

  

## Phase 3 — First strategy (Weeks 5–6)

  

Build something end-to-end. The goal is to understand the full pipeline, not to make money.

  

- [x]  Build a moving average crossover strategy (signal → position → returns)

- [x]  Plot strategy returns vs benchmark (did it beat buy-and-hold?)

- [x]  Calculate Sharpe ratio — the standard risk-adjusted return metric

- [x]  Identify and fix look-ahead bias in your backtest

- [ ]  Read Quantopian Lectures 1–3 (GitHub: quantopian/research_public)

  

**Key resources**

  

- Quantopian Lectures: search "quantopian lectures github"

- Investopedia: Sharpe ratio, drawdown, backtesting

  

---

  

## Phase 4 — Machine learning layer (Weeks 7–10)

  

Now you layer ML on top of a solid foundation — not as a magic box, but as a tool for generating better signals.

  

- [x]  Complete Kaggle Intro to ML course (scikit-learn, train/test split, overfitting)

- [x]  Build a classification model on market data — predict up/down direction honestly

- [x]  Understand overfitting in financial ML — why backtests lie

- [ ]  Feature engineering for markets — turning raw prices into meaningful inputs

- [ ]  Read Lopez de Prado Chapters 1–2 (Advances in Financial Machine Learning)

  

**Key resources**

  

- Kaggle Learn: kaggle.com/learn

- "Advances in Financial Machine Learning" — Marcos Lopez de Prado

  

---

  

## Phase 5 — Portfolio & professional (Ongoing, before/during SSE Year 1)

  

Turn your work into something visible. This is what gets you internships and opportunities.

  

- [ ]  Set up GitHub and push all notebooks publicly

- [ ]  Build one polished end-to-end project (hypothesis → data → analysis → conclusion)

- [ ]  Paper trade systematically using Alpaca API

- [ ]  Read one quant finance paper from SSRN (ask Claude to recommend one)

- [ ]  Write a short research note — one question, one dataset, one conclusion

  

**GitHub** is your technical portfolio. Recruiters and hiring managers at quant funds, tech firms, and data-driven companies will specifically ask for your GitHub. It's proof that you can actually build things, not just talk about them. A well-documented GitHub with real projects is worth more than a CV bullet point. The people who matter in technical roles absolutely look at GitHub.

  

**LinkedIn** is your professional broadcast channel. You post about what you've built — a short write-up, a chart of your results, a brief explanation of the strategy — and it reaches a much wider audience. Professors, alumni, recruiters, potential employers, and peers all see it. Most of them won't click into GitHub, but they'll read a compelling LinkedIn post.

The formula is:

`Build it → Document it on GitHub → Write about it on LinkedIn`

A LinkedIn post saying "I built and validated a pairs trading strategy on Brent/WTI crude oil with a Sharpe ratio of 2.0 on out-of-sample data, now running automated on Google Cloud" — with a chart attached — will get significant engagement from the right people. That's a genuinely impressive thing for someone who hasn't started university yet.

  

---

  

### What to post on LinkedIn specifically

  

Don't post the code. Post the story:

  

- What problem you were trying to solve

- What you built and how you validated it

- One striking result — the Sharpe 2.0 out-of-sample number

- What you're working on next

  

Keep it concise — 150-200 words maximum, one chart, one GitHub link. That's the format that gets read.

  

**Key resources**

  

- GitHub: github.com

- SSRN (free academic papers): ssrn.com

- Alpaca Markets API: alpaca.markets

- [Capital.com](http://Capital.com) API

- Google Cloud

- Google Colab

- Claude

  

## Phase 6 — Real strategies & live implementation

  

**The goal here is professional-grade strategy development — properly validated, realistically assessed, and eventually live.**

  

### 6a — Z-score mean reversion (single asset)

  

- [x]  Build Z-score indicator from scratch (rolling mean + std)

- [x]  Implement entry/exit logic based on standard deviation thresholds

- [x]  Backtest on crude oil with proper transaction costs included

- [x]  Walk-forward validation — test on data the model never saw

- [x]  Compare Z-score strategy vs MA crossover on same asset

  

### 6b — Pairs trading (statistical arbitrage)

  

- [x]  Understand cointegration — what makes two assets a valid pair

- [x]  Test for cointegration statistically (Engle-Granger test)

- [x]  Find a valid cointegrated pair (e.g. Brent vs WTI, KO vs PEP)

- [x]  Build the spread Z-score signal

- [x]  Backtest the full pairs strategy with entry, exit, and stop loss

- [x]  Evaluate: Sharpe, drawdown, number of trades, win rate

  

### 6c — Momentum factor strategy

  

- [x]  Understand the academic basis — Fama-French-Carhart factor models

- [x]  Build a cross-sectional momentum signal across 100 stocks

- [x]  Rank stocks by 6-month and 12-month returns

- [x]  Go long top decile, short bottom decile (long/short portfolio)

- [x]  Backtest and compare against SPY benchmark

- [x]  Understand why momentum and mean reversion strategies complement each other

  

### 6d — Volatility strategy

  

- [ ]  Build a volatility forecasting model using GARCH

- [ ]  Understand VIX and what it measures

- [ ]  Implement a volatility mean reversion signal

- [ ]  Backtest volatility-based position sizing

  

### 6e — ML signal generation (bridges to AI roadmap Phase 4)

  

- [ ]  Engineer features: momentum, volatility, volume, macro indicators

- [ ]  Train a gradient boosting model (XGBoost) to predict return direction

- [ ]  Proper walk-forward validation — no data leakage

- [ ]  Combine ML signal with Z-score for ensemble strategy

- [ ]  Evaluate: does ML improve Sharpe vs pure statistical signal?

  

### 6f — Live implementation with Alpaca

  

- [ ]  Set up Alpaca paper trading account properly

- [ ]  Build automated execution script — strategy signal → order placement

- [ ]  Run paper trading for minimum 3 months

- [ ]  Compare live paper results vs backtest expectations

- [ ]  Diagnose discrepancies — slippage, timing, data feed differences

- [ ]  Go live with small real capital only after paper validation

  

## Phase 7 — Options, Derivatives & Volatility

  

*The most mathematically rich area of quantitative finance*

  

### 7a — Options fundamentals

  

- [x]  What is an option? Calls, puts, strikes, expiry, premium

- [x]  Intrinsic value vs time value

- [x]  Moneyness — ITM, ATM, OTM

- [x]  Put-call parity — the fundamental arbitrage relationship

- [x]  Option payoff diagrams — visualising risk/reward

  

### 7b — Black-Scholes model

  

- [ ]  The assumptions of Black-Scholes — what it gets right and wrong

- [ ]  Deriving the intuition — not the full PDE, but understanding each term

- [ ]  Implementing Black-Scholes in Python from scratch

- [ ]  Pricing calls and puts — d1, d2, N(d) explained

- [ ]  Understanding why Black-Scholes is wrong in practice

  

### 7c — The Greeks

  

- [x]  Delta — sensitivity to underlying price, hedging concept

- [x]  Gamma — rate of change of delta, convexity

- [x]  Theta — time decay, the silent cost of holding options

- [x]  Vega — sensitivity to volatility, why vol matters more than direction

- [ ]  Rho — sensitivity to interest rates

- [x]  Delta hedging — building a market neutral options position

- [ ]  Build a Greeks calculator in Python

  

### 7d — Volatility smile and surface

  

- [x]  Why implied volatility is not constant across strikes

- [x]  The volatility smile — fat tails and skew in practice

- [x]  The volatility skew — why puts are more expensive than calls

- [x]  Building a volatility surface from real options data

- [x]  Term structure of volatility — how vol changes with expiry

- [x]  The volatility surface you built earlier — now understand it properly

  

### 7e — Monte Carlo simulation

  

- [x]  What is Monte Carlo — using randomness to compute expectations

- [x]  Simulating Brownian motion — the random walk of asset prices

- [x]  Monte Carlo option pricing — alternative to Black-Scholes

- [ ]  Variance reduction techniques — antithetic variates, control variates

- [ ]  Monte Carlo for portfolio risk — Value at Risk, Expected Shortfall

- [ ]  Build a full Monte Carlo pricer in Python

  

### 7f — Portfolio optimization

  

- [ ]  Markowitz mean-variance framework

- [ ]  The efficient frontier — visualising the risk/return tradeoff

- [ ]  Sharpe ratio maximisation — finding the optimal portfolio

- [ ]  The Capital Market Line and CAPM

- [ ]  Limitations of Markowitz — estimation error, instability

- [ ]  Black-Litterman model — incorporating views into optimization

- [ ]  Implement efficient frontier in Python using scipy.optimize

  

### 7g — Advanced volatility

  

- [ ]  Stochastic volatility — why vol itself is random

- [ ]  Heston model — the most widely used stochastic vol model

- [ ]  SABR model — used extensively in interest rate derivatives

- [ ]  VIX — what it measures, how it's calculated, how to trade it

- [ ]  Volatility regime detection using ML

- [ ]  Neural volatility surface forecaster — ML predicts the full surface

  

### 7h — Options flow analysis

  

- [ ]  Reading the options chain — open interest, volume, implied vol

- [ ]  Unusual options activity — what institutional positioning reveals

- [ ]  Put/call ratio as sentiment indicator

- [ ]  Flow vs positioning — the difference

- [ ]  Building a basic options flow scanner in Python

  

---

  

## Phase 8 — Crypto & Alternative Markets

  

*New market structures with unique inefficiencies*

  

- [ ]  Crypto market microstructure — how CEX and DEX differ from traditional markets

- [ ]  Exchange inefficiencies — funding rates, basis trading, triangular arbitrage

- [ ]  Funding rate arbitrage — long spot, short perpetual when funding is positive

- [ ]  Cross-exchange arbitrage — same asset, different prices on different exchanges

- [ ]  DEX mechanics — AMMs, liquidity pools, impermanent loss

- [ ]  On-chain data as alpha signal — transaction flows, whale movements

- [ ]  Crypto pairs trading — BTC/ETH spread, similar to Brent/WTI logic

- [ ]  Build a crypto arbitrage scanner using exchange APIs (Binance, Coinbase)

  

---

  

## The professional validation checklist

  

Before trusting any backtest result, verify all of these:

  

- [ ]  Transaction costs included (minimum 0.1% per trade)

- [ ]  No look-ahead bias — signal always shifted by 1 day minimum

- [ ]  Walk-forward tested — strategy never saw test data during development

- [ ]  Survivorship bias addressed — using point-in-time universe

- [ ]  Results hold across multiple time periods, not just one favourable window

- [ ]  Drawdown is psychologically survivable — would you actually hold through it?

- [ ]  Position sizing is realistic — no single trade risks more than 2% of portfolio

  

---

  

## How to use Claude effectively

  

Don't just ask Claude to write code. Use it as a thinking partner:

  

- *"Explain what this line does and why"*

- *"What are the risks of this approach?"*

- *"I want to test X — what's the right statistical method?"*

- *"Here's my backtest — what's wrong with the logic?"*

- *"What would a professional think of this result?"*

  

---

  

## The bigger picture

  

You're not just learning to trade. You're building three transferable skills:

  

1. **Data literacy** — load, clean, explore, and visualize data

2. **Statistical thinking** — know when a result is real vs noise

3. **AI collaboration fluency** — use tools like Claude as a genuine force multiplier

  

These skills apply to investment banking, consulting, asset management, research, and beyond. Markets are the vehicle. The skills are the destination.