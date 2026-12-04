# Last scan 2026-12-04T09:55:17Z - mode: helius (box heartbeat stale (354 min); budget 204/3000)

```
[fast_scan] 108 candidate mints from 9 source tags; 90 with pair data; 14 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored ACT in 67s
[fast_scan] scored SPCX in 75s
[fast_scan] scored MTC in 76s
[fast_scan] scored ZEC in 76s
# Market scan 2026-12-04 09:55 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,659 (-4.9% 24h), ETH $1,547 (+1.4% 24h), SOL $66.60 (+2.5% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.4% (mcap $1.80B, vol $658.69M), pump-fun +3.8% (mcap $734.88M, vol $176.32M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MTC](https://dexscreener.com/solana/J1nkZvKtPR6DNn8jrKmgHH4jrm8mTc94AUsavYZk99Wj) | `J1nkZvKtPR6DNn8jrKmgHH4jrm8mTc94AUsavYZk99Wj` | $175.8k | $102.4k | 1.3 h | h24 +86% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.03M | $7.30M | 775.9 d | h24 +23% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,261 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.06M | $22.3k | 414.7 d | h24 +27% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,590 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.97M | $14.39M | 191.1 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 419,872 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $43.4k | $364.2k | -16% | +1023% | +1023% | 32.0x | thin liq $43.4k; churn 32x vol/liq; spike (-16% 1h, +1023% 6h) | not scored |
| [SI](https://pump.fun/coin/6upYm27ntuqCpe9P6XvAaGR9PUCVCCHJb45ZPaeLpump) | `6upYm27ntuqCpe9P6XvAaGR9PUCVCCHJb45ZPaeLpump` | $17.8k | $74.2k | +167% | +167% | +167% | 7.3x | thin liq $17.8k; spike (+167% 1h, +167% 6h); < 1h old | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $157.4k | $3.14M | +43% | +113% | +492% | 7.9x | none flagged (still high risk) | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $37.3k | $170.9k | +31% | +8% | +290% | 50.8x | thin liq $37.3k; churn 51x vol/liq | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $21.7k | $79.7k | -17% | -73% | +180% | 133.3x | thin liq $21.7k; churn 133x vol/liq | not scored |
| [MTC](https://dexscreener.com/solana/J1nkZvKtPR6DNn8jrKmgHH4jrm8mTc94AUsavYZk99Wj) | `J1nkZvKtPR6DNn8jrKmgHH4jrm8mTc94AUsavYZk99Wj` | $175.8k | $102.4k | +26% | +86% | +86% | 57.6x | churn 58x vol/liq | 53 |

_Timing: total 149s (discovery 71.7s, screen 1.1s, GT prime 0.4s, scoring 76.1s for 4 coins, 4 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 6/89; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
