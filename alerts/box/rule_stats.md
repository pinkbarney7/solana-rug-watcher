# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 19:53 EST. Labeled coins: 1322 (1151 dead/pulled, 171 still alive). Base dead rate 87.1%. Forward 24h samples so far: 220.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1105 | 87% | 139 (13%) | 66% of 65 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1159 | -66% |
| 3 | 448 | 89% | 51 (11%) | 85% of 728 | +2% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1021 | +9% |
| 5 | 949 | 92% | 80 (8%) | 66% of 239 | +5% |
| 6 | 108 | 62% | 41 (38%) | 89% of 978 | -25% |
| 7 | 507 | 78% | 111 (22%) | 94% of 553 | -9% |
| 8 | 573 | 84% | 92 (16%) | 86% of 478 | -3% |
| 9 | 875 | 90% | 90 (10%) | 76% of 302 | +3% |
| 10 | 893 | 92% | 68 (8%) | 67% of 281 | +5% |
| 11 | 706 | 89% | 80 (11%) | 84% of 504 | +2% |
| 12 | 1104 | 90% | 108 (10%) | 49% of 106 | +3% |
| 13 | 780 | 87% | 98 (13%) | 85% of 430 | +0% |
| 14 | 535 | 87% | 71 (13%) | 87% of 675 | -0% |
| 15 | 623 | 81% | 118 (19%) | 93% of 587 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1111 | -3% |
| 18 | 833 | 91% | 79 (9%) | 78% of 377 | +3% |
| 19 | 398 | 88% | 46 (12%) | 88% of 613 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1105)
- check #3: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=448)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=507)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=573)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=875)
- check #11: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=706)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=780)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=535)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=623)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=398)
