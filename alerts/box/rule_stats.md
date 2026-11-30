# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 08:19 EST. Labeled coins: 1262 (1097 dead/pulled, 165 still alive). Base dead rate 86.9%. Forward 24h samples so far: 155.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1050 | 87% | 136 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1100 | -68% |
| 3 | 408 | 88% | 48 (12%) | 85% of 708 | +1% |
| 4 | 155 | 95% | 7 (5%) | 85% of 962 | +9% |
| 5 | 894 | 91% | 77 (9%) | 66% of 234 | +4% |
| 6 | 102 | 59% | 42 (41%) | 89% of 931 | -28% |
| 7 | 477 | 78% | 107 (22%) | 94% of 530 | -9% |
| 8 | 530 | 83% | 88 (17%) | 86% of 463 | -4% |
| 9 | 829 | 90% | 87 (10%) | 76% of 288 | +3% |
| 10 | 844 | 93% | 63 (7%) | 66% of 270 | +6% |
| 11 | 672 | 88% | 81 (12%) | 84% of 478 | +1% |
| 12 | 1048 | 90% | 106 (10%) | 51% of 102 | +3% |
| 13 | 738 | 87% | 98 (13%) | 86% of 412 | -0% |
| 14 | 523 | 85% | 77 (15%) | 87% of 627 | -2% |
| 15 | 602 | 80% | 121 (20%) | 94% of 548 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1055 | -5% |
| 18 | 814 | 90% | 82 (10%) | 78% of 336 | +3% |
| 19 | 376 | 89% | 42 (11%) | 88% of 585 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1050)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=408)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=102)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=477)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=530)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=829)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=672)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1048)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=738)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=523)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=602)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=376)
