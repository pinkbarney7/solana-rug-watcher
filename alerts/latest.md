# Last scan 2026-12-04T09:48:43Z - mode: helius (box heartbeat stale (347 min); budget 194/3000)

```
[fast_scan] 108 candidate mints from 9 source tags; 90 with pair data; 17 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored SPCX in 66s
[fast_scan] scored ACT in 74s
[fast_scan] scored ZEC in 75s
# Market scan 2026-12-04 09:48 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,826 (-5.8% 24h), ETH $1,548 (+0.6% 24h), SOL $66.73 (+2.0% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.4% (mcap $1.80B, vol $658.69M), pump-fun +3.8% (mcap $734.88M, vol $176.32M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.03M | $7.33M | 775.9 d | h24 +22% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,261 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.07M | $22.3k | 414.7 d | h24 +26% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,590 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.97M | $14.37M | 191.1 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 1h (now 419,872) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $43.6k | $366.3k | +11% | +1030% | +1030% | 31.7x | thin liq $43.6k; churn 32x vol/liq; spike (+11% 1h, +1030% 6h) | not scored |
| [AFTERHOURS](https://dexscreener.com/solana/AhxByGUuQgLvexqbZ5FfqbFbfYBq3mtnv4W2CJm8gqNU) | `AhxByGUuQgLvexqbZ5FfqbFbfYBq3mtnv4W2CJm8gqNU` | $144.4k | $94.4k | +125% | +125% | +125% | 55.5x | churn 55x vol/liq; spike (+125% 1h, +125% 6h); < 1h old | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $158.1k | $3.16M | +45% | +107% | +489% | 7.6x | none flagged (still high risk) | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $39.8k | $192.4k | +41% | +29% | +339% | 47.6x | thin liq $39.8k; churn 48x vol/liq | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $21.7k | $80.0k | -10% | -69% | +181% | 132.9x | thin liq $21.7k; churn 133x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $29.0k | $178.3k | -1% | +8% | +431% | 18.6x | thin liq $29.0k | not scored |

_Timing: total 147s (discovery 71.5s, screen 1.1s, GT prime 0.3s, scoring 74.5s for 3 coins, 3 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 3/73; Helius 429s 45; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
