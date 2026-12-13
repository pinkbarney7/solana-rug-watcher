# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-13 23:24 UTC. Labeled coins: 364 (233 dead/pulled, 131 still alive). Base dead rate 64.0%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 339 | 67% | 111 (33%) | 17% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 68% of 341 | -60% |
| 3 | 119 | 62% | 45 (38%) | 65% of 245 | -2% |
| 5 | 262 | 81% | 51 (19%) | 22% of 102 | +17% |
| 6 | 48 | 23% | 37 (77%) | 70% of 310 | -41% |
| 7 | 247 | 64% | 90 (36%) | 74% of 90 | -0% |
| 8 | 291 | 75% | 73 (25%) | 21% of 73 | +11% |
| 9 | 147 | 63% | 54 (37%) | 65% of 217 | -1% |
| 10 | 224 | 76% | 54 (24%) | 45% of 140 | +12% |
| 11 | 364 | 64% | 131 (36%) | n/a | +0% |
| 12 | 364 | 64% | 131 (36%) | n/a | +0% |
| 13 | 364 | 64% | 131 (36%) | n/a | +0% |
| 14 | 364 | 64% | 131 (36%) | n/a | +0% |
| 15 | 364 | 64% | 131 (36%) | n/a | +0% |
| 16 | 52 | 54% | 24 (46%) | 66% of 312 | -10% |
| 18 | 364 | 64% | 131 (36%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 62% vs base 64%, n=119)
- check #6: lower weight: flagged coins die no more often than average (precision 23% vs base 64%, n=48)
- check #7: lower weight: flagged coins die no more often than average (precision 64% vs base 64%, n=247)
- check #9: lower weight: flagged coins die no more often than average (precision 63% vs base 64%, n=147)
- check #16: lower weight: flagged coins die no more often than average (precision 54% vs base 64%, n=52)
