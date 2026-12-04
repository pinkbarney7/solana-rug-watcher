# Last scan 2026-12-04T08:39:51Z - mode: helius (box heartbeat stale (278 min); budget 120/3000)

```
[fast_scan] 116 candidate mints from 10 source tags; 97 with pair data; 14 >= $50,000 liq; 7 pass survivor pre-gates (10s)
[fast_scan] scored ZEC in 105s
[fast_scan] scored SPCX in 149s
[fast_scan] scored ACT in 165s
# Market scan 2026-12-04 08:39 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,178 (-8.5% 24h), ETH $1,557 (-0.7% 24h), SOL $66.91 (+0.2% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -3.4% (mcap $1.78B, vol $633.33M), pump-fun -1.0% (mcap $722.29M, vol $170.77M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.19M | 775.9 d | h24 +15% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,249 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.91M | $21.5k | 414.7 d | h24 +21% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,615 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.97M | $14.42M | 191.0 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 419,521 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $36.5k | $264.7k | -22% | +716% | +716% | 32.1x | thin liq $36.5k; churn 32x vol/liq; spike (-22% 1h, +716% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $196.0k | $306.2k | +29% | +344% | +344% | 87.6x | churn 88x vol/liq; spike (+29% 1h, +344% 6h) | not scored |
| [Rockstar](https://pump.fun/coin/DvqacbxTUbn9WnFbST1WV3k7aWhwap4iDsnSSrNRpump) | `DvqacbxTUbn9WnFbST1WV3k7aWhwap4iDsnSSrNRpump` | $20.9k | $102.1k | +94% | +268% | +268% | 4.3x | thin liq $20.9k | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $32.0k | $127.9k | +53% | -33% | +192% | 58.3x | thin liq $32.0k; churn 58x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $27.5k | $163.2k | -43% | -2% | +386% | 18.8x | thin liq $27.5k | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $23.2k | $91.3k | +13% | -77% | +221% | 123.3x | thin liq $23.2k; churn 123x vol/liq | not scored |

_Timing: total 183s (discovery 9.0s, screen 1.2s, GT prime 7.5s, scoring 165.4s for 3 coins, 3 newly scored). ~54 Helius credits (smart-money discovery 40). HTTP cache hits 3/85; Helius 429s 49; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
