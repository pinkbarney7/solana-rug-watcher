# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-19 17:55 UTC. Labeled coins: 410 (291 dead/pulled, 119 still alive). Base dead rate 71.0%. Forward 24h samples so far: 228.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 383 | 74% | 99 (26%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 386 | -67% |
| 3 | 132 | 71% | 38 (29%) | 71% of 278 | +0% |
| 5 | 295 | 85% | 43 (15%) | 34% of 115 | +14% |
| 6 | 54 | 35% | 35 (65%) | 76% of 344 | -36% |
| 7 | 282 | 66% | 96 (34%) | 87% of 94 | -5% |
| 8 | 330 | 79% | 68 (21%) | 36% of 80 | +8% |
| 9 | 164 | 71% | 48 (29%) | 71% of 246 | -0% |
| 10 | 259 | 82% | 47 (18%) | 52% of 151 | +11% |
| 11 | 410 | 71% | 119 (29%) | n/a | +0% |
| 12 | 410 | 71% | 119 (29%) | n/a | +0% |
| 13 | 410 | 71% | 119 (29%) | n/a | +0% |
| 14 | 410 | 71% | 119 (29%) | n/a | +0% |
| 15 | 410 | 71% | 119 (29%) | n/a | +0% |
| 16 | 54 | 69% | 17 (31%) | 71% of 356 | -2% |
| 18 | 410 | 71% | 119 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 71%, n=132)
- check #6: lower weight: flagged coins die no more often than average (precision 35% vs base 71%, n=54)
- check #7: lower weight: flagged coins die no more often than average (precision 66% vs base 71%, n=282)
- check #9: lower weight: flagged coins die no more often than average (precision 71% vs base 71%, n=164)
- check #16: lower weight: flagged coins die no more often than average (precision 68% vs base 71%, n=54)
