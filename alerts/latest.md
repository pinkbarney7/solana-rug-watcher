# Last scan 2026-12-22T18:07:59Z - mode: helius (box heartbeat stale (25717 min); budget 20/3000)

```
[fast_scan] 111 candidate mints from 9 source tags; 106 with pair data; 21 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored FIGHT in 72s
[fast_scan] scored Cheese in 80s
[fast_scan] scored Pilly in 81s
[fast_scan] scored BIRB in 81s
[fast_scan] scored SPCX in 82s
[fast_scan] scored GRIFFAIN in 83s
[fast_scan] scored SOLC in 83s
[fast_scan] scored BANTHROPIC in 85s
# Market scan 2026-12-22 18:07 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,055 (+0.4% 24h), ETH $1,463 (-1.1% 24h), SOL $57.03 (-0.3% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -3.6% (mcap $1.60B, vol $204.89M), pump-fun +0.1% (mcap $606.39M, vol $93.93M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $335.1k | $2.30M | 1.7 d | h24 +118% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 46* | CAUTION | [BANTHROPIC](https://pump.fun/coin/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump) | `A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump` | $72.3k | $1.05M | 1.8 d | h24 -25% | #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); liq/mcap 6.9% (+3.7) |
| 50* | SKIP | [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $110.8k | $656.2k | 2.5 d | h24 -43% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 56* | SKIP | [Pilly](https://pump.fun/coin/5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump) | `5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump` | $106.7k | $433.7k | 18.4 h | h24 +877% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 64* | SKIP | [FIGHT](https://dexscreener.com/solana/7eCzctjCWWEN8UwZ2WvjPubYqu59BnGNXETCnJee2TrB) | `7eCzctjCWWEN8UwZ2WvjPubYqu59BnGNXETCnJee2TrB` | $162.3k | $436.0k | 7.3 h | h24 +976% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [GRIFFAIN](https://dexscreener.com/solana/KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP) | `KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP` | $1.18M | $9.40M | 779.8 d | h24 -5% | #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 7h (now 178,582) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.63M | $22.98M | 332.8 d | h24 -8% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 7h (now 74,919) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.55M | $15.60M | 209.4 d | h24 -2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 19h (now 451,541) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Grinch](https://dexscreener.com/solana/FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler) | `FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler` | $67.5k | $853.3k | -17% | +3012% | +3526% | 48.4x | churn 48x vol/liq; spike (-17% 1h, +3012% 6h) | not scored |
| [ADA](https://pump.fun/coin/2cJKCVC2jWjayLuE2LU9WLvKcrC8qUkMiNwVjMj5pump) | `2cJKCVC2jWjayLuE2LU9WLvKcrC8qUkMiNwVjMj5pump` | $106.3k | $1.12M | +124% | +1355% | +2082% | 5.9x | spike (+124% 1h, +1355% 6h) | not scored |
| [OBLIT](https://dexscreener.com/solana/6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR) | `6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR` | $49.5k | $450.1k | +40% | +215% | +1648% | 41.1x | thin liq $49.5k; churn 41x vol/liq | not scored |
| [USERZERO](https://pump.fun/coin/5zqj7o6umSxDA5DK9UZGed66W63hgtwMEVGNM8Ykpump) | `5zqj7o6umSxDA5DK9UZGed66W63hgtwMEVGNM8Ykpump` | $23.8k | $137.7k | +112% | +492% | +492% | 18.3x | thin liq $23.8k; spike (+112% 1h, +492% 6h) | not scored |
| [FIGHT](https://dexscreener.com/solana/7eCzctjCWWEN8UwZ2WvjPubYqu59BnGNXETCnJee2TrB) | `7eCzctjCWWEN8UwZ2WvjPubYqu59BnGNXETCnJee2TrB` | $162.6k | $437.2k | +34% | +253% | +979% | 108.0x | churn 108x vol/liq | 64 |
| [Qavvi](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) | `F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump` | $17.6k | $81.2k | +254% | +254% | +254% | 10.6x | thin liq $17.6k; spike (+254% 1h, +254% 6h); < 1h old | not scored |

_Timing: total 157s (discovery 71.0s, screen 1.1s, GT prime 0.3s, scoring 84.6s for 8 coins, 8 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 8/163; Helius 429s 90; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
