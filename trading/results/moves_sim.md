# Big-move scenario farm (115,200 scenarios, 10 coins, 735 days of 1m data)

**Verdict:** NO RELIABLE EDGE: 39 scenarios passed the pick + confirm periods (~61 by luck; similar scenarios share trades so they pass in clusters), and 0 held up in the newest period.

- Scenarios tested: 115,200; with enough trades in every period: 115,200
- Up with t>=2 in A (oldest half, pick): 3,982
- ...and in B (next quarter, confirm): 39 (luck alone ~61, rough: scenarios share trades)
- ...and in C (newest quarter, final): 0
- Costs: taker 0.045% + 0.02% slippage per market fill, maker 0.015%. 'C 2x' = C with costs doubled.

Where the A+B survivors came from: bar: {1: 0, 15: 0, 3: 0, 30: 10, 5: 0, 60: 29}; mode: {'fade': 0, 'follow': 39}; entry: {'limit': 10, 'market': 29}; vol: {0: 1, 1.5: 1, 2: 0, 3: 11, 5: 26}

## Top 30 A+B survivors and their final (C) result
| scenario | A avg % (t) | B avg % (t) | **C avg %** (t) | C 2x costs | C trades/day | C shorts avg % | C longs avg % |
|---|---|---|---|---|---|---|---|
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.313 (2.5) | +0.307 (2.7) | **-0.247** (-3.7) | -0.377 | 1.7 | -0.311 | -0.164 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.310 (2.4) | +0.303 (2.7) | **-0.249** (-3.7) | -0.379 | 1.7 | -0.312 | -0.168 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.310 (2.4) | +0.301 (2.6) | **-0.249** (-3.7) | -0.379 | 1.7 | -0.311 | -0.168 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.310 (2.4) | +0.301 (2.6) | **-0.249** (-3.7) | -0.379 | 1.7 | -0.311 | -0.168 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.438 (2.3) | +0.322 (2.7) | **-0.258** (-3.6) | -0.388 | 1.6 | -0.342 | -0.157 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.438 (2.3) | +0.320 (2.7) | **-0.258** (-3.6) | -0.388 | 1.6 | -0.341 | -0.157 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.438 (2.3) | +0.320 (2.7) | **-0.258** (-3.6) | -0.388 | 1.6 | -0.341 | -0.157 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.436 (2.3) | +0.321 (2.7) | **-0.256** (-3.6) | -0.386 | 1.6 | -0.342 | -0.152 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.448 (3.1) | +0.178 (2.2) | **-0.039** (-0.9) | -0.119 | 2.8 | -0.029 | -0.055 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.496 (2.5) | +0.282 (2.2) | **-0.220** (-2.8) | -0.350 | 1.4 | -0.295 | -0.139 |
| 30m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.891 (3.7) | +0.168 (2.2) | **-0.108** (-2.2) | -0.238 | 2.5 | -0.164 | -0.029 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.511 (2.2) | +0.344 (2.3) | **-0.246** (-2.6) | -0.376 | 1.1 | -0.330 | -0.139 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.511 (2.2) | +0.344 (2.3) | **-0.245** (-2.6) | -0.375 | 1.1 | -0.329 | -0.139 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.511 (2.2) | +0.344 (2.3) | **-0.245** (-2.6) | -0.375 | 1.1 | -0.329 | -0.139 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.499 (2.5) | +0.281 (2.2) | **-0.222** (-2.9) | -0.352 | 1.4 | -0.296 | -0.143 |
| 60m break 48 bars, vol 3x, follow, market, stop 0.5 ATR, TP none, trail on, hold 6 bars | +0.139 (2.1) | +0.126 (2.2) | **-0.034** (-0.8) | -0.164 | 3.3 | -0.121 | +0.077 |
| 60m break 48 bars, vol 3x, follow, market, stop 0.5 ATR, TP none, trail on, hold 12 bars | +0.139 (2.1) | +0.126 (2.2) | **-0.034** (-0.8) | -0.164 | 3.3 | -0.121 | +0.077 |
| 60m break 48 bars, vol 3x, follow, market, stop 0.5 ATR, TP none, trail on, hold 48 bars | +0.139 (2.1) | +0.126 (2.2) | **-0.034** (-0.8) | -0.164 | 3.3 | -0.121 | +0.077 |
| 60m break 48 bars, vol 3x, follow, market, stop 0.5 ATR, TP none, trail on, hold 144 bars | +0.139 (2.1) | +0.126 (2.2) | **-0.034** (-0.8) | -0.164 | 3.3 | -0.121 | +0.077 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.499 (2.5) | +0.278 (2.1) | **-0.221** (-2.9) | -0.351 | 1.4 | -0.295 | -0.143 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.499 (2.5) | +0.278 (2.1) | **-0.221** (-2.9) | -0.351 | 1.4 | -0.295 | -0.143 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.501 (2.1) | +0.349 (2.3) | **-0.244** (-2.6) | -0.374 | 1.1 | -0.331 | -0.133 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.449 (3.1) | +0.168 (2.1) | **-0.052** (-1.2) | -0.132 | 2.8 | -0.040 | -0.069 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.449 (3.1) | +0.168 (2.1) | **-0.052** (-1.2) | -0.132 | 2.8 | -0.040 | -0.069 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.562 (3.2) | +0.212 (2.1) | **-0.087** (-1.7) | -0.167 | 2.2 | -0.094 | -0.077 |
| 60m break 288 bars, vol off, follow, limit, stop 3 ATR, TP 3R, trail on, hold 144 bars | +0.385 (2.1) | +0.494 (2.1) | **-0.192** (-0.8) | -0.270 | 1.9 | -0.890 | +0.673 |
| 60m break 288 bars, vol 3x, follow, limit, stop 2 ATR, TP 3R, trail off, hold 12 bars | +0.496 (2.2) | +0.589 (2.1) | **-0.099** (-0.5) | -0.175 | 1.2 | -0.278 | +0.284 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1.5 ATR, TP none, trail on, hold 6 bars | +0.507 (2.9) | +0.223 (2.1) | **-0.202** (-3.3) | -0.282 | 2.2 | -0.230 | -0.159 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.450 (3.1) | +0.165 (2.1) | **-0.051** (-1.2) | -0.131 | 2.8 | -0.040 | -0.068 |
| 60m break 288 bars, vol 3x, follow, limit, stop 2 ATR, TP 3R, trail off, hold 6 bars | +0.357 (2.1) | +0.442 (2.1) | **-0.400** (-2.5) | -0.478 | 1.2 | -0.542 | -0.096 |

## What picking the best-looking (A only) would have done
| scenario | A avg % | C avg % |
|---|---|---|
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.728 | -0.404 |
| 60m break 192 bars, vol 5x, follow, limit, stop 3 ATR, TP none, trail on, hold 144 bars | +1.717 | +0.194 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 48 bars | +1.702 | -0.474 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 12 bars | +1.655 | -0.550 |
| 30m break 192 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.557 | -0.223 |

Per trade % is of the position. At 30% of the account x 10x, account % per trade = 3x that.
