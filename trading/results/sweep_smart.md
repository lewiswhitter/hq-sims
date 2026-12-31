# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-31 07:00 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-25, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-112 (train -112, test +0), 73 trades, worst month £-44

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -24, test +3), 120 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
16 of 144 distinct settings make money in both halves.
Current: P&L £+148 (train +174, test -25), 131 trades, worst month £-36

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +72 | +52 | +20 | 127 | 45% | -57 | 3/7 | 26% | +50 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +133 | +119 | +14 | 102 | 40% | -32 | 3/7 | 24% | +96 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +55 | +43 | +12 | 92 | 38% | -38 | 3/7 | 37% | +33 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 10 bars | +18 | +12 | +6 | 85 | 33% | -55 | 3/7 | 41% | +18 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +89 | +83 | +6 | 77 | 31% | -31 | 5/7 | 27% | +50 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +94 | +88 | +6 | 137 | 39% | -68 | 3/7 | 35% | +44 |

## bbsq_pro
4 of 144 distinct settings make money in both halves.
Current: P&L £+12 (train +17, test -4), 131 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 4.0R, time 240h, squeeze 10 bars | +4 | +4 | +1 | 97 | 20% | -11 | 3/7 | 16% | +2 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +13 | +12 | +1 | 126 | 45% | -18 | 3/7 | 10% | +8 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +9 | +8 | +1 | 101 | 23% | -13 | 3/7 | 14% | +7 |
| stop 1.0ATR, target 4.0R, time 48h, squeeze 10 bars | +1 | +1 | +0 | 103 | 29% | -8 | 3/7 | 12% | -2 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £+85 (train -19, test +104), 346 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +127 | +103 | +24 | 167 | 42% | -104 | 3/7 | 37% | +98 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+5 (train -10, test +15), 345 trades, worst month £-16

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +23 | +19 | +4 | 166 | 42% | -18 | 3/7 | 15% | +13 |
