# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-22 23:00 UTC. Labeled coins: 439 (315 dead/pulled, 124 still alive). Base dead rate 71.8%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 412 | 75% | 104 (25%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 415 | -68% |
| 3 | 141 | 71% | 41 (29%) | 72% of 298 | -1% |
| 5 | 322 | 85% | 49 (15%) | 36% of 117 | +13% |
| 6 | 56 | 36% | 36 (64%) | 77% of 371 | -36% |
| 7 | 308 | 67% | 102 (33%) | 89% of 97 | -5% |
| 8 | 356 | 79% | 73 (21%) | 39% of 83 | +8% |
| 9 | 181 | 70% | 55 (30%) | 73% of 258 | -2% |
| 10 | 281 | 82% | 50 (18%) | 53% of 158 | +10% |
| 11 | 439 | 72% | 124 (28%) | n/a | +0% |
| 12 | 439 | 72% | 124 (28%) | n/a | +0% |
| 13 | 439 | 72% | 124 (28%) | n/a | +0% |
| 14 | 439 | 72% | 124 (28%) | n/a | +0% |
| 15 | 439 | 72% | 124 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 385 | -1% |
| 18 | 439 | 72% | 124 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=141)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 72%, n=56)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=308)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=181)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
