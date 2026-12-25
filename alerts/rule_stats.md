# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-25 20:29 UTC. Labeled coins: 462 (330 dead/pulled, 132 still alive). Base dead rate 71.4%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 434 | 74% | 112 (26%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 438 | -67% |
| 3 | 148 | 71% | 43 (29%) | 72% of 314 | -0% |
| 5 | 342 | 84% | 54 (16%) | 35% of 120 | +13% |
| 6 | 58 | 38% | 36 (62%) | 76% of 392 | -33% |
| 7 | 328 | 67% | 109 (33%) | 88% of 100 | -5% |
| 8 | 378 | 79% | 80 (21%) | 38% of 84 | +7% |
| 9 | 194 | 69% | 60 (31%) | 73% of 268 | -2% |
| 10 | 299 | 82% | 55 (18%) | 53% of 163 | +10% |
| 11 | 462 | 71% | 132 (29%) | n/a | +0% |
| 12 | 462 | 71% | 132 (29%) | n/a | +0% |
| 13 | 462 | 71% | 132 (29%) | n/a | +0% |
| 14 | 462 | 71% | 132 (29%) | n/a | +0% |
| 15 | 462 | 71% | 132 (29%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 408 | -1% |
| 18 | 462 | 71% | 132 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 71%, n=148)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 71%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 71%, n=328)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 71%, n=194)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 71%, n=54)
