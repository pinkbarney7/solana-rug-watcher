# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 21:40 EST. Labeled coins: 1311 (1140 dead/pulled, 171 still alive). Base dead rate 87.0%. Forward 24h samples so far: 210.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1096 | 87% | 141 (13%) | 68% of 63 | +0% |
| 2 | 28 | 21% | 22 (79%) | 88% of 1148 | -66% |
| 3 | 441 | 88% | 53 (12%) | 85% of 724 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1010 | +9% |
| 5 | 939 | 91% | 81 (9%) | 66% of 238 | +4% |
| 6 | 107 | 62% | 41 (38%) | 88% of 968 | -25% |
| 7 | 502 | 78% | 111 (22%) | 94% of 547 | -9% |
| 8 | 565 | 84% | 93 (16%) | 86% of 475 | -3% |
| 9 | 866 | 89% | 91 (11%) | 76% of 300 | +3% |
| 10 | 886 | 92% | 71 (8%) | 68% of 277 | +5% |
| 11 | 701 | 88% | 82 (12%) | 84% of 498 | +1% |
| 12 | 1093 | 90% | 108 (10%) | 49% of 106 | +3% |
| 13 | 772 | 87% | 100 (13%) | 85% of 427 | +0% |
| 14 | 534 | 87% | 72 (13%) | 86% of 665 | -0% |
| 15 | 620 | 81% | 118 (19%) | 92% of 579 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1100 | -3% |
| 18 | 828 | 91% | 77 (9%) | 77% of 371 | +4% |
| 19 | 394 | 88% | 47 (12%) | 88% of 607 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1096)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=441)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=107)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=502)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=565)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=866)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=701)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=772)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=534)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=620)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=394)
