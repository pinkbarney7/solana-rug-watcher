# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-25 07:29 UTC. Labeled coins: 459 (329 dead/pulled, 130 still alive). Base dead rate 71.7%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 431 | 74% | 110 (26%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 435 | -68% |
| 3 | 147 | 71% | 42 (29%) | 72% of 312 | -0% |
| 5 | 339 | 85% | 52 (15%) | 35% of 120 | +13% |
| 6 | 58 | 38% | 36 (62%) | 76% of 389 | -34% |
| 7 | 325 | 67% | 107 (33%) | 88% of 100 | -5% |
| 8 | 375 | 79% | 78 (21%) | 38% of 84 | +8% |
| 9 | 192 | 70% | 58 (30%) | 73% of 267 | -2% |
| 10 | 298 | 82% | 55 (18%) | 53% of 161 | +10% |
| 11 | 459 | 72% | 130 (28%) | n/a | +0% |
| 12 | 459 | 72% | 130 (28%) | n/a | +0% |
| 13 | 459 | 72% | 130 (28%) | n/a | +0% |
| 14 | 459 | 72% | 130 (28%) | n/a | +0% |
| 15 | 459 | 72% | 130 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 405 | -1% |
| 18 | 459 | 72% | 130 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=147)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=325)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=192)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
