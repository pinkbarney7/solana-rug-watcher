# Last scan 2026-12-04T11:58:51Z - mode: helius (box heartbeat stale (477 min); budget 320/3000)

```
[fast_scan] 111 candidate mints from 9 source tags; 93 with pair data; 20 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored ACT in 67s
[fast_scan] scored ZEC in 75s
[fast_scan] scored pippin in 76s
[fast_scan] scored KOOP in 76s
# Market scan 2026-12-04 11:58 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,053 (-2.9% 24h), ETH $1,566 (+2.8% 24h), SOL $66.95 (+4.0% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.3% (mcap $1.79B, vol $573.79M), pump-fun +3.3% (mcap $730.53M, vol $155.63M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [KOOP](https://dexscreener.com/solana/8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt) | `8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt` | $149.1k | $117.9k | 1.3 h | h24 +72% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.01M | $7.01M | 776.0 d | h24 +13% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,279 (growth n/a: first sighting) |
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.68M | $11.84M | 754.7 d | h24 -6% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 182,517 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.11M | $22.6k | 414.8 d | h24 +31% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,735 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $58.4k | $620.6k | +17% | +718% | +1814% | 34.1x | churn 34x vol/liq; spike (+17% 1h, +718% 6h) | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $212.4k | $327.8k | +34% | +593% | +593% | 87.6x | churn 88x vol/liq; spike (+34% 1h, +593% 6h) | not scored |
| [JAM](https://pump.fun/coin/2XQ1n52fZkNn3k3H3DvRrQMqmmoJ2ptwZ1FQP792pump) | `2XQ1n52fZkNn3k3H3DvRrQMqmmoJ2ptwZ1FQP792pump` | $22.7k | $89.8k | +224% | +224% | +224% | 15.6x | thin liq $22.7k; spike (+224% 1h, +224% 6h); < 1h old | not scored |
| [Lucy](https://pump.fun/coin/J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump) | `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump` | $17.6k | $72.0k | +157% | +157% | +157% | 10.2x | thin liq $17.6k; spike (+157% 1h, +157% 6h); < 1h old | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $146.0k | $2.67M | -10% | +99% | +394% | 9.9x | none flagged (still high risk) | not scored |
| [MUSK](https://pump.fun/coin/HUNVfzysgYuRPj6AGvt71qMqsXcTjXX6QR5YR2qQpump) | `HUNVfzysgYuRPj6AGvt71qMqsXcTjXX6QR5YR2qQpump` | $11.0k | $20.8k | -72% | -48% | -48% | 31.8x | thin liq $11.0k; churn 32x vol/liq | not scored |

_Timing: total 149s (discovery 71.9s, screen 1.1s, GT prime 0.1s, scoring 76.2s for 4 coins, 4 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 4/89; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
