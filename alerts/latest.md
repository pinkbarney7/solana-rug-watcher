# Last scan 2026-12-04T09:30:59Z - mode: helius (box heartbeat stale (330 min); budget 184/3000)

```
[fast_scan] 117 candidate mints from 10 source tags; 99 with pair data; 16 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored CATE in 66s
[fast_scan] scored ZEC in 74s
[fast_scan] scored ACT in 75s
# Market scan 2026-12-04 09:30 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,994 (-7.5% 24h), ETH $1,548 (-0.5% 24h), SOL $67.01 (+1.3% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.2% (mcap $1.80B, vol $660.32M), pump-fun +0.5% (mcap $733.44M, vol $175.98M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.05M | $7.56M | 775.9 d | h24 +22% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,257 (growth n/a: first sighting) |
| 51* | SKIP | [CATE](https://pump.fun/coin/Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump) | `Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump` | $1.66M | $17.82M | 130.7 d | h24 +1% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders 441,561 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.04M | $22.1k | 414.7 d | h24 +25% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,600 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $45.0k | $389.0k | +33% | +1100% | +1100% | 30.1x | thin liq $45.0k; churn 30x vol/liq; spike (+33% 1h, +1100% 6h) | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $155.7k | $3.07M | +33% | +101% | +447% | 6.8x | none flagged (still high risk) | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $38.4k | $179.3k | +46% | +47% | +310% | 49.1x | thin liq $38.4k; churn 49x vol/liq | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $23.5k | $92.4k | +13% | -73% | +225% | 122.9x | thin liq $23.5k; churn 123x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $29.2k | $180.4k | +4% | -1% | +437% | 18.3x | thin liq $29.2k | not scored |
| [Banger](https://pump.fun/coin/A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump) | `A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump` | $12.8k | $28.5k | -34% | -36% | -36% | 3.4x | thin liq $12.8k; spike (-34% 1h, -36% 6h) | not scored |

_Timing: total 147s (discovery 71.1s, screen 1.1s, GT prime 0.1s, scoring 74.6s for 3 coins, 3 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 3/73; Helius 429s 40; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
