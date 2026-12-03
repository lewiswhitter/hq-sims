# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-03 07:58 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-09-27, test = after. '2x fees' = same setting with double fees.

## trend_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-28 (train -2, test -26), 113 trades, worst month £-59

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| target 3.0R | +47 | +45 | +3 | 100 | 29% | -67 | 3/8 | 36% | +34 |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-1 (train +4, test -5), 104 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
27 of 144 distinct settings make money in both halves.
Current: P&L £+292 (train +288, test +5), 131 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +196 | +152 | +44 | 73 | 33% | -31 | 6/8 | 22% | +154 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +143 | +99 | +44 | 128 | 21% | -30 | 3/8 | 34% | +109 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 6 bars | +93 | +55 | +38 | 82 | 33% | -25 | 5/8 | 25% | +77 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +189 | +162 | +27 | 76 | 43% | -34 | 5/8 | 22% | +176 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +85 | +48 | +37 | 89 | 31% | -20 | 4/8 | 27% | +80 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 3 bars | +74 | +46 | +28 | 148 | 18% | -63 | 4/8 | 55% | +10 |

## bbsq_pro
27 of 144 distinct settings make money in both halves.
Current: P&L £+78 (train +78, test +0), 131 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +33 | +26 | +7 | 75 | 43% | -8 | 5/8 | 9% | +28 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +54 | +48 | +6 | 75 | 37% | -9 | 5/8 | 8% | +50 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +19 | +15 | +4 | 73 | 32% | -7 | 4/8 | 8% | +18 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +38 | +35 | +3 | 128 | 21% | -11 | 3/8 | 12% | +33 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +31 | +29 | +3 | 73 | 33% | -17 | 5/8 | 11% | +13 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +24 | +21 | +3 | 76 | 45% | -11 | 5/8 | 9% | +22 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £+68 (train +149, test -80), 367 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £+10 (train +23, test -13), 366 trades, worst month £-18

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
