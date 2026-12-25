# Method

Date: 25 December 2026.

## Rayls (sent by me)

1. Added Rayls Mainnet to my wallet using the settings in the Rayls docs (chain ID 72957, gas token USDr, explorer explorer.rayls.com).
2. Bridged 1.1 USDC to USDr with Stargate. LayerZero Scan shows the message Delivered, Time Taken 01m:40s, with three DVNs (Canary Sponsored, LayerZero Labs, Twinstake). See `evidence/layerzero-bridge-delivered.png`.
3. Sent 1 USDr from 0x460a…86DA to a second address 0x4786…Dd7c through the Rayls dApp.
4. Read the result on explorer.rayls.com: block 17194804, 23:30:10 IST, "Confirmed within <= 1.283 secs", fee 0.001008 USDr (21,000 gas at 48 Gwei). See `evidence/`.
5. In my screen recording, the wallet showed "Transaction confirmed" 8.1 s after I clicked Confirm. That time includes signing and the wallet's status checks, so I treat the explorer figure as the chain-side number.

## Ethereum, Base, Solana, Tron (inspected, not sent)

I did not send on these chains. On the same day I opened an existing USDC or USDT transfer on each chain's main explorer (Etherscan, Basescan, Solscan, Tronscan) and wrote down the block, time, status label, fee in native units and gas token.

Explorer status labels mean different things ("Confirmed" on Etherscan means included, not final), so documented finality for each chain comes from that chain's own docs or a validator operator, linked in `data/observations.csv`.

## Limits

- One transaction per chain. A snapshot, not a benchmark.
- The Rayls explorer figure is an upper bound.
- I did not test Rayls Private Networks or Enygma. Those parts of the article rely on documentation.
- Screenshots of the other four explorers are not included because they carry ads and price data. The tx links let anyone open the same pages.
