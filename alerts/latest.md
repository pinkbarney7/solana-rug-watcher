# Last scan 2026-12-09T01:55:43Z - mode: helius (box heartbeat stale (6025 min); budget 30/3000)

```
[fast_scan] 129 candidate mints from 11 source tags; 125 with pair data; 23 >= $50,000 liq; 6 pass survivor pre-gates (72s)
[fast_scan] scored UBF in 72s
[fast_scan] scored UBF in 80s
[fast_scan] scored COIN in 80s
[fast_scan] scored QBTC in 81s
[fast_scan] scored STRN in 81s
[fast_scan] scored ZEC in 82s
[fast_scan] scored SPCX in 82s
[fast_scan] scored CASH in 82s
# Market scan 2026-12-09 01:55 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,643 (+1.8% 24h), ETH $1,432 (+0.2% 24h), SOL $59.95 (+1.5% 24h)
- Fear & Greed: 5 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.3% (mcap $1.65B, vol $278.45M), pump-fun +2.8% (mcap $686.79M, vol $108.00M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [QBTC](https://dexscreener.com/solana/3nosNqQBXF4EDLcYcbAJxT6UbTCfmhV5aME1UhuenctX) | `3nosNqQBXF4EDLcYcbAJxT6UbTCfmhV5aME1UhuenctX` | $156.2k | $104.9k | 1.5 h | h24 +146% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [STRN](https://dexscreener.com/solana/6punkA8oEvEFGb3BEbnXnJuUgizPRaymDBmBEWCazK7H) | `6punkA8oEvEFGb3BEbnXnJuUgizPRaymDBmBEWCazK7H` | $166.1k | $235.7k | 4.8 h | h24 +254% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 60* | SKIP | [UBF](https://pump.fun/coin/7ydEGFVw6HPRU6MteaHAroexy88dX3AUWDwdue8spump) | `7ydEGFVw6HPRU6MteaHAroexy88dX3AUWDwdue8spump` | $856.2k | $173.96M | 1.3 d | h24 +64% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.5% (+11.4); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [UBF](https://pump.fun/coin/DCBmg7rht4Nq97Hk9MLwQojaNxBqMN5VP5unYjFapump) | `DCBmg7rht4Nq97Hk9MLwQojaNxBqMN5VP5unYjFapump` | $982.0k | $229.02M | 1.6 d | h24 +26% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.4% (+11.5) |
| 77* | SKIP | [COIN](https://dexscreener.com/solana/CoiNzDC8qN2NiBy4ExBPHyVRFNq8J3Pvubq4HurSiVNq) | `CoiNzDC8qN2NiBy4ExBPHyVRFNq8J3Pvubq4HurSiVNq` | $231.8k | $463.6k | 173.6 d | h24 -21% | #2 Authorities / extensions FAIL (+40); #16 Exit liquidity (Jupiter quotes) FAIL (+24); #6 Top-10 holders (excl. pools/programs) FAIL (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.69M | $104.5k | 466.1 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders 1,712,974 (growth n/a: first sighting) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.77M | $14.39M | 195.8 d | h24 +4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.7% in 10h (now 434,249) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.89M | $18.9k | 419.4 d | h24 +2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 10h (now 410,712) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [SANTAHAT](https://dexscreener.com/solana/Hz9zHQXtm7qoqyP6qW92be2NEWnSB4eP8DsbCzMq5wpw) | `Hz9zHQXtm7qoqyP6qW92be2NEWnSB4eP8DsbCzMq5wpw` | $25.8k | $1.86M | +15286% | +15286% | +15286% | 0.6x | thin liq $25.8k; liq/mcap 1.4%; spike (+15286% 1h, +15286% 6h); lopsided buys/sells 9.89; < 1h old | not scored |
| [AMEP](https://pump.fun/coin/GEYjEhRHQcvxU1qPoa4TvpE1NACGhQ5oBK4TfMUcpump) | `GEYjEhRHQcvxU1qPoa4TvpE1NACGhQ5oBK4TfMUcpump` | $61.5k | $832.4k | +94% | +1295% | +1295% | 15.0x | spike (+94% 1h, +1295% 6h); lopsided buys/sells 3.59 | not scored |
| [RUMORS](https://pump.fun/coin/3UwrENcuTMYZfD7z4XGYkD9VKBG5m2Qs355TfbNrpump) | `3UwrENcuTMYZfD7z4XGYkD9VKBG5m2Qs355TfbNrpump` | $33.1k | $234.4k | +242% | +836% | +836% | 14.9x | thin liq $33.1k; spike (+242% 1h, +836% 6h) | not scored |
| [UEI](https://pump.fun/coin/9djms1XRzFfGYBbZAnBKHtFHemJtmat9DDq2N4rZpump) | `9djms1XRzFfGYBbZAnBKHtFHemJtmat9DDq2N4rZpump` | $51.2k | $607.7k | -31% | +1047% | +1047% | 9.8x | spike (-31% 1h, +1047% 6h); lopsided buys/sells 4.19 | not scored |
| [ALM](https://pump.fun/coin/BqAxNGA9h6Aib8ByZTg4tre3v98iH3vijMceF568pump) | `BqAxNGA9h6Aib8ByZTg4tre3v98iH3vijMceF568pump` | $273.1k | $1.06M | +13% | +1052% | +1052% | 8.0x | spike (+13% 1h, +1052% 6h) | not scored |
| [RUMORS](https://pump.fun/coin/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump) | `CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump` | $37.6k | $256.2k | +15% | +829% | +829% | 61.8x | thin liq $37.6k; churn 62x vol/liq; spike (+15% 1h, +829% 6h) | not scored |

_Timing: total 155s (discovery 70.7s, screen 1.3s, GT prime 0.4s, scoring 82.4s for 8 coins, 8 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 9/152; Helius 429s 90; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
