# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-17 22:24 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-12, test = after. '2x fees' = same setting with double fees.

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
21 of 144 distinct settings make money in both halves.
Current: P&L £+251 (train +266, test -16), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +104 | +64 | +40 | 73 | 33% | -31 | 5/7 | 27% | +92 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +120 | +95 | +25 | 78 | 35% | -16 | 5/7 | 24% | +82 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +104 | +83 | +22 | 76 | 41% | -49 | 3/7 | 24% | +91 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 6 bars | +79 | +58 | +21 | 83 | 34% | -25 | 4/7 | 26% | +65 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +61 | +38 | +23 | 126 | 46% | -57 | 3/7 | 29% | +40 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +132 | +115 | +17 | 94 | 41% | -38 | 3/7 | 31% | +117 |

## bbsq_pro
16 of 144 distinct settings make money in both halves.
Current: P&L £+65 (train +68, test -3), 133 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +12 | +8 | +3 | 77 | 36% | -7 | 3/7 | 8% | +10 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +24 | +21 | +3 | 94 | 41% | -10 | 3/7 | 11% | +20 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +10 | +8 | +3 | 125 | 46% | -18 | 3/7 | 10% | +4 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +15 | +13 | +2 | 89 | 33% | -5 | 3/7 | 9% | +13 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +15 | +14 | +1 | 136 | 40% | -16 | 3/7 | 11% | +9 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 6 bars | +4 | +3 | +1 | 87 | 38% | -6 | 3/7 | 8% | -1 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-103 (train -103, test +0), 89 trades, worst month £-55

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +74 | +72 | +3 | 600 | 40% | -44 | 3/7 | 42% | -104 |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-16 (train -20, test +4), 365 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
