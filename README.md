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
- **Week-kind detection first:** platform drift and the growth distribution
  across games tell a quiet week from a viral one and from a week where
  nothing breaks out; the last kind gets an empty list, the only answer
  that scores there.
- **List length follows the expected breakout count:** short and strict on
  a quiet week, a full list of ten on a viral week.

Local grade (leave-one-snapshot-out on the 12 practice snapshots): nDCG
7.87 of 12, passing the 0.4 bar on 11 of 12; all three no-breakout weeks
answered empty. Deterministic, no network, well inside the 2 s cap.
The method is documented in the comments of `main.ts`.

Built for the [make.fun Undervisited Radar bounty](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
— try make.fun yourself: https://make.fun/r/qrg7fvky
