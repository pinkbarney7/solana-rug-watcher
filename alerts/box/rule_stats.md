# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 15:56 EST. Labeled coins: 1269 (1101 dead/pulled, 168 still alive). Base dead rate 86.8%. Forward 24h samples so far: 163.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1057 | 87% | 139 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1107 | -68% |
| 3 | 415 | 88% | 51 (12%) | 85% of 708 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 969 | +9% |
| 5 | 901 | 91% | 80 (9%) | 66% of 234 | +4% |
| 6 | 102 | 59% | 42 (41%) | 88% of 937 | -28% |
| 7 | 479 | 77% | 108 (23%) | 93% of 534 | -9% |
| 8 | 535 | 83% | 89 (17%) | 85% of 465 | -3% |
| 9 | 835 | 89% | 89 (11%) | 76% of 289 | +3% |
| 10 | 851 | 92% | 66 (8%) | 66% of 270 | +5% |
| 11 | 678 | 88% | 84 (12%) | 84% of 479 | +1% |
| 12 | 1055 | 90% | 109 (10%) | 51% of 102 | +3% |
| 13 | 744 | 86% | 101 (14%) | 86% of 413 | -0% |
| 14 | 525 | 85% | 77 (15%) | 87% of 632 | -1% |
| 15 | 604 | 80% | 122 (20%) | 93% of 553 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1062 | -5% |
| 18 | 814 | 90% | 82 (10%) | 78% of 343 | +3% |
| 19 | 380 | 89% | 43 (11%) | 88% of 586 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1057)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=415)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=102)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=479)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=535)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=835)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=678)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1055)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=744)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=525)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=604)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=380)
