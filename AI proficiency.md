
# AI Proficiency Roadmap

  

**Goal:** Build genuine AI literacy — prompt engineering, AI-assisted development, and ML fundamentals — to a professional standard applicable across finance, research, and technical roles.


---

  
## What this roadmap builds

  

Three distinct and stackable layers:

  

- **Layer 1 — Prompt engineering:** Getting precise, useful outputs from AI models

- **Layer 2 — AI-assisted development:** Using AI to build real things faster and better

- **Layer 3 — ML fundamentals:** Understanding, building, and evaluating machine learning models

  

Most people stop at Layer 1. Professionals operate at Layer 3. This roadmap takes you through all three.

  

---

  

## Stage 1 — Understanding what AI actually is

  

*Before using a tool well, understand what it is and isn't*

  

- [ ]  What is a large language model (LLM)? How does it work at a conceptual level?

- [ ]  What is a token? What is a context window? Why do these matter?

- [ ]  What are AI hallucinations and why do they happen?

- [ ]  What is the difference between AI, machine learning, and deep learning?

- [ ]  What can AI reliably do well vs where does it fail?

- [ ]  What is a foundation model vs a fine-tuned model?

- [ ]  What is the difference between generative AI and predictive ML?

  

**Why this matters:** You cannot use a tool intelligently without understanding its failure modes. Most people who "use AI" don't know why it gets things wrong — so they can't catch mistakes.

  

**Resources**

  

- "But what is a neural network?" — 3Blue1Brown YouTube (mandatory, 20 mins)

- Andrej Karpathy: "Intro to Large Language Models" — YouTube (1 hr, the clearest explanation that exists)

- Anthropic's documentation on how Claude works — anthropic.com

  

---

  

## Stage 2 — Prompt engineering

  

*How to talk to AI models to get genuinely useful outputs*

  

- [ ]  The anatomy of a good prompt — context, instruction, format, constraints

- [ ]  Zero-shot vs few-shot prompting — when to give examples

- [ ]  Chain of thought prompting — asking the model to reason step by step

- [ ]  Role prompting — setting context for who the model should behave as

- [ ]  Iterative prompting — treating a conversation as a collaborative process

- [ ]  When to break a big task into smaller prompts vs one large one

- [ ]  How to verify AI outputs — when to trust, when to check

- [ ]  Prompting for code specifically — how to get correct, explained code

  

**Practical exercises**

  

- Take any topic you're studying and prompt Claude three different ways — compare outputs

- Use Claude to explain a concept, then ask it to explain it differently, then ask it to test you on it

- Give Claude a piece of code and ask it to find bugs, then verify whether it found real ones

  

**Resources**

  

- Anthropic prompt engineering guide — docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview

- OpenAI prompt engineering guide — platform.openai.com/docs/guides/prompt-engineering

- Practice: every Claude session you already do is prompt engineering practice

  

---

  

## Stage 3 — AI-assisted development

  

*Using AI to build real things at professional speed*

  

- [ ]  The core workflow: problem → design → prompt → review → iterate

- [ ]  How to read and critically evaluate AI-generated code

- [ ]  Knowing enough to catch AI mistakes — why foundation matters

- [ ]  Using AI for debugging — how to describe errors effectively

- [ ]  Using AI for code review — asking it to find problems in your own code

- [ ]  Using AI for documentation and explanation

- [ ]  When NOT to use AI — tasks where it slows you down or misleads you

- [ ]  Building with APIs — connecting AI capabilities into real applications

- [ ]  Google Colab + Claude workflow mastery (you're already here)

  

**Practical projects**

  

- [ ]  Build a data analysis notebook entirely AI-assisted, but understand every line

- [ ]  Take a broken notebook, describe the error to Claude, fix it yourself based on explanation

- [ ]  Build a simple web-facing tool using Claude to write the code (Streamlit app)

- [ ]  Use Claude to review and improve code you already wrote

  

**Resources**

  

- Everything in your quant finance coursework is Stage 3 practice

- Streamlit docs — streamlit.io (build shareable apps from Python, no web dev needed)

  

---

  

## Stage 4 — Machine learning fundamentals

  

*Understanding, building, and evaluating ML models*

  

### 4a — Core concepts

  

- [ ]  What is supervised vs unsupervised vs reinforcement learning?

- [ ]  The train/test split — why you never evaluate on training data

- [ ]  Overfitting and underfitting — the central tension in ML

- [ ]  Bias-variance tradeoff — the theory behind overfitting

- [ ]  Features and labels — the vocabulary of ML

- [ ]  Feature engineering — turning raw data into useful inputs

- [ ]  Model evaluation metrics — accuracy, precision, recall, F1, ROC-AUC

- [ ]  Cross-validation — more robust than a single train/test split

  

### 4b — Core algorithms (intuition first, implementation second)

  

- [ ]  Linear regression — the foundation of everything

- [ ]  Logistic regression — classification from regression

- [ ]  Decision trees — intuitive, interpretable, limited

- [ ]  Random forests — why ensembles beat single models

- [ ]  Gradient boosting (XGBoost) — the dominant algorithm in tabular data

- [ ]  K-means clustering — unsupervised grouping

- [ ]  Principal Component Analysis (PCA) — dimensionality reduction

- [ ]  Neural networks — conceptual understanding of layers and activation

  

### 4c — ML applied to finance (bridges to your quant roadmap)

  

- [ ]  Predicting return direction as a classification problem

- [ ]  Feature engineering from market data — returns, volatility, momentum

- [ ]  Why financial ML is harder than standard ML (non-stationarity)

- [ ]  Avoiding data leakage in financial models

- [ ]  Walk-forward validation — the correct backtest for ML strategies

  

**Resources**

  

- Kaggle Learn: Intro to ML, Intermediate ML (free, hands-on)

- StatQuest: ML playlist — every algorithm explained visually

- "Hands-On Machine Learning" — Aurélien Géron (the standard ML textbook)

- "Advances in Financial Machine Learning" — Lopez de Prado (finance specific)

  

---

  

## Stage 5 — Building with AI APIs

  

*Going from user to builder — creating AI-powered tools*

  

- [ ]  What is an API? How do you call one from Python?

- [ ]  Anthropic API basics — sending messages, receiving responses

- [ ]  Building a simple AI-powered Python script

- [ ]  Prompt templates — structuring reusable prompts programmatically

- [ ]  Handling API responses and errors gracefully

- [ ]  Building a simple AI-powered research tool for market analysis

- [ ]  Understanding costs, rate limits, and practical constraints

- [ ]  When to use AI APIs vs local models

  

**Practical projects**

  

- [ ]  Build a script that takes a stock ticker, pulls data, and asks Claude to summarise the trend

- [ ]  Build a simple earnings call analyser — paste text, get structured summary

- [ ]  Build a quant research assistant — ask questions, get data-backed answers

  

**Resources**

  

- Anthropic API docs — docs.anthropic.com

- Python requests library for API calls

- Everything you need is free to start at small scale

  

---

  

## Stage 6 — Staying current (ongoing)

  

*AI moves fast — how to keep up without drowning in noise*

  

- [ ]  Follow: Andrej Karpathy on X/YouTube — clearest technical communicator in AI

- [ ]  Follow: Simon Willison's blog — willison.net — practical AI developments

- [ ]  Read: Anthropic research blog — anthropic.com/research

- [ ]  Read: "The Batch" newsletter by Andrew Ng — weekly AI digest, signal not noise

- [ ]  Understand each major model release at a conceptual level — what changed and why

- [ ]  Build something new with each major capability jump

  

## Stage 7 — Google Cloud Infrastructure

  

*Making your work production-grade rather than just notebook experiments*

  

### Tools to learn (in order of relevance to your current work):

  

- [ ]  **Cloud Storage** — store historical market data properly instead of downloading every run. Buckets, blobs, reading/writing from Python

- [ ]  **Cloud Scheduler** — more robust than cron for scheduling. Replace the crontab with a proper managed scheduler

- [ ]  **BigQuery** — run SQL queries on massive financial datasets. Google provides free public datasets including stock price history going back decades. Learn basic SQL alongside this

- [ ]  **Vertex AI** — Google's ML platform. Train and deploy ML models at scale. Relevant when we reach the ML signal generation phase of the quant roadmap

- [ ]  **Cloud Functions** — event-driven automation. Trigger code on a schedule or in response to an event without running a full VM

- [ ]  **Cloud Logging** — proper logging and monitoring for your trading bot instead of a text file

  

## Stage 8 — AI applied to derivatives and volatility

  

*Where ML meets the most sophisticated area of quantitative finance*

  

- [ ]  Neural networks for volatility surface fitting

— Train an NN to interpolate implied vol across strikes and expiries

— Compare against standard parametric models (SVI, SABR)

- [ ]  Neural volatility surface forecaster

— Predict how the surface will shift given market conditions

— Features: VIX level, term structure slope, skew, macro indicators

- [ ]  LSTM for volatility regime prediction

— Sequential model capturing vol clustering we identified earlier

— Predict whether tomorrow is likely high or low vol

- [ ]  Gradient-based optimization in ML context

— Understand backpropagation intuitively

— Implement simple neural net from scratch in numpy

— Then use PyTorch for the real thing

- [ ]  Reinforcement learning for trading (introduction)

— Agent learns a trading policy through trial and error

— Q-learning and policy gradient methods conceptually

— Build a simple RL trading agent in Python

- [ ]  ML for crypto inefficiencies

— Predict funding rate direction

— Classify arbitrage opportunities across exchanges

— NLP on crypto social sentiment

  

### How these connect to your trading work:

  

- Storage → historical data pipeline for backtesting

- Scheduler → replace crontab on the pairs trading bot

- BigQuery → data source for momentum factor strategy

- Vertex AI → ML signal generation (Phase 4 of quant roadmap)

- Functions → event-driven trade alerts and execution

- Logging → proper audit trail for live trading

  

### Suggested order:

  

Build each new strategy in Colab first → then deploy on Google Cloud using these tools → document on GitHub → post results on LinkedIn

  

---

  

## The professional standard you're aiming for

  

You're ready for a professional environment when you can:

  

1. Take an ambiguous research question and break it into a data problem

2. Use AI tools to accelerate the analysis without losing critical judgment

3. Build and evaluate an ML model and know whether its results are trustworthy

4. Explain what you did and why to someone non-technical

5. Know when AI is the wrong tool and do it another way

  

That combination — domain knowledge + statistical thinking + AI fluency — is genuinely rare and increasingly valuable across finance, consulting, research, and technology.

  

---

  

## How this roadmap connects to your others

  

**Quant finance roadmap** — Stage 3 and 4c overlap directly. Every notebook you build there is Stage 3 practice.

  

**Mathematics roadmap** — Stage 4 is built on probability and statistics. Your math track feeds directly into understanding why ML algorithms work.

  

**All three together** — by the time you start SSE Riga, you'll have a foundation that most economics graduates don't build until years into their careers.