# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-06 23:41 UTC. Labeled coins: 317 (188 dead/pulled, 129 still alive). Base dead rate 59.3%. Forward 24h samples so far: 210.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 295 | 62% | 111 (38%) | 15% of 20 | +3% |
| 2 | 17 | 0% | 17 (100%) | 63% of 300 | -59% |
| 3 | 104 | 55% | 47 (45%) | 62% of 213 | -4% |
| 5 | 225 | 76% | 54 (24%) | 18% of 92 | +17% |
| 6 | 39 | 21% | 31 (79%) | 64% of 272 | -39% |
| 7 | 215 | 61% | 84 (39%) | 63% of 79 | +2% |
| 8 | 250 | 71% | 72 (29%) | 15% of 67 | +12% |
| 9 | 124 | 52% | 59 (48%) | 64% of 193 | -7% |
| 10 | 194 | 76% | 46 (24%) | 33% of 123 | +17% |
| 11 | 317 | 59% | 129 (41%) | n/a | +0% |
| 12 | 317 | 59% | 129 (41%) | n/a | +0% |
| 13 | 317 | 59% | 129 (41%) | n/a | +0% |
| 14 | 317 | 59% | 129 (41%) | n/a | +0% |
| 15 | 317 | 59% | 129 (41%) | n/a | +0% |
| 16 | 49 | 49% | 25 (51%) | 61% of 268 | -10% |
| 18 | 317 | 59% | 129 (41%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 55% vs base 59%, n=104)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 59%, n=39)
- check #7: lower weight: flagged coins die no more often than average (precision 61% vs base 59%, n=215)
- check #9: lower weight: flagged coins die no more often than average (precision 52% vs base 59%, n=124)
- check #16: lower weight: flagged coins die no more often than average (precision 49% vs base 59%, n=49)
