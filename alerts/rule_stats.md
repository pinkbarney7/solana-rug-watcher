# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-08 16:18 UTC. Labeled coins: 332 (199 dead/pulled, 133 still alive). Base dead rate 59.9%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 309 | 63% | 114 (37%) | 14% of 21 | +3% |
| 2 | 17 | 0% | 17 (100%) | 63% of 315 | -60% |
| 3 | 111 | 55% | 50 (45%) | 62% of 221 | -5% |
| 5 | 239 | 76% | 57 (24%) | 18% of 93 | +16% |
| 6 | 41 | 20% | 33 (80%) | 65% of 285 | -40% |
| 7 | 224 | 62% | 86 (38%) | 63% of 84 | +2% |
| 8 | 264 | 71% | 76 (29%) | 16% of 68 | +11% |
| 9 | 133 | 53% | 62 (47%) | 64% of 199 | -7% |
| 10 | 202 | 77% | 46 (23%) | 33% of 130 | +17% |
| 11 | 332 | 60% | 133 (40%) | n/a | +0% |
| 12 | 332 | 60% | 133 (40%) | n/a | +0% |
| 13 | 332 | 60% | 133 (40%) | n/a | +0% |
| 14 | 332 | 60% | 133 (40%) | n/a | +0% |
| 15 | 332 | 60% | 133 (40%) | n/a | +0% |
| 16 | 50 | 50% | 25 (50%) | 62% of 282 | -10% |
| 18 | 332 | 60% | 133 (40%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 55% vs base 60%, n=111)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 60%, n=41)
- check #7: lower weight: flagged coins die no more often than average (precision 62% vs base 60%, n=224)
- check #9: lower weight: flagged coins die no more often than average (precision 53% vs base 60%, n=133)
- check #16: lower weight: flagged coins die no more often than average (precision 50% vs base 60%, n=50)
