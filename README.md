# 📈 SentimentAlpha

> **Open-source trading signals from social sentiment — Bloomberg-grade intelligence, free forever.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-green.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111+-teal.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18+-61DAFB.svg)](https://react.dev/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docs.docker.com/compose/)
[![CI](https://github.com/your-org/sentimentalpha/actions/workflows/ci.yml/badge.svg)](https://github.com/your-org/sentimentalpha/actions)

SentimentAlpha aggregates social posts from Twitter/X, Reddit, and financial news RSS feeds, scores them using **FinBERT** (a BERT model fine-tuned on financial text), and converts the scores into actionable **BUY / SELL / HOLD** signals with confidence ratings and SHAP-powered phrase-level explanations — all in real time, all for free.

Built for the **FOSS 2026 Hackathon** by a team of four developers in one month.

---

## Table of Contents

- [Demo](#demo)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Quick Start (Docker)](#quick-start-docker)
  - [Manual Setup](#manual-setup)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Data Sources](#data-sources)
- [Signal Methodology](#signal-methodology)
- [Backtesting](#backtesting)
- [Real-Time Pipeline](#real-time-pipeline)
- [Development Guide](#development-guide)
  - [Git Workflow](#git-workflow)
  - [Commit Convention](#commit-convention)
  - [Running Tests](#running-tests)
- [Roadmap](#roadmap)
- [Known Risks & Limitations](#known-risks--limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Demo

> 🔗 **Live demo:** [sentimentalpha.vercel.app](https://sentimentalpha.vercel.app)

![SentimentAlpha Dashboard Screenshot](docs/screenshots/dashboard.png)

**Demo mode** is built in — set `DEMO_MODE=true` in your `.env` to replay 48 hours of pre-collected data at 60× speed, guaranteeing a smooth live experience without depending on real-time API availability.

---

## Features

- **Real-time signal dashboard** — live BUY / SELL / HOLD signals for 10 major tickers, updated via WebSocket without page refresh
- **FinBERT NLP pipeline** — financial-domain BERT model (ProsusAI) outperforms generic sentiment tools like VADER on financial text
- **Explainable AI** — SHAP values surface the exact phrases that drove each signal (e.g. *"record iPhone sales"*, *"analyst upgrade"*)
- **Three data sources** — Twitter/X (snscrape), Reddit (PRAW), and financial news RSS, providing signal diversity
- **Backtesting module** — simulate historical P&L, compute Sharpe ratio, max drawdown, and win rate on past signals
- **Zero cost** — no paid API keys required for core functionality; runs entirely on free-tier infrastructure
- **One-command local setup** — full stack launches with `docker compose up`
- **Auto-generated API docs** — FastAPI's Swagger UI available at `/docs`

---

## Architecture

SentimentAlpha is composed of **five loosely-coupled layers** that communicate through a well-defined internal API. Each layer can be developed, tested, and scaled independently.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         SentimentAlpha                              │
│                                                                     │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐            │
│  │  Twitter     │   │  Reddit      │   │  News RSS    │  INGESTION  │
│  │  Collector   │   │  Collector   │   │  Collector   │  (Layer 1)  │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘            │
│         └──────────────────┴──────────────────┘                    │
│                             │  raw_posts → PostgreSQL               │
│                             │  tasks → Redis Queue                  │
│                             ▼                                       │
│  ┌──────────────────────────────────────────┐                       │
│  │         NLP Pipeline (Celery + Redis)    │  PROCESSING (Layer 2) │
│  │  text_cleaner → FinBERT → SHAP explainer │                       │
│  └──────────────────────┬───────────────────┘                       │
│                         │  sentiment_scores → PostgreSQL            │
│                         ▼                                           │
│  ┌──────────────────────────────────────────┐                       │
│  │         Signal Engine (30-min cron)      │  SIGNALS (Layer 3)    │
│  │  Aggregation → Baseline → Thresholds     │                       │
│  └──────────────────────┬───────────────────┘                       │
│                         │  signals → PostgreSQL + Redis Pub/Sub     │
│                         ▼                                           │
│  ┌───────────────┐   ┌──────────────────────┐                       │
│  │  PostgreSQL   │   │  Redis               │  STORAGE (Layer 4)    │
│  │  (primary DB) │   │  (cache + broker)    │                       │
│  └───────────────┘   └──────────────────────┘                       │
│                             │                                       │
│                             ▼                                       │
│  ┌──────────────────────────────────────────┐                       │
│  │   FastAPI Backend  +  React Dashboard    │  API + UI (Layer 5)   │
│  │   REST endpoints   +  WebSocket stream   │                       │
│  └──────────────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────────┘
```

See [`docs/architecture.md`](docs/architecture.md) for a detailed component deep-dive.

---

## Tech Stack

| Category | Technology | Why |
|---|---|---|
| Backend Framework | FastAPI 0.111+ | Async, auto-docs, Pydantic, WebSockets built-in |
| Task Queue | Celery + Redis | Battle-tested async pipeline for ML workloads |
| ML Model | FinBERT (ProsusAI) | Purpose-built for financial text, free on HuggingFace |
| ML Explainability | SHAP | Industry standard; produces phrase-level explanations |
| Primary Database | PostgreSQL 16 | ACID compliance, JSON support, full-text search |
| Cache / Message Broker | Redis 7 | Pub/Sub for real-time; caching for API speed |
| ORM | SQLAlchemy 2.0 + Alembic | Type-safe queries, migration management |
| Twitter Scraping | snscrape | No API key required, reliable, open source |
| Reddit API | PRAW 7.7 | Official Python wrapper, free tier is sufficient |
| Frontend Framework | React 18 + Vite | Fast dev server, strong ecosystem |
| UI Components | shadcn/ui + Tailwind CSS | Beautiful, accessible, copy-paste components |
| Charts | Recharts + TradingView Lightweight | Recharts for sentiment; TV for candlestick charts |
| API Client | React Query (TanStack) | Automatic caching, background refetch, loading states |
| Real-time | WebSockets (native browser) | Paired with FastAPI WS endpoint + Redis Pub/Sub |
| Containerisation | Docker + Docker Compose | One-command local setup for the whole team |
| CI/CD | GitHub Actions | Free for public repos, native GitHub integration |
| Deployment | Render.com / Railway | Free tier supports Python + PostgreSQL + Redis |

---

## Getting Started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose)
- Git

That's it for the Quick Start. For manual setup, you'll also need Python 3.11+ and Node.js 20+.

### Quick Start (Docker)

```bash
# 1. Clone the repository
git clone https://github.com/your-org/sentimentalpha.git
cd sentimentalpha

# 2. Copy the environment template
cp .env.example .env
# Edit .env and fill in your Reddit API credentials (free — see Configuration below)

# 3. Download the FinBERT model weights (~400MB, one-time)
python models/download_finbert.py

# 4. Start the full stack
docker compose up --build

# 5. Open the dashboard
open http://localhost:5173

# API docs available at:
open http://localhost:8000/docs
```

All services — PostgreSQL, Redis, Celery workers, FastAPI backend, and the React frontend — start together. On first run, Alembic migrations are applied automatically.

### Manual Setup

**Backend:**

```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

**Data Pipeline (in a separate terminal):**

```bash
cd data_pipeline
source ../.venv/bin/activate
celery -A celery_app worker --loglevel=info &
python scheduler.py
```

**Frontend (in a separate terminal):**

```bash
cd frontend
npm install
npm run dev
# Runs at http://localhost:5173
```

---

## Project Structure

```
sentimentalpha/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                  # Lint + test on every PR
│   │   └── deploy.yml              # Deploy on merge to main
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
│
├── backend/                        # FastAPI application
│   ├── app/
│   │   ├── api/v1/
│   │   │   ├── routes/             # stocks.py, sentiment.py, signals.py, backtest.py
│   │   │   └── deps.py             # Dependency injection (db, redis)
│   │   ├── core/
│   │   │   ├── config.py           # Pydantic-settings config
│   │   │   ├── database.py         # SQLAlchemy engine + session
│   │   │   └── redis.py            # Redis connection
│   │   ├── models/                 # SQLAlchemy ORM models
│   │   ├── schemas/                # Pydantic request/response schemas
│   │   ├── services/
│   │   │   ├── signal_engine.py
│   │   │   └── backtester.py
│   │   └── main.py                 # FastAPI app entry point
│   ├── migrations/                 # Alembic migration files
│   ├── tests/
│   │   ├── test_api.py
│   │   └── test_signal_engine.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── data_pipeline/                  # Celery workers + collectors
│   ├── collectors/
│   │   ├── twitter_collector.py    # snscrape — no API key needed
│   │   ├── reddit_collector.py     # PRAW
│   │   └── news_collector.py       # feedparser RSS
│   ├── processors/
│   │   ├── text_cleaner.py
│   │   ├── sentiment_scorer.py     # FinBERT inference
│   │   └── explainer.py            # SHAP explanations
│   ├── scheduler.py                # APScheduler job definitions
│   ├── celery_app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── models/                         # ML model assets
│   ├── download_finbert.py         # HuggingFace model downloader
│   ├── model_card.md               # Model description + limitations
│   └── .gitkeep                    # Weights stored in .gitignore
│
├── frontend/                       # React + Vite SPA
│   ├── src/
│   │   ├── components/             # Reusable UI components
│   │   ├── pages/                  # Dashboard, Ticker, Backtest, About
│   │   ├── hooks/                  # useSignals, useSentiment, useWebSocket
│   │   ├── api/                    # API client functions
│   │   ├── store/                  # Zustand global state
│   │   └── main.jsx
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
│
├── docs/
│   ├── architecture.md
│   ├── api_reference.md
│   ├── signal_methodology.md       # Full algorithm explanation
│   ├── data_sources.md
│   └── screenshots/
│
├── scripts/
│   ├── seed_data.py                # Generate 30 days of synthetic data
│   └── backfill_history.py
│
├── docker-compose.yml              # Full stack local setup
├── docker-compose.dev.yml          # Dev overrides (hot reload)
├── .env.example                    # Template — safe to commit
├── .env                            # Secrets — NEVER commit (in .gitignore)
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

## Configuration

Copy `.env.example` to `.env` and fill in the required values.

```env
# Database
POSTGRES_USER=sentimentalpha
POSTGRES_PASSWORD=your_password_here
POSTGRES_DB=sentimentalpha
DATABASE_URL=postgresql://sentimentalpha:your_password_here@db:5432/sentimentalpha

# Redis
REDIS_URL=redis://redis:6379/0

# Reddit API (free — register at reddit.com/prefs/apps, select "script")
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_secret
REDDIT_USER_AGENT=SentimentAlpha/1.0

# Model settings
FINBERT_MODEL_PATH=models/finbert
BATCH_SIZE=16

# Signal thresholds
BUY_THRESHOLD=0.15
SELL_THRESHOLD=-0.15
LOOKBACK_HOURS=24

# Demo mode — replays 48h of pre-recorded data at 60x speed
DEMO_MODE=false
```

**Getting Reddit API credentials (free, ~2 minutes):**

1. Log in at [reddit.com/prefs/apps](https://www.reddit.com/prefs/apps)
2. Click **"create another app"**
3. Select **"script"**, give it any name, set redirect URI to `http://localhost`
4. Copy the client ID (under the app name) and the secret

Twitter/X is scraped via `snscrape` — no API key required.

---

## API Reference

All endpoints are prefixed with `/api/v1/`. Interactive documentation is auto-generated at `http://localhost:8000/docs`.

**Standard response envelope:**
```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "timestamp": "2026-01-15T10:30:00Z"
}
```

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/stocks` | List all 10 monitored tickers |
| `GET` | `/api/v1/stocks/{symbol}` | Single ticker details + current signal |
| `GET` | `/api/v1/sentiment/{ticker}` | Scored posts (paginated, filterable by time/source) |
| `GET` | `/api/v1/sentiment/{ticker}/summary` | Aggregate stats: avg score, post counts, trend |
| `GET` | `/api/v1/signals` | Current signals for all 10 tickers |
| `GET` | `/api/v1/signals/{ticker}` | Signal history for one ticker (default: last 7 days) |
| `GET` | `/api/v1/backtest/{ticker}` | Run backtest simulation |
| `GET` | `/api/v1/backtest/compare` | Compare backtest performance across multiple tickers |
| `WS` | `/ws/signals` | WebSocket stream — real-time signal updates as JSON |
| `GET` | `/api/v1/health` | Health check |

**Example — `GET /api/v1/signals?tickers=AAPL,TSLA&min_confidence=50`:**

```json
{
  "success": true,
  "data": {
    "signals": [
      {
        "ticker": "AAPL",
        "signal": "BUY",
        "confidence": 78.4,
        "avg_sentiment": 0.42,
        "post_count": 1247,
        "source_breakdown": { "twitter": 0.61, "reddit": 0.31, "news": 0.08 },
        "generated_at": "2026-01-15T10:28:00Z",
        "top_phrases": ["strong earnings beat", "analyst upgrades", "record revenue"],
        "lookback_hours": 24
      }
    ]
  }
}
```

See [`docs/api_reference.md`](docs/api_reference.md) for full request/response examples for every endpoint.

---

## Data Sources

| Source | Method | Rate Limit | Polling Cadence |
|---|---|---|---|
| Twitter/X | snscrape (web scraper, no API key) | ~100 posts/query | Every 15 min per ticker |
| Reddit | PRAW free tier (60 req/min) | ~1000 posts/subreddit/hour | Every 10 min per subreddit |
| Financial News | RSS feeds (Yahoo Finance, Reuters, MarketWatch, Seeking Alpha) | Unlimited | Every 5 min |
| Stock Prices | yfinance (Yahoo Finance) | Real-time quotes, free | Every 1 min (backtesting) |

Monitored subreddits: `r/wallstreetbets`, `r/stocks`, `r/investing`, `r/SecurityAnalysis`.

Monitored tickers: `AAPL`, `TSLA`, `MSFT`, `GOOGL`, `AMZN`, `NVDA`, `META`, `NFLX`, `AMD`, `COIN` *(configurable)*.

See [`docs/data_sources.md`](docs/data_sources.md) for data quality details including deduplication strategy, spam filtering, and minimum-length filters.

---

## Signal Methodology

The signal engine runs every 30 minutes and aggregates sentiment scores over a configurable lookback window (default: 24 hours) per ticker.

**Algorithm (per ticker, per cycle):**

1. **Weighted average sentiment** — recent posts are weighted higher using exponential time decay.
2. **Volume adjustment** — the score is multiplied by `log(post_count)` to discount low-volume signals.
3. **Baseline comparison** — the adjusted score is compared against a 7-day rolling baseline to detect momentum *shifts* rather than absolute levels.
4. **Threshold logic:**
   - Score > +0.15 above baseline → **BUY**
   - Score < −0.15 below baseline → **SELL**
   - Otherwise → **HOLD**
5. **Confidence score (0–100%)** — based on post volume, source diversity, and temporal consistency.
6. **Audit trail** — every signal is stored with full provenance in the `signals` table.

See [`docs/signal_methodology.md`](docs/signal_methodology.md) for the full mathematical derivation, parameter rationale, and known limitations.

---

## Backtesting

The backtesting module simulates historical trading based on past signals and reports standard performance metrics.

**Metrics computed:** Total return %, Sharpe ratio, Max drawdown %, Win rate %, Total trades.

**Example — `GET /api/v1/backtest/AAPL?start_date=2025-10-01&end_date=2026-01-01&initial_capital=10000`:**

```json
{
  "ticker": "AAPL",
  "period": "2025-10-01 to 2026-01-01",
  "total_return_pct": 12.4,
  "sharpe_ratio": 1.87,
  "max_drawdown_pct": -4.2,
  "win_rate_pct": 63.0,
  "total_trades": 27,
  "equity_curve": [
    { "date": "2025-10-01", "portfolio_value": 10000 },
    { "date": "2025-10-02", "portfolio_value": 10124 }
  ]
}
```

> ⚠️ **Disclaimer:** Backtesting results are for research and educational purposes only. Past signal performance does not guarantee future results. SentimentAlpha is not financial advice.

---

## Real-Time Pipeline

The full data flow from collection to dashboard update:

| Step | Action | Latency Target |
|---|---|---|
| 1 | Collector polls social platform | < 2s per batch |
| 2 | Deduplication check (MD5 hash of source + post_id) | — |
| 3 | Celery task dispatched per new post | < 100ms |
| 4 | Text cleaned and tokenised | < 50ms |
| 5 | FinBERT inference (batched, CPU) | < 500ms/post |
| 6 | SHAP explanation computed | < 200ms |
| 7 | Score + explanation stored in PostgreSQL | < 50ms |
| 8 | Signal engine aggregates (30-min cron) | < 5s total |
| 9 | Signal published to Redis Pub/Sub | < 100ms |
| 10 | WebSocket server broadcasts to browser | < 50ms |
| 11 | Dashboard React state updates | < 16ms (1 frame) |

**WebSocket connection (browser):**
```javascript
const ws = new WebSocket('ws://localhost:8000/ws/signals');
ws.onmessage = (event) => {
  const signal = JSON.parse(event.data);
  // { ticker: "AAPL", signal: "BUY", confidence: 78.4, ... }
};
```

---

## Development Guide

### Git Workflow

| Branch | Purpose | Merge Policy |
|---|---|---|
| `main` | Production-ready only | PR from `dev`, 1 approval required |
| `dev` | Integration branch, always deployable | PR from feature, 1 approval |
| `feature/*` | Individual feature development | Merge to `dev` when complete |
| `hotfix/*` | Urgent production fixes | PR directly to `main` + backport to `dev` |

**PR workflow:**
1. `git checkout -b feature/your-feature dev`
2. Commit using Conventional Commits (see below)
3. Open PR against `dev`
4. Fill in the PR template (what changed, how to test, screenshots for UI)
5. 1 team member approves + all CI checks pass
6. Squash-merge to keep `dev` history clean
7. Delete the feature branch after merge

### Commit Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(pipeline): add Reddit collector with deduplication
fix(signal): correct confidence score calculation edge case
docs(api): add /signals endpoint examples to README
test(backend): add integration test for /sentiment endpoint
refactor(finbert): extract tokenisation to helper function
chore(docker): optimise image size using multi-stage build
perf(celery): increase batch size from 8 to 16, -40% latency
```

### Running Tests

```bash
# Backend unit + integration tests
cd backend
pytest tests/ -v

# Frontend lint
cd frontend
npm run lint

# Full CI check (mirrors GitHub Actions)
docker compose -f docker-compose.dev.yml run --rm backend pytest
docker compose -f docker-compose.dev.yml run --rm frontend npm run lint
```

---

## Roadmap

- [x] Week 1 — Foundation: collectors writing to PostgreSQL, CI/CD live
- [x] Week 2 — Intelligence: FinBERT pipeline end-to-end, `/sentiment` API live
- [x] Week 3 — Signals: BUY/SELL/HOLD engine, backtesting, WebSocket real-time
- [x] Week 4 — Polish & Ship: deployed to public URL, demo mode, full documentation
- [ ] Post-hackathon: add Options flow data source
- [ ] Post-hackathon: multi-language support (FinBERT multilingual)
- [ ] Post-hackathon: user-configurable ticker watchlists
- [ ] Post-hackathon: alert webhooks (Slack, Discord)

---

## Known Risks & Limitations

| Risk | Mitigation |
|---|---|
| **snscrape breaks** (Twitter anti-scraping) — HIGH probability | Fallback: StockTwits RSS + social-searcher.com free API. Demo uses pre-collected 48h dataset. |
| **FinBERT slow on CPU** (>2s/post at scale) | Batch processing (`BATCH_SIZE=32`), model pre-warmed on startup. GPU Colab notebook available for demos. |
| **Reddit API rate limits** | Exponential backoff, requests spread over 10-min windows, subreddit results cached for 5 minutes. |
| **Signal noise from Reddit slang** | Posts under 20 characters filtered; meme-term blocklist applied; scores validated against known market events before demo. |
| **Signal accuracy questioned** | `signal_methodology.md` published openly. Backtesting results presented. Limitations acknowledged transparently. |
| **FinBERT model bias** | See [`models/model_card.md`](models/model_card.md) for documented biases and appropriate use cases. |

> SentimentAlpha is a research and educational tool. It is **not** financial advice. Always do your own research before making investment decisions.

---

## Contributing

Contributions are welcome! Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) for:

- Code style guidelines
- How to add a new data source collector
- How to modify signal thresholds
- Issue labelling conventions (`pipeline`, `ml`, `frontend`, `api`, `bug`, `demo`, `documentation`)

Use the GitHub Project Board (Backlog → In Progress → Review → Done) to track work. Reference issues in PRs with `Closes #42`.

---

## License

[MIT License](LICENSE) — free to use, modify, and distribute. Attribution appreciated.

---

<p align="center">
  Built with ❤️ for FOSS 2026 Hackathon &nbsp;|&nbsp; <a href="docs/signal_methodology.md">How signals work</a> &nbsp;|&nbsp; <a href="http://localhost:8000/docs">API docs</a>
</p>
