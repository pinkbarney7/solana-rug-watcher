# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-18 23:12 UTC. Labeled coins: 400 (286 dead/pulled, 114 still alive). Base dead rate 71.5%. Forward 24h samples so far: 222.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 373 | 75% | 94 (25%) | 24% of 25 | +3% |
| 2 | 23 | 4% | 22 (96%) | 76% of 377 | -67% |
| 3 | 126 | 74% | 33 (26%) | 70% of 274 | +2% |
| 5 | 290 | 85% | 43 (15%) | 35% of 110 | +14% |
| 6 | 53 | 32% | 36 (68%) | 77% of 336 | -39% |
| 7 | 274 | 67% | 91 (33%) | 87% of 93 | -5% |
| 8 | 324 | 80% | 65 (20%) | 36% of 76 | +8% |
| 9 | 161 | 71% | 47 (29%) | 72% of 239 | -1% |
| 10 | 251 | 82% | 44 (18%) | 53% of 149 | +11% |
| 11 | 400 | 72% | 114 (29%) | n/a | +0% |
| 12 | 400 | 72% | 114 (29%) | n/a | +0% |
| 13 | 400 | 72% | 114 (29%) | n/a | +0% |
| 14 | 400 | 72% | 114 (29%) | n/a | +0% |
| 15 | 400 | 72% | 114 (29%) | n/a | +0% |
| 16 | 53 | 70% | 16 (30%) | 72% of 347 | -2% |
| 18 | 400 | 72% | 114 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 74% vs base 72%, n=126)
- check #6: lower weight: flagged coins die no more often than average (precision 32% vs base 72%, n=53)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=274)
- check #9: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=161)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=53)
