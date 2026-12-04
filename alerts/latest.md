# Last scan 2026-12-04T12:46:32Z - mode: helius (box heartbeat stale (525 min); budget 350/3000)

```
[fast_scan] 109 candidate mints from 9 source tags; 90 with pair data; 20 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored MEEBO in 75s
[fast_scan] scored VINE in 83s
[fast_scan] scored ACT in 84s
[fast_scan] scored ZEC in 84s
# Market scan 2026-12-04 12:46 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $52,095 (+0.8% 24h), ETH $1,583 (+4.8% 24h), SOL $66.46 (+5.1% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.5% (mcap $1.81B, vol $582.26M), pump-fun +5.3% (mcap $734.60M, vol $155.34M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MEEBO](https://dexscreener.com/solana/HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe) | `HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe` | $190.8k | $148.2k | 3.2 h | h24 +99% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.03M | $7.36M | 776.1 d | h24 +23% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,287 (growth n/a: first sighting) |
| 51* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.43M | $9.08M | 680.5 d | h24 +27% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 345,059 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.22M | $23.0k | 414.8 d | h24 +34% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,721 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Suzy](https://pump.fun/coin/HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump) | `HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump` | $43.2k | $383.2k | +780% | +780% | +780% | 12.2x | thin liq $43.2k; spike (+780% 1h, +780% 6h); < 1h old | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $163.1k | $443.0k | +41% | +454% | +836% | 131.6x | churn 132x vol/liq; spike (+41% 1h, +454% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $44.8k | $366.2k | -36% | -8% | +1029% | 47.8x | thin liq $44.8k; churn 48x vol/liq | not scored |
| [Speter](https://pump.fun/coin/FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump) | `FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump` | $20.3k | $79.5k | +87% | +134% | +134% | 2.9x | thin liq $20.3k | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $152.7k | $2.94M | +8% | +74% | +438% | 10.5x | none flagged (still high risk) | not scored |
| [MEEBO](https://dexscreener.com/solana/HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe) | `HWAMu3hQs2jSaMf96A3F6p3sNJNYyrem7P7Pa99g5hJe` | $191.0k | $148.2k | +20% | +99% | +99% | 75.6x | churn 76x vol/liq | 53 |

_Timing: total 158s (discovery 71.7s, screen 1.7s, GT prime 0.3s, scoring 84.0s for 4 coins, 4 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 4/89; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
