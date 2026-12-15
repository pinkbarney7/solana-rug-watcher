# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-15 08:11 UTC. Labeled coins: 370 (240 dead/pulled, 130 still alive). Base dead rate 64.9%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 345 | 68% | 110 (32%) | 17% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 69% of 347 | -61% |
| 3 | 119 | 66% | 41 (34%) | 65% of 251 | +1% |
| 5 | 264 | 82% | 48 (18%) | 23% of 106 | +17% |
| 6 | 49 | 22% | 38 (78%) | 71% of 313 | -42% |
| 7 | 251 | 64% | 91 (36%) | 78% of 90 | -1% |
| 8 | 295 | 76% | 70 (24%) | 20% of 75 | +11% |
| 9 | 149 | 65% | 52 (35%) | 65% of 221 | +0% |
| 10 | 227 | 77% | 53 (23%) | 46% of 143 | +12% |
| 11 | 370 | 65% | 130 (35%) | n/a | +0% |
| 12 | 370 | 65% | 130 (35%) | n/a | +0% |
| 13 | 370 | 65% | 130 (35%) | n/a | +0% |
| 14 | 370 | 65% | 130 (35%) | n/a | +0% |
| 15 | 370 | 65% | 130 (35%) | n/a | +0% |
| 16 | 52 | 54% | 24 (46%) | 67% of 318 | -11% |
| 18 | 370 | 65% | 130 (35%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 66% vs base 65%, n=119)
- check #6: lower weight: flagged coins die no more often than average (precision 22% vs base 65%, n=49)
- check #7: lower weight: flagged coins die no more often than average (precision 64% vs base 65%, n=251)
- check #9: lower weight: flagged coins die no more often than average (precision 65% vs base 65%, n=149)
- check #16: lower weight: flagged coins die no more often than average (precision 54% vs base 65%, n=52)
