# Architecture

## Data pipeline

```
FPL API (fantasy.premierleague.com/api)
        │
        ▼
FPLClient (src/fplquant/data/fpl_client.py)   — HTTP wrapper, retries
        │
        ▼
ingest.py (src/fplquant/data/ingest.py)       — upserts into ORM models
        │
        ▼
SQLAlchemy ORM (src/fplquant/models/orm.py)   — Team, Player, Fixture,
        │                                        PlayerGameweekStat
        ▼
SQLite (data/fplquant.db), schema managed by Alembic (alembic/)

Transfermarkt (transfermarkt.com)
        │
        ▼
TransfermarktClient (src/fplquant/data/transfermarkt_client.py) — scrapes
        │                                     player search + injury history
        ▼
player_matching.py                    — fuzzy name+club matching to FPL players
        │
        ▼
ingest_injuries.py                    — caches the match, syncs InjuryRecord rows
```

Two scheduled GitHub Actions workflows keep the database fresh:
- `.github/workflows/ingest.yml` — daily, pulls prices/points/fixtures from the FPL API
- `.github/workflows/ingest_injuries.yml` — weekly, resolves + syncs Transfermarkt
  injury history (lower frequency since it's rate-limited scraping over the full
  player pool)

Both upload the resulting SQLite database as a build artifact. This is
separate from the **live server's own data freshness** — see [Deployment](Deployment)
for how the deployed backend keeps itself fresh via cron.

## Backend (FastAPI)

```
FastAPI app (src/fplquant/api/main.py)
        ├── /players, /players/{id}, /players/{id}/similar
        ├── /form, /risk
        ├── /market/momentum, /market/volatility, /market/correlation
        ├── /optimize        ── cached in Redis (api/cache.py), keyed on request params
        ├── /transfers/plan  ── see [Fixture-Adjusted Predictions and Transfer Planner](Fixture-Adjusted-Predictions-and-Transfer-Planner)
        └── /meta/next-deadline
```

All read endpoints query the same SQLite database and reuse the exact same
scoring/optimizer modules as the CLIs — the API is a thin HTTP layer over
them, not a separate implementation. `/optimize` is the one expensive
computation (an ILP solve, plus — for risk-adjusted requests — the
form/volatility/injury-risk pipelines), so it's the one endpoint that's
cached; the cache degrades gracefully (falls through to a fresh computation,
logging a warning) if Redis is unreachable rather than ever failing a request.

Full endpoint list: [API Reference](API-Reference).

## Frontend

```
frontend/ (static, no build step — no Node/npm involved)
  index.html    ── 4 tabs: Optimizer, Explorer, Market, Transfers, plus a
                   persistent header (nav, live deadline countdown, price/
                   ownership ticker tape) and a squad-summary hero
  config.js     ── API_BASE: same-origin locally, the backend's URL once deployed
  api.js        ── fetch wrapper over the endpoints above
  kits.js       ── real home-kit colors per club, for the jersey icons
  components.js ── jersey icon (SVG), donut gauge, fixture-context meta line
  optimizer.js / explorer.js / ticker.js / transfers.js / main.js
```

The visual design — codenamed "Nocturne", a dark-first quant-terminal
aesthetic — was built in Claude's design tool and imported via the
`claude_design` MCP, then implemented against the real API (the design
tool's own mock data was reference only, never shipped). The starting-XI
pitch view positions players by formation row with jersey icons in each
club's real kit colors; the header's ticker tape and deadline countdown are
driven by `/market/momentum` and `/meta/next-deadline`.

Two ways to serve it, both supported:
- **Local / same-origin:** FastAPI mounts `frontend/` itself (`StaticFiles` at
  `/`, after all API routes) — no CORS needed, `config.js`'s default
  `API_BASE = ""` just works.
- **Deployed:** the frontend is published to GitHub Pages while the backend
  runs separately on the droplet — genuine cross-origin traffic.
  `config.js`'s `API_BASE` points at the droplet's URL, and
  `Settings.cors_allowed_origins` (`src/fplquant/config.py`) allows the
  Pages origin.

Vanilla HTML/CSS/JS by design: no bundler, no framework, no `npm install`.
