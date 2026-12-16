# Last scan 2026-12-16T03:43:36Z - mode: helius (box heartbeat stale (16213 min); budget 20/3000)

```
[fast_scan] 136 candidate mints from 11 source tags; 135 with pair data; 21 >= $50,000 liq; 10 pass survivor pre-gates (65s)
[fast_scan] scored G20 in 68s
[fast_scan] scored DMR in 77s
[fast_scan] scored CASH in 78s
[fast_scan] scored Pnut  in 78s
[fast_scan] scored Punch in 78s
# Market scan 2026-12-16 03:43 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $44,816 (-0.8% 24h), ETH $1,402 (+1.6% 24h), SOL $55.84 (+1.1% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.1% (mcap $1.61B, vol $378.55M), pump-fun +0.9% (mcap $647.06M, vol $148.51M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [G20](https://dexscreener.com/solana/S2DotScFvahimHZ2Q7GW9bteKwuSKxwLPMt27cYTkLd) | `S2DotScFvahimHZ2Q7GW9bteKwuSKxwLPMt27cYTkLd` | $153.5k | $91.3k | 2.4 h | h24 +164% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [DMR](https://pump.fun/coin/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump) | `63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump` | $153.2k | $1.08M | 9.2 h | h24 +4538% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Punch](https://pump.fun/coin/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | `NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump` | $310.4k | $1.18M | 313.8 d | h24 -23% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders -0.1% in 52h (now 107,830) |
| 57* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $1.28M | $13.27M | 775.6 d | h24 -37% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: rug-funder link; holders +0.5% in 412h (now 270,572) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.70M | $104.5k | 473.1 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +1.1% in 113h (now 1,742,783) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [BitBalls](https://pump.fun/coin/9yABYQpocMmrJq3HNvLUKeN3MdHsxeaj1XUY5x6Ppump) | `9yABYQpocMmrJq3HNvLUKeN3MdHsxeaj1XUY5x6Ppump` | $78.0k | $1.39M | -3% | +2684% | +2684% | 16.1x | spike (-3% 1h, +2684% 6h) | not scored |
| [DMR](https://pump.fun/coin/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump) | `63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump` | $78.8k | $1.09M | -8% | -21% | +4579% | 61.7x | churn 62x vol/liq | 55 |
| [ODALL](https://dexscreener.com/solana/BEQpYhrErmd7DkJ6mpQM3bqiqFk6bAinVDQvwZqVYBqR) | `BEQpYhrErmd7DkJ6mpQM3bqiqFk6bAinVDQvwZqVYBqR` | $49.7k | $590.0k | -0% | +7% | +2398% | 17.4x | thin liq $49.7k | not scored |
| [wifmas](https://pump.fun/coin/8FL7YmzAjy25AbsF4Nw9S3dqpBF8F8hVmVC5H15cpump) | `8FL7YmzAjy25AbsF4Nw9S3dqpBF8F8hVmVC5H15cpump` | $25.8k | $173.5k | +17% | +591% | +591% | 11.8x | thin liq $25.8k; spike (+17% 1h, +591% 6h) | not scored |
| [Freefall](https://dexscreener.com/solana/4f7zwn4ddRc7ahPNk6q6N7kfb5em6Ltjq3A5RyibKoya) | `4f7zwn4ddRc7ahPNk6q6N7kfb5em6Ltjq3A5RyibKoya` | $23.1k | $128.0k | -23% | +454% | +454% | 28.4x | thin liq $23.1k; churn 28x vol/liq; spike (-23% 1h, +454% 6h) | not scored |
| [∅](https://pump.fun/coin/GWMNRrVvApffoz4uao3sykWKaaTiugvYX9aGinFSpump) | `GWMNRrVvApffoz4uao3sykWKaaTiugvYX9aGinFSpump` | $19.5k | $87.3k | +31% | +282% | +276% | 44.9x | thin liq $19.5k; churn 45x vol/liq | not scored |

_Timing: total 143s (discovery 63.3s, screen 1.3s, GT prime 0.3s, scoring 78.5s for 5 coins, 5 newly scored). ~30 Helius credits (smart-money discovery 30). HTTP cache hits 5/111; Helius 429s 58; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
