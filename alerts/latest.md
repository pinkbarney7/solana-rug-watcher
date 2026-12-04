# Last scan 2026-12-04T11:41:30Z - mode: helius (box heartbeat stale (460 min); budget 290/3000)

```
[fast_scan] 117 candidate mints from 10 source tags; 99 with pair data; 20 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored pippin in 66s
[fast_scan] scored ACT in 74s
[fast_scan] scored ZEC in 75s
# Market scan 2026-12-04 11:41 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,103 (-2.7% 24h), ETH $1,566 (+3.1% 24h), SOL $67.03 (+4.6% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.7% (mcap $1.79B, vol $601.25M), pump-fun +3.4% (mcap $731.06M, vol $157.46M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.01M | $7.04M | 776.0 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,277 (growth n/a: first sighting) |
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.68M | $11.80M | 754.6 d | h24 -6% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 163h (now 182,514) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.11M | $22.6k | 414.8 d | h24 +31% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,735 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $64.4k | $759.4k | +54% | +4855% | +2242% | 28.3x | churn 28x vol/liq; spike (+54% 1h, +4855% 6h) | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $203.0k | $305.6k | +39% | +546% | +546% | 87.1x | churn 87x vol/liq; spike (+39% 1h, +546% 6h) | not scored |
| [Lucy](https://pump.fun/coin/J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump) | `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump` | $18.5k | $79.2k | +183% | +183% | +183% | 8.3x | thin liq $18.5k; spike (+183% 1h, +183% 6h); < 1h old | not scored |
| [RIZZMAS3](https://pump.fun/coin/B5tVST6Y9xHAHkgSLBLpUgReHB6mjLUUMMZkbFg3pump) | `B5tVST6Y9xHAHkgSLBLpUgReHB6mjLUUMMZkbFg3pump` | $15.3k | $50.2k | +100% | +100% | +100% | 7.9x | thin liq $15.3k; < 1h old | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $147.7k | $2.73M | +1% | +88% | +381% | 9.7x | none flagged (still high risk) | not scored |
| [KOOP](https://dexscreener.com/solana/8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt) | `8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt` | $137.4k | $106.7k | +56% | +56% | +56% | 47.4x | churn 47x vol/liq; < 1h old | not scored |

_Timing: total 147s (discovery 71.1s, screen 1.2s, GT prime 0.3s, scoring 74.7s for 3 coins, 3 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 3/73; Helius 429s 40; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
