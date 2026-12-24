# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-24 06:32 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-24, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
26 of 1728 settings make money in both halves; 0 of 5 stress-tested top ones survive 2x fees.
Current setting: P&L £-126 (train -126, test +0), 16 trades, worst month £-126

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +958 | +636 | +323 | 373 | 33% | +40 | -257 | 12/24 | 78% | -105 |
| stop 2.0ATR, target 5.0R, time 48h, window 3, trend off, zone 30/70 | +1150 | +578 | +573 | 610 | 33% | +48 | -332 | 13/24 | 77% | -105 |
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 20/80 | +878 | +632 | +246 | 327 | 25% | +37 | -396 | 12/24 | 69% | -101 |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend off, zone 30/70 | +972 | +728 | +244 | 608 | 32% | +40 | -332 | 12/24 | 68% | -118 |
| stop 2.5ATR, target 8.0R, time 48h, window 3, trend off, zone 30/70 | +835 | +484 | +351 | 578 | 36% | +35 | -356 | 12/24 | 74% | -100 |
| stop 2.0ATR, target 5.0R, time 48h, window 3, trend on, zone 20/80 | +646 | +392 | +254 | 305 | 32% | +27 | -160 | 13/24 | 70% | - |
| stop 4.0ATR, target 2.0R, time 120h, window 2, trend on, zone 20/80 | +538 | +351 | +188 | 163 | 45% | +22 | -90 | 11/24 | 39% | - |
| stop 4.0ATR, target 5.0R, time 120h, window 2, trend on, zone 20/80 | +502 | +354 | +148 | 157 | 39% | +21 | -90 | 11/24 | 46% | - |

## pionex_majors (£200 start)
368 of 1728 settings make money in both halves; 7 of 8 stress-tested top ones survive 2x fees.
Current setting: P&L £+598 (train +348, test +249), 119 trades, worst month £-134

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1145 | +779 | +366 | 114 | 31% | +48 | -156 | 15/24 | 29% | +826 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +1178 | +867 | +311 | 243 | 40% | +49 | -168 | 15/24 | 69% | -105 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +970 | +660 | +309 | 115 | 32% | +40 | -140 | 14/24 | 33% | +670 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +970 | +662 | +307 | 103 | 37% | +40 | -140 | 16/24 | 35% | +752 |
| stop 1.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1009 | +613 | +396 | 121 | 24% | +42 | -158 | 12/24 | 37% | +595 |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +917 | +581 | +335 | 105 | 36% | +38 | -140 | 15/24 | 40% | - |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +876 | +575 | +300 | 61 | 44% | +38 | -80 | 13/23 | 32% | - |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +956 | +560 | +395 | 114 | 21% | +40 | -160 | 11/24 | 33% | - |

## funded ($10000 start)
679 of 1728 settings make money in both halves; 13 of 13 stress-tested top ones survive 2x fees.
Current setting: P&L $+2883 (train +1628, test +1255), 109 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +11744 | +6462 | +5283 | 338 | 27% | +489 | -1074 | 11/24 | 30% | +10020 | 14/7 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +9908 | +6242 | +3666 | 268 | 37% | +413 | -1037 | 14/24 | 22% | +8368 | 10/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7821 | +5309 | +2512 | 258 | 43% | +326 | -1050 | 14/24 | 13% | +7101 | 9/3 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7913 | +4899 | +3014 | 243 | 38% | +330 | -1004 | 14/24 | 17% | +6597 | 9/4 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7440 | +4844 | +2596 | 230 | 45% | +310 | -635 | 16/24 | 12% | +6521 | 7/1 |
| stop 1.0ATR, target 8.0R, time 120h, window 5, trend off, zone 30/70 | +13338 | +4315 | +9024 | 390 | 18% | +556 | -1741 | 13/24 | 27% | - | 14/9 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +7721 | +4308 | +3413 | 352 | 27% | +322 | -1030 | 13/24 | 17% | - | 10/4 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend off, zone 30/70 | +8474 | +4178 | +4296 | 173 | 32% | +353 | -789 | 13/24 | 26% | - | 8/3 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.