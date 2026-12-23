# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-23 03:06 UTC. Labeled coins: 441 (317 dead/pulled, 124 still alive). Base dead rate 71.9%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 414 | 75% | 104 (25%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 417 | -68% |
| 3 | 141 | 72% | 40 (28%) | 72% of 300 | -0% |
| 5 | 323 | 85% | 48 (15%) | 36% of 118 | +13% |
| 6 | 58 | 38% | 36 (62%) | 77% of 371 | -34% |
| 7 | 310 | 67% | 103 (33%) | 90% of 97 | -5% |
| 8 | 358 | 80% | 73 (20%) | 39% of 83 | +8% |
| 9 | 182 | 70% | 54 (30%) | 73% of 259 | -2% |
| 10 | 282 | 82% | 50 (18%) | 53% of 159 | +10% |
| 11 | 441 | 72% | 124 (28%) | n/a | +0% |
| 12 | 441 | 72% | 124 (28%) | n/a | +0% |
| 13 | 441 | 72% | 124 (28%) | n/a | +0% |
| 14 | 441 | 72% | 124 (28%) | n/a | +0% |
| 15 | 441 | 72% | 124 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 387 | -2% |
| 18 | 441 | 72% | 124 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=141)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=310)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=182)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
