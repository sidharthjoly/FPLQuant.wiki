# Development

```bash
uv run pytest                 # run tests (with coverage)
uv run ruff check .           # lint
uv run black .                # format
uv run mypy src               # type check
uv run pre-commit install     # enable pre-commit hooks (ruff, black, mypy)
```

Creating a new migration after changing `src/fplquant/models/orm.py`:

```bash
uv run alembic revision --autogenerate -m "describe the change"
uv run alembic upgrade head
```

## Testing philosophy

The test suite mirrors `src/` layout 1:1. Backend changes are verified with
pytest; frontend changes are verified live with a headless browser
(Playwright) against a real seeded database — screenshots, console-error
checks, and network tracing, not just "the code looks right." This has
caught real bugs before they shipped: a CSS rule that kept risk-adjusted
inputs visible regardless of the checkbox state, a stale-Redis-cache 500
after a response-schema change, a hardcoded API URL that broke local
testing, and a fixed-width nav that forced horizontal page scroll on mobile.

## CI

`.github/workflows/ci.yml` runs the full check suite (ruff, black, mypy,
pytest) on every push, and auto-commits an updated coverage badge
(`badges/coverage.json`) when coverage changes.
