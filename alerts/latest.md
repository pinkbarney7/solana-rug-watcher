# Last scan 2026-12-16T14:57:24Z - mode: helius (box heartbeat stale (16886 min); budget 0/3000)

```
[fast_scan] 117 candidate mints from 11 source tags; 116 with pair data; 23 >= $50,000 liq; 11 pass survivor pre-gates (72s)
[fast_scan] scored CASH in 67s
[fast_scan] scored jellyjelly in 76s
[fast_scan] scored NBC in 76s
[fast_scan] scored Punch in 76s
# Market scan 2026-12-16 14:57 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $43,355 (-4.2% 24h), ETH $1,339 (-4.0% 24h), SOL $54.45 (-2.8% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.6% (mcap $1.59B, vol $459.22M), pump-fun -0.3% (mcap $644.05M, vol $161.86M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 67* | SKIP | [NBC](https://pump.fun/coin/vaNUp8gQqoGCi6u17NDLaiQi9iRVwkqA9EmLGnRpump) | `vaNUp8gQqoGCi6u17NDLaiQi9iRVwkqA9EmLGnRpump` | $1.05M | $285.30M | 16.4 h | h24 +1225074% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.4% (+11.6) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Punch](https://pump.fun/coin/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | `NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump` | $282.0k | $1.05M | 314.3 d | h24 -20% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders -0.1% in 11h (now 107,732) |
| 54* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.16M | $67.92M | 685.6 d | h24 +26% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.2% in 231h (now 145,033) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.70M | $104.5k | 473.6 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.1% in 11h (now 1,744,004) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [NBC](https://pump.fun/coin/vaNUp8gQqoGCi6u17NDLaiQi9iRVwkqA9EmLGnRpump) | `vaNUp8gQqoGCi6u17NDLaiQi9iRVwkqA9EmLGnRpump` | $1.05M | $285.30M | +0% | +6% | +1225074% | 0.5x | liq/mcap 0.4% | 67 |
| [BROK](https://pump.fun/coin/AhEQuwVHmBufqe9kNpsPah7qUEdAx4kETLD4R4R9pump) | `AhEQuwVHmBufqe9kNpsPah7qUEdAx4kETLD4R4R9pump` | $160.3k | $1.30M | -12% | +7627% | +11397% | 6.1x | spike (-12% 1h, +7627% 6h) | not scored |
| [Matrioshka](https://pump.fun/coin/9HPjA1uhgKdtGet6DRQaKX7LRNGRKpTEH7M9bcNEpump) | `9HPjA1uhgKdtGet6DRQaKX7LRNGRKpTEH7M9bcNEpump` | $19.6k | $90.5k | +27% | +4351% | +217% | 47.8x | thin liq $19.6k; churn 48x vol/liq; spike (+27% 1h, +4351% 6h) | not scored |
| [Achi](https://dexscreener.com/solana/BbukJqJc9xidtk258j9Yp3B9ku215Vc36piYWv6VkkyR) | `BbukJqJc9xidtk258j9Yp3B9ku215Vc36piYWv6VkkyR` | $20.5k | $85.3k | +838% | +838% | +838% | 1.4x | thin liq $20.5k; spike (+838% 1h, +838% 6h); < 1h old | not scored |
| [DMR](https://pump.fun/coin/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump) | `63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump` | $71.5k | $863.9k | +115% | -18% | +3612% | 81.6x | churn 82x vol/liq; spike (+115% 1h, -18% 6h) | not scored |
| [TETSUO](https://pump.fun/coin/8rKiSyuAzmjK47AiMcR8nxjca3XHmFzFpsL4rjYspump) | `8rKiSyuAzmjK47AiMcR8nxjca3XHmFzFpsL4rjYspump` | $21.2k | $171.6k | -37% | +617% | +617% | 3.6x | thin liq $21.2k; spike (-37% 1h, +617% 6h) | not scored |

_Timing: total 149s (discovery 70.9s, screen 1.1s, GT prime 0.3s, scoring 76.5s for 4 coins, 4 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 4/94; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
