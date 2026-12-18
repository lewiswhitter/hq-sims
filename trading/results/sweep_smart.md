# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-18 22:20 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-13, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-58

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-21 (train -20, test -1), 107 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
22 of 144 distinct settings make money in both halves.
Current: P&L £+391 (train +411, test -21), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +141 | +115 | +26 | 95 | 42% | -38 | 4/7 | 31% | +126 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +197 | +172 | +25 | 89 | 34% | -20 | 3/7 | 19% | +186 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +140 | +118 | +23 | 126 | 48% | -70 | 3/7 | 25% | +142 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +291 | +270 | +21 | 101 | 45% | -21 | 3/7 | 18% | +237 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +125 | +106 | +19 | 79 | 42% | -34 | 4/7 | 29% | +129 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 6 bars | +63 | +44 | +19 | 88 | 41% | -33 | 2/7 | 32% | +76 |

## bbsq_pro
18 of 144 distinct settings make money in both halves.
Current: P&L £+67 (train +72, test -4), 133 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +26 | +21 | +4 | 95 | 42% | -10 | 4/7 | 11% | +22 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +35 | +32 | +3 | 125 | 48% | -20 | 3/7 | 10% | +28 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +51 | +49 | +3 | 127 | 50% | -8 | 4/7 | 10% | +47 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +23 | +21 | +3 | 77 | 38% | -7 | 3/7 | 8% | +21 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +9 | +7 | +2 | 144 | 44% | -15 | 5/7 | 12% | +8 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 3 bars | +7 | +5 | +2 | 97 | 34% | -7 | 3/7 | 13% | +7 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-111 (train -87, test -24), 250 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-15 (train -20, test +5), 367 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
