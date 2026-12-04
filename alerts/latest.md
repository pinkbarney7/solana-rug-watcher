# Last scan 2026-12-04T12:31:14Z - mode: helius (box heartbeat stale (510 min); budget 320/3000)

```
[fast_scan] 110 candidate mints from 9 source tags; 91 with pair data; 21 >= $50,000 liq; 10 pass survivor pre-gates (73s)
[fast_scan] scored Jesus in 67s
[fast_scan] scored ZEC in 76s
[fast_scan] scored ACT in 76s
[fast_scan] scored VINE in 76s
# Market scan 2026-12-04 12:31 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,860 (-0.1% 24h), ETH $1,582 (+4.7% 24h), SOL $66.63 (+5.5% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.8% (mcap $1.81B, vol $595.26M), pump-fun +4.0% (mcap $735.10M, vol $168.45M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 56* | SKIP | [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $119.3k | $497.2k | 12.0 h | h24 +1433% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.04M | $7.48M | 776.0 d | h24 +23% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,282 (growth n/a: first sighting) |
| 51* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.34M | $7.99M | 680.5 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 145h (now 345,059) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.25M | $23.2k | 414.8 d | h24 +35% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,721 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [FIGHT](https://dexscreener.com/solana/984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb) | `984BrMgaMq3bMzFFevNmWEpcr2RMMfHio7tKSHijWmhb` | $152.7k | $401.0k | +36% | +485% | +748% | 133.3x | churn 133x vol/liq; spike (+36% 1h, +485% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $52.2k | $497.2k | -5% | +42% | +1433% | 39.7x | churn 40x vol/liq | 56 |
| [Lucy](https://pump.fun/coin/J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump) | `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump` | $25.2k | $139.7k | +92% | +398% | +398% | 10.2x | thin liq $25.2k; spike (+92% 1h, +398% 6h) | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $158.6k | $3.16M | +17% | +115% | +486% | 9.8x | none flagged (still high risk) | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $27.5k | $159.4k | -35% | -13% | +375% | 22.8x | thin liq $27.5k | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $18.4k | $57.9k | -7% | -51% | +104% | 159.5x | thin liq $18.4k; churn 159x vol/liq | not scored |

_Timing: total 150s (discovery 71.5s, screen 1.7s, GT prime 0.4s, scoring 76.3s for 4 coins, 4 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 4/89; Helius 429s 55; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
