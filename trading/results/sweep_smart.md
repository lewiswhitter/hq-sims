# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-27 22:37 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-22, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-108 (train -108, test +0), 72 trades, worst month £-54

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-22 (train -23, test +1), 110 trades, worst month £-13

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
17 of 144 distinct settings make money in both halves.
Current: P&L £+174 (train +189, test -15), 131 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +113 | +89 | +24 | 103 | 42% | -21 | 3/7 | 27% | +77 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +60 | +37 | +23 | 90 | 40% | -38 | 3/7 | 39% | +38 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +82 | +68 | +14 | 134 | 39% | -68 | 4/7 | 38% | +67 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +47 | +24 | +22 | 125 | 45% | -57 | 3/7 | 30% | +28 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +76 | +65 | +11 | 92 | 30% | -44 | 3/7 | 41% | +45 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +86 | +78 | +8 | 121 | 45% | -57 | 4/7 | 22% | +79 |

## bbsq_pro
7 of 144 distinct settings make money in both halves.
Current: P&L £+27 (train +30, test -3), 131 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +5 | +2 | +3 | 90 | 40% | -9 | 3/7 | 11% | +3 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +13 | +12 | +1 | 114 | 40% | -9 | 3/7 | 11% | +10 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +12 | +11 | +1 | 124 | 45% | -18 | 3/7 | 10% | +8 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +4 | +2 | +2 | 100 | 23% | -13 | 3/7 | 14% | +3 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +7 | +6 | +1 | 73 | 32% | -16 | 3/7 | 11% | +5 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +16 | +15 | +0 | 103 | 42% | -6 | 3/7 | 10% | +17 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-102 (train -102, test +0), 60 trades, worst month £-55

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £+12 (train -1, test +13), 356 trades, worst month £-17

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
