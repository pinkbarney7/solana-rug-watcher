# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 20:13 EST. Labeled coins: 1272 (1103 dead/pulled, 169 still alive). Base dead rate 86.7%. Forward 24h samples so far: 170.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1060 | 87% | 140 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1110 | -68% |
| 3 | 417 | 88% | 52 (12%) | 85% of 709 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 972 | +9% |
| 5 | 904 | 91% | 81 (9%) | 66% of 234 | +4% |
| 6 | 103 | 58% | 43 (42%) | 89% of 938 | -28% |
| 7 | 480 | 77% | 109 (23%) | 94% of 535 | -9% |
| 8 | 537 | 83% | 89 (17%) | 85% of 466 | -3% |
| 9 | 838 | 89% | 90 (11%) | 76% of 289 | +3% |
| 10 | 853 | 92% | 68 (8%) | 66% of 271 | +5% |
| 11 | 679 | 87% | 85 (13%) | 84% of 481 | +1% |
| 12 | 1058 | 90% | 110 (10%) | 51% of 102 | +3% |
| 13 | 745 | 86% | 101 (14%) | 86% of 415 | -0% |
| 14 | 526 | 85% | 77 (15%) | 87% of 634 | -1% |
| 15 | 606 | 80% | 123 (20%) | 93% of 554 | -7% |
| 16 | 96 | 82% | 17 (18%) | 87% of 1064 | -4% |
| 18 | 814 | 90% | 81 (10%) | 77% of 346 | +3% |
| 19 | 382 | 88% | 44 (12%) | 88% of 587 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1060)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=417)
- check #6: lower weight: flagged coins die no more often than average (precision 58% vs base 87%, n=103)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=480)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=537)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=838)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=679)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1058)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=745)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=526)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=606)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=96)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=382)
