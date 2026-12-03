# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 07:45 EST. Labeled coins: 1313 (1141 dead/pulled, 172 still alive). Base dead rate 86.9%. Forward 24h samples so far: 212.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1097 | 87% | 141 (13%) | 67% of 64 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1150 | -65% |
| 3 | 442 | 88% | 53 (12%) | 85% of 725 | +1% |
| 4 | 156 | 96% | 6 (4%) | 84% of 1012 | +9% |
| 5 | 940 | 91% | 81 (9%) | 66% of 239 | +4% |
| 6 | 107 | 62% | 41 (38%) | 88% of 970 | -25% |
| 7 | 503 | 78% | 112 (22%) | 94% of 548 | -9% |
| 8 | 565 | 84% | 93 (16%) | 86% of 477 | -3% |
| 9 | 867 | 90% | 91 (10%) | 76% of 301 | +3% |
| 10 | 887 | 92% | 71 (8%) | 67% of 278 | +5% |
| 11 | 701 | 88% | 82 (12%) | 84% of 500 | +1% |
| 12 | 1095 | 90% | 109 (10%) | 49% of 106 | +3% |
| 13 | 773 | 87% | 100 (13%) | 85% of 428 | +0% |
| 14 | 534 | 87% | 72 (13%) | 86% of 667 | -0% |
| 15 | 620 | 81% | 118 (19%) | 92% of 581 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1102 | -3% |
| 18 | 829 | 91% | 77 (9%) | 77% of 372 | +4% |
| 19 | 395 | 88% | 47 (12%) | 88% of 608 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1097)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=442)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=107)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=503)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=565)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=867)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=701)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=773)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=534)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=620)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=395)
