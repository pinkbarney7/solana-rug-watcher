# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 22:51 EST. Labeled coins: 1326 (1153 dead/pulled, 173 still alive). Base dead rate 87.0%. Forward 24h samples so far: 224.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1109 | 87% | 141 (13%) | 66% of 65 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1163 | -66% |
| 3 | 451 | 88% | 53 (12%) | 85% of 729 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1025 | +9% |
| 5 | 953 | 91% | 82 (9%) | 66% of 239 | +4% |
| 6 | 108 | 62% | 41 (38%) | 88% of 982 | -25% |
| 7 | 509 | 78% | 112 (22%) | 94% of 555 | -9% |
| 8 | 576 | 84% | 94 (16%) | 86% of 478 | -3% |
| 9 | 878 | 90% | 92 (10%) | 76% of 303 | +3% |
| 10 | 896 | 92% | 70 (8%) | 67% of 282 | +5% |
| 11 | 708 | 89% | 81 (11%) | 84% of 506 | +2% |
| 12 | 1108 | 90% | 110 (10%) | 49% of 106 | +3% |
| 13 | 783 | 87% | 99 (13%) | 85% of 431 | +0% |
| 14 | 535 | 87% | 71 (13%) | 86% of 679 | -0% |
| 15 | 625 | 81% | 118 (19%) | 92% of 589 | -6% |
| 16 | 100 | 84% | 16 (16%) | 87% of 1114 | -3% |
| 18 | 835 | 90% | 80 (10%) | 78% of 379 | +3% |
| 19 | 400 | 88% | 46 (12%) | 87% of 615 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1109)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=451)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=509)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=576)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=878)
- check #11: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=708)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=783)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=535)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=625)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=100)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=400)
