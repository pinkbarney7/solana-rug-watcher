# Last scan 2026-12-13T07:54:54Z - mode: helius (box heartbeat stale (12144 min); budget 0/3000)

```
[fast_scan] 128 candidate mints from 10 source tags; 126 with pair data; 24 >= $50,000 liq; 11 pass survivor pre-gates (72s)
[fast_scan] scored NBR in 77s
[fast_scan] scored BOME in 85s
[fast_scan] scored ZEC in 86s
[fast_scan] scored OPENAI in 86s
[fast_scan] scored STARLINK in 87s
[fast_scan] scored BEAT in 87s
# Market scan 2026-12-13 07:54 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $48,596 (+2.3% 24h), ETH $1,493 (+2.3% 24h), SOL $58.22 (+0.6% 24h)
- Fear & Greed: 7 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.7% (mcap $1.66B, vol $222.70M), pump-fun +2.3% (mcap $694.01M, vol $86.77M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [BEAT](https://pump.fun/coin/3yEaiiDXzAsvSkEpoksMH6UPMhoMym1bwDTfqyd4pump) | `3yEaiiDXzAsvSkEpoksMH6UPMhoMym1bwDTfqyd4pump` | $372.3k | $1.50M | 1.1 d | h24 +139% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [STARLINK](https://dexscreener.com/solana/5wxaGifXYhfxvsEr2jr64h1dxwf3xWQxm9qRYDm4erfb) | `5wxaGifXYhfxvsEr2jr64h1dxwf3xWQxm9qRYDm4erfb` | $150.6k | $109.4k | 1.4 h | h24 +132% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [NBR](https://pump.fun/coin/rqgDwbp1yoipKSekUqxYupe7XFLTZkRwRUXwJoSpump) | `rqgDwbp1yoipKSekUqxYupe7XFLTZkRwRUXwJoSpump` | $806.1k | $158.63M | 2.1 d | h24 +38% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.5% (+11.4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [BOME](https://dexscreener.com/solana/ukHH6c7mMyiWCf1b9pnWe25TSpkDDt3H5pQZgZ74J82) | `ukHH6c7mMyiWCf1b9pnWe25TSpkDDt3H5pQZgZ74J82` | $8.24M | $29.18M | 1004.0 d | h24 +5% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 324,744 (growth n/a: first sighting) |
| 67* | SKIP | [OPENAI](https://dexscreener.com/solana/PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF) | `PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF` | $499.8k | $1.80M | 453.1 d | h24 -8% | #2 Authorities / extensions FAIL (+40); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 unknown (+3); GATES FAILED: authorities, rug-funder link; holders +0.5% in 13h (now 150,009) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.93M | $18.1k | 423.6 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.2% in 59h (now 412,236) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [ZK256](https://pump.fun/coin/GfU6MjnZagCCbfiaFbnAvVpC92D4rQntt6hHGTLypump) | `GfU6MjnZagCCbfiaFbnAvVpC92D4rQntt6hHGTLypump` | $33.2k | $219.5k | +101% | +821% | +821% | 44.0x | thin liq $33.2k; churn 44x vol/liq; spike (+101% 1h, +821% 6h) | not scored |
| [zk256](https://pump.fun/coin/Da6BZFeGQfvXe5msaUmqhMhXgZoAQRpqP9dpSM5pump) | `Da6BZFeGQfvXe5msaUmqhMhXgZoAQRpqP9dpSM5pump` | $28.6k | $95.5k | +294% | +294% | +294% | 15.6x | thin liq $28.6k; spike (+294% 1h, +294% 6h); < 1h old | not scored |
| [SMH](https://dexscreener.com/solana/EemqQ1v6bo5yb7Fpxrv2LiuWXHrRYPk9fhT7Qppip37Q) | `EemqQ1v6bo5yb7Fpxrv2LiuWXHrRYPk9fhT7Qppip37Q` | $11.6k | $30.4k | -1% | +18% | +1746% | 7.4x | thin liq $11.6k | not scored |
| [FIGHT](https://pump.fun/coin/FLwJLFnG1ep7LqL2BfBFXQ2WpFFxD43RXqmBeVLzpump) | `FLwJLFnG1ep7LqL2BfBFXQ2WpFFxD43RXqmBeVLzpump` | $15.6k | $66.6k | +175% | +175% | +175% | 2.4x | thin liq $15.6k; spike (+175% 1h, +175% 6h); < 1h old | not scored |
| [STARLINK](https://dexscreener.com/solana/5wxaGifXYhfxvsEr2jr64h1dxwf3xWQxm9qRYDm4erfb) | `5wxaGifXYhfxvsEr2jr64h1dxwf3xWQxm9qRYDm4erfb` | $150.8k | $109.6k | +93% | +132% | +132% | 17.9x | none flagged (still high risk) | 53 |
| [CONCENTRIC](https://pump.fun/coin/AejoXuZM4ATs1bv2wk8iKiBUKNoBnxnnS4bzUDPxpump) | `AejoXuZM4ATs1bv2wk8iKiBUKNoBnxnnS4bzUDPxpump` | $27.7k | $145.0k | +22% | +19% | +484% | 67.6x | thin liq $27.7k; churn 68x vol/liq | not scored |

_Timing: total 160s (discovery 71.1s, screen 1.3s, GT prime 0.3s, scoring 86.9s for 6 coins, 6 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/127; Helius 429s 70; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
