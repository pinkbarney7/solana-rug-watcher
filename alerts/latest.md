# Last scan 2026-12-25T15:02:29Z - mode: helius (box heartbeat stale (29851 min); budget 10/3000)

```
[fast_scan] 98 candidate mints from 8 source tags; 92 with pair data; 21 >= $50,000 liq; 8 pass survivor pre-gates (72s)
[fast_scan] scored ZEC in 72s
[fast_scan] scored BIRB in 81s
[fast_scan] scored HELP in 81s
[fast_scan] scored BOO in 82s
[fast_scan] scored JESUS in 82s
[fast_scan] scored jellyjelly in 82s
[fast_scan] scored ZECT in 83s
[fast_scan] scored DSI in 85s
# Market scan 2026-12-25 15:02 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,475 (+0.9% 24h), ETH $1,576 (+0.1% 24h), SOL $61.10 (+0.0% 24h)
- Fear & Greed: 15 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -0.9% (mcap $1.75B, vol $269.91M), pump-fun +4.6% (mcap $677.94M, vol $99.72M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [ZECT](https://pump.fun/coin/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump) | `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump` | $67.9k | $302.6k | 1.3 d | h24 +90% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 45* | CAUTION | [JESUS](https://pump.fun/coin/8zD4ckMYmxGU9oMBtV2YeJAdyJMS5kduN2C63bTepump) | `8zD4ckMYmxGU9oMBtV2YeJAdyJMS5kduN2C63bTepump` | $52.3k | $427.3k | 11.5 h | h24 +442% | #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 49* | CAUTION | [DSI](https://pump.fun/coin/3Uc8RDJb3nyeVAqXTJyGpW6DpDUomce6TdkMvXuvpump) | `3Uc8RDJb3nyeVAqXTJyGpW6DpDUomce6TdkMvXuvpump` | $55.8k | $250.1k | 7.3 h | h24 +489% | #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5); #9 Price momentum WARN (+5) |
| 53* | SKIP | [BOO](https://dexscreener.com/solana/7nbFtSEDUbkaw6skA81AVejNoztteH6nfuak6xmW7CDM) | `7nbFtSEDUbkaw6skA81AVejNoztteH6nfuak6xmW7CDM` | $178.2k | $100.6k | 1.7 h | h24 +61% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 65* | SKIP | [HELP](https://dexscreener.com/solana/2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG) | `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG` | $188.9k | $2.74M | 7.1 h | h24 +10334% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 49* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $2.63M | $23.21M | 694.6 d | h24 +0% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.4% in 94h (now 147,071) |
| 58* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.78M | $32.11M | 335.7 d | h24 +10% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.6% (+5.3); GATES FAILED: rug-funder link; holders +0.1% in 8h (now 75,063) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.80M | $19.7k | 435.9 d | h24 +4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.2% in 8h (now 453,632) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [HELP](https://dexscreener.com/solana/2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG) | `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG` | $120.1k | $2.81M | +4% | +33% | +10633% | 32.6x | liq/mcap 4.3%; churn 33x vol/liq | 65 |
| [REPL](https://dexscreener.com/solana/EFVFJzM2WsjzXim2gQmXsmS6T7H8tu8uA3LdeRCSREPL) | `EFVFJzM2WsjzXim2gQmXsmS6T7H8tu8uA3LdeRCSREPL` | $22.7k | $115.2k | +376% | +376% | +376% | 8.2x | thin liq $22.7k; spike (+376% 1h, +376% 6h); < 1h old | not scored |
| [MEOWCIA](https://pump.fun/coin/rbCxVXkYJGTCzmt3YTusQTCy63UmnTHoboXM9eGpump) | `rbCxVXkYJGTCzmt3YTusQTCy63UmnTHoboXM9eGpump` | $170.8k | $5.60M | +31% | +176% | +636% | 14.4x | liq/mcap 3.0% | not scored |
| [ZEC-MAS](https://pump.fun/coin/AbjVzjWDPUFUNfBDeJvRSgRtd4icV7n3MhRVC46pump) | `AbjVzjWDPUFUNfBDeJvRSgRtd4icV7n3MhRVC46pump` | $16.7k | $65.0k | +154% | +154% | +154% | 10.6x | thin liq $16.7k; spike (+154% 1h, +154% 6h); < 1h old | not scored |
| [JESUS](https://pump.fun/coin/8zD4ckMYmxGU9oMBtV2YeJAdyJMS5kduN2C63bTepump) | `8zD4ckMYmxGU9oMBtV2YeJAdyJMS5kduN2C63bTepump` | $52.2k | $425.6k | +2% | -71% | +440% | 41.9x | churn 42x vol/liq | 45 |
| [DSI](https://pump.fun/coin/3Uc8RDJb3nyeVAqXTJyGpW6DpDUomce6TdkMvXuvpump) | `3Uc8RDJb3nyeVAqXTJyGpW6DpDUomce6TdkMvXuvpump` | $56.0k | $252.5k | -32% | -15% | +494% | 16.0x | none flagged (still high risk) | 49 |

_Timing: total 157s (discovery 70.7s, screen 1.1s, GT prime 0.3s, scoring 84.7s for 8 coins, 8 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 8/168; Helius 429s 90; DEX Screener ok._
_Source gaps: takeovers: empty_

_Full reports: out/<mint>.md (+ .json)_
```
