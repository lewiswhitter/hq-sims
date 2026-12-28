# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-28 22:52 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-23, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-108 (train -108, test +0), 72 trades, worst month £-54

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-22 (train -24, test +2), 110 trades, worst month £-13

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
13 of 144 distinct settings make money in both halves.
Current: P&L £+179 (train +189, test -10), 130 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +109 | +80 | +29 | 101 | 42% | -21 | 3/7 | 27% | +73 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +60 | +32 | +27 | 91 | 40% | -38 | 3/7 | 39% | +38 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +106 | +93 | +12 | 73 | 32% | -60 | 4/7 | 31% | +55 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +76 | +65 | +10 | 93 | 30% | -44 | 3/7 | 41% | +44 |
| stop 1.5ATR, target 4.0R, time 240h, squeeze 10 bars | +77 | +70 | +7 | 79 | 25% | -55 | 2/7 | 39% | +59 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +39 | +14 | +25 | 125 | 44% | -57 | 3/7 | 30% | +19 |

## bbsq_pro
7 of 144 distinct settings make money in both halves.
Current: P&L £+21 (train +23, test -2), 130 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +13 | +11 | +2 | 101 | 42% | -6 | 3/7 | 10% | +15 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +7 | +5 | +2 | 73 | 32% | -16 | 3/7 | 11% | +5 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +10 | +9 | +1 | 113 | 40% | -9 | 3/7 | 11% | +6 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +3 | +2 | +1 | 102 | 23% | -13 | 3/7 | 14% | +2 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +5 | +1 | +4 | 91 | 40% | -9 | 3/7 | 11% | +2 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +16 | +16 | +0 | 123 | 46% | -7 | 3/7 | 10% | +14 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-102 (train -102, test +0), 56 trades, worst month £-55

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-4 (train -16, test +12), 352 trades, worst month £-16

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
