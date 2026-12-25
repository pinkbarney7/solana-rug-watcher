# Last scan 2026-12-25T01:01:55Z - mode: helius (box heartbeat stale (29011 min); budget 50/3000)

```
[fast_scan] 117 candidate mints from 10 source tags; 111 with pair data; 22 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored Qavvi in 78s
[fast_scan] scored ZEC in 84s
[fast_scan] scored BIRB in 85s
[fast_scan] scored ZECT in 85s
[fast_scan] scored SPCX in 85s
# Market scan 2026-12-25 01:01 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,297 (+5.1% 24h), ETH $1,560 (+2.4% 24h), SOL $61.27 (+4.1% 24h)
- Fear & Greed: 15 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +4.6% (mcap $1.76B, vol $251.10M), pump-fun +5.1% (mcap $652.38M, vol $86.34M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Qavvi](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) | `F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump` | $98.3k | $459.1k | 2.3 d | h24 -18% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 58* | SKIP | [ZECT](https://pump.fun/coin/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump) | `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump` | $62.4k | $316.9k | 18.0 h | h24 +570% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.73M | $28.75M | 335.1 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 6.0% (+4.8); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 75,017) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.86M | $20.1k | 435.3 d | h24 +15% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 4h (now 453,109) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.58M | $16.46M | 211.7 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.3% in 17h (now 456,861) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [SI](https://pump.fun/coin/Fr6CqWt4HqAdCgEf3eR1Q7MAq3dzeua3Gr7PTCtppump) | `Fr6CqWt4HqAdCgEf3eR1Q7MAq3dzeua3Gr7PTCtppump` | $58.9k | $752.1k | -12% | +1154% | +1154% | 17.7x | spike (-12% 1h, +1154% 6h) | not scored |
| [SANTAPEPE](https://pump.fun/coin/EWsLZWKAXgf8QdHMMNdP4gTauRs5fCoJHcnrTYdApump) | `EWsLZWKAXgf8QdHMMNdP4gTauRs5fCoJHcnrTYdApump` | $38.7k | $344.6k | +494% | +494% | +494% | 11.7x | thin liq $38.7k; spike (+494% 1h, +494% 6h); < 1h old | not scored |
| [SA](https://pump.fun/coin/7Y3PRi8qypdyoBSAKhXPudDGrwXyeHhfSji7ztTFpump) | `7Y3PRi8qypdyoBSAKhXPudDGrwXyeHhfSji7ztTFpump` | $70.2k | $330.4k | -15% | +674% | +674% | 7.2x | spike (-15% 1h, +674% 6h) | not scored |
| [KM](https://dexscreener.com/solana/FThrNpdic79XRV6i9aCWQ2UTp7oRQuCXAgUWtZR2cs42) | `FThrNpdic79XRV6i9aCWQ2UTp7oRQuCXAgUWtZR2cs42` | $136.3k | $766.9k | +203% | +205% | +541% | 3.2x | spike (+203% 1h, +205% 6h) | not scored |
| [JellyJelly](https://dexscreener.com/solana/99KrSByj1ZFcNiLZ1kEUm3qB7AUYMU36eEBdpiMkVTTR) | `99KrSByj1ZFcNiLZ1kEUm3qB7AUYMU36eEBdpiMkVTTR` | $17.4k | $60.4k | +98% | +144% | +144% | 67.1x | thin liq $17.4k; churn 67x vol/liq | not scored |
| [JellyJelly](https://pump.fun/coin/DrxrgMFmZKghAYpuDMmgBwF5cEFbCgTF1udhTQ58pump) | `DrxrgMFmZKghAYpuDMmgBwF5cEFbCgTF1udhTQ58pump` | $20.7k | $96.8k | -16% | +283% | +283% | 28.0x | thin liq $20.7k; churn 28x vol/liq | not scored |

_Timing: total 158s (discovery 71.4s, screen 1.1s, GT prime 0.5s, scoring 85.1s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/110; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
