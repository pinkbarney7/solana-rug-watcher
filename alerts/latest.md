# Last scan 2026-12-14T10:57:41Z - mode: helius (box heartbeat stale (13765 min); budget 0/3000)

```
[fast_scan] 122 candidate mints from 10 source tags; 120 with pair data; 24 >= $50,000 liq; 12 pass survivor pre-gates (73s)
[fast_scan] scored NBR in 118s
[fast_scan] scored BROK in 138s
[fast_scan] scored ORDILINK in 138s
[fast_scan] scored Starknet in 138s
[fast_scan] scored ZEC in 138s
[fast_scan] scored BIRB in 139s
[fast_scan] scored SI-01 in 140s
[fast_scan] scored ACT in 159s
# Market scan 2026-12-14 10:57 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,907 (-1.6% 24h), ETH $1,457 (-1.1% 24h), SOL $57.29 (-0.4% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.7% (mcap $1.66B, vol $317.29M), pump-fun -1.1% (mcap $669.90M, vol $94.98M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [ORDILINK](https://dexscreener.com/solana/5yRkPBvmENw8xZ8ckW2PhTsc4i9PDq1Qn9cwMJksETCH) | `5yRkPBvmENw8xZ8ckW2PhTsc4i9PDq1Qn9cwMJksETCH` | $64.4k | $302.3k | 3.0 d | h24 +529% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 58* | SKIP | [BROK](https://dexscreener.com/solana/2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH) | `2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH` | $235.4k | $1.25M | 2.1 d | h24 +12528% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); #8 Turnover / bot pattern WARN (+4) |
| 58* | SKIP | [SI-01](https://pump.fun/coin/BgbZcbdbcdfigFtdqQjYzBSoJMUY8akNhdRMStzPpump) | `BgbZcbdbcdfigFtdqQjYzBSoJMUY8akNhdRMStzPpump` | $59.5k | $760.7k | 11.2 h | h24 +714% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 64* | SKIP | [Starknet](https://dexscreener.com/solana/9RZYzE1pHxaQXU8dBbQiNWsQhX54eCMEeTW5Pq7UX7oP) | `9RZYzE1pHxaQXU8dBbQiNWsQhX54eCMEeTW5Pq7UX7oP` | $120.8k | $580.5k | 7.8 h | h24 +1333% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5) |
| 67* | SKIP | [NBR](https://pump.fun/coin/CashYNgCcCReWwXJuzUzTtsQBpdkV11ciCd2cm3hpump) | `CashYNgCcCReWwXJuzUzTtsQBpdkV11ciCd2cm3hpump` | $639.6k | $101.60M | 1.0 d | h24 +18% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.2) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.14M | $10.05M | 786.0 d | h24 +18% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.1% in 72h (now 137,082) |
| 56* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.55M | $18.82M | 324.5 d | h24 +7% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.4% in 194h (now 74,834) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.75M | $17.7k | 424.8 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.2% in 27h (now 412,964) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [BROK](https://dexscreener.com/solana/2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH) | `2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH` | $112.6k | $1.25M | +13% | +7% | +12528% | 31.9x | churn 32x vol/liq | 58 |
| [TWENIGHT](https://pump.fun/coin/3vWQUNi1pgS4Dgx6yhXhmdSNUGRNc63T6yguj5UMpump) | `3vWQUNi1pgS4Dgx6yhXhmdSNUGRNc63T6yguj5UMpump` | $28.5k | $200.1k | -34% | +731% | +731% | 15.6x | thin liq $28.5k; spike (-34% 1h, +731% 6h) | not scored |
| [Starknet](https://dexscreener.com/solana/9RZYzE1pHxaQXU8dBbQiNWsQhX54eCMEeTW5Pq7UX7oP) | `9RZYzE1pHxaQXU8dBbQiNWsQhX54eCMEeTW5Pq7UX7oP` | $120.8k | $580.5k | +0% | +264% | +1333% | 208.7x | churn 209x vol/liq | 64 |
| [snowball](https://pump.fun/coin/Gbu7JAKhTVtGyRryg8cYPiKNhonXpUqbrZuCDjfUpump) | `Gbu7JAKhTVtGyRryg8cYPiKNhonXpUqbrZuCDjfUpump` | $138.2k | $712.4k | +13% | +75% | +1591% | 6.5x | none flagged (still high risk) | not scored |
| [trust](https://pump.fun/coin/o18PKj9nHH5i4t7i1g8XasvrmDJfjmLUMXdrAvWpump) | `o18PKj9nHH5i4t7i1g8XasvrmDJfjmLUMXdrAvWpump` | $11.9k | $36.3k | +120% | +84% | +1125% | 4.0x | thin liq $11.9k; spike (+120% 1h, +84% 6h) | not scored |
| [WEIGHTS](https://pump.fun/coin/9vv3fTog9tHyUV14QyxoRf1zT8WaerH7pLfCbYj6pump) | `9vv3fTog9tHyUV14QyxoRf1zT8WaerH7pLfCbYj6pump` | $43.6k | $352.1k | -9% | -12% | +1265% | 57.3x | thin liq $43.6k; churn 57x vol/liq | not scored |

_Timing: total 232s (discovery 71.3s, screen 1.4s, GT prime 0.4s, scoring 158.8s for 8 coins, 8 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 8/154; Helius 429s 95; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
