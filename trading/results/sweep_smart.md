# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-21 06:03 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-15, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-111 (train -111, test +0), 62 trades, worst month £-106

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-21 (train -23, test +2), 108 trades, worst month £-13

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
15 of 144 distinct settings make money in both halves.
Current: P&L £+230 (train +236, test -6), 131 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +77 | +48 | +30 | 121 | 48% | -57 | 5/7 | 26% | +96 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +126 | +105 | +21 | 98 | 42% | -21 | 3/7 | 26% | +90 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +67 | +41 | +26 | 91 | 41% | -38 | 4/7 | 38% | +45 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +80 | +63 | +18 | 114 | 51% | -58 | 4/7 | 27% | +67 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +44 | +28 | +15 | 125 | 48% | -24 | 3/7 | 37% | +65 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +42 | +15 | +27 | 134 | 40% | -70 | 3/7 | 45% | +23 |

## bbsq_pro
7 of 144 distinct settings make money in both halves.
Current: P&L £+37 (train +38, test -1), 131 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +16 | +12 | +5 | 124 | 48% | -18 | 4/7 | 10% | +10 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +27 | +25 | +3 | 119 | 49% | -18 | 5/7 | 8% | +8 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +27 | +24 | +2 | 124 | 48% | -7 | 4/7 | 10% | +23 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +16 | +14 | +2 | 113 | 51% | -12 | 4/7 | 9% | +13 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +7 | +3 | +4 | 91 | 41% | -9 | 4/7 | 11% | +4 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 6 bars | +36 | +35 | +1 | 116 | 46% | -11 | 4/7 | 10% | +27 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-101 (train -101, test +0), 74 trades, worst month £-51

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-9 (train -15, test +6), 362 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
