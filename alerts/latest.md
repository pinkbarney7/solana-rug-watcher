# Last scan 2026-12-04T08:27:27Z - mode: helius (box heartbeat stale (266 min); budget 100/3000)

```
[fast_scan] 114 candidate mints from 9 source tags; 96 with pair data; 19 >= $50,000 liq; 8 pass survivor pre-gates (72s)
[fast_scan] scored ZEC in 67s
[fast_scan] scored BANANAS31 in 75s
[fast_scan] scored ACT in 76s
[fast_scan] scored FSD in 76s
# Market scan 2026-12-04 08:27 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,401 (-10.3% 24h), ETH $1,541 (-2.4% 24h), SOL $66.45 (-0.7% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.8% (mcap $1.79B, vol $631.07M), pump-fun -1.0% (mcap $725.73M, vol $171.40M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 56* | SKIP | [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $164.3k | $141.4k | 3.0 h | h24 +235% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.04M | $7.48M | 775.9 d | h24 +19% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,249 (growth n/a: first sighting) |
| 57* | SKIP | [BANANAS31](https://dexscreener.com/solana/35zRL2QxCAUACQpHq2genasijr9TycwM3N14315GFGjW) | `35zRL2QxCAUACQpHq2genasijr9TycwM3N14315GFGjW` | $7.93M | $8.08M | 112.7 d | h24 -0% | #16 Exit liquidity (Jupiter quotes) FAIL (+24); #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); GATES FAILED: rug-funder link, exit test; holders 30 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.90M | $21.7k | 414.7 d | h24 +22% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,615 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $34.2k | $234.2k | -36% | +622% | +622% | 33.6x | thin liq $34.2k; churn 34x vol/liq; spike (-36% 1h, +622% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $191.3k | $293.7k | +32% | +326% | +326% | 87.3x | churn 87x vol/liq; spike (+32% 1h, +326% 6h) | not scored |
| [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $164.3k | $141.4k | +20% | +235% | +235% | 148.1x | churn 148x vol/liq | 56 |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $31.6k | $125.5k | +35% | -29% | +187% | 59.0x | thin liq $31.6k; churn 59x vol/liq | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $22.1k | $83.0k | -9% | -79% | +192% | 129.4x | thin liq $22.1k; churn 129x vol/liq | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $133.3k | $2.28M | +24% | +65% | +316% | 6.3x | none flagged (still high risk) | not scored |

_Timing: total 149s (discovery 71.2s, screen 1.1s, GT prime 0.4s, scoring 76.2s for 4 coins, 4 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 4/89; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
