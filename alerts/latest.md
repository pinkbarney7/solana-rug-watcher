# Last scan 2026-12-20T22:04:10Z - mode: helius (box heartbeat stale (23073 min); budget 60/3000)

```
[fast_scan] 122 candidate mints from 10 source tags; 118 with pair data; 27 >= $50,000 liq; 13 pass survivor pre-gates (73s)
[fast_scan] scored P27 in 72s
[fast_scan] scored ELSE in 80s
[fast_scan] scored FCR in 81s
[fast_scan] scored SPCX in 82s
[fast_scan] scored INSTAR in 82s
[fast_scan] scored Pnut  in 82s
[fast_scan] scored jellyjelly in 83s
[fast_scan] scored AgenC in 83s
# Market scan 2026-12-20 22:03 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,390 (-1.7% 24h), ETH $1,537 (-1.5% 24h), SOL $59.52 (-1.4% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.2% (mcap $1.73B, vol $230.66M), pump-fun -2.4% (mcap $636.90M, vol $109.47M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $150.3k | $798.2k | 1.1 d | h24 +87% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [ELSE](https://dexscreener.com/solana/9bLvRoWFYFoQZMsTt3F9YfKcbgW5iJPeu2QYTaipGS8C) | `9bLvRoWFYFoQZMsTt3F9YfKcbgW5iJPeu2QYTaipGS8C` | $175.6k | $134.7k | 3.3 h | h24 +101% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [AgenC](https://dexscreener.com/solana/7rKmRknEd6yNkTnVXtX9NRDXLi6MUup2fhKfTMki8U4E) | `7rKmRknEd6yNkTnVXtX9NRDXLi6MUup2fhKfTMki8U4E` | $191.5k | $159.9k | 6.0 h | h24 +280% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 62* | SKIP | [P27](https://pump.fun/coin/FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump) | `FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump` | $354.1k | $26.22M | 2.9 d | h24 +34% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 1.4% (+10.4); #7 Insiders / bundles / LP lock WARN (+5) |
| 75* | SKIP | [FCR](https://pump.fun/coin/AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump) | `AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump` | $654.8k | $102.44M | 18.3 h | h24 +415458% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $1.05M | $8.12M | 780.3 d | h24 +87% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 273,784) |
| 52* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $2.56M | $22.75M | 689.9 d | h24 -6% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.7% in 28h (now 146,318) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.40M | $16.25M | 207.6 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 3h (now 448,028) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [FCR](https://pump.fun/coin/AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump) | `AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump` | $655.0k | $102.48M | +0% | +4% | +415618% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 459.61 | 75 |
| [FROGBOY](https://pump.fun/coin/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump) | `6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump` | $30.6k | $188.8k | -33% | +628% | +628% | 55.0x | thin liq $30.6k; churn 55x vol/liq; spike (-33% 1h, +628% 6h) | not scored |
| [ETHCH](https://dexscreener.com/solana/J3pn2shiyV5hAgHqTTdLGR93LwgAhg9o1VWT54PKUETH) | `J3pn2shiyV5hAgHqTTdLGR93LwgAhg9o1VWT54PKUETH` | $25.7k | $130.7k | +76% | +418% | +418% | 16.3x | thin liq $25.7k; spike (+76% 1h, +418% 6h) | not scored |
| [SANTAMOUSE](https://dexscreener.com/solana/F64mz8r4YeykNwdVzMU8uLQJkHrDPjLNJnxi13W9JQxr) | `F64mz8r4YeykNwdVzMU8uLQJkHrDPjLNJnxi13W9JQxr` | $27.5k | $166.7k | +13% | +202% | +577% | 17.9x | thin liq $27.5k | not scored |
| [AgenC](https://dexscreener.com/solana/7rKmRknEd6yNkTnVXtX9NRDXLi6MUup2fhKfTMki8U4E) | `7rKmRknEd6yNkTnVXtX9NRDXLi6MUup2fhKfTMki8U4E` | $191.7k | $160.2k | +6% | +269% | +280% | 47.7x | churn 48x vol/liq; lopsided buys/sells 3.65 | 56 |
| [RUNES](https://dexscreener.com/solana/Bc7KjEZYsECE3hRap6srVfdHEDneQtQn1bxQewEUETCH) | `Bc7KjEZYsECE3hRap6srVfdHEDneQtQn1bxQewEUETCH` | $37.5k | $188.9k | +5% | +296% | +296% | 11.4x | thin liq $37.5k | not scored |

_Timing: total 156s (discovery 71.4s, screen 1.4s, GT prime 0.4s, scoring 82.7s for 8 coins, 8 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 8/159; Helius 429s 95; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
