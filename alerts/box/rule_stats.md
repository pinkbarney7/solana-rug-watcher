# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 10:12 EST. Labeled coins: 1314 (1141 dead/pulled, 173 still alive). Base dead rate 86.8%. Forward 24h samples so far: 215.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1098 | 87% | 142 (13%) | 67% of 64 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1151 | -65% |
| 3 | 443 | 88% | 54 (12%) | 85% of 725 | +1% |
| 4 | 156 | 96% | 6 (4%) | 84% of 1013 | +9% |
| 5 | 941 | 91% | 82 (9%) | 66% of 239 | +4% |
| 6 | 107 | 62% | 41 (38%) | 88% of 971 | -25% |
| 7 | 503 | 78% | 112 (22%) | 93% of 549 | -9% |
| 8 | 566 | 83% | 94 (17%) | 86% of 477 | -3% |
| 9 | 868 | 89% | 92 (11%) | 76% of 301 | +3% |
| 10 | 887 | 92% | 71 (8%) | 67% of 279 | +5% |
| 11 | 701 | 88% | 82 (12%) | 84% of 501 | +1% |
| 12 | 1096 | 90% | 110 (10%) | 49% of 106 | +3% |
| 13 | 773 | 87% | 100 (13%) | 85% of 429 | +0% |
| 14 | 534 | 87% | 72 (13%) | 86% of 668 | -0% |
| 15 | 620 | 81% | 118 (19%) | 92% of 582 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1103 | -3% |
| 18 | 830 | 91% | 78 (9%) | 77% of 372 | +4% |
| 19 | 395 | 88% | 47 (12%) | 88% of 609 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1098)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=443)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=107)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=503)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=566)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=868)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=701)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=773)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=534)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=620)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=395)
