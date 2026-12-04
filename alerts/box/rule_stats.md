# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 20:33 EST. Labeled coins: 1323 (1151 dead/pulled, 172 still alive). Base dead rate 87.0%. Forward 24h samples so far: 221.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1106 | 87% | 140 (13%) | 66% of 65 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1160 | -66% |
| 3 | 449 | 88% | 52 (12%) | 85% of 728 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1022 | +9% |
| 5 | 950 | 91% | 81 (9%) | 66% of 239 | +4% |
| 6 | 108 | 62% | 41 (38%) | 88% of 979 | -25% |
| 7 | 508 | 78% | 112 (22%) | 94% of 553 | -9% |
| 8 | 574 | 84% | 93 (16%) | 86% of 478 | -3% |
| 9 | 876 | 90% | 91 (10%) | 76% of 302 | +3% |
| 10 | 894 | 92% | 69 (8%) | 67% of 281 | +5% |
| 11 | 707 | 89% | 81 (11%) | 84% of 504 | +2% |
| 12 | 1105 | 90% | 109 (10%) | 49% of 106 | +3% |
| 13 | 781 | 87% | 99 (13%) | 85% of 430 | +0% |
| 14 | 535 | 87% | 71 (13%) | 86% of 676 | -0% |
| 15 | 623 | 81% | 118 (19%) | 92% of 588 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1112 | -3% |
| 18 | 833 | 91% | 79 (9%) | 78% of 378 | +4% |
| 19 | 398 | 88% | 46 (12%) | 88% of 614 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1106)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=449)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=508)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=574)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=876)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=707)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=781)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=535)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=623)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=398)
