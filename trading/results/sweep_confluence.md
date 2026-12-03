# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-03 07:58 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-03, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
1 of 1728 settings make money in both halves; 0 of 1 stress-tested top ones survive 2x fees.
Current setting: P&L £-105 (train -105, test +0), 9 trades, worst month £-105

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 5.0R, time 120h, window 8, trend on, zone 30/70 | +730 | +459 | +271 | 645 | 28% | +29 | -480 | 13/25 | 84% | -151 |

## pionex_majors (£200 start)
244 of 1728 settings make money in both halves; 5 of 6 stress-tested top ones survive 2x fees.
Current setting: P&L £+609 (train +287, test +321), 120 trades, worst month £-134

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1106 | +729 | +377 | 115 | 31% | +46 | -156 | 15/24 | 42% | +795 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +941 | +621 | +320 | 116 | 33% | +39 | -136 | 14/24 | 43% | +639 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +922 | +586 | +336 | 110 | 32% | +38 | -140 | 13/24 | 40% | +634 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +1006 | +584 | +422 | 103 | 38% | +42 | -140 | 16/24 | 40% | +787 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +888 | +547 | +340 | 62 | 45% | +39 | -77 | 13/23 | 42% | +743 |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +932 | +536 | +395 | 114 | 22% | +39 | -156 | 11/24 | 40% | - |
| stop 1.5ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +1082 | +531 | +550 | 108 | 28% | +45 | -160 | 12/24 | 50% | - |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +920 | +523 | +397 | 106 | 37% | +38 | -136 | 15/24 | 51% | - |

## funded ($10000 start)
519 of 1728 settings make money in both halves; 13 of 13 stress-tested top ones survive 2x fees.
Current setting: P&L $+2658 (train +751, test +1907), 109 trades, worst month $-579, 2 passes / 0 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +12129 | +6002 | +6127 | 337 | 27% | +485 | -979 | 12/25 | 33% | +10346 | 14/7 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +8132 | +4603 | +3530 | 260 | 43% | +325 | -982 | 16/25 | 12% | +6674 | 8/2 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +9210 | +4583 | +4627 | 275 | 36% | +368 | -1037 | 13/25 | 28% | +7726 | 10/4 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6285 | +4080 | +2206 | 217 | 37% | +251 | -832 | 16/25 | 11% | +5281 | 6/2 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6668 | +4027 | +2641 | 237 | 35% | +267 | -1037 | 15/25 | 19% | +5518 | 7/3 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +8369 | +3972 | +4397 | 348 | 27% | +335 | -979 | 14/25 | 18% | - | 8/2 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7268 | +3913 | +3355 | 233 | 45% | +291 | -672 | 16/25 | 14% | - | 7/2 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7911 | +3896 | +4015 | 247 | 38% | +316 | -1004 | 14/25 | 18% | - | 9/4 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.