# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-19 21:39 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-14, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-57

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-19 (train -20, test +1), 109 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
13 of 144 distinct settings make money in both halves.
Current: P&L £+223 (train +229, test -6), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +113 | +87 | +26 | 92 | 41% | -38 | 4/7 | 33% | +100 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +185 | +164 | +21 | 101 | 43% | -21 | 3/7 | 23% | +148 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +50 | +32 | +18 | 115 | 50% | -58 | 4/7 | 30% | +86 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +108 | +93 | +15 | 127 | 48% | -18 | 3/7 | 30% | +109 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +36 | +21 | +15 | 143 | 43% | -50 | 4/7 | 41% | +19 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +29 | +16 | +12 | 120 | 46% | -57 | 3/7 | 29% | +71 |

## bbsq_pro
6 of 144 distinct settings make money in both halves.
Current: P&L £+47 (train +48, test -1), 133 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +17 | +13 | +4 | 92 | 41% | -10 | 4/7 | 11% | +14 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +35 | +32 | +3 | 126 | 48% | -8 | 4/7 | 10% | +31 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +11 | +9 | +2 | 114 | 50% | -12 | 4/7 | 9% | +11 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +20 | +19 | +1 | 102 | 25% | -14 | 3/7 | 14% | +18 |
| stop 1.0ATR, target 4.0R, time 240h, squeeze 10 bars | +15 | +14 | +1 | 99 | 21% | -12 | 3/7 | 16% | +13 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 10 bars | +8 | +7 | +0 | 86 | 35% | -12 | 3/7 | 13% | +6 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-105 (train -105, test +0), 79 trades, worst month £-54

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-7 (train -11, test +3), 364 trades, worst month £-16

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
