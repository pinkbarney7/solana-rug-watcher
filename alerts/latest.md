# Last scan 2026-12-12T19:00:49Z - mode: helius (box heartbeat stale (11370 min); budget 0/3000)

```
[fast_scan] 120 candidate mints from 9 source tags; 119 with pair data; 23 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored BEAT in 70s
[fast_scan] scored ANT in 78s
[fast_scan] scored NBR in 78s
[fast_scan] scored PONKE in 79s
[fast_scan] scored UOF in 79s
[fast_scan] scored OPENAI in 79s
# Market scan 2026-12-12 19:00 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,693 (+2.0% 24h), ETH $1,459 (+1.0% 24h), SOL $57.47 (+1.6% 24h)
- Fear & Greed: 7 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.8% (mcap $1.63B, vol $196.82M), pump-fun +0.4% (mcap $683.69M, vol $89.49M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [UOF](https://dexscreener.com/solana/4QDz5A3mUWkXdBjHNA5tThHVWgAz3bCm6ASiUQN6Fm5p) | `4QDz5A3mUWkXdBjHNA5tThHVWgAz3bCm6ASiUQN6Fm5p` | $152.6k | $90.8k | 2.4 h | h24 +148% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [BEAT](https://pump.fun/coin/3yEaiiDXzAsvSkEpoksMH6UPMhoMym1bwDTfqyd4pump) | `3yEaiiDXzAsvSkEpoksMH6UPMhoMym1bwDTfqyd4pump` | $396.9k | $1.37M | 13.8 h | h24 +1792% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 67* | SKIP | [NBR](https://pump.fun/coin/rqgDwbp1yoipKSekUqxYupe7XFLTZkRwRUXwJoSpump) | `rqgDwbp1yoipKSekUqxYupe7XFLTZkRwRUXwJoSpump` | $735.8k | $133.88M | 1.6 d | h24 +43% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.5% (+11.3) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 67* | SKIP | [OPENAI](https://dexscreener.com/solana/PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF) | `PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF` | $519.8k | $1.76M | 452.6 d | h24 +9% | #2 Authorities / extensions FAIL (+40); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 unknown (+3); GATES FAILED: authorities, rug-funder link; holders +3.2% in 15h (now 149,336) |
| 71* | SKIP | [PONKE](https://dexscreener.com/solana/5z3EqYQo9HiCEs3R84RCDMu2n7anpDMxRhdK8PSWmrRC) | `5z3EqYQo9HiCEs3R84RCDMu2n7anpDMxRhdK8PSWmrRC` | $850.4k | $7.15M | 1084.7 d | h24 -32% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.1% in 15h (now 243,307) |
| 72* | SKIP | [ANT](https://dexscreener.com/solana/ANTBTZQ1EUuTxUs3tfeampxdqTWPHmwyJmcWj4xoAyNe) | `ANTBTZQ1EUuTxUs3tfeampxdqTWPHmwyJmcWj4xoAyNe` | $4.70M | $1.85M | 37.9 d | h24 +2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 67,648 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [BEAT](https://pump.fun/coin/3yEaiiDXzAsvSkEpoksMH6UPMhoMym1bwDTfqyd4pump) | `3yEaiiDXzAsvSkEpoksMH6UPMhoMym1bwDTfqyd4pump` | $104.0k | $1.46M | -18% | +80% | +5663% | 78.2x | churn 78x vol/liq | 55 |
| [Krillion](https://dexscreener.com/solana/8V62jmYaDWiw9qqRqTaq3eKRnnd1ZC7hXRngv5N91MKs) | `8V62jmYaDWiw9qqRqTaq3eKRnnd1ZC7hXRngv5N91MKs` | $17.8k | $77.2k | +219% | +219% | +219% | 21.1x | thin liq $17.8k; spike (+219% 1h, +219% 6h); < 1h old | not scored |
| [FAUCAT](https://dexscreener.com/solana/AUNQGCVWy4kXuaYmrpx9qgNibc3Ze2fS5oPnUTQiDBEo) | `AUNQGCVWy4kXuaYmrpx9qgNibc3Ze2fS5oPnUTQiDBEo` | $23.6k | $114.5k | -46% | +369% | +369% | 59.9x | thin liq $23.6k; churn 60x vol/liq; spike (-46% 1h, +369% 6h) | not scored |
| [TA](https://dexscreener.com/solana/Hmonn6V5txqdG5sgjQs4nWLRFhqT3oySh1iC4j78urPU) | `Hmonn6V5txqdG5sgjQs4nWLRFhqT3oySh1iC4j78urPU` | $40.6k | $265.8k | -19% | -20% | +1062% | 100.1x | thin liq $40.6k; churn 100x vol/liq | not scored |
| [CRAP](https://pump.fun/coin/98nFrkJZYBLW6g6HJJEKdLoj7tZWsCVdKcf6D74wpump) | `98nFrkJZYBLW6g6HJJEKdLoj7tZWsCVdKcf6D74wpump` | $13.6k | $52.2k | +113% | +113% | +113% | 3.7x | thin liq $13.6k; spike (+113% 1h, +113% 6h); < 1h old | not scored |
| [Moe](https://pump.fun/coin/AEtWwKRUfvgyMVDWLvNYgeTiVAC1YfRujmyssrG6pump) | `AEtWwKRUfvgyMVDWLvNYgeTiVAC1YfRujmyssrG6pump` | $11.0k | $17.1k | +9% | +123% | +333% | 35.3x | thin liq $11.0k; churn 35x vol/liq | not scored |

_Timing: total 152s (discovery 71.3s, screen 1.2s, GT prime 0.4s, scoring 79.3s for 6 coins, 6 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/121; Helius 429s 75; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
