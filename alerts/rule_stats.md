# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-17 08:53 UTC. Labeled coins: 384 (267 dead/pulled, 117 still alive). Base dead rate 69.5%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 359 | 73% | 98 (27%) | 22% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 74% of 361 | -65% |
| 3 | 122 | 69% | 38 (31%) | 70% of 262 | -1% |
| 5 | 275 | 83% | 46 (17%) | 35% of 109 | +14% |
| 6 | 51 | 29% | 36 (71%) | 76% of 325 | -40% |
| 7 | 262 | 67% | 87 (33%) | 79% of 92 | -3% |
| 8 | 309 | 78% | 69 (22%) | 36% of 75 | +8% |
| 9 | 155 | 68% | 50 (32%) | 71% of 229 | -2% |
| 10 | 237 | 83% | 41 (17%) | 48% of 147 | +13% |
| 11 | 384 | 70% | 117 (30%) | n/a | +0% |
| 12 | 384 | 70% | 117 (30%) | n/a | +0% |
| 13 | 384 | 70% | 117 (30%) | n/a | +0% |
| 14 | 384 | 70% | 117 (30%) | n/a | +0% |
| 15 | 384 | 70% | 117 (30%) | n/a | +0% |
| 16 | 52 | 71% | 15 (29%) | 69% of 332 | +2% |
| 18 | 384 | 70% | 117 (30%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 70%, n=122)
- check #6: lower weight: flagged coins die no more often than average (precision 29% vs base 70%, n=51)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 70%, n=262)
- check #9: lower weight: flagged coins die no more often than average (precision 68% vs base 70%, n=155)
- check #16: lower weight: flagged coins die no more often than average (precision 71% vs base 70%, n=52)
