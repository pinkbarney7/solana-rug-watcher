# Last scan 2026-12-25T20:29:03Z - mode: helius (box heartbeat stale (30178 min); budget 30/3000)

```
[fast_scan] 103 candidate mints from 10 source tags; 95 with pair data; 21 >= $50,000 liq; 6 pass survivor pre-gates (72s)
[fast_scan] scored HELP in 68s
[fast_scan] scored ZEC in 76s
[fast_scan] scored BIRB in 77s
[fast_scan] scored CLAUDIA in 77s
[fast_scan] scored SANT in 78s
# Market scan 2026-12-25 20:28 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,365 (+2.1% 24h), ETH $1,575 (+2.4% 24h), SOL $60.89 (+1.6% 24h)
- Fear & Greed: 15 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.8% (mcap $1.74B, vol $225.88M), pump-fun +5.9% (mcap $674.71M, vol $99.79M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 59* | SKIP | [SANT](https://pump.fun/coin/4CbZj9jLbnxoEUJjY5phP12CCr6rDvEo6M2AbS8Npump) | `4CbZj9jLbnxoEUJjY5phP12CCr6rDvEo6M2AbS8Npump` | $51.0k | $520.4k | 16.0 h | h24 +643% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 64* | SKIP | [HELP](https://dexscreener.com/solana/2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG) | `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG` | $188.7k | $2.21M | 12.6 h | h24 +8345% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $804.6k | $7.41M | 79.8 d | h24 -0% | #7 Insiders / bundles / LP lock FAIL (+14); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders -0.0% in 13h (now 79,368) |
| 58* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.75M | $29.92M | 335.9 d | h24 +2% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.8% (+5); GATES FAILED: rug-funder link; holders +0.1% in 5h (now 75,115) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.85M | $19.8k | 436.2 d | h24 +7% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.2% in 5h (now 454,395) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [TAPP](https://pump.fun/coin/2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump) | `2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump` | $75.4k | $1.02M | +10% | +3796% | +3796% | 37.3x | churn 37x vol/liq; spike (+10% 1h, +3796% 6h) | not scored |
| [HELP](https://dexscreener.com/solana/2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG) | `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG` | $106.4k | $2.18M | +5% | -23% | +8223% | 40.4x | liq/mcap 4.9%; churn 40x vol/liq | 64 |
| [GOAT](https://pump.fun/coin/tWptfEUbftiQCSF54P1XErzXadDVYFvwZ43iQDgpump) | `tWptfEUbftiQCSF54P1XErzXadDVYFvwZ43iQDgpump` | $35.9k | $252.6k | +9% | +895% | +895% | 28.0x | thin liq $35.9k; churn 28x vol/liq; spike (+9% 1h, +895% 6h) | not scored |
| [MEMEMAS](https://pump.fun/coin/5bbQUvLLueHJ7sJu2hXz9rbWecaLCw138MckPcbkpump) | `5bbQUvLLueHJ7sJu2hXz9rbWecaLCw138MckPcbkpump` | $39.6k | $175.0k | +94% | +308% | +308% | 14.4x | thin liq $39.6k; spike (+94% 1h, +308% 6h) | not scored |
| [SANT](https://pump.fun/coin/4CbZj9jLbnxoEUJjY5phP12CCr6rDvEo6M2AbS8Npump) | `4CbZj9jLbnxoEUJjY5phP12CCr6rDvEo6M2AbS8Npump` | $50.9k | $518.2k | -39% | +77% | +640% | 47.6x | churn 48x vol/liq | 59 |
| [wobbles](https://pump.fun/coin/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump) | `49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump` | $36.2k | $296.4k | -12% | +327% | +327% | 18.9x | thin liq $36.2k; spike (-12% 1h, +327% 6h); lopsided buys/sells 4.10 | not scored |

_Timing: total 150s (discovery 70.9s, screen 1.1s, GT prime 0.3s, scoring 77.6s for 5 coins, 5 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 5/105; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
