# Which blockchains are best for stablecoin payments between banks?

**Published on Medium:** [Read the article on Medium](https://medium.com/@vigneshwaradla/which-blockchains-are-best-for-stablecoin-payments-between-banks-1c4d1a44075c)

**Method:** one payment I sent on Rayls Mainnet, plus existing stablecoin transfers I opened on Ethereum, Base, Solana and Tron on 25 December 2026. Steps in [METHOD.md](METHOD.md), raw data in [data/observations.csv](data/observations.csv), screenshots in [evidence/](evidence/).

*I sent one payment on Rayls Mainnet and checked transfers on four other chains: finality, fees, privacy and the rules banks must follow.*

![Cover: Which blockchains are best for bank stablecoin payments? with a Rayls receipt card showing confirmed within 1.283 s and fee 0.001008 USDr](images/cover.png)

No single chain wins every bank-to-bank payment. The best fit is a chain with fast, deterministic finality, fees paid in dollars, and a private lane for the payment details that still connects to a public chain. [Rayls](https://www.rayls.com/?utm_source=github&utm_medium=community&utm_campaign=the_rail&utm_content=vigneshwar) is built around all three. I measured the first two myself, and the third comes from its docs. Ethereum and Base carry the most bank money today, Solana is now the fastest public chain I checked, and bank-run ledgers like Swift's and Partior keep the most privacy.

That is the short answer. The rest of this post shows how I got there, so you can check every number yourself.

## What I actually tested

I want to be exact here, because this point was flagged in feedback on an earlier post.

- On Rayls Mainnet, I sent a payment myself: 1 USDr from my wallet to a second address on 25 December 2026. I first bridged 1.1 USDC to USDr through Stargate. [LayerZero Scan shows it delivered in 1 min 40 s](https://layerzeroscan.com/tx/0xd2cbf89674e8d67ee935ad50d574c3ddee8a464b41be953e01981c519c4fa86d).
- On Ethereum, Base, Solana and Tron, I did not send anything. I opened existing stablecoin transfers on each chain's explorer on the same day and wrote down what the explorer showed.

So I sent the Rayls payment and only read the other four. Finality figures for the other chains come from their own docs, which I link next to each one.

## One payment on Rayls, read off the explorer

![Annotated Rayls explorer page for a 1 USDr transfer. Box 1 marks the timestamp Dec 25 2026 23:30:10 IST, box 2 marks "Confirmed within <= 1.283 secs", box 3 marks the fee of 0.001008 USDr, and box 4 marks 21,000 gas used at 48 Gwei.](images/image-1-rayls-receipt.png)
*Image 1. My own 1 USDr transfer on [explorer.rayls.com](https://explorer.rayls.com/tx/0x420587d30c4cdfcbdd686990f0d3ac05d58a6c078e99338b13d0830341f4095d?utm_source=github&utm_medium=community&utm_campaign=the_rail&utm_content=vigneshwar), block 17194804. The ad banner is cropped out.*

A treasury desk wants three things from a receipt like this.

1. When it happened. Block 17194804, 25 Dec 2026, 23:30:10 IST.
2. How fast it became final. The explorer says "Confirmed within <= 1.283 secs". That is an upper bound, not a stopwatch. My wallet (the Rayls dApp) showed "confirmed" 8.1 seconds after I clicked Confirm, and that gap includes the wallet's own signing and status checks.
3. What it cost. 0.001008 USDr, which is 21,000 gas at 48 Gwei. The fee came out of the same dollar token I was sending, so I never needed a second coin for gas.

Point 3 matters more to a bank than it sounds. Holding ETH, SOL or TRX just to pay fees means a volatile asset on the balance sheet, a separate top-up process, and one more thing for risk to approve. A gas token priced in dollars removes that whole step. You can add the network to a wallet using the settings in the [Rayls docs](https://docs.rayls.com/?utm_source=github&utm_medium=community&utm_campaign=the_rail&utm_content=vigneshwar) (chain ID 72957, gas token USDr).

## Five chains side by side

![Bar chart of finality on a log scale: Rayls at or under 1.283 seconds, Solana about 0.15 seconds target, Tron about 57 seconds, Ethereum about 12.8 minutes, Base about 20 minutes for L1 batch finality. Below it, a table of what each explorer showed: transfer amount, explorer status, fee in native units, and the coin used for gas.](images/image-2-five-chain-board.png)
*Image 2. Finality and fees across five chains. Rayls is my own payment. The other four are existing USDC or USDT transfers I opened on their explorers on 25 Dec 2026.*

Here is what each explorer showed, with a link to the exact transaction.

- Ethereum, [208.32 USDC](https://etherscan.io/tx/0x13d6fd1330647135387da10fe60994eab91fc9e1949819424020a19db4876938). Etherscan says "Confirmed within 30 secs", but that means included in a block. Finality on Ethereum takes two epochs, about [12.8 minutes](https://everstake.one/resources/blog/consensus-settlement-primitive). The fee was 0.0000058 ETH.
- Base, [0.005 USDC](https://basescan.org/tx/0x553ba96260106734bf768a9a8695e5f5a6b5bbcaa27de5c3ee661f9eb554eb3c). Basescan says "Confirmed by Sequencer". The [Base docs](https://docs.base.org/base-chain/network-information/transaction-finality) list about 200 ms for block inclusion, about 2 minutes until the batch is posted to Ethereum, and about 20 minutes until that batch is final. The gas was paid by an address other than the token sender, which shows that fee sponsorship works on Base.
- Solana, [0.001111 USDC](https://solscan.io/tx/3NGVHufGsytunt5zvxqmo9qT3vCUaumhGWwJXTKxPMP4K5WgjKyNEaLm7wDdgxdiNX3rhu6RrFA86t7mTFvfPaTA). Solscan says "Finalized". The fee was 0.0000051 SOL. Solana switched to its new Alpenglow consensus on 21 October 2026. According to [solana.com](https://solana.com/upgrades/alpenglow), finality dropped from about 12.8 seconds to a target of about 150 ms. Early public readings varied, so I show it as a target.
- Tron, [1,500 USDT](https://tronscan.org/#/transaction/6ce56a391023a51adfff1d1fefe8d562c713236ad8f60600fb39e08dd0e415a9). Tronscan says "Confirmed SRs 19". A Tron block is [solidified](https://eco.com/support/en/articles/15197999) once 19 of the 27 Super Representatives have built on it, which takes about 57 seconds. The cost was 64,285 Energy and 345 Bandwidth. The page did not show a TRX amount, so I don't quote one.

Two things surprised me. First, fees are tiny on every chain I checked, so cost alone does not pick a winner. What differs is which coin you have to hold to pay the fee. Second, I started this post assuming Rayls would be the fastest. Since Alpenglow went live, Solana's target is faster. I kept that in because a bank comparing rails needs the current numbers, not last year's.

## Five questions a treasury desk asks

Speed is only one question. When I lined the chains up against what a bank's payments team actually has to sign off, the picture got more useful.

![Checklist matrix scoring six options (Rayls, Ethereum, Base, Solana, Tron and bank-run ledgers) on five questions: how fast payments are final, which coin pays the fee, who orders transactions, whether details are hidden from the public, and whether bank money already runs on it. Green means it fits today, amber means it works with caveats, red means a gap the bank must close.](images/image-3-bank-checklist.png)
*Image 3. Five questions a treasury desk asks. This is a checklist, not a ranking. Many banks will use one public rail and one private ledger together.*

1. Final in. A payment that can still be reversed is a credit exposure. Rayls and Solana finalise in about a second or less, Tron in about a minute, and Ethereum and Base (for full L1 finality) in 13 to 20 minutes.
2. Fee paid in. Rayls charges gas in USDr. Ethereum and Base charge in ETH (Base can sponsor it), Solana in SOL, and Tron in TRX resources. Bank-run ledgers have no public gas at all.
3. Who orders transactions. Ethereum and Solana have large open validator sets. Base relies on one sequencer run by Coinbase. Tron has 27 elected SRs. Rayls Public Chain runs Axyl BFT consensus, and its validators [stake RLS](https://blog.bitfinex.com/education/what-is-rayls-rls/).
4. Hidden from the public? Ethereum, Base, Solana and Tron show every transfer to everyone. Bank-run ledgers are closed. Rayls offers both, which I explain in the next section.
5. Bank money on it. J.P. Morgan's deposit token JPMD has been [live on Base since November 2025](https://www.jpmorgan.com/payments/newsroom/jpm-coin-usd-deposit-token-institutional-clients) and [on Ethereum since October 2026](https://www.jpmorgan.com/payments/newsroom/jpm-coin-live-on-ethereum), for approved institutional clients only. [Swift's blockchain ledger](https://www.swift.com/news-events/press-releases/swifts-blockchain-ledger-ready-use-17-banks-set-pioneer-tokenised-cross-border-payments-trusted-global-infrastructure) went live for a 17-bank tokenised deposit pilot on 9 July 2026, with final settlement still going through existing payment systems ([The Block](https://www.theblock.co/post/407687/swift-launches-blockchain-ledger-for-tokenized-deposit-pilot-with-17-banks)). [Partior](https://www.partior.com/) runs a multi-bank network backed by DBS, J.P. Morgan, Standard Chartered and Temasek. On the Rayls side, Banco Central do Brasil said it [tested Rayls as a privacy option in its Drex pilot](https://www.bis.org/review/r250703g.htm).

## Confidentiality is not the same as access control

Banks often mix up two separate needs. Access control decides who can join and send. Confidentiality decides who can see the amounts and the parties. A permissioned token like JPMD gives you access control, but the transfers are still visible on a public explorer.

Rayls separates these on purpose.

- Rayls Private Networks are permissioned, multi-institution settlement layers for interbank settlement ([Bitfinex explainer](https://blog.bitfinex.com/education/what-is-rayls-rls/)). Members are known, and the payment details stay inside the network.
- The Rayls Public Chain is open and transparent by default, like my test payment above. Enygma Public, the privacy layer for the public chain, is a testnet pilot. I would not plan production flows on it yet.

The simplest way I can put the Enygma idea is "shielded from the public, not from the auditor". Outsiders can't read the amounts, but a named auditor or regulator can. Check [docs.rayls.com](https://docs.rayls.com/?utm_source=github&utm_medium=community&utm_campaign=the_rail&utm_content=vigneshwar) for the exact view-key scope before relying on it.

## The rules sit off-chain, and every chain has to meet them

No chain makes a bank compliant on its own. The rules apply to the institutions, whichever rail they use.

- In the EU, [MiCA (Regulation 2023/1114)](https://eur-lex.europa.eu/eli/reg/2023/1114/oj) sets the rules for e-money tokens and their issuers. The [Transfer of Funds Regulation (2023/1113)](https://eur-lex.europa.eu/eli/reg/2023/1113/oj) has applied the travel rule to crypto-asset transfers since 30 December 2024. Originator and beneficiary data has to travel with each transfer.
- Globally, the FATF's [seventh targeted update](https://www.fatf-gafi.org/en/publications/Fatfrecommendations/targeted-updated-virtualassets-vasps-2026.html) (16 July 2026) found that 83% of surveyed jurisdictions have passed travel-rule laws, up from 73% in 2025.

In practice, the travel-rule data usually moves alongside the payment rather than on the public chain. So the useful question for a chain is narrower: can it keep that data private while still letting a supervisor see it? A fully public chain can't. A closed ledger can, but it reaches fewer counterparties. That gap is what Rayls Private Networks connected to a public chain are designed to fill.

## What I would pick, by use case

- Two or more banks settling with each other, where the amounts must stay private: a private permissioned network. That means Rayls Private Networks, or a bank-run ledger like Swift's or Partior.
- A bank paying corporate clients who already hold USDC: Ethereum or Base. That is where the clients and JPMD already are, and the bank accepts public visibility and ETH gas.
- High-volume, low-value flows where speed matters most: Solana or Rayls Public Chain. Both finalise in about a second or less. Rayls adds gas in dollars.
- Flows that must reach both private members and public liquidity: Rayls, because the private networks and the public chain are built to connect.

## Limits of this test

- It covers one payment on Rayls and one existing transfer on each other chain. That is a snapshot, not a benchmark.
- "Confirmed within <= 1.283 secs" is the explorer's upper bound. Rayls says finality is under one second ([FF News launch coverage](https://ffnews.com/newsarticle/rayls-launches-public-chain-advancing-its-mission-to-bring-global-finance-onchain/)).
- I did not test Rayls Private Networks or Enygma myself. Those sections rely on the documentation and sources linked above.
- I left out prices and token values on purpose. Fees are shown in native units only.

Evidence: [rayls-explorer-timestamp.png](evidence/rayls-explorer-timestamp.png), [rayls-explorer-fee.png](evidence/rayls-explorer-fee.png), [layerzero-bridge-delivered.png](evidence/layerzero-bridge-delivered.png). Data: [observations.csv](data/observations.csv).

## Sources

- Rayls: [rayls.com](https://www.rayls.com/?utm_source=github&utm_medium=community&utm_campaign=the_rail&utm_content=vigneshwar), [docs.rayls.com](https://docs.rayls.com/?utm_source=github&utm_medium=community&utm_campaign=the_rail&utm_content=vigneshwar), [my transaction on explorer.rayls.com](https://explorer.rayls.com/tx/0x420587d30c4cdfcbdd686990f0d3ac05d58a6c078e99338b13d0830341f4095d?utm_source=github&utm_medium=community&utm_campaign=the_rail&utm_content=vigneshwar), [bridge on LayerZero Scan](https://layerzeroscan.com/tx/0xd2cbf89674e8d67ee935ad50d574c3ddee8a464b41be953e01981c519c4fa86d)
- Bitfinex, [What is Rayls (RLS)?](https://blog.bitfinex.com/education/what-is-rayls-rls/); FF News, [Rayls launches Public Chain](https://ffnews.com/newsarticle/rayls-launches-public-chain-advancing-its-mission-to-bring-global-finance-onchain/)
- Explorers: [Etherscan](https://etherscan.io/tx/0x13d6fd1330647135387da10fe60994eab91fc9e1949819424020a19db4876938), [Basescan](https://basescan.org/tx/0x553ba96260106734bf768a9a8695e5f5a6b5bbcaa27de5c3ee661f9eb554eb3c), [Solscan](https://solscan.io/tx/3NGVHufGsytunt5zvxqmo9qT3vCUaumhGWwJXTKxPMP4K5WgjKyNEaLm7wDdgxdiNX3rhu6RrFA86t7mTFvfPaTA), [Tronscan](https://tronscan.org/#/transaction/6ce56a391023a51adfff1d1fefe8d562c713236ad8f60600fb39e08dd0e415a9)
- Finality: [Everstake on Ethereum and Solana finality](https://everstake.one/resources/blog/consensus-settlement-primitive), [Base docs](https://docs.base.org/base-chain/network-information/transaction-finality), [Solana Alpenglow](https://solana.com/upgrades/alpenglow), [Eco on Tron solidification](https://eco.com/support/en/articles/15197999)
- Bank rails: [J.P. Morgan, JPMD on Base](https://www.jpmorgan.com/payments/newsroom/jpm-coin-usd-deposit-token-institutional-clients), [J.P. Morgan, JPM Coin on Ethereum](https://www.jpmorgan.com/payments/newsroom/jpm-coin-live-on-ethereum), [Swift press release](https://www.swift.com/news-events/press-releases/swifts-blockchain-ledger-ready-use-17-banks-set-pioneer-tokenised-cross-border-payments-trusted-global-infrastructure), [The Block on Swift](https://www.theblock.co/post/407687/swift-launches-blockchain-ledger-for-tokenized-deposit-pilot-with-17-banks), [Partior](https://www.partior.com/), [BIS, Banco Central do Brasil speech on Drex](https://www.bis.org/review/r250703g.htm)
- Rules: [MiCA](https://eur-lex.europa.eu/eli/reg/2023/1114/oj), [EU TFR](https://eur-lex.europa.eu/eli/reg/2023/1113/oj), [FATF seventh targeted update](https://www.fatf-gafi.org/en/publications/Fatfrecommendations/targeted-updated-virtualassets-vasps-2026.html)

*Not financial advice. I'm a community member taking part in The Rail, Rayls' content program.*
