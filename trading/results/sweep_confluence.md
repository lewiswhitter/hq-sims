# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-30 19:53 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-05-01, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
35 of 1728 settings make money in both halves; 2 of 5 stress-tested top ones survive 2x fees.
Current setting: P&L £-120 (train -120, test +0), 12 trades, worst month £-120

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 5.0R, time 48h, window 2, trend on, zone 20/80 | +779 | +446 | +333 | 179 | 34% | +32 | -95 | 12/24 | 71% | -112 |
| stop 2.0ATR, target 8.0R, time 48h, window 2, trend on, zone 20/80 | +827 | +615 | +212 | 179 | 34% | +34 | -107 | 12/24 | 65% | +585 |
| stop 2.0ATR, target 8.0R, time 120h, window 5, trend on, zone 30/70 | +1162 | +390 | +772 | 541 | 24% | +48 | -400 | 13/24 | 82% | -123 |
| stop 4.0ATR, target 2.0R, time 120h, window 2, trend on, zone 20/80 | +578 | +365 | +214 | 162 | 46% | +24 | -90 | 11/24 | 37% | +478 |
| stop 4.0ATR, target 5.0R, time 120h, window 2, trend off, zone 20/80 | +751 | +352 | +399 | 251 | 40% | +31 | -128 | 12/24 | 78% | -129 |
| stop 4.0ATR, target 5.0R, time 120h, window 2, trend on, zone 20/80 | +542 | +368 | +174 | 156 | 40% | +23 | -90 | 11/24 | 42% | - |
| stop 3.0ATR, target 8.0R, time 24h, window 2, trend on, zone 30/70 | +465 | +326 | +139 | 233 | 42% | +19 | -169 | 15/24 | 59% | - |
| stop 2.0ATR, target 8.0R, time 24h, window 2, trend on, zone 20/80 | +463 | +329 | +134 | 182 | 38% | +19 | -134 | 12/24 | 73% | - |

## pionex_majors (£200 start)
299 of 1728 settings make money in both halves; 7 of 8 stress-tested top ones survive 2x fees.
Current setting: P&L £+530 (train +280, test +249), 118 trades, worst month £-128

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
626 of 1728 settings make money in both halves; 11 of 11 stress-tested top ones survive 2x fees.
Current setting: P&L $+2472 (train +1216, test +1255), 108 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +11888 | +6746 | +5142 | 339 | 27% | +495 | -1138 | 11/24 | 31% | +10198 | 14/7 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +9503 | +5944 | +3559 | 269 | 37% | +396 | -1037 | 14/24 | 23% | +8100 | 10/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7660 | +5140 | +2521 | 259 | 42% | +319 | -1050 | 14/24 | 13% | +6955 | 9/3 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7814 | +4882 | +2932 | 244 | 39% | +326 | -1004 | 14/24 | 16% | +6577 | 9/4 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7367 | +4872 | +2494 | 230 | 45% | +307 | -629 | 16/24 | 13% | +6454 | 7/1 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +7503 | +4136 | +3367 | 354 | 27% | +313 | -1030 | 13/24 | 16% | - | 9/3 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6256 | +4294 | +1962 | 235 | 35% | +261 | -1036 | 15/24 | 19% | - | 7/3 |
| stop 3.0ATR, target 3.0R, time 48h, window 5, trend off, zone 30/70 | +6908 | +3913 | +2996 | 282 | 43% | +288 | -786 | 12/24 | 14% | - | 9/4 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.