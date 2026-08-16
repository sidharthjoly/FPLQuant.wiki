# Data sources

- **FPL API** (`fantasy.premierleague.com/api`) — prices, ownership %, points
  history, fixtures, birth dates, and FPL's own xG/xA/ICT/ep_next stats. No
  API key required.
- **Transfermarkt** (`transfermarkt.com`) — injury history (type, dates, days
  out, games missed) and nationality. No official API — scraped via
  `TransfermarktClient` (`src/fplquant/data/transfermarkt_client.py`),
  identifying as a standard browser and rate-limited (~1.5s/request,
  configurable via `FPLQUANT_TRANSFERMARKT_REQUEST_DELAY_SECONDS`) to stay
  polite to their servers. Players are matched by fuzzy name + club
  similarity (`player_matching.py`); ambiguous/unmatched players are skipped
  rather than guessed at. Intended for personal, non-commercial analytics
  use — this is markup-scraping, not an API contract, so it may need
  adjustment if Transfermarkt changes their page structure.
- **Official FPL photo CDN** (`resources.premierleague.com`) — player
  headshots, keyed on the `code` field from bootstrap-static. Same URL
  pattern the live FPL site itself uses; not scraping, just a public asset
  URL. Falls back to an initials avatar if a player has no code or the
  image fails to load.

## Investigated, not pursued

- **FBref / StatsBomb open data** — StatsBomb's open dataset
  (github.com/statsbomb/open-data) doesn't cover any recent Premier League
  season (last EPL coverage: 2015/16), so it can't enrich the current player
  pool. FBref has the right current-season data (progressive passes, etc.)
  but sits behind a Cloudflare bot challenge that blocks even a real
  headless browser — a deliberate anti-scraping measure, not light
  filtering, so it wasn't pursued further.
- **one-versus-one.com** — technically scrapable, but explicitly disallows
  `ClaudeBot` and most AI crawlers by name in `robots.txt`, so it wasn't
  pursued either.

FPL's own `ict_index`/`creativity`/`threat`/`influence` and xG/xA remain the
underlying-stats signal used throughout (form scoring, injury risk,
similarity finder).
