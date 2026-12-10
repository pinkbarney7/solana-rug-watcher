# Last scan 2026-12-10T04:56:09Z - mode: helius (box heartbeat stale (7644 min); budget 30/3000)

```
[fast_scan] 122 candidate mints from 11 source tags; 114 with pair data; 26 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored CLAWDE in 72s
[fast_scan] scored ZEC in 80s
[fast_scan] scored UKFLMS in 80s
[fast_scan] scored ZOGE in 81s
[fast_scan] scored SPCX in 81s
[fast_scan] scored Cupsey in 82s
[fast_scan] scored HOLD in 82s
[fast_scan] scored TWO in 82s
[fast_scan] scored CASH in 71s
# Market scan 2026-12-10 04:55 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $48,949 (+3.0% 24h), ETH $1,484 (+4.3% 24h), SOL $61.05 (+2.4% 24h)
- Fear & Greed: 5 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.3% (mcap $1.70B, vol $321.87M), pump-fun +3.6% (mcap $704.77M, vol $123.42M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [UKFLMS](https://dexscreener.com/solana/A5RibsKRabNKXRNDi7GULusJ8TSDLRT3AjfZo2EhTwhZ) | `A5RibsKRabNKXRNDi7GULusJ8TSDLRT3AjfZo2EhTwhZ` | $166.5k | $98.1k | 2.6 h | h24 +156% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [HOLD](https://pump.fun/coin/qrzxt6CX2C9HNefCEhjTotiHa7FyEFy5Ji7DMKRpump) | `qrzxt6CX2C9HNefCEhjTotiHa7FyEFy5Ji7DMKRpump` | $107.2k | $902.1k | 6.9 h | h24 +851% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 56* | SKIP | [TWO](https://pump.fun/coin/7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump) | `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump` | $129.0k | $865.8k | 16.9 h | h24 +2995% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 57* | SKIP | [CLAWDE](https://pump.fun/coin/HScgBMFKFLQnN3LkU4mBmDTfrSiwzRzGT3ZM5a3apump) | `HScgBMFKFLQnN3LkU4mBmDTfrSiwzRzGT3ZM5a3apump` | $60.5k | $783.9k | 7.4 h | h24 +816% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 59* | SKIP | [Cupsey](https://pump.fun/coin/8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump) | `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump` | $77.0k | $1.23M | 8.6 h | h24 +1954% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 73* | SKIP | [ZOGE](https://dexscreener.com/solana/61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4) | `61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4` | $60.0k | $803.8k | 2.3 d | h24 +19% | #2 Authorities / extensions FAIL (+40); #3 Liquidity vs market cap WARN (+7); #16 Exit liquidity (Jupiter quotes) WARN (+7) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.94M | $14.77M | 196.9 d | h24 +4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.3% in 27h (now 435,472) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.70M | $104.5k | 467.2 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.2% in 15h (now 1,718,188) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.21M | $19.6k | 420.5 d | h24 +6% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.2% in 15h (now 411,447) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [QEPE](https://dexscreener.com/solana/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL) | `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL` | $94.1k | $703.0k | -35% | +1581% | +1581% | 35.5x | churn 35x vol/liq; spike (-35% 1h, +1581% 6h) | not scored |
| [TWO](https://pump.fun/coin/7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump) | `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump` | $71.3k | $882.3k | +16% | +6% | +3054% | 42.2x | churn 42x vol/liq | 56 |
| [QOGE](https://pump.fun/coin/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump) | `D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump` | $43.5k | $249.5k | +443% | +443% | +443% | 7.3x | thin liq $43.5k; spike (+443% 1h, +443% 6h); < 1h old | not scored |
| [SPRTN](https://pump.fun/coin/3imyW46ZTYeCzYgppZFuA3yErDtc49h3sGriWbhkpump) | `3imyW46ZTYeCzYgppZFuA3yErDtc49h3sGriWbhkpump` | $32.5k | $253.0k | +14% | +804% | +804% | 4.9x | thin liq $32.5k; spike (+14% 1h, +804% 6h) | not scored |
| [Cupsey](https://pump.fun/coin/8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump) | `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump` | $77.0k | $1.24M | +5% | +8% | +1956% | 18.0x | none flagged (still high risk) | 59 |
| [QNTS](https://pump.fun/coin/BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump) | `BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump` | $52.0k | $590.3k | -2% | -12% | +1728% | 30.5x | churn 31x vol/liq | not scored |

_Timing: total 216s (discovery 70.8s, screen 1.4s, GT prime 0.4s, scoring 143.0s for 9 coins, 9 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 9/170; Helius 429s 100; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
