# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 14:59 EST. Labeled coins: 1320 (1147 dead/pulled, 173 still alive). Base dead rate 86.9%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1103 | 87% | 141 (13%) | 66% of 65 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1157 | -65% |
| 3 | 447 | 88% | 53 (12%) | 85% of 727 | +1% |
| 4 | 156 | 96% | 6 (4%) | 84% of 1019 | +9% |
| 5 | 947 | 91% | 82 (9%) | 66% of 239 | +4% |
| 6 | 108 | 62% | 41 (38%) | 88% of 976 | -25% |
| 7 | 505 | 78% | 112 (22%) | 93% of 553 | -9% |
| 8 | 571 | 84% | 94 (16%) | 86% of 478 | -3% |
| 9 | 874 | 89% | 92 (11%) | 76% of 301 | +3% |
| 10 | 891 | 92% | 70 (8%) | 67% of 281 | +5% |
| 11 | 704 | 88% | 81 (12%) | 84% of 504 | +2% |
| 12 | 1102 | 90% | 110 (10%) | 49% of 106 | +3% |
| 13 | 778 | 87% | 100 (13%) | 85% of 430 | +0% |
| 14 | 535 | 87% | 72 (13%) | 86% of 673 | -0% |
| 15 | 623 | 81% | 118 (19%) | 92% of 585 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1109 | -3% |
| 18 | 832 | 91% | 79 (9%) | 77% of 376 | +4% |
| 19 | 398 | 88% | 47 (12%) | 88% of 611 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1103)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=447)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=505)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=571)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=874)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=704)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=778)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=535)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=623)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=398)
