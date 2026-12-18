# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-18 02:28 UTC. Labeled coins: 390 (273 dead/pulled, 117 still alive). Base dead rate 70.0%. Forward 24h samples so far: 222.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 365 | 73% | 98 (27%) | 22% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 74% of 367 | -66% |
| 3 | 124 | 69% | 38 (31%) | 70% of 266 | -1% |
| 5 | 281 | 84% | 46 (16%) | 35% of 109 | +14% |
| 6 | 52 | 33% | 35 (67%) | 76% of 329 | -37% |
| 7 | 266 | 67% | 88 (33%) | 81% of 93 | -3% |
| 8 | 314 | 78% | 68 (22%) | 36% of 76 | +8% |
| 9 | 158 | 68% | 50 (32%) | 71% of 232 | -2% |
| 10 | 243 | 82% | 43 (18%) | 50% of 147 | +12% |
| 11 | 390 | 70% | 117 (30%) | n/a | +0% |
| 12 | 390 | 70% | 117 (30%) | n/a | +0% |
| 13 | 390 | 70% | 117 (30%) | n/a | +0% |
| 14 | 390 | 70% | 117 (30%) | n/a | +0% |
| 15 | 390 | 70% | 117 (30%) | n/a | +0% |
| 16 | 52 | 71% | 15 (29%) | 70% of 338 | +1% |
| 18 | 390 | 70% | 117 (30%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 70%, n=124)
- check #6: lower weight: flagged coins die no more often than average (precision 33% vs base 70%, n=52)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 70%, n=266)
- check #9: lower weight: flagged coins die no more often than average (precision 68% vs base 70%, n=158)
- check #16: lower weight: flagged coins die no more often than average (precision 71% vs base 70%, n=52)
