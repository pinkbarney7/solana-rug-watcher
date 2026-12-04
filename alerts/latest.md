# Last scan 2026-12-04T12:53:32Z - mode: helius (box heartbeat stale (532 min); budget 350/3000)

```
[fast_scan] 116 candidate mints from 10 source tags; 97 with pair data; 19 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored MEEBO in 67s
[fast_scan] scored VINE in 75s
[fast_scan] scored ZEC in 76s
[fast_scan] scored ACT in 76s
# Market scan 2026-12-04 12:53 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $52,088 (+2.0% 24h), ETH $1,582 (+5.1% 24h), SOL $66.21 (+5.1% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.5% (mcap $1.81B, vol $582.26M), pump-fun +5.3% (mcap $734.60M, vol $155.34M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MEEBO](https://dexscreener.com/solana/HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe) | `HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe` | $193.6k | $150.0k | 3.3 h | h24 +102% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.26M | 776.1 d | h24 +21% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,287 (growth n/a: first sighting) |
| 51* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.40M | $8.72M | 680.5 d | h24 +24% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 345,100 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.24M | $23.1k | 414.8 d | h24 +33% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,721 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Suzy](https://pump.fun/coin/HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump) | `HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump` | $47.2k | $437.9k | +906% | +906% | +906% | 13.7x | thin liq $47.2k; spike (+906% 1h, +906% 6h); < 1h old | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $169.4k | $471.5k | +46% | +445% | +897% | 129.9x | churn 130x vol/liq; spike (+46% 1h, +445% 6h) | not scored |
| [Speter](https://pump.fun/coin/FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump) | `FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump` | $25.1k | $111.5k | +206% | +228% | +228% | 2.5x | thin liq $25.1k; spike (+206% 1h, +228% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $46.7k | $396.0k | -31% | +30% | +1121% | 46.2x | thin liq $46.7k; churn 46x vol/liq | not scored |
| [RIZZMAS3](https://pump.fun/coin/B5tVST6Y9xHAHkgSLBLpUgReHB6mjLUUMMZkbFg3pump) | `B5tVST6Y9xHAHkgSLBLpUgReHB6mjLUUMMZkbFg3pump` | $15.0k | $48.1k | +244% | +92% | +92% | 11.8x | thin liq $15.0k; spike (+244% 1h, +92% 6h) | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $158.6k | $3.17M | +14% | +85% | +513% | 10.2x | none flagged (still high risk) | not scored |

_Timing: total 149s (discovery 71.4s, screen 1.2s, GT prime 0.2s, scoring 76.3s for 4 coins, 4 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/89; Helius 429s 55; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
