# Last scan 2026-12-25T07:30:19Z - mode: helius (box heartbeat stale (29399 min); budget 0/3000)

```
[fast_scan] 102 candidate mints from 10 source tags; 98 with pair data; 19 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored ZECT in 68s
[fast_scan] scored CLAUDIA in 77s
[fast_scan] scored Christmas in 77s
[fast_scan] scored ZEC in 78s
[fast_scan] scored BIRB in 78s
# Market scan 2026-12-25 07:29 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,694 (+4.1% 24h), ETH $1,573 (+1.6% 24h), SOL $61.64 (+3.2% 24h)
- Fear & Greed: 15 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.9% (mcap $1.76B, vol $249.22M), pump-fun +4.1% (mcap $652.90M, vol $89.22M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [Christmas](https://dexscreener.com/solana/CpTNhLKHTc7c8E23PAD5yQXWHDRkauFNQ2VjwUnquKHF) | `CpTNhLKHTc7c8E23PAD5yQXWHDRkauFNQ2VjwUnquKHF` | $136.4k | $77.8k | 1.7 h | h24 +98% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 54* | SKIP | [ZECT](https://pump.fun/coin/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump) | `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump` | $64.1k | $368.9k | 1.0 d | h24 +681% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #6 Top-10 holders (excl. pools/programs) WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $832.3k | $7.72M | 79.2 d | h24 -4% | #7 Insiders / bundles / LP lock FAIL (+14); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 11h (now 79,378) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.73M | $28.50M | 335.3 d | h24 +4% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 6.1% (+4.7); GATES FAILED: rug-funder link; holders +0.0% in 6h (now 75,022) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.86M | $20.1k | 435.6 d | h24 +12% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.0% in 6h (now 452,906) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [2099](https://pump.fun/coin/GFDABgMvJvuaMujpUbegrWRwU9uu3iy8wXAStCgLpump) | `GFDABgMvJvuaMujpUbegrWRwU9uu3iy8wXAStCgLpump` | $31.8k | $192.4k | -32% | +659% | +659% | 53.9x | thin liq $31.8k; churn 54x vol/liq; spike (-32% 1h, +659% 6h) | not scored |
| [SANT](https://pump.fun/coin/4CbZj9jLbnxoEUJjY5phP12CCr6rDvEo6M2AbS8Npump) | `4CbZj9jLbnxoEUJjY5phP12CCr6rDvEo6M2AbS8Npump` | $43.6k | $434.6k | +110% | +520% | +520% | 11.7x | thin liq $43.6k; spike (+110% 1h, +520% 6h); lopsided buys/sells 35.07 | not scored |
| [ZECT](https://pump.fun/coin/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump) | `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump` | $59.6k | $369.3k | +6% | +16% | +681% | 24.0x | none flagged (still high risk) | 54 |
| [ULTRON](https://pump.fun/coin/ALXj4BYUA19qwPsdamekep1Dr7tpPXwYtEToou8gpump) | `ALXj4BYUA19qwPsdamekep1Dr7tpPXwYtEToou8gpump` | $39.9k | $108.6k | +51% | +159% | +159% | 10.0x | thin liq $39.9k | not scored |
| [JESUS](https://pump.fun/coin/8zD4ckMYmxGU9oMBtV2YeJAdyJMS5kduN2C63bTepump) | `8zD4ckMYmxGU9oMBtV2YeJAdyJMS5kduN2C63bTepump` | $32.6k | $261.1k | +3% | +231% | +231% | 0.4x | thin liq $32.6k | not scored |
| [Christmas](https://dexscreener.com/solana/CpTNhLKHTc7c8E23PAD5yQXWHDRkauFNQ2VjwUnquKHF) | `CpTNhLKHTc7c8E23PAD5yQXWHDRkauFNQ2VjwUnquKHF` | $136.4k | $77.8k | +28% | +98% | +98% | 69.4x | churn 69x vol/liq | 53 |

_Timing: total 151s (discovery 71.5s, screen 1.1s, GT prime 0.4s, scoring 77.8s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/105; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
