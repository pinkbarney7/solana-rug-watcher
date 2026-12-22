# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-22 04:02 UTC. Labeled coins: 434 (312 dead/pulled, 122 still alive). Base dead rate 71.9%. Forward 24h samples so far: 249.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 407 | 75% | 102 (25%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 410 | -68% |
| 3 | 139 | 71% | 41 (29%) | 73% of 295 | -1% |
| 5 | 318 | 85% | 48 (15%) | 36% of 116 | +13% |
| 6 | 56 | 36% | 36 (64%) | 77% of 366 | -36% |
| 7 | 304 | 67% | 100 (33%) | 89% of 96 | -5% |
| 8 | 351 | 80% | 70 (20%) | 37% of 83 | +8% |
| 9 | 177 | 70% | 53 (30%) | 73% of 257 | -2% |
| 10 | 279 | 82% | 50 (18%) | 54% of 155 | +10% |
| 11 | 434 | 72% | 122 (28%) | n/a | +0% |
| 12 | 434 | 72% | 122 (28%) | n/a | +0% |
| 13 | 434 | 72% | 122 (28%) | n/a | +0% |
| 14 | 434 | 72% | 122 (28%) | n/a | +0% |
| 15 | 434 | 72% | 122 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 380 | -2% |
| 18 | 434 | 72% | 122 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=139)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 72%, n=56)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=304)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=177)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
