# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-08 18:56 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-03, test = after. '2x fees' = same setting with double fees.

## trend_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-36 (train -38, test +1), 112 trades, worst month £-44

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| target 3.0R | +43 | +18 | +25 | 99 | 27% | -67 | 2/7 | 37% | +2 |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-14 (train -15, test +1), 103 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
37 of 144 distinct settings make money in both halves.
Current: P&L £+234 (train +214, test +20), 131 trades, worst month £-40

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +296 | +251 | +46 | 100 | 45% | -21 | 3/8 | 18% | +223 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +133 | +93 | +40 | 129 | 21% | -40 | 3/8 | 34% | +89 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +249 | +214 | +35 | 121 | 50% | -70 | 5/8 | 17% | +227 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +156 | +127 | +29 | 126 | 50% | -70 | 4/8 | 24% | +142 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +111 | +82 | +28 | 75 | 43% | -34 | 4/8 | 27% | +99 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +93 | +69 | +24 | 115 | 54% | -58 | 3/8 | 25% | +86 |

## bbsq_pro
38 of 144 distinct settings make money in both halves.
Current: P&L £+63 (train +59, test +3), 131 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +59 | +52 | +7 | 129 | 21% | -16 | 3/8 | 13% | +35 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +20 | +13 | +7 | 74 | 42% | -8 | 4/8 | 9% | +16 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +40 | +34 | +6 | 74 | 36% | -9 | 4/8 | 8% | +36 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +58 | +53 | +5 | 120 | 51% | -21 | 6/8 | 8% | +35 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 3 bars | +17 | +12 | +5 | 76 | 45% | -8 | 4/8 | 9% | +15 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +36 | +32 | +4 | 115 | 43% | -10 | 3/8 | 11% | +22 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-107 (train -63, test -44), 274 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +245 | +196 | +48 | 602 | 41% | -37 | 4/8 | 29% | +78 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-5 (train -8, test +3), 372 trades, worst month £-16

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +57 | +49 | +8 | 601 | 41% | -7 | 5/8 | 13% | +41 |
