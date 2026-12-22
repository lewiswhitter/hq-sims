# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-22 23:27 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-17, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-108 (train -108, test +0), 72 trades, worst month £-54

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-22 (train -24, test +2), 110 trades, worst month £-13

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
7 of 144 distinct settings make money in both halves.
Current: P&L £+188 (train +194, test -6), 130 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +52 | +27 | +25 | 91 | 40% | -38 | 3/7 | 40% | +31 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +52 | +40 | +12 | 114 | 49% | -58 | 3/7 | 29% | +39 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +70 | +60 | +10 | 121 | 46% | -57 | 4/7 | 22% | +64 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +28 | +13 | +16 | 100 | 41% | -21 | 3/7 | 35% | -5 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +46 | +42 | +5 | 93 | 30% | -44 | 3/7 | 44% | +30 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +55 | +54 | +1 | 133 | 20% | -27 | 3/7 | 40% | +17 |

## bbsq_pro
5 of 144 distinct settings make money in both halves.
Current: P&L £+29 (train +31, test -1), 130 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +11 | +10 | +2 | 113 | 50% | -9 | 2/7 | 10% | +11 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +10 | +8 | +1 | 124 | 46% | -18 | 3/7 | 10% | +5 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +9 | +8 | +1 | 93 | 30% | -14 | 3/7 | 14% | -2 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +20 | +20 | +1 | 124 | 47% | -7 | 3/7 | 10% | +18 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +4 | +1 | +4 | 91 | 40% | -9 | 3/7 | 11% | +1 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-101 (train -101, test +0), 69 trades, worst month £-51

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +78 | +70 | +9 | 601 | 40% | -37 | 3/7 | 39% | -28 |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-12 (train -23, test +11), 363 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
