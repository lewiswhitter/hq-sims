# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-02 03:12 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-09-26, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-57 (train -50, test -8), 111 trades, worst month £-44

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-10 (train -8, test -2), 102 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
41 of 144 distinct settings make money in both halves.
Current: P&L £+307 (train +288, test +20), 128 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +210 | +147 | +63 | 74 | 47% | -34 | 5/7 | 22% | +198 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +264 | +203 | +61 | 73 | 40% | -8 | 5/7 | 17% | +249 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +211 | +152 | +59 | 70 | 34% | -31 | 6/7 | 22% | +169 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +219 | +162 | +57 | 73 | 45% | -34 | 5/7 | 22% | +206 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 3 bars | +175 | +126 | +49 | 85 | 48% | -26 | 5/7 | 20% | +160 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +143 | +99 | +44 | 128 | 21% | -30 | 3/8 | 34% | +109 |

## bbsq_pro
39 of 144 distinct settings make money in both halves.
Current: P&L £+81 (train +78, test +4), 128 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +38 | +26 | +12 | 72 | 44% | -8 | 5/7 | 9% | +34 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +60 | +48 | +12 | 72 | 39% | -9 | 5/7 | 8% | +55 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 3 bars | +33 | +21 | +11 | 85 | 47% | -6 | 4/7 | 9% | +27 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +34 | +21 | +13 | 73 | 47% | -8 | 5/7 | 9% | +32 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +72 | +64 | +8 | 117 | 52% | -23 | 6/7 | 8% | +48 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +24 | +15 | +9 | 70 | 33% | -7 | 4/7 | 8% | +23 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £+68 (train +154, test -86), 367 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £+8 (train +23, test -14), 366 trades, worst month £-18

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
