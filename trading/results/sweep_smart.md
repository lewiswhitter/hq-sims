# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-19 05:38 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-13, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-57

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -20, test -0), 108 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
20 of 144 distinct settings make money in both halves.
Current: P&L £+391 (train +411, test -21), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +141 | +115 | +26 | 95 | 42% | -38 | 4/7 | 31% | +126 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +140 | +118 | +22 | 126 | 48% | -70 | 3/7 | 25% | +142 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +192 | +172 | +20 | 90 | 33% | -20 | 3/7 | 19% | +181 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +286 | +270 | +16 | 102 | 44% | -21 | 3/7 | 18% | +232 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +258 | +243 | +15 | 128 | 49% | -18 | 4/7 | 21% | +225 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +126 | +111 | +15 | 145 | 44% | -95 | 5/7 | 38% | +90 |

## bbsq_pro
14 of 144 distinct settings make money in both halves.
Current: P&L £+67 (train +72, test -4), 133 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +26 | +21 | +4 | 95 | 42% | -10 | 4/7 | 11% | +22 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +35 | +32 | +3 | 125 | 48% | -20 | 3/7 | 10% | +28 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +51 | +49 | +3 | 127 | 50% | -8 | 4/7 | 10% | +47 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +9 | +7 | +2 | 144 | 44% | -15 | 5/7 | 12% | +8 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +16 | +15 | +1 | 133 | 41% | -19 | 3/7 | 12% | +13 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 3 bars | +6 | +5 | +1 | 98 | 34% | -7 | 3/7 | 13% | +6 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £+63 (train +26, test +37), 365 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 8% | +63 | +26 | +37 | 365 | 41% | -110 | 4/7 | 59% | +24 |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £+3 (train -2, test +5), 364 trades, worst month £-16

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
