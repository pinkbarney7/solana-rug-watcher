# Last scan 2026-12-18T08:37:32Z - mode: helius (box heartbeat stale (19387 min); budget 0/3000)

```
[fast_scan] 122 candidate mints from 10 source tags; 120 with pair data; 25 >= $50,000 liq; 10 pass survivor pre-gates (64s)
[fast_scan] scored DOF in 72s
[fast_scan] scored Christmas in 80s
[fast_scan] scored ODALL in 81s
[fast_scan] scored jellyjelly in 81s
[fast_scan] scored ZEC in 82s
[fast_scan] scored NOAF in 82s
[fast_scan] scored LENS in 83s
[fast_scan] scored SPCX in 83s
# Market scan 2026-12-18 08:37 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $44,609 (-1.2% 24h), ETH $1,430 (+1.6% 24h), SOL $55.36 (-1.6% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.7% (mcap $1.69B, vol $314.71M), pump-fun +2.8% (mcap $678.29M, vol $127.77M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [LENS](https://dexscreener.com/solana/7kmbkStkcxNRYfgWguwyYiAHtuM2mmcEXUJGUfCZcWMK) | `7kmbkStkcxNRYfgWguwyYiAHtuM2mmcEXUJGUfCZcWMK` | $174.8k | $100.4k | 2.5 h | h24 +78% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [Christmas](https://dexscreener.com/solana/GFZyznV81vevcPR4pV6vSaNCN2eTd6AKt4nZUis8NSNJ) | `GFZyznV81vevcPR4pV6vSaNCN2eTd6AKt4nZUis8NSNJ` | $136.4k | $79.8k | 2.1 h | h24 +127% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [NOAF](https://pump.fun/coin/s3ufnforBeBgWNrFAqryvXo3aEvtMTxGYVktGEgpump) | `s3ufnforBeBgWNrFAqryvXo3aEvtMTxGYVktGEgpump` | $1.02M | $212.19M | 1.9 d | h24 +27% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.5% (+11.4); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [DOF](https://pump.fun/coin/HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump) | `HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump` | $630.8k | $102.23M | 1.6 d | h24 +18% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |
| 73* | SKIP | [ODALL](https://dexscreener.com/solana/BEQpYhrErmd7DkJ6mpQM3bqiqFk6bAinVDQvwZqVYBqR) | `BEQpYhrErmd7DkJ6mpQM3bqiqFk6bAinVDQvwZqVYBqR` | $57.6k | $651.2k | 2.5 d | h24 +19% | #2 Authorities / extensions FAIL (+40); #3 Liquidity vs market cap WARN (+7); #16 Exit liquidity (Jupiter quotes) WARN (+7) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.19M | $67.03M | 687.4 d | h24 -2% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.0% in 9h (now 145,231) |
| 71* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.70M | $15.8k | 428.7 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 9h (now 417,231) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.42M | $15.83M | 205.0 d | h24 +2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.4% in 13h (now 444,625) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [HITLER](https://dexscreener.com/solana/HitLERYp7Z5m1RLNnqCJGQv8JGJrxonvmcWEr5ccMLaM) | `HitLERYp7Z5m1RLNnqCJGQv8JGJrxonvmcWEr5ccMLaM` | $22.20M | $110.74M | +458506% | +435946% | +947807% | 0.0x | spike (+458506% 1h, +435946% 6h) | not scored |
| [pixel](https://pump.fun/coin/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump) | `7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump` | $42.7k | $434.0k | +25% | +3031% | +1802% | 16.4x | thin liq $42.7k; spike (+25% 1h, +3031% 6h) | not scored |
| [e/opt](https://pump.fun/coin/2FW6N66hr2LkN6ZFcb1Vw3DivZwwt6ooDGuD7KkJpump) | `2FW6N66hr2LkN6ZFcb1Vw3DivZwwt6ooDGuD7KkJpump` | $42.3k | $217.6k | +51% | +834% | +834% | 14.0x | thin liq $42.3k; spike (+51% 1h, +834% 6h) | not scored |
| [BROK](https://pump.fun/coin/BDJvaYYTjSFz1h4XPEBujYVfbmwHL4sjd61tXMzwpump) | `BDJvaYYTjSFz1h4XPEBujYVfbmwHL4sjd61tXMzwpump` | $14.9k | $63.9k | +166% | +166% | +166% | 2.0x | thin liq $14.9k; spike (+166% 1h, +166% 6h); < 1h old | not scored |
| [katakana](https://pump.fun/coin/AtVSWHZKEYJPd4yZxHm6t1WSDiximS88yyGQVkN2pump) | `AtVSWHZKEYJPd4yZxHm6t1WSDiximS88yyGQVkN2pump` | $19.2k | $81.5k | +39% | +223% | +228% | 54.7x | thin liq $19.2k; churn 55x vol/liq | not scored |
| [SAKURA ](https://pump.fun/coin/EWiVNxCqNatzV2paBHyfKUwGLnk7WKs9uZTA5jkTpump) | `EWiVNxCqNatzV2paBHyfKUwGLnk7WKs9uZTA5jkTpump` | $88.6k | $778.7k | -21% | +87% | +515% | 13.9x | none flagged (still high risk) | not scored |

_Timing: total 147s (discovery 62.9s, screen 1.3s, GT prime 0.4s, scoring 82.8s for 8 coins, 8 newly scored). ~30 Helius credits (smart-money discovery 30). HTTP cache hits 8/154; Helius 429s 87; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
