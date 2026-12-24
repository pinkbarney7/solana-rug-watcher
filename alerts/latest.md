# Last scan 2026-12-24T20:55:34Z - mode: helius (box heartbeat stale (28765 min); budget 30/3000)

```
[fast_scan] 117 candidate mints from 9 source tags; 110 with pair data; 24 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored QSOLC in 68s
[fast_scan] scored CLAUDIA in 76s
[fast_scan] scored ZEC in 77s
[fast_scan] scored USFF in 77s
[fast_scan] scored BIRB in 78s
# Market scan 2026-12-24 20:55 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $48,347 (+2.7% 24h), ETH $1,541 (+1.4% 24h), SOL $60.04 (+1.3% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.9% (mcap $1.73B, vol $249.02M), pump-fun +2.9% (mcap $642.11M, vol $85.12M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 55* | SKIP | [QSOLC](https://pump.fun/coin/ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump) | `ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump` | $84.4k | $755.0k | 16.8 h | h24 +824% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 56* | SKIP | [USFF](https://dexscreener.com/solana/7ZgW77wgXpmoTMD2eovyQnVwwDP7jDQJMgH8uambSFuz) | `7ZgW77wgXpmoTMD2eovyQnVwwDP7jDQJMgH8uambSFuz` | $177.8k | $108.7k | 3.5 h | h24 +234% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $807.9k | $7.46M | 78.8 d | h24 -18% | #7 Insiders / bundles / LP lock FAIL (+14); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +0.1% in 5h (now 79,372) |
| 58* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.74M | $29.30M | 334.9 d | h24 +21% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.9% (+4.9); GATES FAILED: rug-funder link; holders +0.0% in 5h (now 75,005) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.51M | $18.7k | 435.2 d | h24 +4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.2% in 5h (now 453,607) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [KEKIUS](https://pump.fun/coin/2FimStHzEEKVLBs9Z5iH8sthENYadHQMNJhzzkASpump) | `2FimStHzEEKVLBs9Z5iH8sthENYadHQMNJhzzkASpump` | $97.3k | $740.6k | -29% | +758% | +1267% | 27.2x | churn 27x vol/liq; spike (-29% 1h, +758% 6h) | not scored |
| [GPRO](https://dexscreener.com/solana/D82AkNREQ8eYNbwZrQJGgeDkmmqaC8XDPkB8w1akKREX) | `D82AkNREQ8eYNbwZrQJGgeDkmmqaC8XDPkB8w1akKREX` | $156.3k | $420.2k | +43% | +874% | +874% | 108.4x | churn 108x vol/liq; spike (+43% 1h, +874% 6h) | not scored |
| [Ultron](https://dexscreener.com/solana/rvDRpebKGa5VaE6HLDAoMWkW7nyWKp5fL2ip5Hs3g13) | `rvDRpebKGa5VaE6HLDAoMWkW7nyWKp5fL2ip5Hs3g13` | $29.2k | $183.8k | -36% | +655% | +655% | 18.0x | thin liq $29.2k; spike (-36% 1h, +655% 6h) | not scored |
| [eˣball](https://pump.fun/coin/HC2HtqKg3YUNgUMLHDEm3tRxP4H222x6rfdBtG2vpump) | `HC2HtqKg3YUNgUMLHDEm3tRxP4H222x6rfdBtG2vpump` | $20.8k | $104.0k | +288% | +288% | +288% | 11.5x | thin liq $20.8k; spike (+288% 1h, +288% 6h); < 1h old | not scored |
| [QSOLC](https://pump.fun/coin/ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump) | `ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump` | $84.1k | $751.5k | +46% | -21% | +820% | 36.8x | churn 37x vol/liq | 55 |
| [KEKIUS](https://dexscreener.com/solana/FrGoTHKz7yVYoe1mMHHah3cMY1btZgUz9miA2nYAsbYo) | `FrGoTHKz7yVYoe1mMHHah3cMY1btZgUz9miA2nYAsbYo` | $24.4k | $132.6k | +6% | +323% | +323% | 9.1x | thin liq $24.4k; spike (+6% 1h, +323% 6h) | not scored |

_Timing: total 150s (discovery 71.0s, screen 1.1s, GT prime 0.3s, scoring 77.6s for 5 coins, 5 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 5/105; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
