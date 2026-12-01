# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-01 02:44 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-09-25, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £+22 (train +30, test -8), 113 trades, worst month £-44

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-0 (train +2, test -2), 104 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
49 of 144 distinct settings make money in both halves.
Current: P&L £+307 (train +273, test +34), 128 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +210 | +147 | +63 | 74 | 47% | -34 | 5/7 | 22% | +198 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +264 | +203 | +61 | 73 | 40% | -8 | 5/7 | 17% | +249 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +211 | +152 | +59 | 70 | 34% | -31 | 6/7 | 22% | +169 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 3 bars | +175 | +116 | +59 | 85 | 48% | -26 | 5/7 | 20% | +160 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +219 | +162 | +57 | 73 | 45% | -34 | 5/7 | 22% | +206 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +369 | +319 | +50 | 97 | 46% | -21 | 4/7 | 16% | +280 |

## bbsq_pro
46 of 144 distinct settings make money in both halves.
Current: P&L £+81 (train +75, test +7), 128 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +38 | +26 | +12 | 72 | 44% | -8 | 5/7 | 9% | +34 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +60 | +48 | +12 | 72 | 39% | -9 | 5/7 | 8% | +55 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +34 | +21 | +13 | 73 | 47% | -8 | 5/7 | 9% | +32 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 3 bars | +33 | +20 | +13 | 85 | 47% | -6 | 4/7 | 9% | +27 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +43 | +35 | +9 | 125 | 22% | -11 | 3/7 | 12% | +36 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +72 | +64 | +8 | 117 | 52% | -23 | 6/7 | 8% | +48 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-11 (train +78, test -89), 365 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £+1 (train +15, test -14), 364 trades, worst month £-17

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
