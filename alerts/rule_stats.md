# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-18 19:52 UTC. Labeled coins: 398 (281 dead/pulled, 117 still alive). Base dead rate 70.6%. Forward 24h samples so far: 222.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 372 | 74% | 97 (26%) | 21% of 24 | +3% |
| 2 | 23 | 4% | 22 (96%) | 75% of 375 | -66% |
| 3 | 126 | 71% | 36 (29%) | 70% of 272 | +1% |
| 5 | 288 | 84% | 45 (16%) | 35% of 110 | +14% |
| 6 | 53 | 32% | 36 (68%) | 76% of 334 | -39% |
| 7 | 272 | 67% | 91 (33%) | 84% of 93 | -4% |
| 8 | 322 | 79% | 68 (21%) | 36% of 76 | +8% |
| 9 | 161 | 70% | 49 (30%) | 71% of 237 | -1% |
| 10 | 249 | 82% | 44 (18%) | 51% of 149 | +12% |
| 11 | 398 | 71% | 117 (29%) | n/a | +0% |
| 12 | 398 | 71% | 117 (29%) | n/a | +0% |
| 13 | 398 | 71% | 117 (29%) | n/a | +0% |
| 14 | 398 | 71% | 117 (29%) | n/a | +0% |
| 15 | 398 | 71% | 117 (29%) | n/a | +0% |
| 16 | 53 | 70% | 16 (30%) | 71% of 345 | -1% |
| 18 | 398 | 71% | 117 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 71%, n=126)
- check #6: lower weight: flagged coins die no more often than average (precision 32% vs base 71%, n=53)
- check #7: lower weight: flagged coins die no more often than average (precision 66% vs base 71%, n=272)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 71%, n=161)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 71%, n=53)
