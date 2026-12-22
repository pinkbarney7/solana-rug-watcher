# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-22 11:26 UTC. Labeled coins: 437 (315 dead/pulled, 122 still alive). Base dead rate 72.1%. Forward 24h samples so far: 249.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 410 | 75% | 102 (25%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 413 | -68% |
| 3 | 140 | 71% | 40 (29%) | 72% of 297 | -1% |
| 5 | 320 | 85% | 47 (15%) | 36% of 117 | +13% |
| 6 | 56 | 36% | 36 (64%) | 77% of 369 | -36% |
| 7 | 307 | 67% | 101 (33%) | 90% of 96 | -5% |
| 8 | 354 | 80% | 71 (20%) | 39% of 83 | +8% |
| 9 | 179 | 70% | 53 (30%) | 73% of 258 | -2% |
| 10 | 281 | 82% | 50 (18%) | 54% of 156 | +10% |
| 11 | 437 | 72% | 122 (28%) | n/a | +0% |
| 12 | 437 | 72% | 122 (28%) | n/a | +0% |
| 13 | 437 | 72% | 122 (28%) | n/a | +0% |
| 14 | 437 | 72% | 122 (28%) | n/a | +0% |
| 15 | 437 | 72% | 122 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 383 | -2% |
| 18 | 437 | 72% | 122 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=140)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 72%, n=56)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=307)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=179)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
