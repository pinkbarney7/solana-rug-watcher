# Last scan 2026-12-04T11:27:12Z - mode: helius (box heartbeat stale (446 min); budget 290/3000)

```
[fast_scan] 112 candidate mints from 9 source tags; 95 with pair data; 18 >= $50,000 liq; 7 pass survivor pre-gates (73s)
[fast_scan] scored ACT in 66s
[fast_scan] scored SPCX in 74s
[fast_scan] scored ZEC in 75s
# Market scan 2026-12-04 11:27 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,221 (-3.2% 24h), ETH $1,568 (+2.8% 24h), SOL $67.10 (+4.3% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.2% (mcap $1.80B, vol $611.27M), pump-fun +3.6% (mcap $732.76M, vol $165.40M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.11M | 776.0 d | h24 +17% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,271 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.12M | $22.6k | 414.8 d | h24 +28% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,708 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.98M | $14.51M | 191.1 d | h24 -2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 420,068 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $53.2k | $524.9k | -21% | +1519% | +1519% | 33.0x | churn 33x vol/liq; spike (-21% 1h, +1519% 6h) | not scored |
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $196.4k | $292.7k | +47% | +519% | +519% | 85.2x | churn 85x vol/liq; spike (+47% 1h, +519% 6h) | not scored |
| [RIZZMAS3](https://pump.fun/coin/B5tVST6Y9xHAHkgSLBLpUgReHB6mjLUUMMZkbFg3pump) | `B5tVST6Y9xHAHkgSLBLpUgReHB6mjLUUMMZkbFg3pump` | $17.0k | $61.0k | +143% | +143% | +143% | 5.2x | thin liq $17.0k; spike (+143% 1h, +143% 6h); < 1h old | not scored |
| [Lucy](https://pump.fun/coin/J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump) | `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump` | $15.4k | $56.9k | +103% | +103% | +103% | 7.6x | thin liq $15.4k; spike (+103% 1h, +103% 6h); < 1h old | not scored |
| [Pois](https://dexscreener.com/solana/JBnh4ATnVYfaMAYxh2Cnu3yENK1MpFuzSvkTW7zYrTd) | `JBnh4ATnVYfaMAYxh2Cnu3yENK1MpFuzSvkTW7zYrTd` | $106.6k | $62.2k | +68% | +68% | +68% | 41.5x | churn 42x vol/liq; < 1h old | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $143.1k | $2.57M | -8% | +77% | +357% | 9.9x | none flagged (still high risk) | not scored |

_Timing: total 148s (discovery 71.9s, screen 1.1s, GT prime 0.3s, scoring 74.5s for 3 coins, 3 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 3/73; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
