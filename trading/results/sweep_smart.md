# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-16 08:51 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-10, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-58

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-21 (train -21, test +0), 106 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
29 of 144 distinct settings make money in both halves.
Current: P&L £+256 (train +266, test -11), 132 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +109 | +64 | +45 | 72 | 33% | -31 | 5/7 | 27% | +97 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +114 | +83 | +32 | 74 | 42% | -49 | 3/7 | 24% | +101 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +125 | +95 | +30 | 77 | 35% | -16 | 5/7 | 24% | +87 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 6 bars | +84 | +58 | +26 | 82 | 34% | -25 | 4/7 | 26% | +70 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +159 | +134 | +25 | 120 | 47% | -70 | 5/7 | 20% | +151 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +174 | +154 | +21 | 100 | 44% | -21 | 3/7 | 23% | +137 |

## bbsq_pro
22 of 144 distinct settings make money in both halves.
Current: P&L £+66 (train +68, test -2), 132 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +13 | +8 | +5 | 76 | 37% | -7 | 3/7 | 8% | +12 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +11 | +7 | +4 | 124 | 47% | -18 | 3/7 | 10% | +5 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +25 | +22 | +3 | 93 | 42% | -10 | 3/7 | 11% | +21 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +42 | +39 | +2 | 118 | 48% | -20 | 5/7 | 8% | +21 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +40 | +37 | +2 | 73 | 37% | -9 | 4/7 | 8% | +34 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 3 bars | +14 | +12 | +2 | 86 | 34% | -6 | 3/7 | 12% | +11 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-113 (train -66, test -47), 259 trades, worst month £-90

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +245 | +242 | +3 | 598 | 41% | -37 | 4/7 | 28% | +90 |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-17 (train -18, test +1), 365 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
