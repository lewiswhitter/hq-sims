# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-11-30 08:50 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-01, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
0 of 1728 settings make money in both halves; 0 of 0 stress-tested top ones survive 2x fees.
Current setting: P&L £-126 (train -126, test +0), 20 trades, worst month £-67

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | | |

## pionex_majors (£200 start)
246 of 1728 settings make money in both halves; 5 of 6 stress-tested top ones survive 2x fees.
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
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +853 | +589 | +264 | 221 | 38% | +36 | -154 | 14/24 | 58% | -102 |

## funded ($10000 start)
536 of 1728 settings make money in both halves; 13 of 13 stress-tested top ones survive 2x fees.
Current setting: P&L $+2658 (train +751, test +1907), 109 trades, worst month $-579, 2 passes / 0 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +12227 | +6099 | +6128 | 336 | 27% | +509 | -979 | 12/24 | 33% | +10441 | 14/7 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +9309 | +4781 | +4528 | 274 | 36% | +388 | -1037 | 13/24 | 28% | +7823 | 10/4 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +8330 | +4702 | +3628 | 258 | 43% | +347 | -982 | 16/24 | 12% | +6868 | 8/2 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6767 | +4225 | +2543 | 236 | 35% | +282 | -1037 | 15/24 | 19% | +5615 | 7/3 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6483 | +4178 | +2305 | 215 | 38% | +270 | -832 | 16/24 | 11% | +5474 | 6/2 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +8467 | +4069 | +4398 | 347 | 27% | +353 | -979 | 14/24 | 18% | - | 8/2 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend off, zone 30/70 | +8420 | +4013 | +4407 | 174 | 32% | +351 | -780 | 13/24 | 24% | - | 9/3 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +8108 | +3994 | +4114 | 245 | 38% | +338 | -1004 | 14/24 | 18% | - | 9/4 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.