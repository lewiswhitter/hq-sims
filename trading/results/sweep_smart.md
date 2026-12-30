# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-30 19:53 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-25, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-112 (train -112, test +0), 73 trades, worst month £-44

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-21 (train -24, test +3), 118 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
21 of 144 distinct settings make money in both halves.
Current: P&L £+153 (train +174, test -20), 130 trades, worst month £-31

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +77 | +52 | +25 | 126 | 45% | -57 | 3/7 | 26% | +55 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +143 | +119 | +24 | 100 | 41% | -22 | 3/7 | 24% | +106 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +65 | +43 | +22 | 90 | 39% | -38 | 3/7 | 37% | +43 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +104 | +88 | +16 | 135 | 39% | -68 | 3/7 | 35% | +54 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +94 | +83 | +11 | 76 | 32% | -31 | 5/7 | 27% | +55 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +120 | +110 | +10 | 100 | 23% | -55 | 3/7 | 36% | +119 |

## bbsq_pro
7 of 144 distinct settings make money in both halves.
Current: P&L £+13 (train +17, test -3), 130 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +14 | +12 | +1 | 125 | 46% | -18 | 3/7 | 10% | +9 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +10 | +8 | +1 | 100 | 23% | -13 | 3/7 | 14% | +8 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +9 | +8 | +1 | 100 | 41% | -6 | 3/7 | 10% | +10 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +5 | +4 | +1 | 71 | 31% | -16 | 3/7 | 11% | -2 |
| stop 1.0ATR, target 4.0R, time 240h, squeeze 10 bars | +4 | +4 | +1 | 97 | 20% | -11 | 3/7 | 16% | +2 |
| stop 1.0ATR, target 4.0R, time 48h, squeeze 10 bars | +2 | +1 | +1 | 102 | 29% | -8 | 3/7 | 12% | -1 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £+68 (train -40, test +108), 350 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +109 | +96 | +13 | 166 | 42% | -104 | 3/7 | 39% | +95 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+15 (train -1, test +16), 349 trades, worst month £-17

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +18 | +16 | +2 | 165 | 41% | -17 | 3/7 | 15% | +9 |
