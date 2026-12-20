# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-20 12:47 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-14, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-112 (train -112, test +0), 63 trades, worst month £-106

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
20 of 144 distinct settings make money in both halves.
Current: P&L £+247 (train +253, test -6), 131 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +85 | +58 | +27 | 120 | 47% | -57 | 5/7 | 24% | +69 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +93 | +67 | +26 | 91 | 41% | -38 | 4/7 | 35% | +71 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +165 | +144 | +21 | 99 | 42% | -21 | 3/7 | 24% | +129 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +83 | +65 | +18 | 114 | 51% | -58 | 4/7 | 26% | +77 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +70 | +54 | +15 | 125 | 48% | -24 | 3/7 | 34% | +90 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 3 bars | +52 | +28 | +24 | 133 | 40% | -70 | 4/7 | 44% | +33 |

## bbsq_pro
10 of 144 distinct settings make money in both halves.
Current: P&L £+40 (train +41, test -1), 131 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +18 | +14 | +4 | 123 | 47% | -18 | 4/7 | 10% | +11 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +11 | +7 | +4 | 91 | 41% | -9 | 4/7 | 11% | +7 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +18 | +15 | +3 | 113 | 51% | -9 | 3/7 | 10% | +15 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +31 | +29 | +3 | 124 | 48% | -8 | 4/7 | 10% | +27 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +29 | +26 | +2 | 118 | 48% | -18 | 5/7 | 8% | +9 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 6 bars | +38 | +37 | +1 | 116 | 46% | -11 | 4/7 | 10% | +29 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-112 (train -97, test -15), 245 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-11 (train -17, test +6), 365 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
