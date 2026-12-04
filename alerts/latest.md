# Last scan 2026-12-04T10:41:16Z - mode: helius (box heartbeat stale (400 min); budget 224/3000)

```
[fast_scan] 115 candidate mints from 9 source tags; 95 with pair data; 17 >= $50,000 liq; 7 pass survivor pre-gates (74s)
[fast_scan] scored ACT in 66s
[fast_scan] scored ZEC in 74s
[fast_scan] scored SPCX in 74s
# Market scan 2026-12-04 10:41 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,392 (-3.3% 24h), ETH $1,574 (+3.1% 24h), SOL $67.53 (+3.9% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.7% (mcap $1.81B, vol $625.72M), pump-fun +4.4% (mcap $739.50M, vol $169.71M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $992.3k | $6.71M | 776.0 d | h24 +13% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,262 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.23M | $23.0k | 414.7 d | h24 +30% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,699 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $5.01M | $14.50M | 191.1 d | h24 -2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 419,867 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $52.1k | $502.9k | +21% | +1451% | +1451% | 32.3x | churn 32x vol/liq; spike (+21% 1h, +1451% 6h) | not scored |
| [PATRICK](https://pump.fun/coin/J42RjYeaLX7t7GJx6wpsVWisJ3xu2a7rRNMrRH45pump) | `J42RjYeaLX7t7GJx6wpsVWisJ3xu2a7rRNMrRH45pump` | $13.2k | $29.0k | +14% | +1022% | +1022% | 3.9x | thin liq $13.2k; spike (+14% 1h, +1022% 6h) | not scored |
| [Banger](https://pump.fun/coin/A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump) | `A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump` | $19.8k | $61.1k | +119% | +37% | +37% | 5.5x | thin liq $19.8k; spike (+119% 1h, +37% 6h) | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $36.8k | $164.0k | -13% | +34% | +275% | 51.9x | thin liq $36.8k; churn 52x vol/liq | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $148.3k | $2.74M | -7% | +77% | +375% | 9.0x | none flagged (still high risk) | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $29.2k | $178.0k | -5% | +18% | +430% | 20.0x | thin liq $29.2k | not scored |

_Timing: total 149s (discovery 73.3s, screen 1.1s, GT prime 0.4s, scoring 74.3s for 3 coins, 3 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 5/73; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
