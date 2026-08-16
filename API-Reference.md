# API reference

Base URL locally: `http://localhost:8000`. Production:
`https://fplquant.duckdns.org`. Interactive docs are always available at
`/docs` (Swagger) and `/redoc`, auto-generated from the FastAPI schemas —
this page is a map of what exists, not a full parameter reference.

## Players

| Endpoint | What it does |
|---|---|
| `GET /players` | List/search players. Supports `search` (relevance-ranked, accent-insensitive, matches first/last/web name), `position`, `team_id`, `max_cost`, `sort=popularity`, `limit`. |
| `GET /players/{id}` | Full detail: form score, injury risk, and next-fixture info (opponent, venue, FDR, chance of playing). |
| `GET /players/{id}/history` | Per-gameweek stat series — what the Explorer's points-by-gameweek chart is built from. |
| `GET /players/{id}/similar` | Cosine-similarity nearest neighbors on per-90 stat vectors. `cheaper_only`, `any_position`, `top`. |

## Form & risk

| Endpoint | What it does |
|---|---|
| `GET /form` | EWMA-based form leaderboard (points + underlying stats, z-scored and blended). |
| `GET /risk` | Injury risk leaderboard (age, position, Transfermarkt history, minutes load). |

## Market

| Endpoint | What it does |
|---|---|
| `GET /market/momentum` | Price/ownership momentum over a lookback window (`lookback`, `top`). |
| `GET /market/volatility` | Points volatility (coefficient of variation) per player. |
| `GET /market/correlation` | Teammate points correlation, for portfolio-diversification-style analysis. |

## Optimizer

| Endpoint | What it does |
|---|---|
| `POST /optimize` | Builds the best 15-man squad within budget/position/club constraints, plus a starting XI, captain/vice, and chip values. Supports `risk_adjusted`, `risk_aversion`, `injury_weight`, `formation` (force one of FPL's 8 legal shapes, or auto-pick the best). Cached in Redis, keyed on the request body. |

See [Fixture-Adjusted Predictions and Transfer Planner](Fixture-Adjusted-Predictions-and-Transfer-Planner)
for what "fixture-adjusted" and "risk-adjusted" actually mean here.

## Transfers

| Endpoint | What it does |
|---|---|
| `POST /transfers/plan` | Pulls a manager's current squad from their public `fpl_team_id` and recommends transfers that beat the -4-per-transfer hit. Supports `free_transfers`, `chip` (`none`/`wildcard`/`free_hit`), plus the same `risk_adjusted`/`max_per_club` knobs as `/optimize`. Returns a 400 with a clear message if no gameweek deadline has passed yet (nothing to plan from preseason). |

## Meta

| Endpoint | What it does |
|---|---|
| `GET /meta/next-deadline` | The next gameweek's transfer deadline, straight from FPL's own bootstrap-static — powers the frontend header's countdown clock. |

## Health

| Endpoint | What it does |
|---|---|
| `GET /health` | `{"status": "ok"}` — used by the keep-alive workflow and the deploy script's own readiness check. |
