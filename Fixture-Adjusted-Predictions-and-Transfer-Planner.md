# Fixture-adjusted predictions & the transfer planner

Every predicted-points number in the app — the optimizer, the starting XI's
bench/start and captain choices, and the transfer planner — is fixture-adjusted
for each player's *next match specifically* (`src/fplquant/form/fixtures.py`),
not just a season-long average:

- **Opponent strength**: a continuous multiplier (clamped 0.7–1.3) built from
  each team's own attack/defence ratings, position-aware — GKP/DEF care about
  the opponent's attacking strength (clean sheet odds), MID/FWD care about the
  opponent's defensive strength — plus FPL's own 1–5 fixture difficulty rating
  surfaced alongside it for display.
- **Venue**: home/away, since those ratings differ by venue.
- **Chance of playing**: FPL's own `chance_of_playing_next_round` when set
  (press-conference news), else inferred from `status`.

This feeds the risk-adjusted scorer too (`src/fplquant/risk/adjusted.py`), so
"risk-adjusted" and "fixture-adjusted" compose rather than compete.

## The transfer planner

`src/fplquant/transfers/` pulls a manager's current squad from their public
FPL team ID — no login needed, the same data FPL's own site shows on a
manager's profile — and solves an ILP (`propose_transfers`, extending the
same PuLP formulation as the squad optimizer) for the transfers that
maximize next-match expected points *net of the real -4-per-transfer hit*
beyond the manager's free transfers.

Because making no transfers is always a free, feasible option, a transfer is
only ever recommended when its expected gain outweighs its cost — "is this
transfer worth the hit" is answered by the optimization itself, not a
separate heuristic.

Wildcard/Free Hit chips are supported: they lift the transfer limit and the
hit entirely for that gameweek. Sell price is approximated as current market
value, since FPL's sell-on-fee data isn't available without authenticating
as the manager.

**Note:** FPL only exposes a manager's picks once their first gameweek
deadline has passed, so the transfer planner has nothing to plan from until
then — it returns a clear "season hasn't started yet" message rather than
an error in that case.

## Starting XI, captain, and chips

On top of the 15-man squad, both the CLI and `/optimize` also return a
starting XI: the best of FPL's 8 legal formations for that squad
(`src/fplquant/optimizer/starting_xi.py` — exhaustive search over the
formations, since points are additive per position there's no need for
another ILP), captain + vice-captain (top two starters by predicted
points), and the point value of using Bench Boost or Triple Captain that
week.
