# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-28 14:28 EST. Labeled coins: 1234 (1070 dead/pulled, 164 still alive). Base dead rate 86.7%. Forward 24h samples so far: 136.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1022 | 87% | 134 (13%) | 67% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1072 | -68% |
| 3 | 391 | 88% | 46 (12%) | 84% of 697 | +2% |
| 4 | 153 | 95% | 8 (5%) | 84% of 936 | +8% |
| 5 | 867 | 91% | 74 (9%) | 65% of 233 | +5% |
| 6 | 100 | 58% | 42 (42%) | 88% of 922 | -29% |
| 7 | 472 | 77% | 110 (23%) | 94% of 524 | -10% |
| 8 | 509 | 83% | 86 (17%) | 85% of 456 | -4% |
| 9 | 807 | 90% | 83 (10%) | 74% of 282 | +3% |
| 10 | 823 | 92% | 62 (8%) | 65% of 263 | +6% |
| 11 | 650 | 88% | 77 (12%) | 83% of 472 | +1% |
| 12 | 1020 | 90% | 104 (10%) | 50% of 102 | +3% |
| 13 | 719 | 87% | 93 (13%) | 85% of 403 | +0% |
| 14 | 509 | 85% | 74 (15%) | 87% of 613 | -1% |
| 15 | 590 | 79% | 121 (21%) | 94% of 532 | -7% |
| 16 | 95 | 81% | 18 (19%) | 87% of 1027 | -6% |
| 18 | 800 | 90% | 81 (10%) | 77% of 322 | +3% |
| 19 | 370 | 88% | 45 (12%) | 88% of 574 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1022)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=391)
- check #6: lower weight: flagged coins die no more often than average (precision 58% vs base 87%, n=100)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=472)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=509)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=650)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=719)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=509)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=590)
- check #16: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=370)
