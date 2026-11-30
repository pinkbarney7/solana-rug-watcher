# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 11:26 EST. Labeled coins: 1265 (1099 dead/pulled, 166 still alive). Base dead rate 86.9%. Forward 24h samples so far: 156.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1053 | 87% | 137 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1103 | -68% |
| 3 | 411 | 88% | 49 (12%) | 85% of 708 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 965 | +9% |
| 5 | 897 | 91% | 78 (9%) | 66% of 234 | +4% |
| 6 | 102 | 59% | 42 (41%) | 89% of 933 | -28% |
| 7 | 478 | 78% | 107 (22%) | 94% of 531 | -9% |
| 8 | 532 | 83% | 88 (17%) | 85% of 464 | -3% |
| 9 | 832 | 89% | 88 (11%) | 76% of 288 | +3% |
| 10 | 847 | 92% | 64 (8%) | 66% of 270 | +6% |
| 11 | 675 | 88% | 82 (12%) | 84% of 478 | +1% |
| 12 | 1051 | 90% | 107 (10%) | 51% of 102 | +3% |
| 13 | 740 | 87% | 99 (13%) | 86% of 413 | -0% |
| 14 | 525 | 85% | 77 (15%) | 87% of 628 | -2% |
| 15 | 602 | 80% | 121 (20%) | 93% of 551 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1058 | -5% |
| 18 | 814 | 90% | 82 (10%) | 78% of 339 | +3% |
| 19 | 378 | 89% | 42 (11%) | 88% of 585 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1053)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=411)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=102)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=478)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=532)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=832)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=675)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1051)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=740)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=525)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=602)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=378)
