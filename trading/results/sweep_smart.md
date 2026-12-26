# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-26 06:23 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-20, test = after. '2x fees' = same setting with double fees.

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
6 of 144 distinct settings make money in both halves.
Current: P&L £+170 (train +184, test -15), 132 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +57 | +34 | +23 | 91 | 40% | -38 | 3/7 | 39% | +35 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +47 | +37 | +10 | 114 | 48% | -58 | 3/7 | 29% | +41 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +32 | +17 | +15 | 90 | 31% | -20 | 3/7 | 30% | +25 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +65 | +57 | +8 | 121 | 45% | -57 | 4/7 | 23% | +24 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +72 | +66 | +6 | 93 | 30% | -44 | 3/7 | 41% | +35 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +23 | +8 | +16 | 101 | 41% | -21 | 3/7 | 36% | +70 |

## bbsq_pro
3 of 144 distinct settings make money in both halves.
Current: P&L £+26 (train +29, test -3), 132 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +5 | +2 | +3 | 91 | 40% | -9 | 3/7 | 11% | +2 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +14 | +13 | +0 | 124 | 46% | -7 | 3/7 | 10% | +11 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +1 | +0 | +1 | 93 | 30% | -12 | 3/7 | 13% | -1 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-100 (train -100, test +0), 66 trades, worst month £-64

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+18 (train +3, test +15), 358 trades, worst month £-18

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 8% | +18 | +3 | +15 | 358 | 40% | -18 | 4/7 | 18% | +10 |
