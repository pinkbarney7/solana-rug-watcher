# Last scan 2026-12-04T07:29:14Z - mode: helius (box heartbeat stale (208 min); budget 50/3000)

```
[fast_scan] 119 candidate mints from 10 source tags; 100 with pair data; 19 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored FSD in 69s
[fast_scan] scored ACT in 77s
[fast_scan] scored ZEC in 78s
[fast_scan] scored CATE in 78s
[fast_scan] scored Warren in 78s
# Market scan 2026-12-04 07:29 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,077 (-9.1% 24h), ETH $1,552 (-1.7% 24h), SOL $67.44 (+1.4% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.9% (mcap $1.81B, vol $652.41M), pump-fun -2.0% (mcap $728.36M, vol $166.51M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $90.5k | $344.2k | 2.3 d | h24 -29% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 53* | SKIP | [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $183.9k | $117.7k | 2.0 h | h24 +179% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.04M | $7.41M | 775.8 d | h24 +18% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,232 (growth n/a: first sighting) |
| 51* | SKIP | [CATE](https://pump.fun/coin/Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump) | `Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump` | $1.69M | $18.14M | 130.6 d | h24 -0% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders 441,508 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.06M | $22.3k | 414.6 d | h24 +28% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,604 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $92.8k | $1.65M | +4% | +1519% | +1519% | 20.5x | spike (+4% 1h, +1519% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $41.2k | $335.9k | -7% | +936% | +936% | 23.6x | thin liq $41.2k; spike (-7% 1h, +936% 6h) | not scored |
| [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $184.4k | $117.9k | +25% | +179% | +179% | 88.7x | churn 89x vol/liq | 53 |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $21.5k | $78.3k | -33% | -66% | +175% | 131.2x | thin liq $21.5k; churn 131x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $31.1k | $203.6k | +0% | +17% | +506% | 15.7x | thin liq $31.1k | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $26.2k | $87.6k | -18% | -62% | +100% | 69.9x | thin liq $26.2k; churn 70x vol/liq | not scored |

_Timing: total 151s (discovery 71.5s, screen 1.2s, GT prime 0.5s, scoring 78.2s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/110; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
