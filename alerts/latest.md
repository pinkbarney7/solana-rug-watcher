# Last scan 2026-12-20T08:26:12Z - mode: helius (box heartbeat stale (22255 min); budget 0/3000)

```
[fast_scan] 130 candidate mints from 10 source tags; 127 with pair data; 21 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored Pnut  in 69s
[fast_scan] scored CASH in 77s
[fast_scan] scored BIRB in 78s
[fast_scan] scored WAVE in 78s
[fast_scan] scored INSTAR in 79s
# Market scan 2026-12-20 08:25 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,542 (-1.5% 24h), ETH $1,549 (-1.9% 24h), SOL $59.64 (-0.9% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -0.2% (mcap $1.74B, vol $202.93M), pump-fun -8.1% (mcap $643.28M, vol $100.11M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 49* | CAUTION | [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $179.2k | $872.9k | 13.7 h | h24 +479% | #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5); #9 Price momentum WARN (+5) |
| 58* | SKIP | [WAVE](https://pump.fun/coin/5V9ATsr78UaZzGxyhvifduHAUuxTmfG3mMLB7ghwpump) | `5V9ATsr78UaZzGxyhvifduHAUuxTmfG3mMLB7ghwpump` | $145.3k | $1.67M | 8.4 h | h24 +3034% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $878.5k | $5.70M | 779.8 d | h24 +56% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 6h (now 273,517) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.67M | $25.31M | 330.4 d | h24 +10% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 6.6% (+4.1); GATES FAILED: rug-funder link; holders +0.0% in 6h (now 74,942) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.69M | $104.5k | 477.3 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.0% in 6h (now 1,758,412) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $71.7k | $887.4k | -2% | +91% | +2947% | 45.7x | churn 46x vol/liq | 49 |
| [WAVE](https://pump.fun/coin/5V9ATsr78UaZzGxyhvifduHAUuxTmfG3mMLB7ghwpump) | `5V9ATsr78UaZzGxyhvifduHAUuxTmfG3mMLB7ghwpump` | $146.5k | $1.70M | +20% | +11% | +3087% | 5.7x | none flagged (still high risk) | 58 |
| [LAMPORT](https://dexscreener.com/solana/D4CzGsZgusVj2K8R1its5H8WWdo9mazbDwBc6qvsmfun) | `D4CzGsZgusVj2K8R1its5H8WWdo9mazbDwBc6qvsmfun` | $85.2k | $1.20M | -13% | +408% | +1468% | 16.5x | spike (-13% 1h, +408% 6h) | not scored |
| [DECLAUDE](https://pump.fun/coin/5LZvvDPCxCVDnXg7jMAFM9uAjNErZWcZmyRowL6bpump) | `5LZvvDPCxCVDnXg7jMAFM9uAjNErZWcZmyRowL6bpump` | $20.8k | $105.5k | +150% | +150% | +150% | 17.5x | thin liq $20.8k; spike (+150% 1h, +150% 6h); < 1h old | not scored |
| [INSTAR](https://dexscreener.com/solana/4fGZcVEZdg4jzLEbL1ssXmiLeGYx77zyV4fywJFfDg4J) | `4fGZcVEZdg4jzLEbL1ssXmiLeGYx77zyV4fywJFfDg4J` | $134.7k | $96.2k | +130% | +130% | +130% | 21.6x | spike (+130% 1h, +130% 6h); < 1h old | not scored |
| [OSTR](https://pump.fun/coin/5kgQQTnQpfTKL1u4dEquQqTosUDMz7wqpKGrjmKWpump) | `5kgQQTnQpfTKL1u4dEquQqTosUDMz7wqpKGrjmKWpump` | $30.2k | $192.0k | +8% | +38% | +619% | 38.3x | thin liq $30.2k; churn 38x vol/liq | not scored |

_Timing: total 152s (discovery 71.3s, screen 1.3s, GT prime 0.3s, scoring 78.7s for 5 coins, 5 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 5/111; Helius 429s 61; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
