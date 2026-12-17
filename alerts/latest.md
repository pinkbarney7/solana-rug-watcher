# Last scan 2026-12-17T15:32:54Z - mode: helius (box heartbeat stale (18362 min); budget 10/3000)

```
[fast_scan] 118 candidate mints from 10 source tags; 118 with pair data; 21 >= $50,000 liq; 11 pass survivor pre-gates (72s)
[fast_scan] scored NOAH in 67s
[fast_scan] scored Fartcoin  in 76s
[fast_scan] scored ZEC in 76s
[fast_scan] scored jellyjelly in 76s
# Market scan 2026-12-17 15:32 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,324 (+5.3% 24h), ETH $1,461 (+10.6% 24h), SOL $57.14 (+5.6% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +8.0% (mcap $1.71B, vol $391.52M), pump-fun +6.4% (mcap $683.48M, vol $144.85M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 63* | SKIP | [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $161.7k | $2.74M | 21.0 h | h24 +12424% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.23M | $68.50M | 686.7 d | h24 +0% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders -0.0% in 7h (now 145,185) |
| 58* | SKIP | [Fartcoin ](https://pump.fun/coin/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump) | `9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump` | $4.62M | $67.92M | 790.4 d | h24 +13% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: rug-funder link; holders +0.1% in 292h (now 588,794) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.13M | $16.5k | 427.9 d | h24 +9% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.6% in 17h (now 418,149) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $160.7k | $2.75M | -1% | +15% | +12447% | 15.0x | none flagged (still high risk) | 63 |
| [404](https://dexscreener.com/solana/7YjM5AEDTirPupecSY83aABPom3tZFUo7RhtSnyrmAwx) | `7YjM5AEDTirPupecSY83aABPom3tZFUo7RhtSnyrmAwx` | $19.0k | $63.1k | +165% | +165% | +165% | 7.2x | thin liq $19.0k; spike (+165% 1h, +165% 6h); < 1h old | not scored |
| [ASSTRA](https://pump.fun/coin/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump) | `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump` | $46.7k | $167.0k | -17% | -78% | +457% | 63.4x | thin liq $46.7k; churn 63x vol/liq | not scored |
| [MCU](https://pump.fun/coin/nti5rQLTGsoxTLGzQq4eyvBFZ8bGxX12yFYQbuMpump) | `nti5rQLTGsoxTLGzQq4eyvBFZ8bGxX12yFYQbuMpump` | $387.5k | $37.00M | -80% | -99% | -98% | 19.9x | liq/mcap 1.0%; dumping -98% 24h; lopsided buys/sells 8.13 | not scored |
| [TOYS](https://dexscreener.com/solana/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M) | `Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M` | $35.4k | $165.2k | -15% | -53% | +260% | 22.3x | thin liq $35.4k | not scored |
| [TENEO](https://pump.fun/coin/Geuu6gbdxjmjRMomfnAybs1TSQmUSZt9qeHoPi9gpump) | `Geuu6gbdxjmjRMomfnAybs1TSQmUSZt9qeHoPi9gpump` | $15.4k | $66.4k | +18% | +115% | +183% | 0.8x | thin liq $15.4k | not scored |

_Timing: total 149s (discovery 71.0s, screen 1.1s, GT prime 0.3s, scoring 76.4s for 4 coins, 4 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 4/89; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
