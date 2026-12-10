# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-10 04:55 UTC. Labeled coins: 340 (206 dead/pulled, 134 still alive). Base dead rate 60.6%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 317 | 64% | 115 (36%) | 14% of 21 | +3% |
| 2 | 19 | 5% | 18 (95%) | 64% of 321 | -55% |
| 3 | 113 | 55% | 51 (45%) | 63% of 227 | -6% |
| 5 | 243 | 77% | 56 (23%) | 20% of 97 | +16% |
| 6 | 43 | 21% | 34 (79%) | 66% of 291 | -40% |
| 7 | 230 | 62% | 87 (38%) | 64% of 85 | +2% |
| 8 | 270 | 71% | 77 (29%) | 19% of 70 | +11% |
| 9 | 135 | 56% | 60 (44%) | 64% of 205 | -5% |
| 10 | 210 | 77% | 49 (23%) | 35% of 130 | +16% |
| 11 | 340 | 61% | 134 (39%) | n/a | +0% |
| 12 | 340 | 61% | 134 (39%) | n/a | +0% |
| 13 | 340 | 61% | 134 (39%) | n/a | +0% |
| 14 | 340 | 61% | 134 (39%) | n/a | +0% |
| 15 | 340 | 61% | 134 (39%) | n/a | +0% |
| 16 | 51 | 53% | 24 (47%) | 62% of 289 | -8% |
| 18 | 340 | 61% | 134 (39%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 55% vs base 61%, n=113)
- check #6: lower weight: flagged coins die no more often than average (precision 21% vs base 61%, n=43)
- check #7: lower weight: flagged coins die no more often than average (precision 62% vs base 61%, n=230)
- check #9: lower weight: flagged coins die no more often than average (precision 56% vs base 61%, n=135)
- check #16: lower weight: flagged coins die no more often than average (precision 53% vs base 61%, n=51)
