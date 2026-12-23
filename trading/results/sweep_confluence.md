# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-23 14:11 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-24, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
30 of 1728 settings make money in both halves; 2 of 6 stress-tested top ones survive 2x fees.
Current setting: P&L £-119 (train -119, test +0), 28 trades, worst month £-98

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 5.0R, time 48h, window 2, trend on, zone 30/70 | +1020 | +647 | +373 | 230 | 34% | +43 | -156 | 12/24 | 77% | -101 |
| stop 2.0ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +985 | +682 | +303 | 374 | 33% | +41 | -257 | 12/24 | 75% | +517 |
| stop 2.0ATR, target 5.0R, time 48h, window 3, trend off, zone 30/70 | +1150 | +578 | +573 | 610 | 33% | +48 | -332 | 13/24 | 77% | -105 |
| stop 2.0ATR, target 8.0R, time 48h, window 2, trend on, zone 30/70 | +1121 | +847 | +274 | 230 | 34% | +47 | -180 | 14/24 | 70% | -101 |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend off, zone 30/70 | +972 | +728 | +244 | 608 | 32% | +40 | -332 | 12/24 | 68% | -118 |
| stop 2.5ATR, target 8.0R, time 48h, window 3, trend off, zone 30/70 | +835 | +484 | +351 | 578 | 36% | +35 | -356 | 12/24 | 74% | - |
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 20/80 | +946 | +720 | +226 | 328 | 26% | +39 | -396 | 12/24 | 66% | - |
| stop 2.0ATR, target 5.0R, time 48h, window 3, trend on, zone 20/80 | +681 | +447 | +234 | 306 | 32% | +28 | -160 | 13/24 | 68% | - |

## pionex_majors (£200 start)
368 of 1728 settings make money in both halves; 9 of 10 stress-tested top ones survive 2x fees.
Current setting: P&L £+598 (train +368, test +229), 119 trades, worst month £-134

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1145 | +799 | +346 | 114 | 31% | +48 | -156 | 15/24 | 29% | +826 |
| stop 1.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1009 | +633 | +376 | 121 | 24% | +42 | -158 | 12/24 | 37% | +595 |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +917 | +601 | +315 | 105 | 36% | +38 | -140 | 15/24 | 40% | +686 |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +956 | +580 | +375 | 114 | 21% | +40 | -160 | 11/24 | 33% | +548 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +970 | +680 | +289 | 115 | 32% | +40 | -140 | 14/24 | 33% | +670 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +876 | +575 | +300 | 61 | 44% | +38 | -80 | 13/23 | 32% | - |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +891 | +575 | +316 | 110 | 31% | +37 | -140 | 13/24 | 34% | - |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +970 | +682 | +287 | 103 | 37% | +40 | -140 | 16/24 | 35% | - |

## funded ($10000 start)
679 of 1728 settings make money in both halves; 15 of 15 stress-tested top ones survive 2x fees.
Current setting: P&L $+2883 (train +1822, test +1062), 109 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +11744 | +6462 | +5283 | 338 | 27% | +489 | -1074 | 11/24 | 30% | +10020 | 14/7 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +9841 | +6242 | +3598 | 267 | 37% | +410 | -1037 | 14/24 | 22% | +8303 | 10/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7821 | +5309 | +2512 | 258 | 43% | +326 | -1050 | 14/24 | 13% | +7101 | 9/3 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7851 | +4899 | +2952 | 242 | 38% | +327 | -1004 | 14/24 | 17% | +6530 | 9/4 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7375 | +4844 | +2531 | 229 | 45% | +307 | -635 | 16/24 | 12% | +6452 | 7/1 |
| stop 1.0ATR, target 8.0R, time 120h, window 5, trend off, zone 30/70 | +13338 | +4315 | +9024 | 390 | 18% | +556 | -1741 | 13/24 | 27% | - | 14/9 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +7721 | +4308 | +3413 | 352 | 27% | +322 | -1030 | 13/24 | 17% | - | 10/4 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend off, zone 30/70 | +8474 | +4178 | +4296 | 173 | 32% | +353 | -789 | 13/24 | 26% | - | 8/3 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.