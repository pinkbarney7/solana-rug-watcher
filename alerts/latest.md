# Last scan 2026-12-21T23:25:19Z - mode: helius (box heartbeat stale (24594 min); budget 30/3000)

```
[fast_scan] 124 candidate mints from 10 source tags; 120 with pair data; 25 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored Cheese in 70s
[fast_scan] scored ACT in 78s
[fast_scan] scored GRIFFAIN in 79s
[fast_scan] scored SOLC in 79s
[fast_scan] scored BANTHROPIC in 80s
[fast_scan] scored SPCX in 80s
# Market scan 2026-12-21 23:24 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,011 (-2.7% 24h), ETH $1,481 (-3.5% 24h), SOL $57.93 (-2.2% 24h)
- Fear & Greed: 14 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.4% (mcap $1.67B, vol $204.14M), pump-fun -1.5% (mcap $615.93M, vol $96.94M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 47* | CAUTION | [BANTHROPIC](https://pump.fun/coin/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump) | `A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump` | $78.0k | $1.31M | 1.0 d | h24 +91% | #3 Liquidity vs market cap WARN (+7); liq/mcap 5.9% (+4.9); #8 Turnover / bot pattern WARN (+4) |
| 50* | SKIP | [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $178.7k | $1.12M | 1.7 d | h24 +66% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 55* | SKIP | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $585.3k | $2.61M | 23.0 h | h24 +1212% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [GRIFFAIN](https://dexscreener.com/solana/KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP) | `KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP` | $1.21M | $9.83M | 779.0 d | h24 +15% | #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 178,457 (growth n/a: first sighting) |
| 52* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $943.3k | $6.75M | 793.5 d | h24 -3% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.1% in 180h (now 137,155) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.61M | $16.15M | 208.6 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 6h (now 451,377) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $131.9k | $2.77M | -19% | +235% | +10874% | 58.9x | liq/mcap 4.8%; churn 59x vol/liq | 55 |
| [OBLIT](https://dexscreener.com/solana/6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR) | `6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR` | $29.3k | $196.6k | +664% | +664% | +664% | 18.1x | thin liq $29.3k; spike (+664% 1h, +664% 6h); < 1h old | not scored |
| [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $76.9k | $1.16M | +8% | +101% | +3161% | 34.0x | churn 34x vol/liq | 50 |
| [YOKAI](https://pump.fun/coin/9MX6LvQ3QSc7e7k1jNGg7xVzmhjoqTWTVVVndUNjpump) | `9MX6LvQ3QSc7e7k1jNGg7xVzmhjoqTWTVVVndUNjpump` | $65.8k | $291.6k | -17% | +1211% | +838% | 7.6x | spike (-17% 1h, +1211% 6h) | not scored |
| [ZOL](https://dexscreener.com/solana/UQLWvkwiSsnViuVBy7oArMtzb5RAZyrdJ79amQFrzoL) | `UQLWvkwiSsnViuVBy7oArMtzb5RAZyrdJ79amQFrzoL` | $27.7k | $127.1k | -34% | +612% | +1402% | 27.3x | thin liq $27.7k; churn 27x vol/liq; spike (-34% 1h, +612% 6h) | not scored |
| [CC](https://pump.fun/coin/9BZAnpKoFDupGcKTXL8ktgrgzbCV66ox5RfVV9kkpump) | `9BZAnpKoFDupGcKTXL8ktgrgzbCV66ox5RfVV9kkpump` | $49.9k | $572.3k | +0% | +622% | +622% | 18.9x | thin liq $49.9k; spike (+0% 1h, +622% 6h) | not scored |

_Timing: total 153s (discovery 71.4s, screen 1.4s, GT prime 0.4s, scoring 79.9s for 6 coins, 6 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/127; Helius 429s 75; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
