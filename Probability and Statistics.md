
# Mathematics & Statistics Roadmap

  

**Goal:** Build mathematical intuition for quantitative finance, economics, and data analysis. Run this as a parallel enjoyable practice track alongside the main quant finance roadmap.

  

**Context prompt for Claude** (paste at the start of any new conversation):

  

> "I'm a Latvian student starting SSE Riga in September. I'm building mathematical intuition for quant finance as a parallel track to my data science work. I'm currently on [TOPIC], working on [CONCEPT]. Help me continue."

>

  

---

  

## Philosophy

  

This track is not about grinding through textbooks. It's about building genuine intuition — the kind where you can look at a problem and immediately have a feel for the answer before you calculate it. That instinct is what Citadel and similar firms are actually testing.

  

Each topic has three layers:

  

- **Understand it** — what does this concept actually mean?

- **Feel it** — build intuition through examples and thought experiments

- **Apply it** — see it in market data or a real problem

  

---

  

## Stage 1 — Probability foundations

  

*The language everything else is written in*

  

- [ ]  What is probability? Frequentist vs Bayesian interpretation

- [ ]  Sample spaces, events, and outcomes

- [ ]  Basic probability rules — addition, multiplication

- [ ]  Conditional probability — P(A|B)

- [ ]  Independence — what it really means and when it fails

- [ ]  Bayes' theorem — updating beliefs with new information

- [ ]  Expected value — the single most important concept in quant finance

- [ ]  Variance and standard deviation from first principles

  

**Citadel connection:** Almost every Citadel quant interview question is a disguised expected value or conditional probability problem. Get these cold.

  

**Resources**

  

- Khan Academy: Probability & Statistics (free, start here)

- Practice: Citadel interview questions on expected value

- Book: "Heard on the Street" — classic quant interview prep

  

---

  

## Stage 2 — Probability distributions

  

*The shapes that data takes*

  

- [ ]  Discrete vs continuous distributions

- [ ]  Uniform distribution — the simplest case

- [ ]  Binomial distribution — repeated yes/no events

- [ ]  Normal (Gaussian) distribution — why it's everywhere

- [ ]  Central Limit Theorem — the most important theorem in statistics

- [ ]  Log-normal distribution — why stock prices use this, not normal

- [ ]  Poisson distribution — modeling rare events

- [ ]  Fat tails and power laws — why markets aren't normal (you've seen this already)

  

**Citadel connection:** dice, cards, and coin problems are all discrete distributions in disguise. Stock price questions are log-normal.

  

**Resources**

  

- Khan Academy: Probability distributions

- StatQuest YouTube: distributions playlist

- Apply in Colab: fit distributions to real market data

  

---

  

## Stage 3 — Statistical inference

  

*How do you know if something is real or just noise?*

  

- [ ]  Population vs sample — the fundamental distinction

- [ ]  Sampling distributions

- [ ]  Confidence intervals — what they actually mean (most people misunderstand this)

- [ ]  Hypothesis testing — the framework

- [ ]  P-values — what they mean and what they don't

- [ ]  Type I and Type II errors — false positives and false negatives

- [ ]  Statistical power

- [ ]  The multiple comparisons problem — why most backtests are lies

  

**Citadel connection:** "Is this result statistically significant?" is the question behind every strategy evaluation.

  

**Finance connection:** The multiple comparisons problem is the #1 reason quant strategies fail out of sample.

  

**Resources**

  

- StatQuest: Hypothesis testing playlist (essential)

- Khan Academy: Inference

  

---

  

## Stage 4 — Regression & relationships

  

*How do variables relate to each other?*

  

- [ ]  Correlation vs causation — the classic distinction

- [ ]  Pearson correlation coefficient — what r actually means

- [ ]  Simple linear regression — fitting a line to data

- [ ]  Interpreting coefficients, R², residuals

- [ ]  Multiple regression — more than one input variable

- [ ]  Assumptions of regression and when they break

- [ ]  Spurious regression — why you have to be careful with time series

  

**Finance connection:** Factor models (the backbone of quantitative investing) are just regressions. Beta, the most used risk metric in finance, is a regression coefficient.

  

**Resources**

  

- StatQuest: Regression playlist

- Apply in Colab: regress oil returns against S&P 500

  

---

  

## Stage 5 — Mathematical intuition for finance

  

*Concepts that bridge math and markets*

  

- [ ]  Compounding and the nature of exponential growth

- [ ]  Log returns vs simple returns — why quants use log

- [ ]  The law of large numbers in practice

- [ ]  Jensen's inequality — why average return ≠ compound return

- [ ]  Kelly criterion — optimal position sizing from probability theory

- [ ]  Monte Carlo simulation — using randomness to model uncertainty

- [ ]  Basic combinatorics — permutations, combinations (essential for interview problems)

  

**Citadel connection:** Kelly criterion, combinatorics, and Monte Carlo questions appear constantly in quant interviews.

  

**Resources**

  

- "Fortune's Formula" by William Poundstone — Kelly criterion, readable and fascinating

- Apply in Colab: build a Monte Carlo simulation of oil prices

  

---

  

## Stage 6 — Calculus intuition (light touch)

  

*You don't need to grind integrals — you need to understand what they mean*

  

- [ ]  What a derivative means geometrically — rate of change

- [ ]  What an integral means geometrically — area under a curve

- [ ]  Partial derivatives intuitively — how sensitive is X to Y?

- [ ]  Optimization — finding maximum and minimum points

- [ ]  The concept of a limit

  

**Finance connection:** Options Greeks (delta, gamma, theta) are all derivatives in the calculus sense. You don't need to derive them, but you need to know what they mean.

  

**Resources**

  

- 3Blue1Brown: Essence of Calculus (YouTube) — the best calculus intuition resource ever made

- Khan Academy: Differential calculus

  

---

  

## Stage 7 — Linear algebra intuition (light touch)

  

*The math of ML and portfolio theory*

  

- [ ]  Vectors — what they represent geometrically

- [ ]  Matrices as transformations

- [ ]  Matrix multiplication intuitively

- [ ]  Dot products and what they measure

- [ ]  Covariance matrix — the key object in portfolio theory

- [ ]  Eigenvalues and eigenvectors conceptually — used in PCA

  

**Finance connection:** A portfolio is a vector of weights. Its risk is computed using a covariance matrix. PCA (used in factor analysis) is linear algebra.

  

**Resources**

  

- 3Blue1Brown: Essence of Linear Algebra (YouTube) — mandatory viewing, genuinely beautiful

- Khan Academy: Linear algebra

  

---

  

## Stage 8 — Mathematical methods for derivatives & optimization

  

*The math behind options pricing and portfolio theory*

  

### Monte Carlo methods

  

- [ ]  Law of large numbers — why averaging random samples converges

- [ ]  Pseudo-random number generation — how computers simulate randomness

- [ ]  Brownian motion mathematically — the Wiener process

- [ ]  Geometric Brownian Motion — the standard model for asset prices

- [ ]  Simulating GBM paths in Python

- [ ]  Monte Carlo integration — computing expectations by simulation

- [ ]  Variance reduction — making simulations more efficient

  

### Stochastic calculus (intuition only)

  

- [ ]  What makes stochastic calculus different from regular calculus

- [ ]  Ito's lemma — the chain rule for random processes

- [ ]  The intuition behind the Black-Scholes PDE

- [ ]  Why you don't need to derive it — but should understand what it says

- [ ]  Resource: "Paul Wilmott Introduces Quantitative Finance" — readable intro

  

### Optimization

  

- [ ]  Convex vs non-convex optimization — why it matters

- [ ]  Gradient descent — the algorithm behind ML and portfolio optimization

- [ ]  Lagrange multipliers — constrained optimization intuition

- [ ]  Quadratic programming — the math of Markowitz portfolio optimization

- [ ]  scipy.optimize in Python — practical implementation

- [ ]  Gradient in ML context — how neural networks learn

  

### Linear algebra for finance (deeper)

  

- [ ]  Covariance matrix — the key object in portfolio theory

- [ ]  Eigenvalue decomposition of covariance matrix

- [ ]  PCA on asset returns — finding hidden risk factors

- [ ]  Implement PCA on S&P 500 returns in Python

  

---

  

## Enjoyable practice resources

  

Things to do when you want math without structure:

  

- **Citadel interview questions** — you're already doing this, keep going

- **"Heard on the Street"** — classic quant interview book, probability and statistics puzzles

- **"A Practical Guide to Quantitative Finance Interviews"** (Green Book) — the standard quant prep book

- **Brilliant.org** — interactive math and probability, more engaging than textbooks

- **Project Euler** — programming + math problems, addictive

- **r/quant on Reddit** — see what real quants discuss

  

---

  

## The one thing to remember

  

The goal is not to memorize formulas. It's to develop the instinct to look at a problem and immediately think:

  

- *"This is an expected value problem"*

- *"These variables aren't independent"*

- *"This result could easily be noise"*

- *"The distribution here has fat tails"*

  

You've already started building that instinct in the finance track. This roadmap sharpens it mathematically.