# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-17 06:16 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-11, test = after. '2x fees' = same setting with double fees.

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
24 of 144 distinct settings make money in both halves.
Current: P&L £+251 (train +266, test -16), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +104 | +64 | +40 | 73 | 33% | -31 | 5/7 | 27% | +92 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +109 | +83 | +27 | 75 | 41% | -49 | 3/7 | 24% | +96 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +159 | +134 | +25 | 120 | 47% | -70 | 5/7 | 20% | +151 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +120 | +95 | +25 | 78 | 35% | -16 | 5/7 | 24% | +82 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 6 bars | +79 | +58 | +21 | 83 | 34% | -25 | 4/7 | 26% | +65 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +66 | +37 | +29 | 125 | 46% | -57 | 3/7 | 29% | +45 |

## bbsq_pro
18 of 144 distinct settings make money in both halves.
Current: P&L £+65 (train +68, test -3), 133 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +11 | +7 | +4 | 124 | 47% | -18 | 3/7 | 10% | +5 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +12 | +8 | +3 | 77 | 36% | -7 | 3/7 | 8% | +10 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +42 | +39 | +2 | 118 | 48% | -20 | 5/7 | 8% | +21 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 3 bars | +14 | +12 | +2 | 86 | 34% | -6 | 3/7 | 12% | +11 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +24 | +22 | +2 | 94 | 41% | -10 | 3/7 | 11% | +20 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 3 bars | +31 | +29 | +2 | 84 | 33% | -11 | 3/7 | 11% | +29 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-113 (train -74, test -39), 253 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-17 (train -17, test -0), 364 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
