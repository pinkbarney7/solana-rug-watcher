# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-21 01:12 UTC. Labeled coins: 428 (306 dead/pulled, 122 still alive). Base dead rate 71.5%. Forward 24h samples so far: 244.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 401 | 75% | 102 (25%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 404 | -67% |
| 3 | 136 | 69% | 42 (31%) | 73% of 292 | -2% |
| 5 | 313 | 85% | 47 (15%) | 35% of 115 | +13% |
| 6 | 55 | 36% | 35 (64%) | 76% of 361 | -35% |
| 7 | 298 | 67% | 97 (33%) | 85% of 96 | -4% |
| 8 | 347 | 80% | 71 (20%) | 37% of 81 | +8% |
| 9 | 171 | 70% | 51 (30%) | 72% of 257 | -1% |
| 10 | 275 | 82% | 50 (18%) | 53% of 153 | +10% |
| 11 | 428 | 71% | 122 (29%) | n/a | +0% |
| 12 | 428 | 71% | 122 (29%) | n/a | +0% |
| 13 | 428 | 71% | 122 (29%) | n/a | +0% |
| 14 | 428 | 71% | 122 (29%) | n/a | +0% |
| 15 | 428 | 71% | 122 (29%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 374 | -1% |
| 18 | 428 | 71% | 122 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=136)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 72%, n=55)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=298)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=171)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
