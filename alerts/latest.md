# Last scan 2026-12-04T10:14:22Z - mode: helius (box heartbeat stale (373 min); budget 204/3000)

```
[fast_scan] 120 candidate mints from 9 source tags; 101 with pair data; 20 >= $50,000 liq; 7 pass survivor pre-gates (72s)
[fast_scan] scored ACT in 66s
[fast_scan] scored ZEC in 74s
[fast_scan] scored SPCX in 74s
# Market scan 2026-12-04 10:14 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,408 (-6.4% 24h), ETH $1,545 (+0.5% 24h), SOL $66.74 (+1.4% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.7% (mcap $1.79B, vol $628.20M), pump-fun +3.4% (mcap $732.25M, vol $177.04M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.11M | 775.9 d | h24 +18% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,260 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.07M | $22.3k | 414.7 d | h24 +25% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,699 (growth n/a: first sighting) |
| 77* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $9.23B | $14.48M | 191.1 d | h24 +2003263% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); GATES FAILED: authorities, rug-funder link; holders 419,872 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $57.4k | $619.4k | +39% | +1810% | +1810% | 26.5x | churn 26x vol/liq; spike (+39% 1h, +1810% 6h) | not scored |
| [SI](https://pump.fun/coin/6upYm27ntuqCpe9P6XvAaGR9PUCVCCHJb45ZPaeLpump) | `6upYm27ntuqCpe9P6XvAaGR9PUCVCCHJb45ZPaeLpump` | $25.1k | $135.8k | +389% | +389% | +389% | 9.8x | thin liq $25.1k; spike (+389% 1h, +389% 6h); < 1h old | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $149.8k | $2.83M | +10% | +107% | +523% | 8.8x | none flagged (still high risk) | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $38.4k | $180.7k | +22% | +34% | +313% | 49.6x | thin liq $38.4k; churn 50x vol/liq | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $20.5k | $71.8k | -19% | -75% | +152% | 141.1x | thin liq $20.5k; churn 141x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $28.7k | $174.4k | -6% | +4% | +419% | 19.7x | thin liq $28.7k | not scored |

_Timing: total 147s (discovery 70.9s, screen 1.1s, GT prime 0.2s, scoring 74.4s for 3 coins, 3 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 3/73; Helius 429s 40; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
