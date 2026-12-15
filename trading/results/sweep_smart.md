# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-15 14:20 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-09, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-58

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -21, test +1), 104 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
21 of 144 distinct settings make money in both halves.
Current: P&L £+236 (train +271, test -35), 130 trades, worst month £-30

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +109 | +64 | +45 | 72 | 33% | -31 | 5/7 | 27% | +97 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +114 | +83 | +32 | 74 | 42% | -49 | 3/7 | 24% | +101 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +125 | +95 | +30 | 77 | 35% | -16 | 5/7 | 24% | +87 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 6 bars | +84 | +63 | +21 | 82 | 34% | -25 | 4/7 | 26% | +70 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 6 bars | +58 | +34 | +24 | 87 | 40% | -23 | 2/7 | 32% | +47 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +174 | +159 | +16 | 100 | 44% | -21 | 3/7 | 23% | +137 |

## bbsq_pro
13 of 144 distinct settings make money in both halves.
Current: P&L £+62 (train +69, test -7), 130 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +13 | +8 | +5 | 76 | 37% | -7 | 3/7 | 8% | +12 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +40 | +37 | +2 | 73 | 37% | -9 | 4/7 | 8% | +34 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +24 | +22 | +2 | 91 | 42% | -10 | 3/7 | 11% | +20 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +16 | +14 | +2 | 88 | 33% | -4 | 3/7 | 9% | +14 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 3 bars | +31 | +29 | +2 | 84 | 33% | -11 | 3/7 | 11% | +29 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 6 bars | +5 | +3 | +1 | 86 | 38% | -6 | 3/7 | 8% | -0 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-100 (train -100, test +0), 90 trades, worst month £-51

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +187 | +181 | +6 | 598 | 40% | -40 | 4/8 | 31% | +74 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -21, test +1), 365 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +28 | +27 | +0 | 597 | 40% | -6 | 4/8 | 13% | +15 |
