# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-18 08:37 UTC. Labeled coins: 395 (276 dead/pulled, 119 still alive). Base dead rate 69.9%. Forward 24h samples so far: 222.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 370 | 73% | 100 (27%) | 22% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 74% of 372 | -66% |
| 3 | 126 | 69% | 39 (31%) | 70% of 269 | -1% |
| 5 | 286 | 83% | 48 (17%) | 35% of 109 | +13% |
| 6 | 52 | 33% | 35 (67%) | 75% of 332 | -37% |
| 7 | 269 | 67% | 90 (33%) | 81% of 93 | -3% |
| 8 | 319 | 78% | 70 (22%) | 36% of 76 | +8% |
| 9 | 161 | 68% | 52 (32%) | 71% of 234 | -2% |
| 10 | 247 | 82% | 44 (18%) | 49% of 148 | +12% |
| 11 | 395 | 70% | 119 (30%) | n/a | +0% |
| 12 | 395 | 70% | 119 (30%) | n/a | +0% |
| 13 | 395 | 70% | 119 (30%) | n/a | +0% |
| 14 | 395 | 70% | 119 (30%) | n/a | +0% |
| 15 | 395 | 70% | 119 (30%) | n/a | +0% |
| 16 | 53 | 70% | 16 (30%) | 70% of 342 | -0% |
| 18 | 395 | 70% | 119 (30%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 70%, n=126)
- check #6: lower weight: flagged coins die no more often than average (precision 33% vs base 70%, n=52)
- check #7: lower weight: flagged coins die no more often than average (precision 66% vs base 70%, n=269)
- check #9: lower weight: flagged coins die no more often than average (precision 68% vs base 70%, n=161)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 70%, n=53)
