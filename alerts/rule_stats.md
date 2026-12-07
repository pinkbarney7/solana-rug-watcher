# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-07 04:37 UTC. Labeled coins: 318 (188 dead/pulled, 130 still alive). Base dead rate 59.1%. Forward 24h samples so far: 210.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 295 | 62% | 111 (38%) | 14% of 21 | +3% |
| 2 | 17 | 0% | 17 (100%) | 62% of 301 | -59% |
| 3 | 105 | 54% | 48 (46%) | 62% of 213 | -5% |
| 5 | 225 | 76% | 54 (24%) | 18% of 93 | +17% |
| 6 | 40 | 20% | 32 (80%) | 64% of 272 | -39% |
| 7 | 216 | 61% | 85 (39%) | 63% of 79 | +2% |
| 8 | 251 | 71% | 73 (29%) | 15% of 67 | +12% |
| 9 | 124 | 52% | 59 (48%) | 63% of 194 | -7% |
| 10 | 194 | 76% | 46 (24%) | 32% of 124 | +17% |
| 11 | 318 | 59% | 130 (41%) | n/a | +0% |
| 12 | 318 | 59% | 130 (41%) | n/a | +0% |
| 13 | 318 | 59% | 130 (41%) | n/a | +0% |
| 14 | 318 | 59% | 130 (41%) | n/a | +0% |
| 15 | 318 | 59% | 130 (41%) | n/a | +0% |
| 16 | 49 | 49% | 25 (51%) | 61% of 269 | -10% |
| 18 | 318 | 59% | 130 (41%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 54% vs base 59%, n=105)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 59%, n=40)
- check #7: lower weight: flagged coins die no more often than average (precision 61% vs base 59%, n=216)
- check #9: lower weight: flagged coins die no more often than average (precision 52% vs base 59%, n=124)
- check #16: lower weight: flagged coins die no more often than average (precision 49% vs base 59%, n=49)
