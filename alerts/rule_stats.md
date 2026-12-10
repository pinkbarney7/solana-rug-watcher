# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-10 20:31 UTC. Labeled coins: 342 (207 dead/pulled, 135 still alive). Base dead rate 60.5%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 319 | 64% | 116 (36%) | 14% of 21 | +3% |
| 2 | 19 | 5% | 18 (95%) | 64% of 323 | -55% |
| 3 | 114 | 54% | 52 (46%) | 64% of 228 | -6% |
| 5 | 245 | 77% | 57 (23%) | 20% of 97 | +16% |
| 6 | 44 | 20% | 35 (80%) | 66% of 292 | -40% |
| 7 | 231 | 62% | 87 (38%) | 63% of 86 | +2% |
| 8 | 272 | 71% | 78 (29%) | 19% of 70 | +11% |
| 9 | 136 | 55% | 61 (45%) | 64% of 206 | -5% |
| 10 | 211 | 77% | 49 (23%) | 34% of 131 | +16% |
| 11 | 342 | 61% | 135 (39%) | n/a | +0% |
| 12 | 342 | 61% | 135 (39%) | n/a | +0% |
| 13 | 342 | 61% | 135 (39%) | n/a | +0% |
| 14 | 342 | 61% | 135 (39%) | n/a | +0% |
| 15 | 342 | 61% | 135 (39%) | n/a | +0% |
| 16 | 51 | 53% | 24 (47%) | 62% of 291 | -8% |
| 18 | 342 | 61% | 135 (39%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 54% vs base 60%, n=114)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 60%, n=44)
- check #7: lower weight: flagged coins die no more often than average (precision 62% vs base 60%, n=231)
- check #9: lower weight: flagged coins die no more often than average (precision 55% vs base 60%, n=136)
- check #16: lower weight: flagged coins die no more often than average (precision 53% vs base 60%, n=51)
