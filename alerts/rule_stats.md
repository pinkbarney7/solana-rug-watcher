# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-06 01:14 UTC. Labeled coins: 305 (180 dead/pulled, 125 still alive). Base dead rate 59.0%. Forward 24h samples so far: 210.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 284 | 62% | 108 (38%) | 16% of 19 | +3% |
| 2 | 17 | 0% | 17 (100%) | 62% of 288 | -59% |
| 3 | 100 | 55% | 45 (45%) | 61% of 205 | -4% |
| 5 | 215 | 76% | 52 (24%) | 19% of 90 | +17% |
| 6 | 36 | 19% | 29 (81%) | 64% of 263 | -40% |
| 7 | 206 | 61% | 81 (39%) | 63% of 76 | +2% |
| 8 | 238 | 71% | 68 (29%) | 15% of 67 | +12% |
| 9 | 117 | 52% | 56 (48%) | 63% of 188 | -7% |
| 10 | 187 | 76% | 45 (24%) | 32% of 118 | +17% |
| 11 | 305 | 59% | 125 (41%) | n/a | +0% |
| 12 | 305 | 59% | 125 (41%) | n/a | +0% |
| 13 | 305 | 59% | 125 (41%) | n/a | +0% |
| 14 | 305 | 59% | 125 (41%) | n/a | +0% |
| 15 | 305 | 59% | 125 (41%) | n/a | +0% |
| 16 | 49 | 47% | 26 (53%) | 61% of 256 | -12% |
| 18 | 305 | 59% | 125 (41%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 55% vs base 59%, n=100)
- check #6: lower weight: flagged coins die no more often than average (precision 19% vs base 59%, n=36)
- check #7: lower weight: flagged coins die no more often than average (precision 61% vs base 59%, n=206)
- check #9: lower weight: flagged coins die no more often than average (precision 52% vs base 59%, n=117)
- check #16: lower weight: flagged coins die no more often than average (precision 47% vs base 59%, n=49)
