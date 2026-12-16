# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-16 14:57 UTC. Labeled coins: 380 (250 dead/pulled, 130 still alive). Base dead rate 65.8%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 355 | 69% | 110 (31%) | 17% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 70% of 357 | -61% |
| 3 | 122 | 67% | 40 (33%) | 65% of 258 | +1% |
| 5 | 271 | 83% | 47 (17%) | 24% of 109 | +17% |
| 6 | 51 | 29% | 36 (71%) | 71% of 321 | -36% |
| 7 | 258 | 65% | 90 (35%) | 78% of 92 | -1% |
| 8 | 305 | 77% | 71 (23%) | 21% of 75 | +11% |
| 9 | 154 | 67% | 51 (33%) | 65% of 226 | +1% |
| 10 | 234 | 77% | 53 (23%) | 47% of 146 | +12% |
| 11 | 380 | 66% | 130 (34%) | n/a | +0% |
| 12 | 380 | 66% | 130 (34%) | n/a | +0% |
| 13 | 380 | 66% | 130 (34%) | n/a | +0% |
| 14 | 380 | 66% | 130 (34%) | n/a | +0% |
| 15 | 380 | 66% | 130 (34%) | n/a | +0% |
| 16 | 52 | 54% | 24 (46%) | 68% of 328 | -12% |
| 18 | 380 | 66% | 130 (34%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 67% vs base 66%, n=122)
- check #6: lower weight: flagged coins die no more often than average (precision 29% vs base 66%, n=51)
- check #7: lower weight: flagged coins die no more often than average (precision 65% vs base 66%, n=258)
- check #9: lower weight: flagged coins die no more often than average (precision 67% vs base 66%, n=154)
- check #16: lower weight: flagged coins die no more often than average (precision 54% vs base 66%, n=52)
