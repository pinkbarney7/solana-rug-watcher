# Last scan 2026-12-11T10:32:59Z - mode: helius (box heartbeat stale (9422 min); budget 0/3000)

```
[fast_scan] 111 candidate mints from 11 source tags; 111 with pair data; 21 >= $50,000 liq; 8 pass survivor pre-gates (72s)
[fast_scan] scored MOONCAT in 68s
[fast_scan] scored CASH in 76s
[fast_scan] scored ACT in 77s
[fast_scan] scored BITPE in 77s
[fast_scan] scored SPCX in 77s
# Market scan 2026-12-11 10:32 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,793 (-2.2% 24h), ETH $1,457 (-0.5% 24h), SOL $57.34 (-4.0% 24h)
- Fear & Greed: 5 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.7% (mcap $1.63B, vol $233.22M), pump-fun -1.1% (mcap $675.10M, vol $106.37M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 56* | SKIP | [MOONCAT](https://dexscreener.com/solana/HrXVHg2C2ckdaKtVL9N1Ls8BjTi5v9gkV4XhXErcETCH) | `HrXVHg2C2ckdaKtVL9N1Ls8BjTi5v9gkV4XhXErcETCH` | $98.7k | $452.4k | 9.5 h | h24 +912% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 66* | SKIP | [BITPE](https://pump.fun/coin/4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump) | `4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump` | $96.3k | $1.95M | 16.7 h | h24 +2282% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 4.9% (+6.1) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.21M | $11.49M | 783.0 d | h24 +4% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.1% in 66h (now 136,909) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.96M | $14.98M | 198.1 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.4% in 14h (now 437,945) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.70M | $104.5k | 468.4 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.1% in 14h (now 1,723,250) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [パンチ](https://pump.fun/coin/7gMi7ypUFGjyEcydydprhKpMoP89xHxbQGMcoZfapump) | `7gMi7ypUFGjyEcydydprhKpMoP89xHxbQGMcoZfapump` | $32.7k | $215.9k | +84% | +809% | +809% | 41.4x | thin liq $32.7k; churn 41x vol/liq; spike (+84% 1h, +809% 6h) | not scored |
| [Punch](https://pump.fun/coin/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | `NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump` | $481.8k | $5.32M | +6% | +964% | +872% | 15.1x | spike (+6% 1h, +964% 6h) | not scored |
| [BITPE](https://pump.fun/coin/4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump) | `4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump` | $94.0k | $1.86M | +18% | -4% | +2173% | 28.7x | churn 29x vol/liq | 66 |
| [MOONCAT](https://dexscreener.com/solana/HrXVHg2C2ckdaKtVL9N1Ls8BjTi5v9gkV4XhXErcETCH) | `HrXVHg2C2ckdaKtVL9N1Ls8BjTi5v9gkV4XhXErcETCH` | $66.3k | $452.8k | +21% | -33% | +913% | 55.3x | churn 55x vol/liq | 56 |
| [ORANMAMA](https://pump.fun/coin/29JU4mA9A66F6GLkdGUwL3rKdBpL8Mw6VZZHb8t8pump) | `29JU4mA9A66F6GLkdGUwL3rKdBpL8Mw6VZZHb8t8pump` | $14.4k | $23.9k | -12% | +376% | +398% | 4.6x | thin liq $14.4k; spike (-12% 1h, +376% 6h) | not scored |
| [PUNCH](https://dexscreener.com/solana/9PjVeywZNMR8prDYZy29eDxeQdEcsP52dwXyKi6LEZMc) | `9PjVeywZNMR8prDYZy29eDxeQdEcsP52dwXyKi6LEZMc` | $19.7k | $91.9k | -48% | +180% | +180% | 10.1x | thin liq $19.7k | not scored |

_Timing: total 150s (discovery 70.8s, screen 1.1s, GT prime 0.3s, scoring 77.5s for 5 coins, 5 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 5/105; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
