# Last scan 2026-12-06T23:41:25Z - mode: helius (box heartbeat stale (3009 min); budget 40/3000)

```
[fast_scan] 131 candidate mints from 10 source tags; 129 with pair data; 27 >= $50,000 liq; 9 pass survivor pre-gates (77s)
[fast_scan] scored QROLL in 72s
[fast_scan] scored GEP in 81s
[fast_scan] scored SPCX in 81s
[fast_scan] scored ZEC in 82s
[fast_scan] scored QI in 82s
[fast_scan] scored Blip in 82s
[fast_scan] scored qrBTC in 83s
[fast_scan] scored MONA in 83s
[fast_scan] scored jellyjelly in 72s
# Market scan 2026-12-06 23:41 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,245 (+8.4% 24h), ETH $1,432 (+8.9% 24h), SOL $60.86 (+8.8% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +6.0% (mcap $1.67B, vol $331.19M), pump-fun +12.1% (mcap $685.58M, vol $126.65M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 46* | CAUTION | [QI](https://pump.fun/coin/9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump) | `9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump` | $76.5k | $1.15M | 2.9 d | h24 -49% | #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); liq/mcap 6.7% (+4) |
| 53* | SKIP | [MONA](https://dexscreener.com/solana/AqdGUDWapWqs4wKAicjFBnuF71g6bDWKAN4bNh2LSqkN) | `AqdGUDWapWqs4wKAicjFBnuF71g6bDWKAN4bNh2LSqkN` | $184.5k | $180.5k | 4.2 h | h24 +164% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [Blip](https://pump.fun/coin/2V1VcRwbu9qpdfApnZ8iMwX8dTjZJK8eRy55jR5Upump) | `2V1VcRwbu9qpdfApnZ8iMwX8dTjZJK8eRy55jR5Upump` | $101.2k | $491.0k | 12.2 h | h24 +1215% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 57* | SKIP | [QROLL](https://pump.fun/coin/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump) | `Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump` | $50.2k | $563.3k | 11.2 h | h24 +1974% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 57* | SKIP | [qrBTC](https://pump.fun/coin/DfXxGVgxPz2gLP4cya65bLNRVC2WSBXsGCeRYYiDpump) | `DfXxGVgxPz2gLP4cya65bLNRVC2WSBXsGCeRYYiDpump` | $54.4k | $622.2k | 20.5 h | h24 +547% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 71* | SKIP | [GEP](https://pump.fun/coin/DsoKnnKUjjAbRS2fZAPszamwfGTqFRMkfnYX98G5pump) | `DsoKnnKUjjAbRS2fZAPszamwfGTqFRMkfnYX98G5pump` | $667.4k | $104.12M | 16.1 h | h24 +427594% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.6% (+11.2) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $3.44M | $42.04M | 676.0 d | h24 +43% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.0% in 6h (now 144,680) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.52M | $14.18M | 193.7 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.2% in 6h (now 426,351) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.88M | $20.3k | 417.3 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 6h (now 408,724) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [GEP](https://pump.fun/coin/DsoKnnKUjjAbRS2fZAPszamwfGTqFRMkfnYX98G5pump) | `DsoKnnKUjjAbRS2fZAPszamwfGTqFRMkfnYX98G5pump` | $667.4k | $104.13M | +1% | +10% | +427648% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 490.10 | 71 |
| [Cockroach](https://dexscreener.com/solana/GypF641gjmrUcpq7yUscUpqNQa1UVP6fJ8aYAttQiGmT) | `GypF641gjmrUcpq7yUscUpqNQa1UVP6fJ8aYAttQiGmT` | $29.2k | $184.1k | +650% | +576% | +576% | 22.9x | thin liq $29.2k; spike (+650% 1h, +576% 6h) | not scored |
| [QROLL](https://pump.fun/coin/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump) | `Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump` | $50.2k | $563.3k | +21% | -4% | +1974% | 13.7x | none flagged (still high risk) | 57 |
| [GAYTES](https://dexscreener.com/solana/C6nBhDj9DjexUm8q9Jy49EcKbRsATt5jSM7X6FUmYg7g) | `C6nBhDj9DjexUm8q9Jy49EcKbRsATt5jSM7X6FUmYg7g` | $136.6k | $296.1k | +30% | +565% | +565% | 204.1x | churn 204x vol/liq; spike (+30% 1h, +565% 6h) | not scored |
| [WBTC](https://pump.fun/coin/Cu7UgYXspvL3TCmD27A6rhYttvLjHWps5h732MF1pump) | `Cu7UgYXspvL3TCmD27A6rhYttvLjHWps5h732MF1pump` | $51.8k | $590.2k | +25% | +593% | +593% | 18.2x | spike (+25% 1h, +593% 6h) | not scored |
| [HKR](https://pump.fun/coin/5DLMQuAJdQp4sWvPoNqNqLx8uEjWcFBaTLxLDRCBpump) | `5DLMQuAJdQp4sWvPoNqNqLx8uEjWcFBaTLxLDRCBpump` | $20.7k | $84.1k | -20% | +0% | +1561% | 30.6x | thin liq $20.7k; churn 31x vol/liq | not scored |

_Timing: total 221s (discovery 71.2s, screen 5.5s, GT prime 0.3s, scoring 144.1s for 9 coins, 9 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 9/175; Helius 429s 100; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
