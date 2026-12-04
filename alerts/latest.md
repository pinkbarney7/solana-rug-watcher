# Last scan 2026-12-04T10:03:04Z - mode: helius (box heartbeat stale (362 min); budget 204/3000)

```
[fast_scan] 109 candidate mints from 9 source tags; 91 with pair data; 16 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored ALCH in 66s
[fast_scan] scored ZEC in 74s
[fast_scan] scored ACT in 74s
# Market scan 2026-12-04 10:03 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,401 (-4.7% 24h), ETH $1,544 (+1.1% 24h), SOL $66.46 (+2.1% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.7% (mcap $1.79B, vol $629.80M), pump-fun +3.5% (mcap $732.89M, vol $165.26M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.27M | 775.9 d | h24 +22% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,260 (growth n/a: first sighting) |
| 53* | SKIP | [ALCH](https://pump.fun/coin/HNg5PYJmtqcmzXrv6S9zP1CDKk5BgDuyFBxbvNApump) | `HNg5PYJmtqcmzXrv6S9zP1CDKk5BgDuyFBxbvNApump` | $1.97M | $26.84M | 736.7 d | h24 +10% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.1% in 169h (now 133,152) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.08M | $22.4k | 414.7 d | h24 +27% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,590 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $49.8k | $473.3k | +9% | +1360% | +1360% | 28.6x | thin liq $49.8k; churn 29x vol/liq; spike (+9% 1h, +1360% 6h) | not scored |
| [SI](https://pump.fun/coin/6upYm27ntuqCpe9P6XvAaGR9PUCVCCHJb45ZPaeLpump) | `6upYm27ntuqCpe9P6XvAaGR9PUCVCCHJb45ZPaeLpump` | $21.5k | $102.7k | +270% | +270% | +270% | 7.3x | thin liq $21.5k; spike (+270% 1h, +270% 6h); < 1h old | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $151.4k | $2.91M | +17% | +100% | +499% | 8.4x | none flagged (still high risk) | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $20.1k | $68.9k | -26% | -76% | +142% | 144.4x | thin liq $20.1k; churn 144x vol/liq | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $35.4k | $155.2k | +26% | +12% | +254% | 53.5x | thin liq $35.4k; churn 54x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $29.4k | $183.0k | -2% | +11% | +445% | 18.8x | thin liq $29.4k | not scored |

_Timing: total 148s (discovery 71.7s, screen 1.2s, GT prime 0.3s, scoring 74.4s for 3 coins, 3 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 3/73; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
