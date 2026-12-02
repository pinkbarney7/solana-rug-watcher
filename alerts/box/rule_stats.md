# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 17:55 EST. Labeled coins: 1307 (1136 dead/pulled, 171 still alive). Base dead rate 86.9%. Forward 24h samples so far: 203.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1092 | 87% | 141 (13%) | 68% of 63 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1144 | -65% |
| 3 | 438 | 88% | 52 (12%) | 85% of 723 | +1% |
| 4 | 156 | 96% | 6 (4%) | 84% of 1006 | +9% |
| 5 | 935 | 91% | 81 (9%) | 66% of 238 | +4% |
| 6 | 106 | 61% | 41 (39%) | 88% of 965 | -26% |
| 7 | 499 | 78% | 110 (22%) | 93% of 546 | -9% |
| 8 | 561 | 83% | 93 (17%) | 86% of 475 | -3% |
| 9 | 862 | 89% | 91 (11%) | 76% of 300 | +3% |
| 10 | 883 | 92% | 70 (8%) | 67% of 276 | +5% |
| 11 | 697 | 88% | 81 (12%) | 84% of 498 | +1% |
| 12 | 1089 | 90% | 108 (10%) | 49% of 106 | +3% |
| 13 | 769 | 87% | 100 (13%) | 85% of 426 | +0% |
| 14 | 534 | 86% | 73 (14%) | 87% of 661 | -1% |
| 15 | 618 | 81% | 119 (19%) | 93% of 577 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1096 | -3% |
| 18 | 827 | 91% | 78 (9%) | 77% of 368 | +4% |
| 19 | 392 | 88% | 47 (12%) | 88% of 606 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1092)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=438)
- check #6: lower weight: flagged coins die no more often than average (precision 61% vs base 87%, n=106)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=499)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=561)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=862)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=697)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=769)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=534)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=618)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=392)
