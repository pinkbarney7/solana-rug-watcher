# Last scan 2026-12-04T07:02:00Z - mode: helius (box heartbeat stale (181 min); budget 50/3000)

```
[fast_scan] 116 candidate mints from 9 source tags; 99 with pair data; 16 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored ZEC in 67s
[fast_scan] scored CATE in 76s
[fast_scan] scored ACT in 76s
[fast_scan] scored Warren in 77s
# Market scan 2026-12-04 07:01 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,403 (-9.7% 24h), ETH $1,552 (-2.6% 24h), SOL $67.35 (-0.5% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.2% (mcap $1.82B, vol $612.27M), pump-fun -1.4% (mcap $733.27M, vol $158.65M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $88.3k | $322.4k | 2.3 d | h24 -29% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.01M | $6.92M | 775.8 d | h24 +8% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,227 (growth n/a: first sighting) |
| 51* | SKIP | [CATE](https://pump.fun/coin/Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump) | `Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump` | $1.68M | $18.09M | 130.6 d | h24 -3% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders 441,509 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.04M | $22.2k | 414.6 d | h24 +24% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,604 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $99.7k | $1.90M | +33% | +1768% | +1768% | 18.5x | spike (+33% 1h, +1768% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $37.9k | $289.2k | +283% | +792% | +792% | 21.2x | thin liq $37.9k; spike (+283% 1h, +792% 6h) | not scored |
| [ELON](https://pump.fun/coin/CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump) | `CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump` | $25.7k | $139.0k | +92% | +389% | +389% | 13.5x | thin liq $25.7k; spike (+92% 1h, +389% 6h) | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $22.8k | $87.9k | -30% | +209% | +209% | 123.5x | thin liq $22.8k; churn 124x vol/liq | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $22.8k | $67.5k | -44% | -73% | +54% | 79.7x | thin liq $22.8k; churn 80x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $29.1k | $179.6k | +12% | +3% | +435% | 16.4x | thin liq $29.1k | not scored |

_Timing: total 150s (discovery 71.7s, screen 1.2s, GT prime 0.4s, scoring 76.6s for 4 coins, 4 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 6/94; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
