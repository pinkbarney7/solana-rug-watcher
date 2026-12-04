# Last scan 2026-12-04T10:31:34Z - mode: helius (box heartbeat stale (390 min); budget 224/3000)

```
[fast_scan] 116 candidate mints from 9 source tags; 97 with pair data; 16 >= $50,000 liq; 6 pass survivor pre-gates (73s)
[fast_scan] scored SPCX in 66s
[fast_scan] scored ACT in 74s
[fast_scan] scored ZEC in 75s
# Market scan 2026-12-04 10:31 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,556 (-3.8% 24h), ETH $1,582 (+3.1% 24h), SOL $68.09 (+4.0% 24h)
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
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.01M | $6.93M | 776.0 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,261 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.26M | $23.2k | 414.7 d | h24 +30% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,699 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $5.02M | $14.47M | 191.1 d | h24 -2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 419,867 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $55.2k | $552.5k | +43% | +1604% | +1604% | 29.7x | churn 30x vol/liq; spike (+43% 1h, +1604% 6h) | not scored |
| [PATRICK](https://pump.fun/coin/J42RjYeaLX7t7GJx6wpsVWisJ3xu2a7rRNMrRH45pump) | `J42RjYeaLX7t7GJx6wpsVWisJ3xu2a7rRNMrRH45pump` | $15.1k | $37.5k | +69% | +1348% | +1348% | 3.2x | thin liq $15.1k; spike (+69% 1h, +1348% 6h) | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $150.8k | $2.81M | -7% | +83% | +415% | 8.8x | none flagged (still high risk) | not scored |
| [SI](https://dexscreener.com/solana/GCgWQ21gwAF7YejX6o4P7h51kswCiyP7rTbcMd187wtJ) | `GCgWQ21gwAF7YejX6o4P7h51kswCiyP7rTbcMd187wtJ` | $12.4k | $26.3k | +120% | -38% | -38% | 10.1x | thin liq $12.4k; spike (+120% 1h, -38% 6h) | not scored |
| [Banger](https://pump.fun/coin/A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump) | `A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump` | $20.2k | $63.3k | +116% | +42% | +42% | 5.0x | thin liq $20.2k; spike (+116% 1h, +42% 6h) | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $21.2k | $74.7k | -19% | -58% | +163% | 136.9x | thin liq $21.2k; churn 137x vol/liq | not scored |

_Timing: total 148s (discovery 72.0s, screen 1.1s, GT prime 0.2s, scoring 74.6s for 3 coins, 3 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 3/73; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
