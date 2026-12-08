# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-08 05:01 UTC. Labeled coins: 327 (195 dead/pulled, 132 still alive). Base dead rate 59.6%. Forward 24h samples so far: 213.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 304 | 63% | 113 (37%) | 14% of 21 | +3% |
| 2 | 17 | 0% | 17 (100%) | 63% of 310 | -60% |
| 3 | 109 | 55% | 49 (45%) | 62% of 218 | -5% |
| 5 | 234 | 76% | 56 (24%) | 18% of 93 | +16% |
| 6 | 41 | 20% | 33 (80%) | 65% of 280 | -40% |
| 7 | 222 | 61% | 87 (39%) | 65% of 82 | +1% |
| 8 | 260 | 71% | 75 (29%) | 15% of 67 | +12% |
| 9 | 130 | 53% | 61 (47%) | 64% of 197 | -7% |
| 10 | 199 | 76% | 47 (24%) | 34% of 128 | +17% |
| 11 | 327 | 60% | 132 (40%) | n/a | +0% |
| 12 | 327 | 60% | 132 (40%) | n/a | +0% |
| 13 | 327 | 60% | 132 (40%) | n/a | +0% |
| 14 | 327 | 60% | 132 (40%) | n/a | +0% |
| 15 | 327 | 60% | 132 (40%) | n/a | +0% |
| 16 | 49 | 49% | 25 (51%) | 62% of 278 | -11% |
| 18 | 327 | 60% | 132 (40%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 55% vs base 60%, n=109)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 60%, n=41)
- check #7: lower weight: flagged coins die no more often than average (precision 61% vs base 60%, n=222)
- check #9: lower weight: flagged coins die no more often than average (precision 53% vs base 60%, n=130)
- check #16: lower weight: flagged coins die no more often than average (precision 49% vs base 60%, n=49)
