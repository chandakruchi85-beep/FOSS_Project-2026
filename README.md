# SentimentAlpha

**Open-source financial sentiment intelligence for retail traders, students, and researchers.**

SentimentAlpha analyzes real-time news and social media using financial NLP to generate transparent **BUY / SELL / HOLD** signals with explainability and backtesting.

It aims to make sentiment intelligence accessible to everyone, not just institutions paying for expensive terminals like Bloomberg.

---

## The Problem
Financial markets suffer from **information asymmetry**. 

* **Institutions** use premium terminals and AI-powered sentiment engines to detect signals before price moves. 
* **Retail traders, students, and researchers** often rely on lagging price charts.

SentimentAlpha closes that gap using:
* Public social media data
* Public financial news
* Open-source financial NLP
* Transparent signal logic

---

## What This Project Does

### Pipeline
1. Social Media + News
2. Data Collection
3. Cleaning + Normalization
4. Financial Sentiment Model (FinBERT)
5. Signal Generation
6. Dashboard + Backtesting

### Data Sources
* **Reddit:** r/stocks, r/investing, r/wallstreetbets
* **Financial News:** NewsAPI, Yahoo Finance RSS
* **Historical price data:** via `yfinance`

### Sentiment Model
We use **FinBERT**, a BERT model fine-tuned specifically on financial text. It classifies text as:
* Positive
* Neutral
* Negative

We convert this into a numeric score and aggregate it per stock.

---

## MVP Scope
For the initial release, we track:
`AAPL`, `TSLA`, `MSFT`, `AMZN`, `GOOGL`, `META`, `NVDA`, `AMD`, `NFLX`, `GME`

**Each stock page shows:**
* Current signal (BUY / SELL / HOLD)
* Confidence score
* Sentiment trend (last 24 hours)
* Top phrases driving sentiment
* 30-day backtest results

---

## Signal Logic (MVP)

**Per-text score:**
$score = positive\_probability - negative\_probability$

**Aggregate score per stock:**
$stock\_sentiment = average(score\ over\ last\ N\ texts)$

**Signal thresholds:**
* **> +0.6** → BUY
* **-0.6 to +0.6** → HOLD
* **< -0.6** → SELL

*Note: These thresholds are configurable.*

---

## Backtesting
We simulate:
1. Entry on **BUY** signal
2. Exit on **SELL** signal
3. Compare against buy-and-hold

**Metrics:**
* Accuracy
* Win rate
* Sharpe ratio
* Max drawdown

This validates whether the sentiment signal has predictive value.

---

## Tech Stack

| Layer | Tool |
| :--- | :--- |
| **NLP Model** | FinBERT (HuggingFace) |
| **Backend** | Python + FastAPI |
| **Scheduler** | APScheduler |
| **Database** | SQLite (MVP) → PostgreSQL |
| **Price Data** | yfinance |
| **Frontend** | React + Recharts |
| **Deployment** | Docker |

---

## Project Structure
```text
sentimentalpha/
│
├── backend/
│   ├── collectors/
│   ├── sentiment/
│   ├── signals/
│   ├── backtest/
│   ├── api/
│   └── scheduler/
│
├── frontend/
│   ├── components/
│   ├── pages/
│   └── services/
│
├── docker-compose.yml
└── README.md
