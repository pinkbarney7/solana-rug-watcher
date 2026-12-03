# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 12:32 EST. Labeled coins: 1316 (1144 dead/pulled, 172 still alive). Base dead rate 86.9%. Forward 24h samples so far: 216.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1100 | 87% | 141 (13%) | 67% of 64 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1153 | -66% |
| 3 | 444 | 88% | 53 (12%) | 85% of 726 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1015 | +9% |
| 5 | 943 | 91% | 81 (9%) | 66% of 239 | +4% |
| 6 | 108 | 62% | 41 (38%) | 88% of 972 | -25% |
| 7 | 503 | 78% | 111 (22%) | 93% of 551 | -9% |
| 8 | 568 | 84% | 93 (16%) | 86% of 477 | -3% |
| 9 | 870 | 90% | 91 (10%) | 76% of 301 | +3% |
| 10 | 888 | 92% | 70 (8%) | 67% of 280 | +5% |
| 11 | 703 | 88% | 81 (12%) | 84% of 501 | +2% |
| 12 | 1098 | 90% | 109 (10%) | 49% of 106 | +3% |
| 13 | 774 | 87% | 99 (13%) | 85% of 430 | +0% |
| 14 | 535 | 87% | 72 (13%) | 86% of 669 | -0% |
| 15 | 622 | 81% | 118 (19%) | 92% of 582 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1105 | -3% |
| 18 | 830 | 91% | 78 (9%) | 77% of 374 | +4% |
| 19 | 396 | 88% | 47 (12%) | 88% of 610 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1100)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=444)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=503)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=568)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=870)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=703)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=774)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=535)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=622)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=396)
