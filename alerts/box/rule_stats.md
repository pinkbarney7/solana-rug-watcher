# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 11:15 EST. Labeled coins: 1315 (1143 dead/pulled, 172 still alive). Base dead rate 86.9%. Forward 24h samples so far: 215.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1099 | 87% | 141 (13%) | 67% of 64 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1152 | -65% |
| 3 | 443 | 88% | 53 (12%) | 85% of 726 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1014 | +9% |
| 5 | 942 | 91% | 81 (9%) | 66% of 239 | +4% |
| 6 | 108 | 62% | 41 (38%) | 88% of 971 | -25% |
| 7 | 503 | 78% | 111 (22%) | 93% of 550 | -9% |
| 8 | 567 | 84% | 93 (16%) | 86% of 477 | -3% |
| 9 | 869 | 90% | 91 (10%) | 76% of 301 | +3% |
| 10 | 887 | 92% | 70 (8%) | 67% of 280 | +5% |
| 11 | 702 | 88% | 81 (12%) | 84% of 501 | +2% |
| 12 | 1097 | 90% | 109 (10%) | 49% of 106 | +3% |
| 13 | 773 | 87% | 99 (13%) | 85% of 430 | +0% |
| 14 | 534 | 87% | 72 (13%) | 86% of 669 | -0% |
| 15 | 621 | 81% | 118 (19%) | 92% of 582 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1104 | -3% |
| 18 | 830 | 91% | 78 (9%) | 77% of 373 | +4% |
| 19 | 396 | 88% | 47 (12%) | 88% of 609 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1099)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=443)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=503)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=567)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=869)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=702)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=773)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=534)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=621)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=396)
