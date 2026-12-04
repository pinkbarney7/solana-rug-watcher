# Last scan 2026-12-04T13:16:23Z - mode: helius (box heartbeat stale (555 min); budget 370/3000)

```
[fast_scan] 118 candidate mints from 10 source tags; 101 with pair data; 19 >= $50,000 liq; 7 pass survivor pre-gates (73s)
[fast_scan] scored KOOP in 76s
[fast_scan] scored MEEBO in 84s
[fast_scan] scored VINE in 85s
[fast_scan] scored ZEC in 85s
[fast_scan] scored ACT in 86s
# Market scan 2026-12-04 13:16 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,854 (-0.5% 24h), ETH $1,574 (+2.9% 24h), SOL $65.70 (+2.6% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.2% (mcap $1.81B, vol $579.30M), pump-fun +4.7% (mcap $730.45M, vol $159.15M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MEEBO](https://dexscreener.com/solana/HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe) | `HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe` | $201.8k | $157.1k | 3.7 h | h24 +111% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [KOOP](https://dexscreener.com/solana/8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt) | `8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt` | $189.2k | $155.2k | 2.6 h | h24 +126% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.42M | $9.05M | 680.5 d | h24 +28% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 345,100 (growth n/a: first sighting) |
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.20M | 776.1 d | h24 +18% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,287 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.17M | $22.8k | 414.9 d | h24 +29% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,906 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Suzy](https://pump.fun/coin/HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump) | `HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump` | $45.1k | $411.1k | +844% | +844% | +844% | 19.9x | thin liq $45.1k; spike (+844% 1h, +844% 6h); < 1h old | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $184.3k | $536.2k | +56% | +398% | +1033% | 128.4x | churn 128x vol/liq; spike (+56% 1h, +398% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $46.3k | $393.3k | -19% | -5% | +1113% | 47.6x | thin liq $46.3k; churn 48x vol/liq | not scored |
| [SpaceX](https://pump.fun/coin/H8FVLreFb5LcHkM2zaWDrQdHgZABmhRbtJgruTdppump) | `H8FVLreFb5LcHkM2zaWDrQdHgZABmhRbtJgruTdppump` | $17.4k | $73.0k | +164% | +164% | +164% | 4.3x | thin liq $17.4k; spike (+164% 1h, +164% 6h); < 1h old | not scored |
| [Speter](https://pump.fun/coin/FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump) | `FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump` | $19.5k | $86.0k | +165% | +153% | +153% | 3.9x | thin liq $19.5k; spike (+165% 1h, +153% 6h) | not scored |
| [KOOP](https://dexscreener.com/solana/8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt) | `8FULr7rAk7frPHiu68ZXx2MpuX4ssPCFncusaGjDbwt` | $189.4k | $155.5k | +21% | +127% | +127% | 83.4x | churn 83x vol/liq | 53 |

_Timing: total 159s (discovery 71.5s, screen 1.5s, GT prime 0.4s, scoring 85.6s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 7/105; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
