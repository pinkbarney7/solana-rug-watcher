# Last scan 2026-12-24T15:47:40Z - mode: helius (box heartbeat stale (28457 min); budget 20/3000)

```
[fast_scan] 109 candidate mints from 9 source tags; 104 with pair data; 20 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored QSOLC in 68s
[fast_scan] scored JUNE in 77s
[fast_scan] scored CLAUDIA in 77s
[fast_scan] scored BIRB in 77s
[fast_scan] scored ZEC in 78s
# Market scan 2026-12-24 15:47 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,362 (+6.6% 24h), ETH $1,580 (+6.2% 24h), SOL $61.43 (+5.7% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +6.7% (mcap $1.77B, vol $240.65M), pump-fun +6.1% (mcap $653.65M, vol $87.83M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 55* | SKIP | [QSOLC](https://pump.fun/coin/ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump) | `ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump` | $81.1k | $769.2k | 11.7 h | h24 +841% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 62* | SKIP | [JUNE](https://pump.fun/coin/4zNvaRvz75H8GvNEzKJ1vBoAgBJd7zvC4gqpNdxjpump) | `4zNvaRvz75H8GvNEzKJ1vBoAgBJd7zvC4gqpNdxjpump` | $86.1k | $1.47M | 12.7 h | h24 +2402% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $827.0k | $7.65M | 78.6 d | h24 -13% | #7 Insiders / bundles / LP lock FAIL (+14); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +0.5% in 30h (now 79,287) |
| 58* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.74M | $29.45M | 334.7 d | h24 +29% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.9% (+4.9); GATES FAILED: rug-funder link; holders +0.1% in 7h (now 75,002) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.69M | $18.8k | 435.0 d | h24 +11% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.6% in 7h (now 452,661) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [KEKIUS](https://pump.fun/coin/2FimStHzEEKVLBs9Z5iH8sthENYadHQMNJhzzkASpump) | `2FimStHzEEKVLBs9Z5iH8sthENYadHQMNJhzzkASpump` | $44.2k | $436.1k | +406% | +361% | +705% | 8.9x | thin liq $44.2k; spike (+406% 1h, +361% 6h); lopsided buys/sells 3.61 | not scored |
| [JUNE](https://pump.fun/coin/4zNvaRvz75H8GvNEzKJ1vBoAgBJd7zvC4gqpNdxjpump) | `4zNvaRvz75H8GvNEzKJ1vBoAgBJd7zvC4gqpNdxjpump` | $86.1k | $1.47M | -31% | +7% | +2404% | 29.9x | churn 30x vol/liq | 62 |
| [GIRK](https://pump.fun/coin/EEFuUzZh52MVFtLa3hstCyQazfyJZGBY4GMEcow2pump) | `EEFuUzZh52MVFtLa3hstCyQazfyJZGBY4GMEcow2pump` | $40.8k | $381.1k | +2% | +163% | +1105% | 9.7x | thin liq $40.8k | not scored |
| [SantaHat](https://pump.fun/coin/CkySovZjNFSWNK12mx7o57vKotV21S7kmPr71HEgpump) | `CkySovZjNFSWNK12mx7o57vKotV21S7kmPr71HEgpump` | $17.5k | $69.2k | +169% | +169% | +169% | 6.7x | thin liq $17.5k; spike (+169% 1h, +169% 6h); < 1h old | not scored |
| [QSOLC](https://pump.fun/coin/ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump) | `ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump` | $81.5k | $778.8k | -14% | -36% | +853% | 29.0x | churn 29x vol/liq | 55 |
| [Ladder](https://pump.fun/coin/4MXBHE2wsq96Yb8AWfTALkBnj61SrU69dKJQFNm5pump) | `4MXBHE2wsq96Yb8AWfTALkBnj61SrU69dKJQFNm5pump` | $33.2k | $214.7k | +8% | +18% | +680% | 33.9x | thin liq $33.2k; churn 34x vol/liq | not scored |

_Timing: total 151s (discovery 71.3s, screen 1.2s, GT prime 0.5s, scoring 77.7s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/105; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
