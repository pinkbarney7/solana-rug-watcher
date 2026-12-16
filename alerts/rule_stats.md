# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-16 03:43 UTC. Labeled coins: 374 (242 dead/pulled, 132 still alive). Base dead rate 64.7%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 349 | 68% | 112 (32%) | 17% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 69% of 351 | -60% |
| 3 | 121 | 65% | 42 (35%) | 64% of 253 | +1% |
| 5 | 266 | 82% | 48 (18%) | 22% of 108 | +17% |
| 6 | 50 | 26% | 37 (74%) | 71% of 316 | -39% |
| 7 | 254 | 63% | 93 (37%) | 78% of 91 | -1% |
| 8 | 299 | 76% | 72 (24%) | 20% of 75 | +11% |
| 9 | 152 | 65% | 53 (35%) | 64% of 222 | +0% |
| 10 | 229 | 76% | 54 (24%) | 46% of 145 | +12% |
| 11 | 374 | 65% | 132 (35%) | n/a | +0% |
| 12 | 374 | 65% | 132 (35%) | n/a | +0% |
| 13 | 374 | 65% | 132 (35%) | n/a | +0% |
| 14 | 374 | 65% | 132 (35%) | n/a | +0% |
| 15 | 374 | 65% | 132 (35%) | n/a | +0% |
| 16 | 52 | 54% | 24 (46%) | 66% of 322 | -11% |
| 18 | 374 | 65% | 132 (35%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 65% vs base 65%, n=121)
- check #6: lower weight: flagged coins die no more often than average (precision 26% vs base 65%, n=50)
- check #7: lower weight: flagged coins die no more often than average (precision 63% vs base 65%, n=254)
- check #9: lower weight: flagged coins die no more often than average (precision 65% vs base 65%, n=152)
- check #16: lower weight: flagged coins die no more often than average (precision 54% vs base 65%, n=52)
