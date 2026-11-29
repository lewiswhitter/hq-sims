# Big-move scenario farm (115,200 scenarios, 10 coins, 758 days of 1m data)

**Verdict:** NO RELIABLE EDGE: 93 scenarios passed the pick + confirm periods (~61 by luck; similar scenarios share trades so they pass in clusters), and 0 held up in the newest period.

- Scenarios tested: 115,200; with enough trades in every period: 115,200
- Up with t>=2 in A (oldest half, pick): 4,052
- ...and in B (next quarter, confirm): 93 (luck alone ~61, rough: scenarios share trades)
- ...and in C (newest quarter, final): 0
- Costs: taker 0.045% + 0.02% slippage per market fill, maker 0.015%. 'C 2x' = C with costs doubled.

Where the A+B survivors came from: bar: {1: 0, 15: 19, 3: 0, 30: 66, 5: 0, 60: 8}; mode: {'fade': 0, 'follow': 93}; entry: {'limit': 34, 'market': 59}; vol: {0: 0, 1.5: 0, 2: 0, 3: 0, 5: 93}

## Top 30 A+B survivors and their final (C) result
| scenario | A avg % (t) | B avg % (t) | **C avg %** (t) | C 2x costs | C trades/day | C shorts avg % | C longs avg % |
|---|---|---|---|---|---|---|---|
| 30m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.669 (3.7) | +0.190 (3.2) | **-0.108** (-3.0) | -0.238 | 3.5 | -0.134 | -0.068 |
| 30m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.658 (3.7) | +0.183 (3.1) | **-0.110** (-3.0) | -0.240 | 3.5 | -0.135 | -0.073 |
| 30m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.658 (3.7) | +0.183 (3.1) | **-0.110** (-3.0) | -0.240 | 3.5 | -0.135 | -0.073 |
| 30m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.658 (3.7) | +0.183 (3.1) | **-0.110** (-3.0) | -0.240 | 3.5 | -0.135 | -0.072 |
| 30m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.620 (3.6) | +0.168 (2.9) | **-0.105** (-3.0) | -0.235 | 3.7 | -0.130 | -0.068 |
| 30m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.698 (3.6) | +0.192 (2.9) | **-0.100** (-2.5) | -0.230 | 3.2 | -0.149 | -0.028 |
| 30m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.687 (3.6) | +0.185 (2.8) | **-0.103** (-2.5) | -0.233 | 3.2 | -0.150 | -0.033 |
| 30m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.687 (3.6) | +0.185 (2.8) | **-0.103** (-2.5) | -0.233 | 3.2 | -0.150 | -0.033 |
| 30m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.687 (3.6) | +0.185 (2.8) | **-0.103** (-2.5) | -0.233 | 3.2 | -0.150 | -0.032 |
| 30m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.609 (3.6) | +0.161 (2.8) | **-0.109** (-3.0) | -0.239 | 3.7 | -0.132 | -0.074 |
| 30m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.609 (3.6) | +0.161 (2.8) | **-0.109** (-3.0) | -0.239 | 3.7 | -0.132 | -0.074 |
| 30m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.609 (3.6) | +0.160 (2.8) | **-0.107** (-3.0) | -0.237 | 3.7 | -0.130 | -0.072 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.393 (2.8) | +0.229 (2.8) | **-0.048** (-1.1) | -0.128 | 2.8 | -0.019 | -0.094 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.388 (2.8) | +0.224 (2.7) | **-0.055** (-1.3) | -0.135 | 2.8 | -0.024 | -0.105 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.388 (2.8) | +0.224 (2.7) | **-0.055** (-1.3) | -0.135 | 2.8 | -0.024 | -0.105 |
| 30m break 12 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.357 (2.9) | +0.192 (2.7) | **-0.045** (-1.1) | -0.125 | 3.2 | +0.006 | -0.127 |
| 30m break 24 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.387 (3.0) | +0.201 (2.7) | **-0.052** (-1.3) | -0.132 | 3.1 | -0.010 | -0.120 |
| 30m break 24 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.383 (2.9) | +0.202 (2.7) | **-0.058** (-1.5) | -0.138 | 3.1 | -0.014 | -0.131 |
| 30m break 24 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.383 (2.9) | +0.202 (2.7) | **-0.058** (-1.5) | -0.138 | 3.1 | -0.014 | -0.131 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.389 (2.8) | +0.221 (2.7) | **-0.055** (-1.3) | -0.135 | 2.8 | -0.024 | -0.104 |
| 30m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.804 (3.5) | +0.210 (2.7) | **-0.116** (-2.4) | -0.246 | 2.5 | -0.174 | -0.030 |
| 30m break 12 bars, vol 5x, follow, market, stop 1.5 ATR, TP none, trail on, hold 6 bars | +0.564 (3.3) | +0.168 (2.6) | **-0.157** (-3.8) | -0.287 | 3.7 | -0.204 | -0.085 |
| 30m break 12 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.358 (2.9) | +0.189 (2.6) | **-0.051** (-1.3) | -0.131 | 3.2 | +0.002 | -0.137 |
| 30m break 12 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.358 (2.9) | +0.189 (2.6) | **-0.051** (-1.3) | -0.131 | 3.2 | +0.002 | -0.137 |
| 30m break 24 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.384 (2.9) | +0.197 (2.6) | **-0.058** (-1.5) | -0.138 | 3.1 | -0.014 | -0.130 |
| 30m break 48 bars, vol 5x, follow, market, stop 1.5 ATR, TP none, trail on, hold 6 bars | +0.637 (3.4) | +0.188 (2.6) | **-0.161** (-3.5) | -0.291 | 3.2 | -0.241 | -0.041 |
| 30m break 24 bars, vol 5x, follow, market, stop 1.5 ATR, TP none, trail on, hold 6 bars | +0.611 (3.4) | +0.173 (2.6) | **-0.167** (-4.0) | -0.297 | 3.5 | -0.223 | -0.083 |
| 30m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.790 (3.4) | +0.206 (2.6) | **-0.118** (-2.4) | -0.248 | 2.5 | -0.175 | -0.033 |
| 30m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.790 (3.4) | +0.206 (2.6) | **-0.118** (-2.4) | -0.248 | 2.5 | -0.175 | -0.033 |
| 30m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.790 (3.4) | +0.205 (2.6) | **-0.117** (-2.4) | -0.247 | 2.5 | -0.175 | -0.032 |

## What picking the best-looking (A only) would have done
| scenario | A avg % | C avg % |
|---|---|---|
| 60m break 96 bars, vol 5x, follow, limit, stop 3 ATR, TP 3R, trail off, hold 144 bars | +1.760 | +0.198 |
| 60m break 192 bars, vol 5x, follow, limit, stop 3 ATR, TP none, trail on, hold 144 bars | +1.709 | +0.215 |
| 60m break 96 bars, vol 5x, follow, limit, stop 3 ATR, TP none, trail on, hold 144 bars | +1.701 | +0.363 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.658 | -0.399 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 48 bars | +1.625 | -0.464 |

Per trade % is of the position. At 30% of the account x 10x, account % per trade = 3x that.
