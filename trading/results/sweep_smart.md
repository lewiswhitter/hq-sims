# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-11-30 08:50 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-09-24, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-107 (train -107, test +0), 34 trades, worst month £-37

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-21 (train -19, test -2), 101 trades, worst month £-13

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
35 of 144 distinct settings make money in both halves.
Current: P&L £+232 (train +197, test +34), 129 trades, worst month £-45

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +233 | +183 | +50 | 98 | 46% | -21 | 3/7 | 21% | +101 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +153 | +99 | +54 | 126 | 21% | -35 | 3/7 | 34% | +119 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +152 | +88 | +65 | 74 | 47% | -34 | 4/7 | 25% | +141 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 3 bars | +135 | +94 | +41 | 71 | 44% | -34 | 3/7 | 25% | +124 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +141 | +83 | +58 | 73 | 45% | -34 | 4/7 | 27% | +129 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 6 bars | +232 | +197 | +34 | 129 | 42% | -45 | 4/7 | 25% | +143 |

## bbsq_pro
42 of 144 distinct settings make money in both halves.
Current: P&L £+77 (train +71, test +7), 129 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +56 | +44 | +12 | 72 | 39% | -9 | 5/7 | 8% | +52 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +35 | +22 | +12 | 72 | 44% | -8 | 5/7 | 9% | +30 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +31 | +18 | +13 | 73 | 47% | -8 | 5/7 | 9% | +29 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 3 bars | +29 | +17 | +13 | 85 | 47% | -6 | 3/7 | 9% | +24 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +68 | +60 | +8 | 118 | 52% | -22 | 6/7 | 8% | +42 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +41 | +33 | +8 | 126 | 21% | -12 | 3/7 | 12% | +33 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £+56 (train +148, test -92), 365 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £+15 (train +31, test -16), 364 trades, worst month £-18

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
