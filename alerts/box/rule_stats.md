# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 14:03 EST. Labeled coins: 1304 (1134 dead/pulled, 170 still alive). Base dead rate 87.0%. Forward 24h samples so far: 202.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1089 | 87% | 140 (13%) | 68% of 63 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1141 | -66% |
| 3 | 437 | 88% | 51 (12%) | 85% of 721 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1003 | +9% |
| 5 | 932 | 91% | 80 (9%) | 66% of 238 | +4% |
| 6 | 106 | 61% | 41 (39%) | 88% of 962 | -26% |
| 7 | 497 | 78% | 110 (22%) | 94% of 545 | -9% |
| 8 | 558 | 84% | 92 (16%) | 86% of 475 | -3% |
| 9 | 861 | 90% | 90 (10%) | 76% of 298 | +3% |
| 10 | 880 | 92% | 69 (8%) | 67% of 276 | +5% |
| 11 | 697 | 88% | 81 (12%) | 84% of 495 | +1% |
| 12 | 1086 | 90% | 107 (10%) | 49% of 106 | +3% |
| 13 | 768 | 87% | 99 (13%) | 85% of 424 | +0% |
| 14 | 533 | 86% | 72 (14%) | 86% of 659 | -0% |
| 15 | 618 | 81% | 119 (19%) | 93% of 574 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1093 | -3% |
| 18 | 825 | 91% | 78 (9%) | 77% of 367 | +4% |
| 19 | 391 | 88% | 46 (12%) | 88% of 604 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1089)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=437)
- check #6: lower weight: flagged coins die no more often than average (precision 61% vs base 87%, n=106)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=497)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=558)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=861)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=697)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=768)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=533)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=618)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=391)
