# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-21 15:56 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-15, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-111 (train -111, test +0), 62 trades, worst month £-106

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-22 (train -24, test +2), 109 trades, worst month £-13

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
12 of 144 distinct settings make money in both halves.
Current: P&L £+193 (train +194, test -1), 129 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +90 | +60 | +30 | 119 | 47% | -57 | 5/7 | 22% | +74 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +58 | +40 | +18 | 112 | 50% | -58 | 4/7 | 29% | +45 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +111 | +93 | +18 | 75 | 31% | -18 | 5/7 | 25% | +97 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +54 | +27 | +26 | 90 | 40% | -38 | 4/7 | 40% | +32 |
| stop 1.5ATR, target 4.0R, time 120h, squeeze 3 bars | +49 | +40 | +8 | 148 | 33% | -46 | 3/7 | 41% | +27 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +33 | +13 | +21 | 99 | 41% | -21 | 3/7 | 35% | +0 |

## bbsq_pro
8 of 144 distinct settings make money in both halves.
Current: P&L £+30 (train +31, test -0), 129 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +13 | +8 | +5 | 122 | 47% | -18 | 4/7 | 10% | +7 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +24 | +21 | +3 | 117 | 48% | -18 | 5/7 | 8% | +5 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +12 | +10 | +3 | 111 | 50% | -9 | 3/7 | 10% | +12 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +22 | +20 | +2 | 122 | 48% | -7 | 4/7 | 10% | +19 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 6 bars | +31 | +30 | +1 | 114 | 45% | -11 | 4/7 | 10% | +23 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +9 | +8 | +1 | 93 | 30% | -14 | 3/7 | 14% | -2 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-104 (train -104, test +0), 88 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-18 (train -26, test +8), 360 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
