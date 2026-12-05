# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-05 20:51 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-06, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
2 of 1728 settings make money in both halves; 1 of 2 stress-tested top ones survive 2x fees.
Current setting: P&L £-126 (train -126, test +0), 20 trades, worst month £-67

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 120h, window 8, trend off, zone 30/70 | +2808 | +2088 | +720 | 1059 | 20% | +112 | -364 | 14/25 | 56% | +1182 |
| stop 2.5ATR, target 5.0R, time 120h, window 8, trend on, zone 30/70 | +826 | +415 | +412 | 648 | 28% | +33 | -480 | 14/25 | 84% | -153 |

## pionex_majors (£200 start)
245 of 1728 settings make money in both halves; 5 of 5 stress-tested top ones survive 2x fees.
Current setting: P&L £+609 (train +267, test +341), 120 trades, worst month £-134

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1106 | +709 | +397 | 115 | 31% | +46 | -156 | 15/24 | 42% | +795 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +941 | +601 | +340 | 116 | 33% | +39 | -136 | 14/24 | 43% | +639 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +922 | +566 | +356 | 110 | 32% | +38 | -140 | 13/24 | 40% | +634 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +1006 | +564 | +442 | 103 | 38% | +42 | -140 | 16/24 | 40% | +787 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +888 | +547 | +340 | 62 | 45% | +39 | -77 | 13/23 | 42% | +743 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +813 | +544 | +269 | 223 | 38% | +33 | -154 | 14/25 | 58% | - |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +932 | +516 | +415 | 114 | 22% | +39 | -156 | 11/24 | 40% | - |
| stop 1.5ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +1082 | +511 | +570 | 108 | 28% | +45 | -160 | 12/24 | 50% | - |

## funded ($10000 start)
526 of 1728 settings make money in both halves; 11 of 12 stress-tested top ones survive 2x fees.
Current setting: P&L $+2658 (train +751, test +1907), 109 trades, worst month $-579, 2 passes / 0 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +11482 | +5693 | +5788 | 337 | 26% | +459 | -911 | 12/25 | 34% | +11242 | 14/7 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +10021 | +5570 | +4451 | 271 | 37% | +401 | -1037 | 14/25 | 22% | +8062 | 10/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +8250 | +4781 | +3469 | 259 | 43% | +330 | -982 | 16/25 | 13% | +6891 | 8/2 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7551 | +4272 | +3279 | 230 | 45% | +302 | -623 | 16/25 | 13% | +6762 | 8/2 |
| stop 1.0ATR, target 8.0R, time 120h, window 5, trend off, zone 30/70 | +14128 | +4254 | +9874 | 388 | 18% | +565 | -1741 | 13/25 | 28% | +7550 | 14/8 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7940 | +4080 | +3860 | 245 | 38% | +318 | -1004 | 14/25 | 18% | - | 9/4 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +8227 | +4080 | +4147 | 348 | 27% | +329 | -1030 | 14/25 | 17% | - | 9/3 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6285 | +3957 | +2329 | 217 | 37% | +251 | -832 | 16/25 | 11% | - | 6/2 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.