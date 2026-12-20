# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-20 22:03 UTC. Labeled coins: 427 (305 dead/pulled, 122 still alive). Base dead rate 71.4%. Forward 24h samples so far: 243.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 400 | 74% | 102 (26%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 403 | -67% |
| 3 | 136 | 69% | 42 (31%) | 73% of 291 | -2% |
| 5 | 312 | 85% | 47 (15%) | 35% of 115 | +14% |
| 6 | 55 | 36% | 35 (64%) | 76% of 360 | -35% |
| 7 | 297 | 67% | 97 (33%) | 85% of 96 | -4% |
| 8 | 346 | 79% | 71 (21%) | 37% of 81 | +8% |
| 9 | 171 | 70% | 51 (30%) | 72% of 256 | -1% |
| 10 | 274 | 82% | 50 (18%) | 53% of 153 | +10% |
| 11 | 427 | 71% | 122 (29%) | n/a | +0% |
| 12 | 427 | 71% | 122 (29%) | n/a | +0% |
| 13 | 427 | 71% | 122 (29%) | n/a | +0% |
| 14 | 427 | 71% | 122 (29%) | n/a | +0% |
| 15 | 427 | 71% | 122 (29%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 373 | -1% |
| 18 | 427 | 71% | 122 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 71%, n=136)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 71%, n=55)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 71%, n=297)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 71%, n=171)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 71%, n=54)
