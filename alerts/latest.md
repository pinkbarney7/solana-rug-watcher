# Last scan 2026-12-04T12:12:21Z - mode: helius (box heartbeat stale (490 min); budget 320/3000)

```
[fast_scan] 117 candidate mints from 10 source tags; 98 with pair data; 21 >= $50,000 liq; 10 pass survivor pre-gates (65s)
[fast_scan] scored pippin in 74s
[fast_scan] scored ZEC in 82s
[fast_scan] scored ACT in 121s
# Market scan 2026-12-04 12:12 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,121 (-2.0% 24h), ETH $1,566 (+3.3% 24h), SOL $66.71 (+4.7% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.6% (mcap $1.79B, vol $589.14M), pump-fun +3.1% (mcap $728.70M, vol $154.75M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.67M | $11.79M | 754.7 d | h24 -6% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 182,517 (growth n/a: first sighting) |
| 54* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.18M | 776.0 d | h24 +17% | #7 Insiders / bundles / LP lock FAIL (+14); #18 Wash trading (recent swaps) FAIL (+8); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: rug-funder link, wash trading; holders 136,278 (growth n/a: first sighting) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.18M | $22.7k | 414.8 d | h24 +32% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,735 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $50.8k | $473.0k | -6% | +591% | +1359% | 40.1x | churn 40x vol/liq; spike (-6% 1h, +591% 6h) | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $217.8k | $341.3k | +30% | +621% | +621% | 88.0x | churn 88x vol/liq; spike (+30% 1h, +621% 6h) | not scored |
| [MUSK](https://pump.fun/coin/DZ23m3Vv9e3N6hEitRyCiRGuyB1tC5J9zY3sLeRCpump) | `DZ23m3Vv9e3N6hEitRyCiRGuyB1tC5J9zY3sLeRCpump` | $20.4k | $94.8k | +236% | +236% | +236% | 8.0x | thin liq $20.4k; spike (+236% 1h, +236% 6h); < 1h old | not scored |
| [Lucy](https://pump.fun/coin/J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump) | `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump` | $25.0k | $139.3k | +62% | +397% | +397% | 8.2x | thin liq $25.0k; spike (+62% 1h, +397% 6h) | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $151.6k | $2.88M | +7% | +101% | +452% | 9.9x | none flagged (still high risk) | not scored |
| [JAM](https://pump.fun/coin/2XQ1n52fZkNn3k3H3DvRrQMqmmoJ2ptwZ1FQP792pump) | `2XQ1n52fZkNn3k3H3DvRrQMqmmoJ2ptwZ1FQP792pump` | $17.5k | $47.0k | +69% | +69% | +69% | 35.7x | thin liq $17.5k; churn 36x vol/liq; < 1h old | not scored |

_Timing: total 186s (discovery 62.7s, screen 2.0s, GT prime 0.2s, scoring 121.4s for 3 coins, 3 newly scored). ~80 Helius credits (smart-money discovery 30). HTTP cache hits 3/81; Helius 429s 44; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
