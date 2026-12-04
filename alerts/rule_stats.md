# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-04 21:36 UTC. Labeled coins: 300 (176 dead/pulled, 124 still alive). Base dead rate 58.7%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 279 | 62% | 107 (38%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 62% of 284 | -59% |
| 3 | 99 | 56% | 44 (44%) | 60% of 201 | -3% |
| 5 | 213 | 75% | 54 (25%) | 20% of 87 | +16% |
| 6 | 36 | 19% | 29 (81%) | 64% of 258 | -39% |
| 7 | 202 | 60% | 80 (40%) | 62% of 76 | +2% |
| 8 | 236 | 71% | 69 (29%) | 14% of 64 | +12% |
| 9 | 115 | 51% | 56 (49%) | 63% of 185 | -7% |
| 10 | 183 | 77% | 43 (23%) | 31% of 117 | +18% |
| 11 | 300 | 59% | 124 (41%) | n/a | +0% |
| 12 | 300 | 59% | 124 (41%) | n/a | +0% |
| 13 | 300 | 59% | 124 (41%) | n/a | +0% |
| 14 | 300 | 59% | 124 (41%) | n/a | +0% |
| 15 | 300 | 59% | 124 (41%) | n/a | +0% |
| 16 | 48 | 46% | 26 (54%) | 61% of 252 | -13% |
| 18 | 300 | 59% | 124 (41%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 56% vs base 59%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 19% vs base 59%, n=36)
- check #7: lower weight: flagged coins die no more often than average (precision 60% vs base 59%, n=202)
- check #9: lower weight: flagged coins die no more often than average (precision 51% vs base 59%, n=115)
- check #16: lower weight: flagged coins die no more often than average (precision 46% vs base 59%, n=48)
