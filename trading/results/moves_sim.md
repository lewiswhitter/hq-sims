# Big-move scenario farm (115,200 scenarios, 10 coins, 742 days of 1m data)

**Verdict:** NO RELIABLE EDGE: 30 scenarios passed the pick + confirm periods (~61 by luck; similar scenarios share trades so they pass in clusters), and 0 held up in the newest period.

- Scenarios tested: 115,200; with enough trades in every period: 115,200
- Up with t>=2 in A (oldest half, pick): 3,907
- ...and in B (next quarter, confirm): 30 (luck alone ~61, rough: scenarios share trades)
- ...and in C (newest quarter, final): 0
- Costs: taker 0.045% + 0.02% slippage per market fill, maker 0.015%. 'C 2x' = C with costs doubled.

Where the A+B survivors came from: bar: {1: 0, 15: 0, 3: 0, 30: 8, 5: 0, 60: 22}; mode: {'fade': 0, 'follow': 30}; entry: {'limit': 10, 'market': 20}; vol: {0: 0, 1.5: 0, 2: 0, 3: 6, 5: 24}

## Top 30 A+B survivors and their final (C) result
| scenario | A avg % (t) | B avg % (t) | **C avg %** (t) | C 2x costs | C trades/day | C shorts avg % | C longs avg % |
|---|---|---|---|---|---|---|---|
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.311 (2.4) | +0.311 (2.7) | **-0.257** (-3.9) | -0.387 | 1.7 | -0.324 | -0.164 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.307 (2.4) | +0.307 (2.7) | **-0.259** (-3.9) | -0.389 | 1.7 | -0.325 | -0.168 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.307 (2.4) | +0.305 (2.7) | **-0.259** (-3.9) | -0.389 | 1.7 | -0.324 | -0.168 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.307 (2.4) | +0.305 (2.7) | **-0.259** (-3.9) | -0.389 | 1.7 | -0.324 | -0.168 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.435 (2.3) | +0.327 (2.7) | **-0.269** (-3.9) | -0.399 | 1.6 | -0.354 | -0.157 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.435 (2.3) | +0.325 (2.7) | **-0.268** (-3.8) | -0.398 | 1.6 | -0.353 | -0.157 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.435 (2.3) | +0.325 (2.7) | **-0.268** (-3.8) | -0.398 | 1.6 | -0.353 | -0.157 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.433 (2.3) | +0.326 (2.7) | **-0.267** (-3.8) | -0.397 | 1.6 | -0.353 | -0.152 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.446 (3.1) | +0.178 (2.3) | **+0.062** (1.2) | -0.018 | 2.9 | +0.146 | -0.076 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.493 (2.5) | +0.287 (2.2) | **-0.233** (-3.1) | -0.363 | 1.5 | -0.313 | -0.139 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.496 (2.5) | +0.286 (2.2) | **-0.235** (-3.1) | -0.365 | 1.5 | -0.313 | -0.143 |
| 60m break 288 bars, vol 3x, follow, limit, stop 2 ATR, TP 3R, trail off, hold 12 bars | +0.496 (2.2) | +0.696 (2.5) | **-0.269** (-1.3) | -0.344 | 1.2 | -0.520 | +0.284 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.496 (2.5) | +0.283 (2.2) | **-0.235** (-3.1) | -0.365 | 1.5 | -0.312 | -0.143 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.496 (2.5) | +0.283 (2.2) | **-0.235** (-3.1) | -0.365 | 1.5 | -0.312 | -0.143 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.447 (3.1) | +0.169 (2.2) | **+0.022** (0.5) | -0.058 | 2.9 | +0.091 | -0.091 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.447 (3.1) | +0.169 (2.2) | **+0.022** (0.5) | -0.058 | 2.9 | +0.091 | -0.091 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.511 (2.2) | +0.344 (2.3) | **-0.241** (-2.6) | -0.371 | 1.1 | -0.314 | -0.139 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.511 (2.2) | +0.344 (2.3) | **-0.241** (-2.6) | -0.371 | 1.1 | -0.313 | -0.139 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.511 (2.2) | +0.344 (2.3) | **-0.241** (-2.6) | -0.371 | 1.1 | -0.313 | -0.139 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.559 (3.2) | +0.210 (2.1) | **+0.045** (0.7) | -0.035 | 2.3 | +0.136 | -0.105 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.447 (3.1) | +0.166 (2.1) | **+0.023** (0.5) | -0.057 | 2.9 | +0.091 | -0.090 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.501 (2.1) | +0.349 (2.3) | **-0.240** (-2.6) | -0.370 | 1.1 | -0.315 | -0.133 |
| 60m break 288 bars, vol 3x, follow, limit, stop 3 ATR, TP 2R, trail on, hold 12 bars | +0.449 (2.1) | +0.653 (2.3) | **-0.054** (-0.2) | -0.130 | 1.2 | -0.535 | +1.004 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.565 (3.3) | +0.197 (2.0) | **-0.005** (-0.1) | -0.085 | 2.3 | +0.065 | -0.119 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.565 (3.3) | +0.197 (2.0) | **-0.005** (-0.1) | -0.085 | 2.3 | +0.065 | -0.119 |
| 60m break 24 bars, vol 3x, follow, market, stop 0.5 ATR, TP none, trail on, hold 6 bars | +0.113 (2.0) | +0.120 (2.4) | **+0.006** (0.1) | -0.124 | 3.9 | -0.032 | +0.062 |
| 60m break 24 bars, vol 3x, follow, market, stop 0.5 ATR, TP none, trail on, hold 12 bars | +0.113 (2.0) | +0.120 (2.4) | **+0.006** (0.1) | -0.124 | 3.9 | -0.032 | +0.062 |
| 60m break 24 bars, vol 3x, follow, market, stop 0.5 ATR, TP none, trail on, hold 48 bars | +0.113 (2.0) | +0.120 (2.4) | **+0.006** (0.1) | -0.124 | 3.9 | -0.032 | +0.062 |
| 60m break 24 bars, vol 3x, follow, market, stop 0.5 ATR, TP none, trail on, hold 144 bars | +0.113 (2.0) | +0.120 (2.4) | **+0.006** (0.1) | -0.124 | 3.9 | -0.032 | +0.062 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.565 (3.3) | +0.196 (2.0) | **-0.003** (-0.1) | -0.083 | 2.3 | +0.066 | -0.118 |

## What picking the best-looking (A only) would have done
| scenario | A avg % | C avg % |
|---|---|---|
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.728 | -0.349 |
| 60m break 192 bars, vol 5x, follow, limit, stop 3 ATR, TP none, trail on, hold 144 bars | +1.717 | +0.198 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 48 bars | +1.702 | -0.415 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 12 bars | +1.655 | -0.470 |
| 30m break 192 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.557 | -0.197 |

Per trade % is of the position. At 30% of the account x 10x, account % per trade = 3x that.
