# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-26 18:22 UTC. Labeled coins: 474 (339 dead/pulled, 135 still alive). Base dead rate 71.5%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 446 | 74% | 115 (26%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 450 | -67% |
| 3 | 149 | 71% | 43 (29%) | 72% of 325 | -0% |
| 5 | 354 | 84% | 57 (16%) | 35% of 120 | +12% |
| 6 | 60 | 37% | 38 (63%) | 76% of 402 | -35% |
| 7 | 339 | 67% | 111 (33%) | 87% of 101 | -4% |
| 8 | 390 | 78% | 84 (22%) | 39% of 84 | +7% |
| 9 | 201 | 69% | 63 (31%) | 74% of 273 | -3% |
| 10 | 308 | 82% | 56 (18%) | 52% of 166 | +10% |
| 11 | 474 | 72% | 135 (28%) | n/a | +0% |
| 12 | 474 | 72% | 135 (28%) | n/a | +0% |
| 13 | 474 | 72% | 135 (28%) | n/a | +0% |
| 14 | 474 | 72% | 135 (28%) | n/a | +0% |
| 15 | 474 | 72% | 135 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 420 | -1% |
| 18 | 474 | 72% | 135 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=149)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=60)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=339)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=201)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
