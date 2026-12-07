# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-07 16:11 UTC. Labeled coins: 319 (190 dead/pulled, 129 still alive). Base dead rate 59.6%. Forward 24h samples so far: 210.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 296 | 63% | 110 (37%) | 14% of 21 | +3% |
| 2 | 17 | 0% | 17 (100%) | 63% of 302 | -60% |
| 3 | 106 | 56% | 47 (44%) | 62% of 213 | -4% |
| 5 | 226 | 77% | 53 (23%) | 18% of 93 | +17% |
| 6 | 41 | 20% | 33 (80%) | 65% of 272 | -40% |
| 7 | 216 | 61% | 85 (39%) | 65% of 80 | +1% |
| 8 | 252 | 71% | 72 (29%) | 15% of 67 | +12% |
| 9 | 125 | 54% | 58 (46%) | 63% of 194 | -6% |
| 10 | 194 | 76% | 46 (24%) | 34% of 125 | +17% |
| 11 | 319 | 60% | 129 (40%) | n/a | +0% |
| 12 | 319 | 60% | 129 (40%) | n/a | +0% |
| 13 | 319 | 60% | 129 (40%) | n/a | +0% |
| 14 | 319 | 60% | 129 (40%) | n/a | +0% |
| 15 | 319 | 60% | 129 (40%) | n/a | +0% |
| 16 | 49 | 49% | 25 (51%) | 61% of 270 | -11% |
| 18 | 319 | 60% | 129 (40%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 56% vs base 60%, n=106)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 60%, n=41)
- check #7: lower weight: flagged coins die no more often than average (precision 61% vs base 60%, n=216)
- check #9: lower weight: flagged coins die no more often than average (precision 54% vs base 60%, n=125)
- check #16: lower weight: flagged coins die no more often than average (precision 49% vs base 60%, n=49)
