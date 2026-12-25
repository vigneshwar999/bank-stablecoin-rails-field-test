# Bank stablecoin rails: a five-chain field test

Research repo for my Medium article "Which blockchains are best for stablecoin payments between banks?"

Article: ARTICLE_LINK

## What is here

- `ARTICLE.md`: the full article text with all links
- `METHOD.md`: exactly what I did, and what I did not do
- `SOURCES.md`: every source, grouped by topic
- `data/observations.csv`: one row per chain: tx link, block, time, explorer status, fee in native units, documented finality and its source
- `evidence/`: cropped screenshots of my own Rayls transaction and the bridge that funded it (ads cropped out)
- `images/`: the cover and the three figures used in the article

## The short version

| Chain | What I did | Explorer said | Fee (native) | Gas paid in |
|---|---|---|---|---|
| Rayls | Sent 1 USDr myself | Confirmed within <= 1.283 secs | 0.001008 USDr | USDr |
| Ethereum | Opened an existing USDC transfer | Confirmed within 30 secs (inclusion) | 0.0000058 ETH | ETH |
| Base | Opened an existing USDC transfer | Confirmed by Sequencer | 0.00000086 ETH | ETH |
| Solana | Opened an existing USDC transfer | Finalized | 0.0000051 SOL | SOL |
| Tron | Opened an existing USDT transfer | Confirmed, 19 SRs | 64,285 Energy + 345 BW | TRX resources |

Every row links to the live transaction in `data/observations.csv`, so anyone can re-check it.

Prices and token values are left out on purpose. Not financial advice.
