# Last scan 2026-12-18T02:28:42Z - mode: helius (box heartbeat stale (19017 min); budget 60/3000)

```
[fast_scan] 128 candidate mints from 10 source tags; 126 with pair data; 25 >= $50,000 liq; 5 pass survivor pre-gates (64s)
[fast_scan] scored GTFS in 72s
[fast_scan] scored GEN in 81s
[fast_scan] scored BITCAT in 82s
[fast_scan] scored ODALL in 85s
[fast_scan] scored NOAH in 86s
[fast_scan] scored BYTE in 87s
[fast_scan] scored Punch in 88s
[fast_scan] scored AgenC in 88s
[fast_scan] scored JOB in 73s
# Market scan 2026-12-18 02:28 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $44,673 (-0.3% 24h), ETH $1,431 (+2.9% 24h), SOL $55.51 (+0.6% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.2% (mcap $1.69B, vol $332.28M), pump-fun +2.2% (mcap $679.93M, vol $136.18M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 47* | CAUTION | [BITCAT](https://dexscreener.com/solana/AVUjnmRnizm2g6mZEzidDbkdKdNhJbcQu95eufbiurJh) | `AVUjnmRnizm2g6mZEzidDbkdKdNhJbcQu95eufbiurJh` | $129.9k | $83.2k | 1.2 h | h24 +108% | #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4); #6 unknown (+3) |
| 47* | CAUTION | [BYTE](https://dexscreener.com/solana/BEjY7UpzkHYdxihFbb39mZymWUJackgPPXeZbyZdK5bt) | `BEjY7UpzkHYdxihFbb39mZymWUJackgPPXeZbyZdK5bt` | $115.0k | $67.6k | 1.2 h | h24 +90% | #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4); #6 unknown (+3) |
| 48* | CAUTION | [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $146.7k | $2.03M | 1.3 d | h24 -12% | #3 Liquidity vs market cap WARN (+7); #7 Insiders / bundles / LP lock WARN (+5); liq/mcap 7.2% (+3.3) |
| 53* | SKIP | [GEN](https://dexscreener.com/solana/87teUipoqS1vFDDDRSgNRmKKdNysNA4cC3iUTMy1Wqno) | `87teUipoqS1vFDDDRSgNRmKKdNysNA4cC3iUTMy1Wqno` | $197.8k | $153.8k | 5.1 h | h24 +138% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 70* | SKIP | [GTFS](https://pump.fun/coin/Cz3LEhsv5enHmwomeZG5JUcvNU7rRK52oXkkrm3Tpump) | `Cz3LEhsv5enHmwomeZG5JUcvNU7rRK52oXkkrm3Tpump` | $813.9k | $169.07M | 11.8 h | h24 +711363% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.5% (+11.4) |
| 73* | SKIP | [ODALL](https://dexscreener.com/solana/BEQpYhrErmd7DkJ6mpQM3bqiqFk6bAinVDQvwZqVYBqR) | `BEQpYhrErmd7DkJ6mpQM3bqiqFk6bAinVDQvwZqVYBqR` | $56.8k | $644.4k | 2.2 d | h24 +14% | #2 Authorities / extensions FAIL (+40); #3 Liquidity vs market cap WARN (+7); #16 Exit liquidity (Jupiter quotes) WARN (+7) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Punch](https://pump.fun/coin/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | `NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump` | $248.6k | $778.0k | 315.7 d | h24 -23% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders -0.1% in 18h (now 107,575) |
| 38* | CAUTION | [AgenC](https://pump.fun/coin/5yC9BM8KUsJTPbWPLfA2N8qH1s9V8DQ3Vcw1G6Jdpump) | `5yC9BM8KUsJTPbWPLfA2N8qH1s9V8DQ3Vcw1G6Jdpump` | $378.5k | $2.83M | 296.1 d | h24 -29% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders 38,604 (growth n/a: first sighting) |
| 48* | CAUTION | [JOB](https://pump.fun/coin/9Pq7aLAbhDG2tTnS22cm6kuysZVcZpLFE368HWuypump) | `9Pq7aLAbhDG2tTnS22cm6kuysZVcZpLFE368HWuypump` | $164.8k | $1.84M | 51.3 d | h24 -25% | #3 Liquidity vs market cap WARN (+7); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 11,050 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [GTFS](https://pump.fun/coin/Cz3LEhsv5enHmwomeZG5JUcvNU7rRK52oXkkrm3Tpump) | `Cz3LEhsv5enHmwomeZG5JUcvNU7rRK52oXkkrm3Tpump` | $810.7k | $168.13M | +9% | +19% | +707409% | 0.5x | liq/mcap 0.5% | 70 |
| [BTC](https://pump.fun/coin/2WqJ35eJnJwL7tLxqnJxip74qs6SFRuskkmzk5fMpump) | `2WqJ35eJnJwL7tLxqnJxip74qs6SFRuskkmzk5fMpump` | $20.9k | $118.2k | +162% | +162% | +162% | 9.1x | thin liq $20.9k; spike (+162% 1h, +162% 6h); lopsided buys/sells 3.61; < 1h old | not scored |
| [e/opt](https://pump.fun/coin/6DHFFGa2RnsUFQAGfbc6Wv1woNsnUrydzXihJqxbpump) | `6DHFFGa2RnsUFQAGfbc6Wv1woNsnUrydzXihJqxbpump` | $17.3k | $74.4k | +70% | +215% | +215% | 21.6x | thin liq $17.3k | not scored |
| [ABTC](https://pump.fun/coin/9VgxBSbNXQNqLXeuiB5Rc5zrZKvTTzVBbdHdqewcpump) | `9VgxBSbNXQNqLXeuiB5Rc5zrZKvTTzVBbdHdqewcpump` | $22.7k | $140.8k | +122% | +122% | +122% | 3.4x | thin liq $22.7k; spike (+122% 1h, +122% 6h); lopsided buys/sells 8.90; < 1h old | not scored |
| [ROBMAS](https://pump.fun/coin/J4QucFx6SiUELVZZgdhDU5AhcJkChGLw7YecFSihpump) | `J4QucFx6SiUELVZZgdhDU5AhcJkChGLw7YecFSihpump` | $12.9k | $48.5k | +117% | +104% | +104% | 3.2x | thin liq $12.9k; spike (+117% 1h, +104% 6h) | not scored |
| [Worgl](https://pump.fun/coin/CJFoEkY1hMN4Am8ERgPdTCTuh81SVvn2VkcTgiBDpump) | `CJFoEkY1hMN4Am8ERgPdTCTuh81SVvn2VkcTgiBDpump` | $16.7k | $70.3k | -6% | +211% | +211% | 30.0x | thin liq $16.7k; churn 30x vol/liq | not scored |

_Timing: total 209s (discovery 62.6s, screen 1.3s, GT prime 0.4s, scoring 144.9s for 9 coins, 9 newly scored). ~30 Helius credits (smart-money discovery 30). HTTP cache hits 9/196; Helius 429s 95; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
