# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-19 07:48 UTC. Labeled coins: 409 (291 dead/pulled, 118 still alive). Base dead rate 71.1%. Forward 24h samples so far: 227.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 382 | 74% | 98 (26%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 385 | -67% |
| 3 | 131 | 72% | 37 (28%) | 71% of 278 | +1% |
| 5 | 295 | 85% | 43 (15%) | 34% of 114 | +14% |
| 6 | 54 | 35% | 35 (65%) | 76% of 343 | -36% |
| 7 | 282 | 66% | 96 (34%) | 88% of 93 | -5% |
| 8 | 329 | 80% | 67 (20%) | 36% of 80 | +8% |
| 9 | 164 | 71% | 48 (29%) | 71% of 245 | -0% |
| 10 | 258 | 82% | 46 (18%) | 52% of 151 | +11% |
| 11 | 409 | 71% | 118 (29%) | n/a | +0% |
| 12 | 409 | 71% | 118 (29%) | n/a | +0% |
| 13 | 409 | 71% | 118 (29%) | n/a | +0% |
| 14 | 409 | 71% | 118 (29%) | n/a | +0% |
| 15 | 409 | 71% | 118 (29%) | n/a | +0% |
| 16 | 54 | 69% | 17 (31%) | 72% of 355 | -3% |
| 18 | 409 | 71% | 118 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 71%, n=131)
- check #6: lower weight: flagged coins die no more often than average (precision 35% vs base 71%, n=54)
- check #7: lower weight: flagged coins die no more often than average (precision 66% vs base 71%, n=282)
- check #9: lower weight: flagged coins die no more often than average (precision 71% vs base 71%, n=164)
- check #16: lower weight: flagged coins die no more often than average (precision 68% vs base 71%, n=54)
