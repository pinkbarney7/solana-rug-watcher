# Last scan 2026-12-04T12:36:26Z - mode: helius (box heartbeat stale (515 min); budget 330/3000)

```
[fast_scan] 115 candidate mints from 10 source tags; 97 with pair data; 22 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored ACT in 67s
[fast_scan] scored VINE in 68s
[fast_scan] scored ZEC in 76s
[fast_scan] scored Jesus in 76s
# Market scan 2026-12-04 12:36 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $52,142 (+0.1% 24h), ETH $1,586 (+4.8% 24h), SOL $66.63 (+5.1% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.8% (mcap $1.81B, vol $595.26M), pump-fun +4.0% (mcap $735.10M, vol $168.45M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 56* | SKIP | [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $120.1k | $486.5k | 12.1 h | h24 +1400% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.04M | $7.48M | 776.0 d | h24 +23% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,282 (growth n/a: first sighting) |
| 51* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.42M | $8.89M | 680.5 d | h24 +29% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 345,059 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.24M | $23.1k | 414.8 d | h24 +34% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,721 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $156.0k | $413.5k | +36% | +469% | +774% | 132.9x | churn 133x vol/liq; spike (+36% 1h, +469% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $51.8k | $488.6k | -21% | +50% | +1407% | 40.2x | churn 40x vol/liq | 56 |
| [Speter](https://pump.fun/coin/FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump) | `FirtzLWYUwoSPMZ5MQsSFfggzpH2vWD6KMwryV69pump` | $22.8k | $91.1k | +114% | +168% | +168% | 2.3x | thin liq $22.8k; spike (+114% 1h, +168% 6h) | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $160.7k | $3.24M | +18% | +104% | +506% | 9.8x | liq/mcap 5.0% | not scored |
| [Lucy](https://pump.fun/coin/J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump) | `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump` | $17.3k | $66.3k | -25% | +136% | +136% | 16.9x | thin liq $17.3k | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $28.9k | $175.9k | +6% | +3% | +424% | 21.7x | thin liq $28.9k | not scored |

_Timing: total 149s (discovery 71.1s, screen 1.6s, GT prime 0.2s, scoring 76.4s for 4 coins, 4 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/89; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
