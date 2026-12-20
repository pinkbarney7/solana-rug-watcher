# Last scan 2026-12-20T18:55:42Z - mode: helius (box heartbeat stale (22885 min); budget 40/3000)

```
[fast_scan] 134 candidate mints from 11 source tags; 131 with pair data; 24 >= $50,000 liq; 10 pass survivor pre-gates (72s)
[fast_scan] scored BIRB in 69s
[fast_scan] scored INSTAR in 78s
[fast_scan] scored P27 in 78s
[fast_scan] scored SPCX in 79s
[fast_scan] scored FCR in 79s
[fast_scan] scored Pnut  in 79s
# Market scan 2026-12-20 18:55 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,845 (-0.0% 24h), ETH $1,551 (+0.5% 24h), SOL $60.27 (+1.0% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.1% (mcap $1.74B, vol $228.81M), pump-fun -6.4% (mcap $642.13M, vol $130.95M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $177.7k | $1.01M | 1.0 d | h24 +1594% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 62* | SKIP | [P27](https://pump.fun/coin/FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump) | `FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump` | $346.3k | $25.80M | 2.8 d | h24 +38% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 1.3% (+10.4); #7 Insiders / bundles / LP lock WARN (+5) |
| 75* | SKIP | [FCR](https://pump.fun/coin/AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump) | `AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump` | $656.0k | $101.35M | 15.2 h | h24 +411025% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $1.09M | $8.65M | 780.2 d | h24 +140% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.1% in 4h (now 273,762) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.65M | $24.15M | 330.8 d | h24 +3% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 4h (now 74,914) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.50M | $16.29M | 207.5 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 4h (now 448,008) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [FCR](https://pump.fun/coin/AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump) | `AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump` | $655.9k | $101.36M | +1% | +6% | +411063% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 506.66 | 75 |
| [BLOCKFLY](https://dexscreener.com/solana/5daYhGE25BxjSxWqHhvhUWDLKKEzLJbWht8mxndETCH) | `5daYhGE25BxjSxWqHhvhUWDLKKEzLJbWht8mxndETCH` | $24.1k | $71.6k | +31% | +162% | +2541% | 14.1x | thin liq $24.1k | not scored |
| [PUMPMAS](https://dexscreener.com/solana/FFmrFamGHXFcLzPuKvrCjWPXpM3U8QYSyfRamUfePdgC) | `FFmrFamGHXFcLzPuKvrCjWPXpM3U8QYSyfRamUfePdgC` | $29.3k | $44.0k | +38% | +815% | +815% | 1.0x | thin liq $29.3k; spike (+38% 1h, +815% 6h) | not scored |
| [SANTAMOUSE](https://dexscreener.com/solana/F64mz8r4YeykNwdVzMU8uLQJkHrDPjLNJnxi13W9JQxr) | `F64mz8r4YeykNwdVzMU8uLQJkHrDPjLNJnxi13W9JQxr` | $31.2k | $215.9k | -3% | +777% | +777% | 10.5x | thin liq $31.2k; spike (-3% 1h, +777% 6h) | not scored |
| [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $78.7k | $1.01M | +6% | +22% | +1644% | 48.0x | churn 48x vol/liq | 52 |
| [KIN3TIQ](https://dexscreener.com/solana/9r9r5KD6ZzsN3adKoX29eaDv3hKypaTJxnPpQL6qPHpY) | `9r9r5KD6ZzsN3adKoX29eaDv3hKypaTJxnPpQL6qPHpY` | $24.6k | $137.0k | +37% | +460% | +460% | 20.7x | thin liq $24.6k; spike (+37% 1h, +460% 6h) | not scored |

_Timing: total 152s (discovery 71.0s, screen 1.3s, GT prime 0.3s, scoring 79.1s for 6 coins, 6 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/122; Helius 429s 71; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
