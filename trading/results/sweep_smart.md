# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2027-01-01 07:23 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-26, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-105 (train -105, test +0), 68 trades, worst month £-55

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -24, test +3), 115 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
12 of 144 distinct settings make money in both halves.
Current: P&L £+168 (train +194, test -25), 130 trades, worst month £-36

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +93 | +80 | +14 | 101 | 40% | -32 | 3/7 | 27% | +58 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +113 | +104 | +9 | 122 | 45% | -70 | 5/7 | 22% | +97 |
| stop 1.5ATR, target 4.0R, time 120h, squeeze 10 bars | +50 | +42 | +7 | 93 | 29% | -40 | 3/7 | 42% | +33 |
| stop 2.5ATR, target 2.0R, time 240h, squeeze 6 bars | +65 | +58 | +7 | 90 | 40% | -34 | 3/7 | 29% | +14 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +27 | +13 | +14 | 126 | 44% | -57 | 3/7 | 30% | +8 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +59 | +53 | +5 | 100 | 22% | -41 | 3/7 | 38% | +25 |

## bbsq_pro
0 of 144 distinct settings make money in both halves.
Current: P&L £+16 (train +20, test -4), 130 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-101 (train -101, test +0), 57 trades, worst month £-71

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +103 | +85 | +18 | 165 | 41% | -104 | 3/7 | 38% | +85 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-13 (train -28, test +15), 348 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +13 | +11 | +3 | 164 | 40% | -17 | 3/7 | 15% | +5 |
