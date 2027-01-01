# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2027-01-01 20:13 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-27, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-102 (train -102, test -1), 102 trades, worst month £-87

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-13 (train -17, test +3), 119 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
8 of 144 distinct settings make money in both halves.
Current: P&L £+116 (train +141, test -25), 129 trades, worst month £-36

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +55 | +41 | +14 | 100 | 39% | -32 | 2/7 | 30% | -16 |
| stop 1.5ATR, target 4.0R, time 120h, squeeze 10 bars | +50 | +42 | +7 | 93 | 29% | -40 | 3/7 | 42% | +33 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +59 | +53 | +5 | 100 | 22% | -41 | 3/7 | 38% | +25 |
| stop 1.0ATR, target 4.0R, time 240h, squeeze 10 bars | +10 | +4 | +6 | 96 | 19% | -46 | 3/7 | 52% | -19 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +16 | +3 | +12 | 91 | 37% | -38 | 3/7 | 42% | -5 |
| stop 1.0ATR, target 6.0R, time 120h, squeeze 10 bars | +76 | +75 | +2 | 99 | 21% | -34 | 3/7 | 33% | +51 |

## bbsq_pro
0 of 144 distinct settings make money in both halves.
Current: P&L £+7 (train +11, test -4), 129 trades, worst month £-7

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-108 (train -108, test +0), 33 trades, worst month £-84

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-19 (train -32, test +13), 346 trades, worst month £-14

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 12% | +5 | +2 | +3 | 161 | 40% | -16 | 2/7 | 15% | -1 |
