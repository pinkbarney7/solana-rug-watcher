# Last scan 2026-12-04T13:09:19Z - mode: helius (box heartbeat stale (548 min); budget 360/3000)

```
[fast_scan] 115 candidate mints from 9 source tags; 97 with pair data; 18 >= $50,000 liq; 7 pass survivor pre-gates (73s)
[fast_scan] scored KOOP in 69s
[fast_scan] scored MEEBO in 77s
[fast_scan] scored ACT in 78s
[fast_scan] scored ZEC in 78s
[fast_scan] scored VINE in 78s
# Market scan 2026-12-04 13:09 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,797 (+0.1% 24h), ETH $1,575 (+3.3% 24h), SOL $65.67 (+2.8% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.2% (mcap $1.81B, vol $579.30M), pump-fun +4.7% (mcap $730.45M, vol $159.15M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MEEBO](https://dexscreener.com/solana/HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe) | `HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe` | $199.7k | $155.2k | 3.6 h | h24 +109% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [KOOP](https://dexscreener.com/solana/8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt) | `8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt` | $186.4k | $151.4k | 2.5 h | h24 +121% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.23M | 776.1 d | h24 +19% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,287 (growth n/a: first sighting) |
| 51* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.45M | $9.40M | 680.5 d | h24 +33% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 345,100 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.18M | $22.8k | 414.8 d | h24 +30% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,906 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Suzy](https://pump.fun/coin/HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump) | `HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump` | $43.8k | $374.4k | +760% | +760% | +760% | 19.5x | thin liq $43.8k; spike (+760% 1h, +760% 6h); < 1h old | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $179.2k | $513.1k | +51% | +407% | +984% | 129.2x | churn 129x vol/liq; spike (+51% 1h, +407% 6h) | not scored |
| [Speter](https://pump.fun/coin/FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump) | `FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump` | $23.5k | $110.1k | +198% | +224% | +224% | 3.0x | thin liq $23.5k; spike (+198% 1h, +224% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $43.5k | $346.2k | -28% | -5% | +968% | 50.4x | thin liq $43.5k; churn 50x vol/liq | not scored |
| [RIZZMAS3](https://pump.fun/coin/B5tVST6Y9xHAHkgSLBLpUgReHB6mjLUUMMZkbFg3pump) | `B5tVST6Y9xHAHkgSLBLpUgReHB6mjLUUMMZkbFg3pump` | $14.8k | $47.0k | +140% | +87% | +87% | 13.1x | thin liq $14.8k; spike (+140% 1h, +87% 6h) | not scored |
| [KOOP](https://dexscreener.com/solana/8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt) | `8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt` | $186.4k | $151.4k | +21% | +121% | +121% | 83.2x | churn 83x vol/liq | 53 |

_Timing: total 152s (discovery 71.6s, screen 1.4s, GT prime 0.4s, scoring 78.1s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/105; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
