# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-29 07:34 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-23, test = after. '2x fees' = same setting with double fees.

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
11 of 144 distinct settings make money in both halves.
Current: P&L £+174 (train +189, test -15), 131 trades, worst month £-26

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +109 | +80 | +29 | 101 | 42% | -21 | 3/7 | 27% | +73 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +55 | +32 | +22 | 92 | 39% | -38 | 3/7 | 39% | +33 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +101 | +93 | +7 | 74 | 31% | -60 | 4/7 | 31% | +50 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +39 | +14 | +25 | 125 | 44% | -57 | 3/7 | 30% | +19 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +37 | +31 | +7 | 142 | 42% | -65 | 3/7 | 40% | +13 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 10 bars | +70 | +65 | +5 | 94 | 30% | -44 | 3/7 | 41% | +39 |

## bbsq_pro
6 of 144 distinct settings make money in both halves.
Current: P&L £+20 (train +23, test -3), 131 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +13 | +11 | +2 | 101 | 42% | -6 | 3/7 | 10% | +15 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +10 | +9 | +1 | 113 | 40% | -9 | 3/7 | 11% | +6 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +3 | +2 | +1 | 102 | 23% | -13 | 3/7 | 14% | +2 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +6 | +5 | +1 | 74 | 31% | -16 | 3/7 | 11% | +4 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +5 | +1 | +3 | 92 | 39% | -9 | 3/7 | 11% | +2 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +16 | +16 | +0 | 123 | 46% | -7 | 3/7 | 10% | +14 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-107 (train -107, test +0), 58 trades, worst month £-62

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +109 | +106 | +3 | 166 | 42% | -104 | 3/7 | 39% | +95 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+9 (train -5, test +13), 351 trades, worst month £-17

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +18 | +18 | +0 | 165 | 41% | -17 | 3/7 | 15% | +9 |
