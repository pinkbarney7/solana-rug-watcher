# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-04 18:17 UTC. Labeled coins: 300 (174 dead/pulled, 126 still alive). Base dead rate 58.0%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 279 | 61% | 109 (39%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 61% of 284 | -58% |
| 3 | 99 | 56% | 44 (44%) | 59% of 201 | -2% |
| 5 | 213 | 74% | 56 (26%) | 20% of 87 | +16% |
| 6 | 36 | 17% | 30 (83%) | 63% of 258 | -41% |
| 7 | 202 | 60% | 80 (40%) | 59% of 76 | +2% |
| 8 | 236 | 70% | 70 (30%) | 12% of 64 | +12% |
| 9 | 115 | 50% | 57 (50%) | 63% of 185 | -8% |
| 10 | 183 | 76% | 44 (24%) | 30% of 117 | +18% |
| 11 | 300 | 58% | 126 (42%) | n/a | +0% |
| 12 | 300 | 58% | 126 (42%) | n/a | +0% |
| 13 | 300 | 58% | 126 (42%) | n/a | +0% |
| 14 | 300 | 58% | 126 (42%) | n/a | +0% |
| 15 | 300 | 58% | 126 (42%) | n/a | +0% |
| 16 | 48 | 42% | 28 (58%) | 61% of 252 | -16% |
| 18 | 300 | 58% | 126 (42%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 56% vs base 58%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 17% vs base 58%, n=36)
- check #7: lower weight: flagged coins die no more often than average (precision 60% vs base 58%, n=202)
- check #9: lower weight: flagged coins die no more often than average (precision 50% vs base 58%, n=115)
- check #16: lower weight: flagged coins die no more often than average (precision 42% vs base 58%, n=48)
