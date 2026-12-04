# Last scan 2026-12-04T11:46:23Z - mode: helius (box heartbeat stale (465 min); budget 310/3000)

```
[fast_scan] 117 candidate mints from 10 source tags; 99 with pair data; 20 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored KOOP in 67s
[fast_scan] scored pippin in 75s
[fast_scan] scored ACT in 76s
[fast_scan] scored ZEC in 76s
# Market scan 2026-12-04 11:46 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,075 (-3.3% 24h), ETH $1,566 (+2.8% 24h), SOL $67.07 (+4.4% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.7% (mcap $1.79B, vol $601.25M), pump-fun +3.4% (mcap $731.06M, vol $157.46M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [KOOP](https://dexscreener.com/solana/8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt) | `8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt` | $141.0k | $110.1k | 1.1 h | h24 +61% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.09M | 776.0 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,277 (growth n/a: first sighting) |
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.69M | $11.84M | 754.6 d | h24 -6% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 182,514 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.12M | $22.6k | 414.8 d | h24 +30% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,735 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $55.9k | $553.1k | +13% | +2996% | +1606% | 34.7x | churn 35x vol/liq; spike (+13% 1h, +2996% 6h) | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $205.9k | $311.9k | +35% | +559% | +559% | 87.1x | churn 87x vol/liq; spike (+35% 1h, +559% 6h) | not scored |
| [Lucy](https://pump.fun/coin/J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump) | `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump` | $18.5k | $78.2k | +179% | +179% | +179% | 8.7x | thin liq $18.5k; spike (+179% 1h, +179% 6h); < 1h old | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $148.0k | $2.74M | +5% | +86% | +379% | 9.7x | none flagged (still high risk) | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $28.4k | $169.0k | +2% | +8% | +403% | 21.5x | thin liq $28.4k | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $19.5k | $64.3k | -14% | -54% | +126% | 149.9x | thin liq $19.5k; churn 150x vol/liq | not scored |

_Timing: total 149s (discovery 71.5s, screen 1.2s, GT prime 0.4s, scoring 76.3s for 4 coins, 4 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/89; Helius 429s 55; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
