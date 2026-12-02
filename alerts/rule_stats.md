# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 15:44 UTC. Labeled coins: 292 (158 dead/pulled, 134 still alive). Base dead rate 54.1%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 271 | 57% | 117 (43%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 57% of 276 | -54% |
| 3 | 99 | 48% | 51 (52%) | 57% of 193 | -6% |
| 5 | 205 | 69% | 63 (31%) | 18% of 87 | +15% |
| 6 | 36 | 17% | 30 (83%) | 59% of 250 | -37% |
| 7 | 194 | 59% | 80 (41%) | 50% of 76 | +5% |
| 8 | 228 | 66% | 77 (34%) | 11% of 64 | +12% |
| 9 | 114 | 43% | 65 (57%) | 61% of 178 | -11% |
| 10 | 175 | 74% | 45 (26%) | 24% of 117 | +20% |
| 11 | 292 | 54% | 134 (46%) | n/a | +0% |
| 12 | 292 | 54% | 134 (46%) | n/a | +0% |
| 13 | 292 | 54% | 134 (46%) | n/a | +0% |
| 14 | 292 | 54% | 134 (46%) | n/a | +0% |
| 15 | 292 | 54% | 134 (46%) | n/a | +0% |
| 16 | 48 | 40% | 29 (60%) | 57% of 244 | -15% |
| 18 | 292 | 54% | 134 (46%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 48% vs base 54%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 17% vs base 54%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 43% vs base 54%, n=114)
- check #10: consider treating WARN like FAIL: strong lift (precision 74% vs base 54%, n=175)
- check #16: lower weight: flagged coins die no more often than average (precision 40% vs base 54%, n=48)
