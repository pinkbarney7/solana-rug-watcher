# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 19:38 EST. Labeled coins: 1271 (1102 dead/pulled, 169 still alive). Base dead rate 86.7%. Forward 24h samples so far: 170.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1059 | 87% | 140 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1109 | -68% |
| 3 | 417 | 88% | 52 (12%) | 85% of 708 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 971 | +9% |
| 5 | 903 | 91% | 81 (9%) | 66% of 234 | +4% |
| 6 | 103 | 58% | 43 (42%) | 89% of 937 | -28% |
| 7 | 480 | 77% | 109 (23%) | 94% of 534 | -9% |
| 8 | 536 | 83% | 89 (17%) | 85% of 466 | -3% |
| 9 | 837 | 89% | 90 (11%) | 76% of 289 | +3% |
| 10 | 853 | 92% | 68 (8%) | 66% of 270 | +5% |
| 11 | 679 | 87% | 85 (13%) | 84% of 480 | +1% |
| 12 | 1057 | 90% | 110 (10%) | 51% of 102 | +3% |
| 13 | 745 | 86% | 101 (14%) | 86% of 414 | -0% |
| 14 | 526 | 85% | 77 (15%) | 87% of 633 | -1% |
| 15 | 605 | 80% | 123 (20%) | 93% of 554 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1064 | -5% |
| 18 | 814 | 90% | 81 (10%) | 77% of 345 | +3% |
| 19 | 381 | 88% | 44 (12%) | 88% of 587 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1059)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=417)
- check #6: lower weight: flagged coins die no more often than average (precision 58% vs base 87%, n=103)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=480)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=536)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=837)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=679)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1057)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=745)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=526)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=605)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=381)
