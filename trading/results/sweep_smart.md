# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-20 21:55 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-15, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 62 trades, worst month £-106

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
18 of 144 distinct settings make money in both halves.
Current: P&L £+247 (train +253, test -6), 131 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +88 | +58 | +30 | 121 | 48% | -57 | 5/7 | 24% | +72 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +93 | +67 | +26 | 91 | 41% | -38 | 4/7 | 35% | +71 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +165 | +144 | +21 | 99 | 42% | -21 | 3/7 | 24% | +129 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +83 | +65 | +18 | 114 | 51% | -58 | 4/7 | 26% | +77 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +70 | +54 | +15 | 125 | 48% | -24 | 3/7 | 34% | +90 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +55 | +28 | +27 | 134 | 40% | -70 | 4/7 | 44% | +36 |

## bbsq_pro
9 of 144 distinct settings make money in both halves.
Current: P&L £+40 (train +41, test -1), 131 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +19 | +14 | +5 | 124 | 48% | -18 | 4/7 | 10% | +12 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +11 | +7 | +4 | 91 | 41% | -9 | 4/7 | 11% | +7 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +29 | +26 | +3 | 119 | 49% | -18 | 5/7 | 8% | +10 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +18 | +15 | +3 | 113 | 51% | -9 | 3/7 | 10% | +15 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +31 | +29 | +3 | 124 | 48% | -8 | 4/7 | 10% | +27 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 6 bars | +38 | +37 | +1 | 116 | 46% | -11 | 4/7 | 10% | +29 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £+21 (train -23, test +45), 365 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-8 (train -14, test +6), 364 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
