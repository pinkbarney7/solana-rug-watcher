# Last scan 2026-12-17T23:20:08Z - mode: helius (box heartbeat stale (18828 min); budget 40/3000)

```
[fast_scan] 128 candidate mints from 9 source tags; 125 with pair data; 31 >= $50,000 liq; 13 pass survivor pre-gates (72s)
[fast_scan] scored NOAH in 73s
[fast_scan] scored USQR in 80s
[fast_scan] scored ZEC in 81s
[fast_scan] scored jellyjelly in 81s
[fast_scan] scored DOF in 82s
[fast_scan] scored ODALL in 82s
[fast_scan] scored NFL in 83s
[fast_scan] scored GEN in 83s
[fast_scan] scored Pnut  in 71s
# Market scan 2026-12-17 23:19 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,462 (+3.5% 24h), ETH $1,464 (+8.1% 24h), SOL $57.03 (+5.0% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +6.8% (mcap $1.71B, vol $331.28M), pump-fun +4.7% (mcap $689.21M, vol $131.66M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 47* | CAUTION | [GEN](https://dexscreener.com/solana/87teUipoqS1vFDDDRSgNRmKKdNysNA4cC3iUTMy1Wqno) | `87teUipoqS1vFDDDRSgNRmKKdNysNA4cC3iUTMy1Wqno` | $181.6k | $101.2k | 2.0 h | h24 +57% | #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4); #6 unknown (+3) |
| 47* | CAUTION | [NFL](https://dexscreener.com/solana/F3igfF7ESQcsaSoC2cSS3cka3XJWJsBaLRR1wRqEG2RS) | `F3igfF7ESQcsaSoC2cSS3cka3XJWJsBaLRR1wRqEG2RS` | $153.7k | $103.7k | 1.6 h | h24 +152% | #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4); #6 unknown (+3) |
| 48* | CAUTION | [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $158.1k | $2.32M | 1.2 d | h24 -26% | #3 Liquidity vs market cap WARN (+7); #7 Insiders / bundles / LP lock WARN (+5); liq/mcap 6.8% (+3.8) |
| 67* | SKIP | [DOF](https://pump.fun/coin/HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump) | `HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump` | $627.9k | $98.39M | 1.2 d | h24 +25% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.2) |
| 73* | SKIP | [USQR](https://pump.fun/coin/FCuRnHGymnLEhemtVm1P3wvLLz7PZEJPA6mA7D2jpump) | `FCuRnHGymnLEhemtVm1P3wvLLz7PZEJPA6mA7D2jpump` | $1.10M | $249.18M | 9.4 h | h24 +1044227% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |
| 76* | SKIP | [ODALL](https://dexscreener.com/solana/BEQpYhrErmd7DkJ6mpQM3bqiqFk6bAinVDQvwZqVYBqR) | `BEQpYhrErmd7DkJ6mpQM3bqiqFk6bAinVDQvwZqVYBqR` | $55.1k | $637.7k | 2.1 d | h24 -7% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 49* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $938.0k | $6.87M | 777.4 d | h24 -14% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.7% in 44h (now 272,539) |
| 53* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.25M | $67.15M | 687.0 d | h24 +0% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 145,220) |
| 71* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.93M | $16.5k | 428.3 d | h24 +3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.0% in 3h (now 417,827) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [USQR](https://pump.fun/coin/FCuRnHGymnLEhemtVm1P3wvLLz7PZEJPA6mA7D2jpump) | `FCuRnHGymnLEhemtVm1P3wvLLz7PZEJPA6mA7D2jpump` | $1.00M | $249.18M | +3% | +16% | +1044261% | 0.5x | liq/mcap 0.4% | 73 |
| [DMR](https://dexscreener.com/solana/BExyUr82a3TLoom3haHxYGgbUGLRJQBqats9QMrSeTWs) | `BExyUr82a3TLoom3haHxYGgbUGLRJQBqats9QMrSeTWs` | $12.0k | $1.55M | +30282% | +30282% | +30282% | 0.7x | thin liq $12.0k; liq/mcap 0.8%; spike (+30282% 1h, +30282% 6h); lopsided buys/sells 9.25; < 1h old | not scored |
| [WIN](https://pump.fun/coin/9QvRgJU4orfQacN2jWQ9jzU4nLHWuVqi8RT1udnepump) | `9QvRgJU4orfQacN2jWQ9jzU4nLHWuVqi8RT1udnepump` | $823.1k | $1.14M | -1% | +69312% | +4983% | 0.1x | spike (-1% 1h, +69312% 6h) | not scored |
| [MDX](https://dexscreener.com/solana/AqiLGoAsmrXbaL5dS6NQWWyCua1c8nAYP4N1hj4p3Kch) | `AqiLGoAsmrXbaL5dS6NQWWyCua1c8nAYP4N1hj4p3Kch` | $35.6k | $217.1k | +15% | +13020% | +13020% | 14.4x | thin liq $35.6k; spike (+15% 1h, +13020% 6h) | not scored |
| [E/OPT](https://pump.fun/coin/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump) | `3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump` | $28.0k | $167.6k | +606% | +606% | +606% | 44.1x | thin liq $28.0k; churn 44x vol/liq; spike (+606% 1h, +606% 6h); < 1h old | not scored |
| [katakana](https://pump.fun/coin/6QqBQebUsqon1yBLXD3o8DUY18oduPFLsvdUdx4mpump) | `6QqBQebUsqon1yBLXD3o8DUY18oduPFLsvdUdx4mpump` | $19.4k | $94.0k | +296% | +296% | +296% | 14.2x | thin liq $19.4k; spike (+296% 1h, +296% 6h); < 1h old | not scored |

_Timing: total 217s (discovery 70.9s, screen 1.3s, GT prime 0.4s, scoring 144.8s for 9 coins, 9 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 9/181; Helius 429s 100; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
