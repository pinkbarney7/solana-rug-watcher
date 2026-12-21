# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-21 16:56 UTC. Labeled coins: 431 (310 dead/pulled, 121 still alive). Base dead rate 71.9%. Forward 24h samples so far: 247.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 404 | 75% | 101 (25%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 407 | -68% |
| 3 | 138 | 71% | 40 (29%) | 72% of 293 | -1% |
| 5 | 315 | 85% | 47 (15%) | 36% of 116 | +13% |
| 6 | 56 | 36% | 36 (64%) | 77% of 363 | -36% |
| 7 | 301 | 67% | 99 (33%) | 89% of 96 | -5% |
| 8 | 348 | 80% | 69 (20%) | 37% of 83 | +8% |
| 9 | 174 | 70% | 52 (30%) | 73% of 257 | -2% |
| 10 | 276 | 82% | 49 (18%) | 54% of 155 | +10% |
| 11 | 431 | 72% | 121 (28%) | n/a | +0% |
| 12 | 431 | 72% | 121 (28%) | n/a | +0% |
| 13 | 431 | 72% | 121 (28%) | n/a | +0% |
| 14 | 431 | 72% | 121 (28%) | n/a | +0% |
| 15 | 431 | 72% | 121 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 377 | -2% |
| 18 | 431 | 72% | 121 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=138)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 72%, n=56)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=301)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=174)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
