# Last scan 2026-12-08T05:01:30Z - mode: helius (box heartbeat stale (4770 min); budget 10/3000)

```
[fast_scan] 121 candidate mints from 10 source tags; 118 with pair data; 19 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored SATINU in 69s
[fast_scan] scored SPCX in 76s
[fast_scan] scored AVA in 77s
[fast_scan] scored ZEC in 77s
[fast_scan] scored Poppy in 85s
# Market scan 2026-12-08 05:01 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,236 (-0.6% 24h), ETH $1,445 (-2.3% 24h), SOL $59.58 (-3.4% 24h)
- Fear & Greed: 7 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.0% (mcap $1.65B, vol $279.08M), pump-fun -0.7% (mcap $676.63M, vol $101.40M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 47* | CAUTION | [SATINU](https://pump.fun/coin/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump) | `wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump` | $91.7k | $1.67M | 1.0 d | h24 +108% | #3 Liquidity vs market cap WARN (+7); liq/mcap 5.5% (+5.4); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [Poppy](https://dexscreener.com/solana/BcHwWcAq7yLpXjbERHwqgTGy7NAtcyoTLGTNW1xces7H) | `BcHwWcAq7yLpXjbERHwqgTGy7NAtcyoTLGTNW1xces7H` | $187.2k | $120.3k | 2.8 h | h24 +218% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [AVA](https://pump.fun/coin/DKu9kykSfbN5LBfFXtNNDPaX35o4Fv6vJ9FKk7pZpump) | `DKu9kykSfbN5LBfFXtNNDPaX35o4Fv6vJ9FKk7pZpump` | $1.01M | $8.12M | 754.4 d | h24 -9% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +1.2% in 357h (now 113,633) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.93M | $19.0k | 418.5 d | h24 -4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.3% in 13h (now 410,379) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.58M | $14.01M | 194.9 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); GATES FAILED: authorities, rug-funder link; holders +1.0% in 24h (now 431,177) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [GRINDOOR](https://pump.fun/coin/HebauSrhg2LqS1RGrP6mnXKDTYnUgJhJE1nUPiWQpump) | `HebauSrhg2LqS1RGrP6mnXKDTYnUgJhJE1nUPiWQpump` | $51.4k | $597.2k | +556% | +556% | +556% | 19.9x | spike (+556% 1h, +556% 6h); < 1h old | not scored |
| [Flokimas](https://pump.fun/coin/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump) | `8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump` | $49.1k | $571.4k | -9% | +988% | +988% | 6.9x | thin liq $49.1k; spike (-9% 1h, +988% 6h); lopsided buys/sells 5.82 | not scored |
| [BitJesus](https://pump.fun/coin/CcGypbPxD7Q4iMBNjwwsNyLQoMLdZVJyy4kYDqDMpump) | `CcGypbPxD7Q4iMBNjwwsNyLQoMLdZVJyy4kYDqDMpump` | $41.5k | $397.4k | -32% | +444% | +444% | 17.3x | thin liq $41.5k; spike (-32% 1h, +444% 6h) | not scored |
| [Poppy](https://dexscreener.com/solana/6SjiDj8z9BrMdUCiYAYbJ4pqGM2ofpgWpKd8fuTG1qu8) | `6SjiDj8z9BrMdUCiYAYbJ4pqGM2ofpgWpKd8fuTG1qu8` | $39.4k | $283.9k | -8% | -22% | +1128% | 61.1x | thin liq $39.4k; churn 61x vol/liq | not scored |
| [ballhog](https://pump.fun/coin/3fWp9A3QXU5kkCSGPNazezMJ7ze99W15NKTbiST8pump) | `3fWp9A3QXU5kkCSGPNazezMJ7ze99W15NKTbiST8pump` | $22.3k | $109.5k | +43% | +338% | +338% | 46.6x | thin liq $22.3k; churn 47x vol/liq; spike (+43% 1h, +338% 6h) | not scored |
| [Poppy](https://dexscreener.com/solana/BcHwWcAq7yLpXjbERHwqgTGy7NAtcyoTLGTNW1xces7H) | `BcHwWcAq7yLpXjbERHwqgTGy7NAtcyoTLGTNW1xces7H` | $187.7k | $120.7k | +18% | +219% | +219% | 100.7x | churn 101x vol/liq | 56 |

_Timing: total 158s (discovery 70.9s, screen 1.6s, GT prime 0.3s, scoring 84.9s for 5 coins, 5 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 5/111; Helius 429s 61; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
