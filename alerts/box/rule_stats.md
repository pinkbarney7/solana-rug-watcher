# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 21:47 EST. Labeled coins: 1277 (1105 dead/pulled, 172 still alive). Base dead rate 86.5%. Forward 24h samples so far: 175.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1065 | 87% | 143 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 87% of 1115 | -68% |
| 3 | 421 | 87% | 55 (13%) | 85% of 710 | +0% |
| 4 | 155 | 95% | 7 (5%) | 84% of 977 | +9% |
| 5 | 909 | 91% | 84 (9%) | 66% of 234 | +4% |
| 6 | 103 | 59% | 42 (41%) | 89% of 939 | -27% |
| 7 | 481 | 78% | 108 (22%) | 94% of 535 | -9% |
| 8 | 541 | 83% | 92 (17%) | 85% of 466 | -4% |
| 9 | 842 | 89% | 93 (11%) | 76% of 290 | +2% |
| 10 | 858 | 92% | 71 (8%) | 66% of 271 | +5% |
| 11 | 682 | 87% | 86 (13%) | 84% of 483 | +1% |
| 12 | 1063 | 89% | 113 (11%) | 51% of 102 | +3% |
| 13 | 750 | 86% | 104 (14%) | 86% of 415 | -0% |
| 14 | 526 | 86% | 76 (14%) | 86% of 639 | -1% |
| 15 | 608 | 80% | 123 (20%) | 93% of 557 | -7% |
| 16 | 97 | 82% | 17 (18%) | 86% of 1068 | -4% |
| 18 | 816 | 90% | 82 (10%) | 77% of 349 | +3% |
| 19 | 383 | 89% | 43 (11%) | 88% of 588 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 86%, n=1065)
- check #3: lower weight: flagged coins die no more often than average (precision 87% vs base 86%, n=421)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 86%, n=103)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 86%, n=481)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 86%, n=541)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 86%, n=842)
- check #11: lower weight: flagged coins die no more often than average (precision 87% vs base 86%, n=682)
- check #12: lower weight: flagged coins die no more often than average (precision 89% vs base 86%, n=1063)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 86%, n=750)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 86%, n=526)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 86%, n=608)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 86%, n=97)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 86%, n=383)
