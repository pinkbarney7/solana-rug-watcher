# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-23 16:57 UTC. Labeled coins: 444 (321 dead/pulled, 123 still alive). Base dead rate 72.3%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 416 | 75% | 103 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 420 | -68% |
| 3 | 141 | 73% | 38 (27%) | 72% of 303 | +1% |
| 5 | 326 | 86% | 47 (14%) | 36% of 118 | +13% |
| 6 | 58 | 38% | 36 (62%) | 77% of 374 | -34% |
| 7 | 313 | 67% | 103 (33%) | 91% of 97 | -5% |
| 8 | 361 | 80% | 72 (20%) | 39% of 83 | +8% |
| 9 | 183 | 71% | 53 (29%) | 73% of 261 | -1% |
| 10 | 285 | 82% | 50 (18%) | 54% of 159 | +10% |
| 11 | 444 | 72% | 123 (28%) | n/a | +0% |
| 12 | 444 | 72% | 123 (28%) | n/a | +0% |
| 13 | 444 | 72% | 123 (28%) | n/a | +0% |
| 14 | 444 | 72% | 123 (28%) | n/a | +0% |
| 15 | 444 | 72% | 123 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 73% of 390 | -2% |
| 18 | 444 | 72% | 123 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 73% vs base 72%, n=141)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=313)
- check #9: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=183)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
