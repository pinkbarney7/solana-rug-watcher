# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 08:02 EST. Labeled coins: 1298 (1132 dead/pulled, 166 still alive). Base dead rate 87.2%. Forward 24h samples so far: 194.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1084 | 87% | 137 (13%) | 69% of 62 | +0% |
| 2 | 27 | 22% | 21 (78%) | 88% of 1136 | -65% |
| 3 | 434 | 88% | 50 (12%) | 85% of 718 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 997 | +9% |
| 5 | 929 | 91% | 79 (9%) | 67% of 235 | +4% |
| 6 | 105 | 62% | 40 (38%) | 89% of 957 | -25% |
| 7 | 493 | 78% | 108 (22%) | 94% of 543 | -9% |
| 8 | 554 | 84% | 90 (16%) | 86% of 473 | -3% |
| 9 | 858 | 90% | 89 (10%) | 77% of 295 | +2% |
| 10 | 877 | 92% | 67 (8%) | 67% of 273 | +5% |
| 11 | 695 | 88% | 81 (12%) | 85% of 491 | +1% |
| 12 | 1083 | 90% | 106 (10%) | 50% of 103 | +3% |
| 13 | 766 | 87% | 99 (13%) | 86% of 420 | -0% |
| 14 | 531 | 87% | 71 (13%) | 87% of 655 | -1% |
| 15 | 615 | 81% | 118 (19%) | 93% of 571 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1087 | -3% |
| 18 | 824 | 90% | 79 (10%) | 78% of 362 | +3% |
| 19 | 388 | 89% | 43 (11%) | 88% of 602 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1084)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=434)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=105)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=493)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=554)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=858)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=695)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=766)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=531)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=615)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=388)
