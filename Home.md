# FPL Quant

A Fantasy Premier League analytics and squad optimization platform. Treats players
like financial instruments — combining price momentum, volatility, and portfolio
theory with real sports analytics (injury risk, form) to select an optimal,
risk-adjusted squad.

**Live:** [sidharthjoly.github.io/FPLQuant](https://sidharthjoly.github.io/FPLQuant/)
(frontend) talking to a real backend at
[fplquant.duckdns.org](https://fplquant.duckdns.org).

All 10 planned milestones are shipped — see [Roadmap](Roadmap) for the full list.

## Pages

- **[Architecture](Architecture)** — how the pieces fit together: data pipeline, backend, frontend
- **[Fixture-Adjusted Predictions and Transfer Planner](Fixture-Adjusted-Predictions-and-Transfer-Planner)** — the prediction engine and the ILP-based transfer recommender
- **[Getting Started](Getting-Started)** — local setup, running the CLIs, the API
- **[API Reference](API-Reference)** — endpoint list and what each one does
- **[Data Sources](Data-Sources)** — where the data comes from, and what wasn't pursued
- **[Development](Development)** — tests, lint, type checks, migrations
- **[Deployment](Deployment)** — the full production runbook (Oracle Cloud, DuckDNS, Caddy, CI/CD)
- **[Roadmap](Roadmap)** — the 10 milestones, all complete

## Repo layout at a glance

```
src/fplquant/
  config.py        typed settings (pydantic-settings), env-overridable
  models/           SQLAlchemy ORM models + engine/session setup
  data/             FPL API client + ingestion pipeline
  form/             EWMA-based form scoring + fixture-adjusted predictions
  optimizer/        ILP squad selection (PuLP), budget/position/club constraints
  risk/             injury risk scoring + risk-adjusted expected points (Sharpe-style)
  market/           price/ownership momentum, points volatility, teammate correlation
  similarity/       per-90 stat vectors, cosine k-NN, PCA/t-SNE projection
  transfers/        FPL-team-ID pull + ILP transfer planner
  api/              FastAPI backend (routers/, schemas.py, cache.py — Redis)
frontend/           static dashboard (vanilla HTML/CSS/JS, served by the API)
alembic/            database migrations
tests/              pytest suite (mirrors src/ layout)
```

See the [repo README](https://github.com/SidharthJoly/FPLQuant#readme) for
screenshots and the top-level project summary.
