# Last scan 2026-12-04T11:03:04Z - mode: helius (box heartbeat stale (421 min); budget 224/3000)

```
[fast_scan] 116 candidate mints from 10 source tags; 94 with pair data; 16 >= $50,000 liq; 6 pass survivor pre-gates (64s)
[fast_scan] scored SPCX in 88s
[fast_scan] scored ZEC in 112s
[fast_scan] scored ACT in 150s
# Market scan 2026-12-04 11:03 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,194 (-3.2% 24h), ETH $1,568 (+3.0% 24h), SOL $67.11 (+4.0% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.4% (mcap $1.80B, vol $612.74M), pump-fun +4.1% (mcap $736.30M, vol $168.44M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.01M | $7.05M | 776.0 d | h24 +18% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,265 (growth n/a: first sighting) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $5.00M | $14.47M | 191.1 d | h24 -2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 420,068 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.12M | $22.7k | 414.8 d | h24 +29% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,708 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $55.5k | $569.1k | +22% | +1655% | +1655% | 31.1x | churn 31x vol/liq; spike (+22% 1h, +1655% 6h) | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $38.6k | $180.2k | +16% | +84% | +312% | 49.6x | thin liq $38.6k; churn 50x vol/liq | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $150.7k | $2.84M | -3% | +89% | +393% | 9.1x | none flagged (still high risk) | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $27.6k | $160.3k | -12% | +4% | +377% | 21.4x | thin liq $27.6k | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $19.7k | $65.9k | -4% | -58% | +132% | 147.5x | thin liq $19.7k; churn 147x vol/liq | not scored |
| [STRK](https://dexscreener.com/solana/HsRpHQn6VbyMs5b5j5SV6xQ2VvpvvCCzu19GjytVSCoz) | `HsRpHQn6VbyMs5b5j5SV6xQ2VvpvvCCzu19GjytVSCoz` | $90.7k | $264.18M | +3% | +4% | +8% | 55.7x | liq/mcap 0.0%; churn 56x vol/liq | not scored |

_Timing: total 215s (discovery 62.8s, screen 1.4s, GT prime 0.2s, scoring 150.3s for 3 coins, 3 newly scored). ~66 Helius credits (smart-money discovery 30). HTTP cache hits 3/91; Helius 429s 43; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
