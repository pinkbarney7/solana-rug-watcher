# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 14:22 UTC. Labeled coins: 292 (164 dead/pulled, 128 still alive). Base dead rate 56.2%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 271 | 59% | 111 (41%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 59% of 276 | -56% |
| 3 | 99 | 54% | 46 (46%) | 58% of 193 | -3% |
| 5 | 205 | 72% | 58 (28%) | 20% of 87 | +16% |
| 6 | 36 | 17% | 30 (83%) | 61% of 250 | -39% |
| 7 | 194 | 59% | 80 (41%) | 58% of 76 | +3% |
| 8 | 228 | 69% | 71 (31%) | 11% of 64 | +13% |
| 9 | 114 | 48% | 59 (52%) | 61% of 178 | -8% |
| 10 | 175 | 74% | 45 (26%) | 29% of 117 | +18% |
| 11 | 292 | 56% | 128 (44%) | n/a | +0% |
| 12 | 292 | 56% | 128 (44%) | n/a | +0% |
| 13 | 292 | 56% | 128 (44%) | n/a | +0% |
| 14 | 292 | 56% | 128 (44%) | n/a | +0% |
| 15 | 292 | 56% | 128 (44%) | n/a | +0% |
| 16 | 48 | 42% | 28 (58%) | 59% of 244 | -14% |
| 18 | 292 | 56% | 128 (44%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 54% vs base 56%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 17% vs base 56%, n=36)
- check #7: lower weight: flagged coins die no more often than average (precision 59% vs base 56%, n=194)
- check #9: lower weight: flagged coins die no more often than average (precision 48% vs base 56%, n=114)
- check #16: lower weight: flagged coins die no more often than average (precision 42% vs base 56%, n=48)
