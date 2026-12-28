# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-28 07:06 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-22, test = after. '2x fees' = same setting with double fees.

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
16 of 144 distinct settings make money in both halves.
Current: P&L £+238 (train +247, test -10), 130 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +148 | +124 | +24 | 102 | 42% | -21 | 3/7 | 24% | +111 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +81 | +58 | +23 | 125 | 45% | -57 | 3/7 | 27% | +60 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +60 | +32 | +28 | 90 | 40% | -38 | 3/7 | 39% | +38 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +77 | +62 | +15 | 134 | 40% | -68 | 4/7 | 38% | +46 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +106 | +93 | +12 | 73 | 32% | -60 | 4/7 | 31% | +55 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +76 | +65 | +11 | 92 | 30% | -44 | 3/7 | 41% | +45 |

## bbsq_pro
9 of 144 distinct settings make money in both halves.
Current: P&L £+31 (train +32, test -2), 130 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +7 | +5 | +2 | 73 | 32% | -16 | 3/7 | 11% | +5 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +7 | +6 | +1 | 124 | 45% | -17 | 3/7 | 10% | +2 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +4 | +2 | +2 | 100 | 23% | -13 | 3/7 | 14% | +3 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +5 | +1 | +4 | 90 | 40% | -9 | 3/7 | 11% | +3 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +3 | +3 | +1 | 141 | 43% | -15 | 4/7 | 12% | +2 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +19 | +19 | +0 | 102 | 42% | -6 | 3/7 | 10% | +21 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-102 (train -102, test +0), 221 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+17 (train +4, test +13), 354 trades, worst month £-17

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 8% | +17 | +4 | +13 | 354 | 40% | -17 | 4/7 | 18% | +9 |
