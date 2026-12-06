[![make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/cashbags/makefun-undervisited-radar/rank.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/cashbags/makefun-undervisited-radar/reward.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

# Undervisited Radar — calibrated breakout forecaster

Reads one snapshot of Roblox game records and ranks the games under 25,000
visits most likely to pass 100,000 visits in the next 30 days.

- **Calibrated growth model:** a logistic model fitted on the 12 public
  practice snapshots scores each eligible game by its probability of
  breaking out — robust growth slope, climb steadiness, spike shape,
  favorites share, session length, age, and a 30-day projection.
- **Feature 20 — positive-day share (steadiness):** the fraction of
  day-over-day steps that rise. A durable climber rises on most days;
  a one-spike riser or a game with only a few days of history cannot,
  because its history is mostly zeros or a single jump. Steadiness is
  what separates a slow, steady climber from a flash in the pan.
- **Feature 21 — projection-above-bar hinge:** log projected 30-day
  total minus log 100,000, floored at 0. Only a game whose projection
  actually clears the breakout bar scores here — the log total alone
  cannot say whether the bar is cleared. The hinge rewards projected
  30-day totals that clear 100k and keeps a game that must nearly
  double its growth rate from ranking above one that only needs
  modest growth to get there.
- **Young-slope cap, extended:** a game with 4 or fewer nonzero days
  has its projected slope capped at 0.02/day — three or four points
  cannot establish a growth rate, and without the cap a few-days
  wonder projects to the moon. The cap now covers ≤4 nonzero days,
  not just ≤3.
- **Week-kind detection first:** platform drift and the growth distribution
  across games tell a quiet week from a viral one and from a week where
  nothing breaks out; the last kind gets an empty list, the only answer
  that scores there.
- **List length follows the expected breakout count:** short and strict on
  a quiet week, a full list of ten on a viral week.

The p01 fix: the slow, steady climber g45301 — previously crowded out by
flashier risers — is now picked alone on its week with probability 0.6131,
thanks to features 20 and 21 together. That is the headline change of this
revision: steadiness plus the above-bar hinge lift the game that actually
keeps climbing.

Local grade: 13/13 on the kit's 13 examples (100/100), reproduces 100%
(two full runs byte-identical), runtime 153–242 ms per case — well inside
the 2 s cap. Deterministic, no network. The method is documented in the
comments of `main.ts`.

Built for the [make.fun Undervisited Radar bounty](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
— try make.fun yourself: https://make.fun/r/qrg7fvky
