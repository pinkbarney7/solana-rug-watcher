# Last scan 2026-12-07T04:37:38Z - mode: helius (box heartbeat stale (3307 min); budget 60/3000)

```
[fast_scan] 132 candidate mints from 10 source tags; 131 with pair data; 28 >= $50,000 liq; 11 pass survivor pre-gates (73s)
[fast_scan] scored QRL in 69s
[fast_scan] scored SPCX in 77s
[fast_scan] scored BITCOINER in 78s
[fast_scan] scored QBTC in 78s
[fast_scan] scored Fartcoin  in 87s
[fast_scan] scored ZEC in 94s
# Market scan 2026-12-07 04:37 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,375 (+7.1% 24h), ETH $1,473 (+5.6% 24h), SOL $61.56 (+4.6% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +5.0% (mcap $1.68B, vol $319.42M), pump-fun +7.8% (mcap $685.69M, vol $124.84M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [QBTC](https://dexscreener.com/solana/7nycdrcWFA7gXJDfQsmYXoazWoS2TAbEpiMdT79yQbR) | `7nycdrcWFA7gXJDfQsmYXoazWoS2TAbEpiMdT79yQbR` | $106.2k | $64.9k | 1.3 h | h24 +98% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [QRL](https://dexscreener.com/solana/C5Mg3nw1kohvnnfaZK5a2JvcgdZ2BZJx6RdZFBvLtPUg) | `C5Mg3nw1kohvnnfaZK5a2JvcgdZ2BZJx6RdZFBvLtPUg` | $134.2k | $79.0k | 1.4 h | h24 +103% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [BITCOINER](https://dexscreener.com/solana/4QYrpXcZJEET8B6ymQTtFB8AEU4KATGDiQCEYyhRn36y) | `4QYrpXcZJEET8B6ymQTtFB8AEU4KATGDiQCEYyhRn36y` | $211.7k | $149.5k | 2.9 h | h24 +247% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 47* | CAUTION | [Fartcoin ](https://pump.fun/coin/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump) | `9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump` | $4.45M | $61.07M | 779.9 d | h24 +9% | #3 Liquidity vs market cap WARN (+7); liq/mcap 7.3% (+3.3); #6 unknown (+3); GATES FAILED: rug-funder link |
| 68* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.72M | $19.6k | 417.3 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #8 Turnover / bot pattern WARN (+4); #6 unknown (+3); GATES FAILED: authorities, rug-funder link |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.00M | $13.92M | 193.9 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 5h (now 426,823) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [LAURA](https://pump.fun/coin/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump) | `HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump` | $155.7k | $5.01M | +19% | +7064% | +7064% | 13.2x | liq/mcap 3.1%; spike (+19% 1h, +7064% 6h) | not scored |
| [PumpFrog](https://pump.fun/coin/ATSgEAfycVBsUFTZ4ncryqnpphh6WckJnywc8fEKpump) | `ATSgEAfycVBsUFTZ4ncryqnpphh6WckJnywc8fEKpump` | $75.1k | $1.23M | -16% | +1353% | +1353% | 12.3x | spike (-16% 1h, +1353% 6h) | not scored |
| [BITCOINER](https://dexscreener.com/solana/CiYjMv6g6QvsAExDtdpcHPraCcZPRNu28Fad4ekEETCH) | `CiYjMv6g6QvsAExDtdpcHPraCcZPRNu28Fad4ekEETCH` | $50.5k | $308.4k | -38% | +657% | +657% | 60.6x | churn 61x vol/liq; spike (-38% 1h, +657% 6h) | not scored |
| [SCHROD](https://pump.fun/coin/467MibxQuzAGcHPCyCrisDMkgq457Do2fR42E12qpump) | `467MibxQuzAGcHPCyCrisDMkgq457Do2fR42E12qpump` | $37.9k | $323.2k | +20% | +496% | +496% | 15.6x | thin liq $37.9k; spike (+20% 1h, +496% 6h); lopsided buys/sells 3.90 | not scored |
| [BITCOINER](https://dexscreener.com/solana/4QYrpXcZJEET8B6ymQTtFB8AEU4KATGDiQCEYyhRn36y) | `4QYrpXcZJEET8B6ymQTtFB8AEU4KATGDiQCEYyhRn36y` | $212.1k | $149.9k | +25% | +247% | +247% | 77.5x | churn 78x vol/liq | 56 |
| [BI](https://pump.fun/coin/3Bu91PMecenDDpuq53pq55bQfBBTnPk6UL4k7YAbpump) | `3Bu91PMecenDDpuq53pq55bQfBBTnPk6UL4k7YAbpump` | $27.8k | $177.6k | +125% | +125% | +125% | 21.5x | thin liq $27.8k; spike (+125% 1h, +125% 6h); < 1h old | not scored |

_Timing: total 167s (discovery 71.4s, screen 1.4s, GT prime 0.5s, scoring 94.2s for 6 coins, 6 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/123; Helius 429s 75; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
