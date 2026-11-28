# Last scan 2026-11-28T23:40:34Z - mode: helius (box heartbeat stale (29 min); budget 394/3000)

```
[fast_scan] 123 candidate mints from 9 source tags; 122 with pair data; 25 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored UGOS in 72s
[fast_scan] scored Fartcoin  in 80s
[fast_scan] scored Pnut  in 81s
[fast_scan] scored STEADY in 82s
[fast_scan] scored SPCX in 82s
[fast_scan] scored CEO in 83s
[fast_scan] scored MoonBoy in 84s
[fast_scan] scored Memeball in 105s
# Market scan 2026-11-28 23:40 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $59,373 (-0.7% 24h), ETH $1,647 (-0.7% 24h), SOL $70.60 (-1.2% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -4.9% (mcap $1.81B, vol $390.84M), pump-fun -3.3% (mcap $778.33M, vol $93.71M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 33* | CAUTION | [CEO](https://dexscreener.com/solana/FfpFYBVWHHHmAvh67A1xrQxZNGvURSvMzUjyFNPfLoat) | `FfpFYBVWHHHmAvh67A1xrQxZNGvURSvMzUjyFNPfLoat` | $94.6k | $292.4k | 1.0 d | h24 +181% | #11 not checked (+3); #12 not checked (+3); #13 not checked (+3) |
| 39* | CAUTION | [MoonBoy](https://pump.fun/coin/GXjSWDoMQkDEbhon9ALxz8chUUsVKg3x8V3NajjDpump) | `GXjSWDoMQkDEbhon9ALxz8chUUsVKg3x8V3NajjDpump` | $233.2k | $975.7k | 1.1 d | h24 +109% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 52* | SKIP | [STEADY](https://dexscreener.com/solana/AvvXpCVph4PtJ5urfhetPkdZYh8o4uW7CawUA2MK8hFT) | `AvvXpCVph4PtJ5urfhetPkdZYh8o4uW7CawUA2MK8hFT` | $59.6k | $165.4k | 23.6 h | h24 +709% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 63* | SKIP | [Memeball](https://pump.fun/coin/9G9Ssh55SZEoniFjMrMefug9fBy67bUvHzWAxb5Ypump) | `9G9Ssh55SZEoniFjMrMefug9fBy67bUvHzWAxb5Ypump` | $99.9k | $1.86M | 23.2 h | h24 +5567% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.4% (+5.5) |
| 67* | SKIP | [UGOS](https://pump.fun/coin/FTF6S5GJvnBMcKALHZFP5Lbg9DeEEqtdrVBBraUYpump) | `FTF6S5GJvnBMcKALHZFP5Lbg9DeEEqtdrVBBraUYpump` | $1.05M | $220.62M | 2.1 d | h24 +42% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.5% (+11.4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 56* | SKIP | [Fartcoin ](https://pump.fun/coin/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump) | `9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump` | $5.41M | $77.90M | 771.7 d | h24 -3% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: rug-funder link; holders +0.1% in 108h (now 588,535) |
| 56* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $1.99M | $25.93M | 758.4 d | h24 -5% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: rug-funder link; holders +0.0% in 18h (now 269,312) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $5.14M | $14.07M | 20786.0 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +1.8% in 10h (now 410,866) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [SIS](https://pump.fun/coin/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump) | `ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump` | $55.2k | $586.3k | +1407% | +1407% | +1407% | 12.7x | spike (+1407% 1h, +1407% 6h); < 1h old | not scored |
| [KarenBench](https://pump.fun/coin/6wypr7QfYzmN3aQ7JnCXLgBWCQZDJ2uGGHuw3Kq7pump) | `6wypr7QfYzmN3aQ7JnCXLgBWCQZDJ2uGGHuw3Kq7pump` | $98.2k | $1.77M | +377% | +1536% | +1536% | 17.3x | spike (+377% 1h, +1536% 6h) | not scored |
| [Memeball](https://pump.fun/coin/9G9Ssh55SZEoniFjMrMefug9fBy67bUvHzWAxb5Ypump) | `9G9Ssh55SZEoniFjMrMefug9fBy67bUvHzWAxb5Ypump` | $100.0k | $1.86M | -2% | +58% | +5580% | 14.6x | none flagged (still high risk) | 63 |
| [USAID](https://dexscreener.com/solana/H8c9Nv87Fc4LpeC9wZEQZ5cH74dqxvUnXaEtF1jjibeF) | `H8c9Nv87Fc4LpeC9wZEQZ5cH74dqxvUnXaEtF1jjibeF` | $124.0k | $539.9k | +83% | +954% | +954% | 113.8x | churn 114x vol/liq; spike (+83% 1h, +954% 6h) | not scored |
| [nelson](https://pump.fun/coin/ChMSoitxHt2cYCqqJzQ3S5ZzFmNVtkZ4HW5qqDRupump) | `ChMSoitxHt2cYCqqJzQ3S5ZzFmNVtkZ4HW5qqDRupump` | $45.6k | $347.6k | +9% | +968% | +1014% | 44.5x | thin liq $45.6k; churn 45x vol/liq; spike (+9% 1h, +968% 6h) | not scored |
| [MoonBoy](https://dexscreener.com/solana/DwTW8hyUXoBNNC79uPMQAkDiUoLPqzUbprfaUNd7Pwu4) | `DwTW8hyUXoBNNC79uPMQAkDiUoLPqzUbprfaUNd7Pwu4` | $110.2k | $364.3k | +80% | +611% | +611% | 128.4x | churn 128x vol/liq; spike (+80% 1h, +611% 6h) | not scored |

_Timing: total 179s (discovery 71.8s, screen 1.3s, GT prime 0.3s, scoring 105.4s for 8 coins, 8 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 8/162; Helius 429s 100; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
