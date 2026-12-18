# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-18 05:48 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-12, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-58

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-21 (train -21, test -0), 107 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
21 of 144 distinct settings make money in both halves.
Current: P&L £+390 (train +411, test -21), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +215 | +175 | +40 | 73 | 34% | -31 | 5/7 | 21% | +143 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +197 | +165 | +32 | 89 | 34% | -20 | 3/7 | 19% | +186 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +124 | +99 | +25 | 79 | 42% | -34 | 4/7 | 29% | +128 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +121 | +98 | +23 | 127 | 47% | -70 | 3/7 | 26% | +114 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 3 bars | +95 | +72 | +22 | 99 | 35% | -61 | 4/7 | 38% | +71 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +171 | +149 | +22 | 75 | 41% | -54 | 3/7 | 21% | +159 |

## bbsq_pro
19 of 144 distinct settings make money in both halves.
Current: P&L £+68 (train +72, test -4), 133 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +23 | +20 | +3 | 77 | 38% | -7 | 3/7 | 8% | +21 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +9 | +6 | +3 | 72 | 32% | -7 | 3/7 | 8% | +8 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +11 | +8 | +3 | 76 | 41% | -7 | 4/7 | 10% | +9 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +32 | +29 | +3 | 126 | 48% | -19 | 3/7 | 10% | +24 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +24 | +21 | +3 | 94 | 41% | -10 | 3/7 | 11% | +20 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +16 | +14 | +2 | 75 | 40% | -8 | 4/7 | 9% | +13 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-109 (train -85, test -24), 250 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +81 | +73 | +8 | 600 | 40% | -37 | 3/7 | 41% | -105 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-7 (train -13, test +6), 364 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +1 | +1 | +1 | 599 | 40% | -6 | 3/7 | 13% | -14 |
