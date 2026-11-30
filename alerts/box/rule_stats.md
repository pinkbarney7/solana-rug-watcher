# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 13:36 EST. Labeled coins: 1268 (1101 dead/pulled, 167 still alive). Base dead rate 86.8%. Forward 24h samples so far: 161.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1056 | 87% | 138 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1106 | -68% |
| 3 | 414 | 88% | 50 (12%) | 85% of 708 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 968 | +9% |
| 5 | 900 | 91% | 79 (9%) | 66% of 234 | +4% |
| 6 | 102 | 59% | 42 (41%) | 89% of 936 | -28% |
| 7 | 479 | 77% | 108 (23%) | 94% of 533 | -9% |
| 8 | 535 | 83% | 89 (17%) | 85% of 464 | -3% |
| 9 | 835 | 89% | 89 (11%) | 76% of 288 | +3% |
| 10 | 850 | 92% | 65 (8%) | 66% of 270 | +6% |
| 11 | 677 | 88% | 83 (12%) | 84% of 479 | +1% |
| 12 | 1054 | 90% | 108 (10%) | 51% of 102 | +3% |
| 13 | 743 | 87% | 100 (13%) | 86% of 413 | -0% |
| 14 | 525 | 85% | 77 (15%) | 87% of 631 | -1% |
| 15 | 603 | 80% | 121 (20%) | 93% of 553 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1061 | -5% |
| 18 | 814 | 90% | 82 (10%) | 78% of 342 | +3% |
| 19 | 379 | 89% | 42 (11%) | 88% of 586 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1056)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=414)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=102)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=479)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=535)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=835)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=677)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1054)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=743)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=525)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=603)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=379)
