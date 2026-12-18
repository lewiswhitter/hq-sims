# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-18 13:09 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-12, test = after. '2x fees' = same setting with double fees.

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
18 of 144 distinct settings make money in both halves.
Current: P&L £+390 (train +411, test -21), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +215 | +181 | +34 | 73 | 34% | -31 | 5/7 | 21% | +143 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +197 | +172 | +25 | 89 | 34% | -20 | 3/7 | 19% | +186 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +109 | +86 | +23 | 128 | 46% | -57 | 3/7 | 25% | +88 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 6 bars | +62 | +44 | +19 | 88 | 41% | -33 | 2/7 | 32% | +76 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +132 | +115 | +17 | 94 | 41% | -38 | 3/7 | 31% | +117 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +292 | +276 | +16 | 76 | 41% | -42 | 3/7 | 17% | +282 |

## bbsq_pro
14 of 144 distinct settings make money in both halves.
Current: P&L £+68 (train +72, test -4), 133 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +13 | +10 | +3 | 127 | 46% | -18 | 3/7 | 10% | +6 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +24 | +21 | +3 | 94 | 41% | -10 | 3/7 | 11% | +20 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +23 | +21 | +3 | 77 | 38% | -7 | 3/7 | 8% | +21 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +9 | +7 | +2 | 72 | 32% | -7 | 3/7 | 8% | +8 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 3 bars | +8 | +6 | +2 | 98 | 35% | -8 | 3/7 | 12% | +6 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +20 | +19 | +1 | 75 | 41% | -11 | 4/7 | 8% | +19 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-109 (train -85, test -24), 250 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +128 | +120 | +7 | 598 | 40% | -37 | 4/7 | 36% | -23 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-7 (train -13, test +6), 364 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +1 | +1 | +0 | 597 | 40% | -6 | 3/7 | 13% | -10 |
