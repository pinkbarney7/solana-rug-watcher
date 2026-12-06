# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-06 17:36 UTC. Labeled coins: 314 (185 dead/pulled, 129 still alive). Base dead rate 58.9%. Forward 24h samples so far: 210.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 293 | 62% | 112 (38%) | 16% of 19 | +3% |
| 2 | 17 | 0% | 17 (100%) | 62% of 297 | -59% |
| 3 | 104 | 54% | 48 (46%) | 61% of 210 | -5% |
| 5 | 222 | 76% | 54 (24%) | 18% of 92 | +17% |
| 6 | 39 | 21% | 31 (79%) | 64% of 269 | -38% |
| 7 | 212 | 61% | 83 (39%) | 62% of 79 | +2% |
| 8 | 247 | 71% | 72 (29%) | 15% of 67 | +12% |
| 9 | 122 | 52% | 59 (48%) | 64% of 192 | -7% |
| 10 | 192 | 76% | 46 (24%) | 32% of 122 | +17% |
| 11 | 314 | 59% | 129 (41%) | n/a | +0% |
| 12 | 314 | 59% | 129 (41%) | n/a | +0% |
| 13 | 314 | 59% | 129 (41%) | n/a | +0% |
| 14 | 314 | 59% | 129 (41%) | n/a | +0% |
| 15 | 314 | 59% | 129 (41%) | n/a | +0% |
| 16 | 49 | 49% | 25 (51%) | 61% of 265 | -10% |
| 18 | 314 | 59% | 129 (41%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 54% vs base 59%, n=104)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 59%, n=39)
- check #7: lower weight: flagged coins die no more often than average (precision 61% vs base 59%, n=212)
- check #9: lower weight: flagged coins die no more often than average (precision 52% vs base 59%, n=122)
- check #16: lower weight: flagged coins die no more often than average (precision 49% vs base 59%, n=49)
