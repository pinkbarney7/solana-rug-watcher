# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 09:06 EST. Labeled coins: 1284 (1114 dead/pulled, 170 still alive). Base dead rate 86.8%. Forward 24h samples so far: 183.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1071 | 87% | 141 (13%) | 69% of 61 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1122 | -68% |
| 3 | 425 | 88% | 52 (12%) | 85% of 713 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 984 | +9% |
| 5 | 915 | 91% | 81 (9%) | 66% of 235 | +4% |
| 6 | 104 | 59% | 43 (41%) | 89% of 944 | -28% |
| 7 | 484 | 78% | 108 (22%) | 93% of 538 | -9% |
| 8 | 547 | 84% | 90 (16%) | 85% of 467 | -3% |
| 9 | 848 | 89% | 90 (11%) | 76% of 291 | +3% |
| 10 | 863 | 92% | 69 (8%) | 67% of 273 | +5% |
| 11 | 688 | 88% | 85 (12%) | 84% of 484 | +1% |
| 12 | 1069 | 90% | 110 (10%) | 50% of 103 | +3% |
| 13 | 756 | 87% | 102 (13%) | 86% of 416 | -0% |
| 14 | 528 | 86% | 76 (14%) | 87% of 644 | -1% |
| 15 | 611 | 80% | 123 (20%) | 93% of 561 | -7% |
| 16 | 97 | 82% | 17 (18%) | 87% of 1075 | -4% |
| 18 | 820 | 90% | 82 (10%) | 78% of 352 | +3% |
| 19 | 385 | 88% | 45 (12%) | 88% of 593 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1071)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=425)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=104)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=484)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=547)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=848)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=688)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1069)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=756)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=528)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=611)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=97)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=385)
