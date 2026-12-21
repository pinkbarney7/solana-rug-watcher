# Last scan 2026-12-21T01:12:38Z - mode: helius (box heartbeat stale (23262 min); budget 70/3000)

```
[fast_scan] 133 candidate mints from 10 source tags; 131 with pair data; 27 >= $50,000 liq; 12 pass survivor pre-gates (72s)
[fast_scan] scored INSTAR in 71s
[fast_scan] scored CASH in 78s
[fast_scan] scored Pnut  in 79s
[fast_scan] scored AgenC in 79s
[fast_scan] scored jellyjelly in 80s
[fast_scan] scored FCR in 80s
# Market scan 2026-12-21 01:12 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,851 (-2.4% 24h), ETH $1,516 (-3.0% 24h), SOL $58.70 (-2.5% 24h)
- Fear & Greed: 14 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -3.0% (mcap $1.71B, vol $234.53M), pump-fun -3.4% (mcap $627.33M, vol $102.97M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $135.3k | $706.9k | 1.3 d | h24 +12% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 56* | SKIP | [AgenC](https://dexscreener.com/solana/7rKmRknEd6yNkTnVXtX9NRDXLi6MUup2fhKfTMki8U4E) | `7rKmRknEd6yNkTnVXtX9NRDXLi6MUup2fhKfTMki8U4E` | $154.3k | $228.8k | 9.2 h | h24 +443% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 75* | SKIP | [FCR](https://pump.fun/coin/AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump) | `AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump` | $655.0k | $103.75M | 21.5 h | h24 +420785% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $1.07M | $8.47M | 780.5 d | h24 +56% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 273,839) |
| 52* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $2.64M | $24.53M | 690.1 d | h24 -5% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 146,358) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.69M | $104.5k | 478.0 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.1% in 17h (now 1,760,657) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [FCR](https://pump.fun/coin/AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump) | `AwStzpr3uEzWuCPPnp1FwcS28E8GwAoQmwzJTbRBpump` | $655.2k | $103.78M | +0% | +2% | +420881% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 434.77 | 75 |
| [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $28.4k | $193.7k | +297% | +1498% | +653% | 13.4x | thin liq $28.4k; spike (+297% 1h, +1498% 6h) | not scored |
| [BUTTHOLE](https://pump.fun/coin/5TS8b4q7WrTJMUPLZFSGXz4MnAVY5PxHYWFYDsu8pump) | `5TS8b4q7WrTJMUPLZFSGXz4MnAVY5PxHYWFYDsu8pump` | $61.7k | $313.2k | +497% | +497% | +497% | 3.9x | spike (+497% 1h, +497% 6h); lopsided buys/sells 4.87; < 1h old | not scored |
| [FROGBOY](https://pump.fun/coin/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump) | `6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump` | $26.4k | $138.8k | -21% | +679% | +435% | 73.6x | thin liq $26.4k; churn 74x vol/liq; spike (-21% 1h, +679% 6h) | not scored |
| [MISANTHROPIC](https://pump.fun/coin/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump) | `BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump` | $61.7k | $491.9k | -16% | +626% | +626% | 21.2x | spike (-16% 1h, +626% 6h) | not scored |
| [MOUSE](https://dexscreener.com/solana/ERNjroUijM8GBfJThTzxX9Fqhe9j62EuHJXhZRiGpz3i) | `ERNjroUijM8GBfJThTzxX9Fqhe9j62EuHJXhZRiGpz3i` | $15.8k | $62.4k | -1% | +335% | +218% | 19.7x | thin liq $15.8k; spike (-1% 1h, +335% 6h) | not scored |

_Timing: total 153s (discovery 71.1s, screen 1.3s, GT prime 0.4s, scoring 79.7s for 6 coins, 6 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/127; Helius 429s 70; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
