# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 22:36 EST. Labeled coins: 1325 (1152 dead/pulled, 173 still alive). Base dead rate 86.9%. Forward 24h samples so far: 224.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1108 | 87% | 141 (13%) | 66% of 65 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1162 | -66% |
| 3 | 450 | 88% | 53 (12%) | 85% of 729 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1024 | +9% |
| 5 | 952 | 91% | 82 (9%) | 66% of 239 | +4% |
| 6 | 108 | 62% | 41 (38%) | 88% of 981 | -25% |
| 7 | 509 | 78% | 112 (22%) | 94% of 554 | -9% |
| 8 | 575 | 84% | 94 (16%) | 86% of 478 | -3% |
| 9 | 877 | 90% | 92 (10%) | 76% of 303 | +3% |
| 10 | 896 | 92% | 70 (8%) | 67% of 281 | +5% |
| 11 | 708 | 89% | 81 (11%) | 84% of 505 | +2% |
| 12 | 1107 | 90% | 110 (10%) | 49% of 106 | +3% |
| 13 | 782 | 87% | 99 (13%) | 85% of 431 | +0% |
| 14 | 535 | 87% | 71 (13%) | 86% of 678 | -0% |
| 15 | 624 | 81% | 118 (19%) | 92% of 589 | -6% |
| 16 | 100 | 84% | 16 (16%) | 87% of 1113 | -3% |
| 18 | 834 | 90% | 80 (10%) | 78% of 379 | +3% |
| 19 | 399 | 88% | 46 (12%) | 87% of 615 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1108)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=450)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=509)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=575)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=877)
- check #11: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=708)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=782)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=535)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=624)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=100)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=399)
