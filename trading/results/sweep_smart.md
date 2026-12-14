# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-14 14:40 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-08, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-58

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-19 (train -21, test +2), 103 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
26 of 144 distinct settings make money in both halves.
Current: P&L £+241 (train +271, test -30), 129 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +115 | +83 | +33 | 72 | 42% | -49 | 3/7 | 24% | +102 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +110 | +64 | +46 | 70 | 33% | -31 | 5/7 | 27% | +98 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +125 | +95 | +30 | 75 | 35% | -16 | 5/7 | 24% | +87 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 6 bars | +84 | +63 | +21 | 80 | 34% | -25 | 4/7 | 26% | +70 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 6 bars | +59 | +34 | +25 | 85 | 40% | -23 | 2/7 | 32% | +48 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +59 | +42 | +17 | 122 | 46% | -57 | 3/7 | 29% | +39 |

## bbsq_pro
20 of 144 distinct settings make money in both halves.
Current: P&L £+63 (train +69, test -6), 129 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +15 | +8 | +6 | 75 | 37% | -7 | 3/7 | 8% | +13 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +41 | +37 | +4 | 72 | 38% | -9 | 4/7 | 8% | +35 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +25 | +22 | +3 | 90 | 42% | -10 | 3/7 | 11% | +21 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 3 bars | +32 | +29 | +3 | 83 | 34% | -11 | 3/7 | 11% | +30 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +17 | +14 | +2 | 87 | 33% | -4 | 3/7 | 9% | +15 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 3 bars | +14 | +12 | +2 | 85 | 34% | -6 | 3/7 | 12% | +12 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-102 (train -102, test +0), 100 trades, worst month £-62

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +246 | +238 | +8 | 600 | 41% | -37 | 4/8 | 28% | +90 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-13 (train -14, test +1), 367 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +41 | +41 | +1 | 599 | 41% | -7 | 4/8 | 13% | +27 |
