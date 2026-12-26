# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-26 13:34 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-20, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-108 (train -108, test +0), 72 trades, worst month £-54

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-22 (train -25, test +2), 110 trades, worst month £-13

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
12 of 144 distinct settings make money in both halves.
Current: P&L £+174 (train +189, test -15), 131 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +67 | +48 | +19 | 134 | 39% | -68 | 4/7 | 40% | +50 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +60 | +37 | +23 | 90 | 40% | -38 | 3/7 | 39% | +38 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +115 | +99 | +16 | 101 | 42% | -21 | 3/7 | 27% | +79 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +93 | +80 | +13 | 121 | 45% | -57 | 5/7 | 22% | +88 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +30 | +20 | +10 | 142 | 42% | -65 | 3/7 | 42% | +5 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +50 | +40 | +10 | 113 | 49% | -58 | 3/7 | 29% | +37 |

## bbsq_pro
5 of 144 distinct settings make money in both halves.
Current: P&L £+27 (train +30, test -3), 131 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +10 | +8 | +2 | 124 | 45% | -18 | 3/7 | 10% | -0 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +5 | +3 | +2 | 99 | 23% | -13 | 3/7 | 14% | +3 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +5 | +2 | +3 | 90 | 40% | -9 | 3/7 | 11% | +3 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +11 | +11 | +0 | 114 | 40% | -9 | 3/7 | 11% | +8 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +20 | +20 | +0 | 123 | 46% | -7 | 3/7 | 10% | +17 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-102 (train -102, test +0), 65 trades, worst month £-62

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £+8 (train -6, test +14), 358 trades, worst month £-17

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
