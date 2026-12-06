# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-06 07:57 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-09-30, test = after. '2x fees' = same setting with double fees.

## trend_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-42 (train -31, test -11), 113 trades, worst month £-44

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| target 3.0R | +58 | +46 | +12 | 100 | 28% | -67 | 3/8 | 35% | +47 |

## trend_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-12 (train -11, test -1), 105 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| target 3.0R | +3 | +1 | +3 | 97 | 30% | -16 | 4/8 | 10% | +1 |

## bbsq_lewis
25 of 144 distinct settings make money in both halves.
Current: P&L £+234 (train +224, test +10), 131 trades, worst month £-40

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +296 | +256 | +40 | 100 | 45% | -21 | 3/8 | 18% | +223 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +138 | +108 | +30 | 128 | 21% | -40 | 3/8 | 34% | +94 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +249 | +219 | +30 | 121 | 50% | -70 | 5/8 | 17% | +227 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +111 | +83 | +28 | 75 | 43% | -34 | 4/8 | 27% | +99 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +156 | +132 | +24 | 126 | 50% | -70 | 4/8 | 24% | +142 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +93 | +74 | +19 | 115 | 54% | -58 | 3/8 | 25% | +86 |

## bbsq_pro
23 of 144 distinct settings make money in both halves.
Current: P&L £+63 (train +61, test +1), 131 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +20 | +13 | +7 | 74 | 42% | -8 | 4/8 | 9% | +16 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +40 | +34 | +6 | 74 | 36% | -9 | 4/8 | 8% | +36 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +17 | +12 | +5 | 76 | 45% | -8 | 4/8 | 9% | +15 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +60 | +55 | +5 | 128 | 21% | -16 | 3/8 | 13% | +35 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +58 | +54 | +4 | 120 | 51% | -21 | 6/8 | 8% | +35 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +31 | +28 | +4 | 73 | 33% | -17 | 5/8 | 11% | +13 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-103 (train -103, test +0), 121 trades, worst month £-62

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +234 | +210 | +24 | 604 | 41% | -37 | 4/8 | 30% | +96 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+4 (train +7, test -3), 374 trades, worst month £-17

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +52 | +49 | +3 | 603 | 41% | -7 | 5/8 | 13% | +36 |
