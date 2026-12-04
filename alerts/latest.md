# Last scan 2026-12-04T09:04:22Z - mode: helius (box heartbeat stale (303 min); budget 184/3000)

```
[fast_scan] 113 candidate mints from 9 source tags; 95 with pair data; 19 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored CATE in 66s
[fast_scan] scored ACT in 74s
[fast_scan] scored ZEC in 75s
# Market scan 2026-12-04 09:04 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,042 (-8.6% 24h), ETH $1,548 (-1.2% 24h), SOL $66.87 (+0.1% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.9% (mcap $1.79B, vol $643.83M), pump-fun -0.3% (mcap $727.85M, vol $165.08M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.03M | $7.32M | 775.9 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,253 (growth n/a: first sighting) |
| 51* | SKIP | [CATE](https://pump.fun/coin/Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump) | `Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump` | $1.66M | $17.90M | 130.7 d | h24 +0% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders -0.0% in 2h (now 441,507) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.97M | $21.8k | 414.7 d | h24 +23% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,600 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $47.6k | $431.0k | +87% | +1229% | +1229% | 27.1x | thin liq $47.6k; churn 27x vol/liq; spike (+87% 1h, +1229% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $208.7k | $334.5k | +26% | +385% | +385% | 87.8x | churn 88x vol/liq; spike (+26% 1h, +385% 6h) | not scored |
| [Suzy](https://pump.fun/coin/35tFqjkqF7v2zMqJSJSA15EPusNTSdL7appKiX5upump) | `35tFqjkqF7v2zMqJSJSA15EPusNTSdL7appKiX5upump` | $17.9k | $75.9k | +135% | +174% | +174% | 4.4x | thin liq $17.9k; spike (+135% 1h, +174% 6h) | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $23.6k | $93.4k | +28% | -77% | +228% | 122.1x | thin liq $23.6k; churn 122x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $29.5k | $185.3k | -3% | +11% | +452% | 17.7x | thin liq $29.5k | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $138.2k | $2.44M | +2% | +85% | +314% | 6.6x | none flagged (still high risk) | not scored |

_Timing: total 148s (discovery 71.9s, screen 1.2s, GT prime 0.3s, scoring 74.7s for 3 coins, 3 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 5/73; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
