# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 18:06 EST. Labeled coins: 1308 (1136 dead/pulled, 172 still alive). Base dead rate 86.9%. Forward 24h samples so far: 206.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1093 | 87% | 142 (13%) | 68% of 63 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1145 | -65% |
| 3 | 439 | 88% | 53 (12%) | 85% of 723 | +1% |
| 4 | 156 | 96% | 6 (4%) | 84% of 1007 | +9% |
| 5 | 936 | 91% | 82 (9%) | 66% of 238 | +4% |
| 6 | 106 | 61% | 41 (39%) | 88% of 966 | -26% |
| 7 | 500 | 78% | 111 (22%) | 93% of 546 | -9% |
| 8 | 562 | 83% | 94 (17%) | 86% of 475 | -4% |
| 9 | 863 | 89% | 92 (11%) | 76% of 300 | +2% |
| 10 | 884 | 92% | 71 (8%) | 67% of 276 | +5% |
| 11 | 698 | 88% | 82 (12%) | 84% of 498 | +1% |
| 12 | 1090 | 90% | 109 (10%) | 49% of 106 | +3% |
| 13 | 770 | 87% | 101 (13%) | 85% of 426 | +0% |
| 14 | 534 | 86% | 73 (14%) | 86% of 662 | -1% |
| 15 | 618 | 81% | 119 (19%) | 92% of 578 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1097 | -3% |
| 18 | 827 | 91% | 78 (9%) | 77% of 369 | +4% |
| 19 | 392 | 88% | 47 (12%) | 88% of 606 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1093)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=439)
- check #6: lower weight: flagged coins die no more often than average (precision 61% vs base 87%, n=106)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=500)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=562)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=863)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=698)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=770)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=534)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=618)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=392)
