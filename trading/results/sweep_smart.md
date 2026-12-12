# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-12 09:55 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-06, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-106 (train -85, test -21), 86 trades, worst month £-48

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -21, test +1), 104 trades, worst month £-14

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
64 of 144 distinct settings make money in both halves.
Current: P&L £+422 (train +388, test +34), 130 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +281 | +226 | +54 | 98 | 45% | -21 | 3/7 | 19% | +227 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +296 | +252 | +45 | 128 | 21% | -43 | 3/7 | 24% | +242 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +214 | +173 | +41 | 71 | 31% | -31 | 5/7 | 21% | +142 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +213 | +178 | +36 | 111 | 44% | -25 | 5/8 | 22% | +189 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +173 | +138 | +34 | 119 | 48% | -70 | 4/8 | 20% | +152 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 6 bars | +422 | +388 | +34 | 130 | 41% | -25 | 3/7 | 18% | +391 |

## bbsq_pro
59 of 144 distinct settings make money in both halves.
Current: P&L £+74 (train +67, test +7), 130 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +64 | +57 | +8 | 128 | 21% | -16 | 3/7 | 13% | +56 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 6 bars | +74 | +67 | +7 | 130 | 41% | -10 | 2/7 | 11% | +67 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +44 | +38 | +6 | 111 | 44% | -10 | 4/8 | 11% | +39 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +25 | +20 | +5 | 92 | 42% | -10 | 3/7 | 11% | +21 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +40 | +36 | +5 | 117 | 49% | -20 | 5/8 | 8% | +20 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +19 | +14 | +4 | 143 | 45% | -16 | 5/8 | 12% | +14 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-115 (train -58, test -57), 268 trades, worst month £-90

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +267 | +188 | +79 | 602 | 41% | -37 | 5/8 | 28% | +128 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-5 (train -6, test +1), 370 trades, worst month £-16

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +54 | +40 | +14 | 601 | 41% | -7 | 5/8 | 13% | +40 |
