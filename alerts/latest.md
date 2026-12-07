# Last scan 2026-12-07T16:11:51Z - mode: helius (box heartbeat stale (4000 min); budget 0/3000)

```
[fast_scan] 130 candidate mints from 10 source tags; 128 with pair data; 26 >= $50,000 liq; 7 pass survivor pre-gates (73s)
[fast_scan] scored QBTC in 72s
[fast_scan] scored ACT in 81s
[fast_scan] scored QRL in 81s
[fast_scan] scored ZEC in 81s
[fast_scan] scored PumpFrog in 83s
[fast_scan] scored ACR in 83s
[fast_scan] scored SATINU in 83s
[fast_scan] scored Blip in 84s
[fast_scan] scored VINE in 72s
# Market scan 2026-12-07 16:11 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,851 (+3.0% 24h), ETH $1,475 (+2.4% 24h), SOL $61.28 (-0.9% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.3% (mcap $1.68B, vol $301.38M), pump-fun +0.2% (mcap $683.04M, vol $120.32M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [Blip](https://pump.fun/coin/2V1VcRwbu9qpdfApnZ8iMwX8dTjZJK8eRy55jR5Upump) | `2V1VcRwbu9qpdfApnZ8iMwX8dTjZJK8eRy55jR5Upump` | $101.1k | $405.5k | 1.2 d | h24 -31% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [QRL](https://dexscreener.com/solana/E4rtH4wU9VkuhPgFcxb1uQETbiGz61pwxVf3hNhknsPK) | `E4rtH4wU9VkuhPgFcxb1uQETbiGz61pwxVf3hNhknsPK` | $160.0k | $97.2k | 2.7 h | h24 +199% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [ACR](https://dexscreener.com/solana/C2emSMfY3S7ejmMfvZiroWzA64b1pBBBkpTzrxKCL4PH) | `C2emSMfY3S7ejmMfvZiroWzA64b1pBBBkpTzrxKCL4PH` | $179.9k | $110.6k | 4.2 h | h24 +222% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 59* | SKIP | [QBTC](https://dexscreener.com/solana/6Vidyc5mz6D9iw8BeiMTXcDUgkyjbrxHBFea2NsQQBTC) | `6Vidyc5mz6D9iw8BeiMTXcDUgkyjbrxHBFea2NsQQBTC` | $1.86M | $1.86M | 3.8 h | h24 +0% | #16 Exit liquidity (Jupiter quotes) FAIL (+24); #5 Token / pool age WARN (+5); #7 unknown (+3) |
| 59* | SKIP | [SATINU](https://pump.fun/coin/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump) | `wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump` | $79.9k | $1.31M | 11.4 h | h24 +1311% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 66* | SKIP | [PumpFrog](https://pump.fun/coin/ATSgEAfycVBsUFTZ4ncryqnpphh6WckJnywc8fEKpump) | `ATSgEAfycVBsUFTZ4ncryqnpphh6WckJnywc8fEKpump` | $101.5k | $2.16M | 14.0 h | h24 +2455% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 4.7% (+6.4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 48* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.20M | $6.94M | 683.7 d | h24 -4% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 45h (now 345,367) |
| 52* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.13M | $9.37M | 779.2 d | h24 -5% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 39h (now 136,844) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.80M | $19.1k | 418.0 d | h24 -7% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 17h (now 409,164) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [LAURA](https://pump.fun/coin/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump) | `HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump` | $144.9k | $4.25M | -12% | +5% | +5975% | 21.2x | liq/mcap 3.4% | not scored |
| [Poppy](https://dexscreener.com/solana/6SjiDj8z9BrMdUCiYAYbJ4pqGM2ofpgWpKd8fuTG1qu8) | `6SjiDj8z9BrMdUCiYAYbJ4pqGM2ofpgWpKd8fuTG1qu8` | $30.6k | $173.1k | +649% | +649% | +649% | 22.5x | thin liq $30.6k; spike (+649% 1h, +649% 6h); < 1h old | not scored |
| [PumpFrog](https://pump.fun/coin/ATSgEAfycVBsUFTZ4ncryqnpphh6WckJnywc8fEKpump) | `ATSgEAfycVBsUFTZ4ncryqnpphh6WckJnywc8fEKpump` | $101.6k | $2.17M | +6% | +13% | +2457% | 17.2x | liq/mcap 4.7% | 66 |
| [HASH](https://pump.fun/coin/6PockCsoXZWUfteUASsLkW7LpPVEPj8nXhB1B3ujpump) | `6PockCsoXZWUfteUASsLkW7LpPVEPj8nXhB1B3ujpump` | $19.7k | $84.0k | +234% | +234% | +234% | 15.3x | thin liq $19.7k; spike (+234% 1h, +234% 6h); < 1h old | not scored |
| [SATINU](https://pump.fun/coin/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump) | `wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump` | $79.7k | $1.30M | -6% | +130% | +1305% | 23.4x | none flagged (still high risk) | 59 |
| [INCARNA](https://pump.fun/coin/7suRCkLB9X1Z6UY6EKsHp5vnobZ5zrsiUkq9xtNopump) | `7suRCkLB9X1Z6UY6EKsHp5vnobZ5zrsiUkq9xtNopump` | $17.6k | $71.6k | +180% | +180% | +180% | 5.3x | thin liq $17.6k; spike (+180% 1h, +180% 6h); < 1h old | not scored |

_Timing: total 218s (discovery 71.6s, screen 1.6s, GT prime 0.6s, scoring 144.5s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 9/175; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
