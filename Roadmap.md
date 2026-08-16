# Roadmap

All 10 planned milestones are complete:

1. ✅ Data pipeline (FPL API → SQLite via SQLAlchemy/Alembic)
2. ✅ Form analysis module (EWMA of points + underlying stats)
3. ✅ Basic ILP optimizer (budget/position/club constraints, maximize points)
4. ✅ Injury risk module (age, position, Transfermarkt injury history, minutes load)
5. ✅ "Stock market" layer (price momentum, volatility, correlation)
6. ✅ Risk-adjusted optimizer (Sharpe-style combined metric)
7. ✅ Player similarity finder (cosine similarity / k-NN, PCA/t-SNE viz)
8. ✅ FastAPI backend with Redis caching
9. ✅ Frontend dashboard (squad optimizer, player explorer, market view)
10. ✅ Fixture-adjusted predictions (opponent strength, venue, playing chance)
    and a transfer planner (FPL team ID pull, -4-hit-aware ILP recommendations,
    wildcard/free hit support)

Since milestone 9, the frontend also went through a full visual redesign
("Nocturne" — see [Architecture](Architecture)) implemented against the real
API, imported from a design built in Claude's design tool.

No further milestones are currently planned. See the repo's issues for
anything more granular.
