# Last scan 2026-12-13T23:24:24Z - mode: helius (box heartbeat stale (13073 min); budget 20/3000)

```
[fast_scan] 131 candidate mints from 10 source tags; 128 with pair data; 24 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored ORDILINK in 67s
[fast_scan] scored VINE in 78s
[fast_scan] scored Punch in 79s
[fast_scan] scored USQR in 86s
[fast_scan] scored PENGUIN in 110s
# Market scan 2026-12-13 23:24 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,712 (+0.3% 24h), ETH $1,473 (+1.2% 24h), SOL $57.51 (+0.8% 24h)
- Fear & Greed: 7 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -0.3% (mcap $1.63B, vol $206.88M), pump-fun -0.3% (mcap $681.53M, vol $98.13M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 51* | CAUTION | [USQR](https://dexscreener.com/solana/HMXDFEzPN3zwjjKmwpYW6tGqT6scTyxGZ3vAj3LjxK2N) | `HMXDFEzPN3zwjjKmwpYW6tGqT6scTyxGZ3vAj3LjxK2N` | $133.4k | $145.8k | 4.8 h | h24 +245% | #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 52* | SKIP | [ORDILINK](https://dexscreener.com/solana/5yRkPBvmENw8xZ8ckW2PhTsc4i9PDq1Qn9cwMJksETCH) | `5yRkPBvmENw8xZ8ckW2PhTsc4i9PDq1Qn9cwMJksETCH` | $78.0k | $316.8k | 2.5 d | h24 +559% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Punch](https://pump.fun/coin/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | `NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump` | $478.1k | $2.45M | 311.6 d | h24 +6% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders 107,974 (growth n/a: first sighting) |
| 38* | CAUTION | [PENGUIN](https://pump.fun/coin/8Jx8AAHj86wbQgUTjGuj6GTTL5Ps3cqxKRTvpaJApump) | `8Jx8AAHj86wbQgUTjGuj6GTTL5Ps3cqxKRTvpaJApump` | $226.3k | $1.59M | 331.2 d | h24 +74% | #6 unknown (+3); #7 unknown (+3); #11 not checked (+3); GATES FAILED: rug-funder link |
| 42* | CAUTION | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.19M | $7.16M | 690.0 d | h24 +5% | #8 Turnover / bot pattern WARN (+4); #6 unknown (+3); #7 unknown (+3); GATES FAILED: rug-funder link |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [BROK](https://dexscreener.com/solana/2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH) | `2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH` | $55.6k | $334.6k | -23% | +545% | +2811% | 34.2x | churn 34x vol/liq; spike (-23% 1h, +545% 6h) | not scored |
| [snowball](https://pump.fun/coin/Gbu7JAKhTVtGyRryg8cYPiKNhonXpUqbrZuCDjfUpump) | `Gbu7JAKhTVtGyRryg8cYPiKNhonXpUqbrZuCDjfUpump` | $125.0k | $586.3k | -7% | +1289% | +1294% | 4.9x | spike (-7% 1h, +1289% 6h) | not scored |
| [QSATOSHI](https://pump.fun/coin/QVjUFxgy8tNAiKyfEGZmFy2PPiMUpJWmCpjobMGpump) | `QVjUFxgy8tNAiKyfEGZmFy2PPiMUpJWmCpjobMGpump` | $41.2k | $410.6k | +454% | +454% | +454% | 11.5x | thin liq $41.2k; spike (+454% 1h, +454% 6h); < 1h old | not scored |
| [BITCAT](https://dexscreener.com/solana/8WCp1tuMZDSywUNraVEi3E1RgFGKfQQPiuhQqccjETCH) | `8WCp1tuMZDSywUNraVEi3E1RgFGKfQQPiuhQqccjETCH` | $12.0k | $32.0k | +18% | +529% | +436% | 9.6x | thin liq $12.0k; spike (+18% 1h, +529% 6h) | not scored |
| [ASSet](https://pump.fun/coin/318ceNhpGnZfjLMu1GvhmL1SjTYdLGHQvBj6jRMppump) | `318ceNhpGnZfjLMu1GvhmL1SjTYdLGHQvBj6jRMppump` | $17.0k | $78.0k | +177% | +177% | +177% | 8.4x | thin liq $17.0k; spike (+177% 1h, +177% 6h); lopsided buys/sells 6.80; < 1h old | not scored |
| [USQR](https://dexscreener.com/solana/HMXDFEzPN3zwjjKmwpYW6tGqT6scTyxGZ3vAj3LjxK2N) | `HMXDFEzPN3zwjjKmwpYW6tGqT6scTyxGZ3vAj3LjxK2N` | $133.6k | $146.1k | +18% | +245% | +245% | 172.7x | churn 173x vol/liq | 51 |

_Timing: total 183s (discovery 71.4s, screen 1.4s, GT prime 0.5s, scoring 109.8s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/120; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
