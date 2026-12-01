# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 22:58 EST. Labeled coins: 1278 (1107 dead/pulled, 171 still alive). Base dead rate 86.6%. Forward 24h samples so far: 176.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1066 | 87% | 142 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 87% of 1116 | -68% |
| 3 | 422 | 87% | 54 (13%) | 85% of 710 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 978 | +9% |
| 5 | 910 | 91% | 83 (9%) | 66% of 234 | +4% |
| 6 | 103 | 59% | 42 (41%) | 89% of 939 | -27% |
| 7 | 481 | 78% | 108 (22%) | 94% of 535 | -9% |
| 8 | 541 | 83% | 91 (17%) | 85% of 467 | -3% |
| 9 | 843 | 89% | 92 (11%) | 76% of 290 | +2% |
| 10 | 859 | 92% | 70 (8%) | 66% of 271 | +5% |
| 11 | 683 | 87% | 87 (13%) | 84% of 483 | +1% |
| 12 | 1064 | 89% | 112 (11%) | 51% of 102 | +3% |
| 13 | 751 | 86% | 104 (14%) | 86% of 415 | -0% |
| 14 | 526 | 86% | 76 (14%) | 87% of 640 | -1% |
| 15 | 608 | 80% | 123 (20%) | 93% of 558 | -7% |
| 16 | 97 | 82% | 17 (18%) | 86% of 1069 | -4% |
| 18 | 816 | 90% | 82 (10%) | 77% of 350 | +3% |
| 19 | 383 | 89% | 43 (11%) | 88% of 589 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1066)
- check #3: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=422)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=103)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=481)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=541)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=843)
- check #11: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=683)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1064)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=751)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=526)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=608)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=97)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=383)
