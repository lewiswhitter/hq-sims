# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-31 20:08 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-05-02, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
35 of 1728 settings make money in both halves; 2 of 5 stress-tested top ones survive 2x fees.
Current setting: P&L £-120 (train -120, test +0), 12 trades, worst month £-120

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 5.0R, time 48h, window 2, trend on, zone 20/80 | +759 | +446 | +313 | 180 | 33% | +32 | -95 | 12/24 | 71% | -112 |
| stop 2.0ATR, target 8.0R, time 48h, window 2, trend on, zone 20/80 | +807 | +615 | +192 | 180 | 33% | +34 | -107 | 12/24 | 65% | +565 |
| stop 2.0ATR, target 8.0R, time 120h, window 5, trend on, zone 30/70 | +1102 | +383 | +719 | 544 | 24% | +46 | -400 | 13/24 | 82% | -123 |
| stop 4.0ATR, target 2.0R, time 120h, window 2, trend on, zone 20/80 | +578 | +365 | +214 | 162 | 46% | +24 | -90 | 11/24 | 37% | +478 |
| stop 4.0ATR, target 5.0R, time 120h, window 2, trend off, zone 20/80 | +731 | +352 | +379 | 252 | 40% | +30 | -128 | 12/24 | 78% | -129 |
| stop 4.0ATR, target 5.0R, time 120h, window 2, trend on, zone 20/80 | +542 | +368 | +174 | 156 | 40% | +23 | -90 | 11/24 | 42% | - |
| stop 3.0ATR, target 8.0R, time 24h, window 2, trend on, zone 30/70 | +465 | +326 | +139 | 233 | 42% | +19 | -169 | 15/24 | 59% | - |
| stop 2.0ATR, target 8.0R, time 24h, window 2, trend on, zone 20/80 | +463 | +329 | +134 | 182 | 38% | +19 | -134 | 12/24 | 73% | - |

## pionex_majors (£200 start)
302 of 1728 settings make money in both halves; 7 of 8 stress-tested top ones survive 2x fees.
Current setting: P&L £+584 (train +280, test +303), 119 trades, worst month £-128

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1047 | +681 | +366 | 113 | 30% | +44 | -156 | 15/24 | 34% | +742 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +897 | +590 | +307 | 102 | 36% | +37 | -140 | 16/24 | 41% | +686 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +876 | +575 | +300 | 61 | 44% | +38 | -80 | 13/23 | 32% | +728 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +875 | +565 | +309 | 114 | 32% | +36 | -138 | 14/24 | 40% | +582 |
| stop 2.0ATR, target 8.0R, time 120h, window 2, trend on, zone 30/70 | +1035 | +521 | +515 | 60 | 38% | +45 | -100 | 11/23 | 42% | +861 |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +856 | +520 | +335 | 104 | 36% | +36 | -139 | 15/24 | 47% | - |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +802 | +467 | +336 | 109 | 30% | +33 | -140 | 13/24 | 37% | - |
| stop 2.0ATR, target 4.0R, time 48h, window 2, trend on, zone 30/70 | +743 | +463 | +280 | 64 | 42% | +32 | -73 | 13/23 | 41% | - |

## funded ($10000 start)
630 of 1728 settings make money in both halves; 11 of 11 stress-tested top ones survive 2x fees.
Current setting: P&L $+2743 (train +1216, test +1526), 109 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +11791 | +6648 | +5142 | 340 | 26% | +491 | -1236 | 11/24 | 31% | +10104 | 14/7 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +9405 | +6004 | +3401 | 270 | 37% | +392 | -1037 | 14/24 | 23% | +8004 | 10/3 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7775 | +4932 | +2843 | 245 | 38% | +324 | -1004 | 14/24 | 16% | +6481 | 9/5 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7219 | +4713 | +2506 | 231 | 45% | +301 | -629 | 16/24 | 13% | +6308 | 7/1 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7463 | +5190 | +2273 | 261 | 42% | +311 | -1050 | 14/24 | 13% | +6761 | 9/3 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +7406 | +4038 | +3367 | 355 | 26% | +309 | -1030 | 13/24 | 16% | - | 9/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 20/80 | +5958 | +3945 | +2014 | 227 | 42% | +248 | -830 | 15/24 | 12% | - | 5/0 |
| stop 3.0ATR, target 3.0R, time 48h, window 5, trend off, zone 30/70 | +6711 | +3814 | +2897 | 283 | 42% | +280 | -786 | 12/24 | 14% | - | 9/4 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.