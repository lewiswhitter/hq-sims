# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-11-28 20:27 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-09-23, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £+5 (train +13, test -8), 117 trades, worst month £-59

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+7 (train +10, test -2), 108 trades, worst month £-11

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| target 3.0R | +6 | +1 | +5 | 93 | 30% | -16 | 4/7 | 10% | +3 |

## bbsq_lewis
30 of 144 distinct settings make money in both halves.
Current: P&L £+232 (train +202, test +29), 129 trades, worst month £-45

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +233 | +188 | +45 | 98 | 46% | -21 | 3/7 | 21% | +101 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +146 | +104 | +42 | 125 | 21% | -35 | 3/7 | 34% | +112 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 6 bars | +232 | +202 | +29 | 129 | 42% | -45 | 4/7 | 25% | +143 |
| stop 1.5ATR, target 3.0R, time 240h, squeeze 6 bars | +93 | +65 | +29 | 111 | 35% | -45 | 4/7 | 42% | +68 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +100 | +72 | +28 | 71 | 42% | -34 | 3/7 | 27% | +90 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +94 | +67 | +27 | 75 | 33% | -16 | 4/7 | 28% | +113 |

## bbsq_pro
35 of 144 distinct settings make money in both halves.
Current: P&L £+77 (train +72, test +6), 129 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +56 | +45 | +11 | 72 | 39% | -9 | 5/7 | 8% | +52 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +31 | +21 | +11 | 73 | 44% | -8 | 5/7 | 9% | +21 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +28 | +16 | +11 | 74 | 46% | -8 | 4/7 | 9% | +21 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 3 bars | +26 | +15 | +11 | 86 | 47% | -6 | 3/7 | 9% | +14 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +21 | +13 | +9 | 70 | 33% | -7 | 4/7 | 8% | +20 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +64 | +59 | +6 | 119 | 51% | -21 | 6/7 | 8% | +36 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £+34 (train +149, test -115), 368 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £+14 (train +33, test -20), 367 trades, worst month £-18

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
