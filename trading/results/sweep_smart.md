# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-05 20:51 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-09-30, test = after. '2x fees' = same setting with double fees.

## trend_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-42 (train -26, test -16), 113 trades, worst month £-44

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| target 3.0R | +58 | +51 | +8 | 100 | 28% | -67 | 3/8 | 35% | +47 |

## trend_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-12 (train -10, test -2), 105 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| target 3.0R | +3 | +1 | +2 | 97 | 30% | -16 | 4/8 | 10% | +1 |

## bbsq_lewis
23 of 144 distinct settings make money in both halves.
Current: P&L £+234 (train +224, test +10), 131 trades, worst month £-40

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +296 | +261 | +35 | 100 | 45% | -21 | 3/8 | 18% | +223 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +138 | +108 | +30 | 128 | 21% | -40 | 3/8 | 34% | +94 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +111 | +83 | +28 | 75 | 43% | -34 | 4/8 | 27% | +99 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +249 | +224 | +25 | 121 | 50% | -70 | 5/8 | 17% | +227 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +156 | +137 | +19 | 126 | 50% | -70 | 4/8 | 24% | +142 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +70 | +53 | +17 | 76 | 32% | -20 | 4/8 | 30% | +89 |

## bbsq_pro
24 of 144 distinct settings make money in both halves.
Current: P&L £+63 (train +61, test +1), 131 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +20 | +13 | +7 | 74 | 42% | -8 | 4/8 | 9% | +16 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +40 | +34 | +6 | 74 | 36% | -9 | 4/8 | 8% | +36 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +17 | +12 | +5 | 76 | 45% | -8 | 4/8 | 9% | +15 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +60 | +55 | +5 | 128 | 21% | -16 | 3/8 | 13% | +35 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +31 | +28 | +4 | 73 | 33% | -17 | 5/8 | 11% | +13 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +58 | +55 | +3 | 120 | 51% | -21 | 6/8 | 8% | +35 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £+120 (train +140, test -19), 374 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +404 | +381 | +22 | 603 | 41% | -37 | 5/8 | 22% | +229 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+21 (train +25, test -4), 373 trades, worst month £-18

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +71 | +68 | +4 | 602 | 41% | -7 | 5/8 | 13% | +53 |
