# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-27 14:46 UTC. Labeled coins: 483 (350 dead/pulled, 133 still alive). Base dead rate 72.5%. Forward 24h samples so far: 262.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 454 | 75% | 113 (25%) | 30% of 27 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 459 | -68% |
| 3 | 150 | 73% | 41 (27%) | 72% of 333 | +0% |
| 5 | 362 | 85% | 55 (15%) | 36% of 121 | +12% |
| 6 | 60 | 37% | 38 (63%) | 77% of 411 | -36% |
| 7 | 348 | 68% | 111 (32%) | 89% of 101 | -4% |
| 8 | 398 | 80% | 81 (20%) | 39% of 85 | +7% |
| 9 | 204 | 69% | 63 (31%) | 75% of 279 | -3% |
| 10 | 314 | 83% | 53 (17%) | 53% of 169 | +11% |
| 11 | 483 | 72% | 133 (28%) | n/a | +0% |
| 12 | 483 | 72% | 133 (28%) | n/a | +0% |
| 13 | 483 | 72% | 133 (28%) | n/a | +0% |
| 14 | 483 | 72% | 133 (28%) | n/a | +0% |
| 15 | 483 | 72% | 133 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 73% of 429 | -2% |
| 18 | 483 | 72% | 133 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 73% vs base 72%, n=150)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=60)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=348)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=204)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
