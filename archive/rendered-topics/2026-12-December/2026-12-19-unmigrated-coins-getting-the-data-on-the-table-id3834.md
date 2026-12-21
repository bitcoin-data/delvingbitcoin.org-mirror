# Unmigrated coins: getting the data on the table

jonathanbulkeley | 2026-12-19 19:39:52 UTC | #1

Once the output-type discussion settles, the next hard question is what happens to coins that never migrate, and whether a freeze is part of the answer. 

That debate will likely start in earnest early in the new year. I'd like to use the time before then to collect the known data in one place and get it checked and agreed, so that when people turn to the freeze and no-freeze proposals, the numbers are already settled and we can spend the time on the decision itself. You don't need to take a side to help here. Corrections, better sources and missing data are all useful, whether you're deep in the technical work or not.

This is what I have so far. Let's hammer at it and get the data right.

* **Exposed supply.** A key-level count based on the draft BIP 362 exposure rules puts it at 7.24M BTC on 30 November (arXiv:2612.26891). Glassnode and CryptoQuant both report about 7.27M on 3 December falling to about 6.35M by 13 December. Their methods may not be independent, so I treat these as corroborating estimates rather than two measurements. Definitions of "exposed" also differ between sources, for example key-level versus address-level matching and how Taproot is counted, which explains some of the spread.
* **Who moved.** CryptoQuant reports that Binance moved 506,400 BTC and Upbit 200,000 BTC to fresh addresses, about three quarters of the December fall. Another 117,000 BTC moved from addresses it couldn't identify. By its labels, exchanges still held 1.39M exposed BTC on 13 December, including 392,000 at Bitfinex and 215,000 at Kraken. Individuals moved too. Chainalysis found that individual holders moved coins at 7.6 times their normal daily rate in early December, against 4.4 times for exchanges.
* **What looks dormant.** Bitcoin Magazine's count at block 950,000 found 2.28M BTC in exposed holdings of at least 1 BTC that were never spent or inactive, after removing known operational entities. About 1.1M of that is attributed to Satoshi. CryptoQuant separately counts about 529,000 BTC still held in exposed outputs by other 2009–2010 miners. The sources don't show how far these overlap, so I haven't subtracted one from the other. Chainalysis, using a different definition (no movement in 10 years), puts about 2M BTC of lost coins in exposed addresses, which is roughly the same size.
* **The hardest core.** About 1.7M BTC sits in pay-to-public-key outputs, mostly from 2009–2010, where the key is exposed by design. These coins have moved much more slowly than reused addresses.
* **Dormant is not lost.** Early miners moved 20,250 BTC between 3 and 10 December, against 850 BTC of pre-2013 block rewards in the six months before.
* **Warnings.** A study of six quantum-risk events found no detectable migration response to general warnings, while a wallet-specific disclosure about tripled migration in the affected cohort (arXiv:2612.23015).

What I couldn't find is just as important. Nobody seems to know how many distinct holders sit behind the dormant coins, how much exposure exists only off-chain through xpubs and similar leaks, or how many coins are held up by insolvency, lost cosigners or inheritance rather than lost keys. If anyone has data on those, it would help a lot. When you share data, please include the source so everyone can check it.

For the record, my own view is that a freeze isn't an option for Bitcoin. But the data should stand on its own whichever way people come out.

Sources. CryptoQuant via The Block: https://theblock.co/news/macro/2026-12-16-bitcoin-supply-exposed-to-quantum-risk-drops-cryptoquant-455839 · Glassnode via Crypto Briefing: https://cryptobriefing.com/bitcoin-quantum-exposed-supply-drops-824000-btc/ · Bitcoin Magazine: https://bitcoinmagazine.com/print/the-quantum-issue-bitcoin-quantum-exposure-at-block-950000 · Chainalysis figures via CoinCentral and Cryptonews: https://coincentral.com/bitcoins-30-billion-quantum-scramble-why-moving-coins-may-not-be-enough/ and https://cryptonews.net/news/bitcoin/33895898/ · arXiv:2612.26891 and arXiv:2612.23015

-------------------------

Danblitz | 2026-12-19 21:22:06 UTC | #2

[quote="jonathanbulkeley, post:1, topic:3834"]
For the record, my own view is that a freeze isn’t an option for Bitcoin.

[/quote]

There won't be any freeze, there's no way to get consens for that. My view is that is not ideologically absurd, in software protocols gets deprecated all the time and everyone has to migrate, Satoshi himself, said that if there is a break in security everyone **will have** to move onto a new chain, so a compulsatory move, yet many in the community become more fanatic than Satoshi himself.,

Anyway, without a preemptive move, if old addresses start being cracked, price will drop over 80%, and don't believe it wont, 100k - 200k drops the price noe 30%, talk about millions of coins. Many will freak out and there will be a hard fork that will deprecate unsecure coins. Some will move on the new fork some will remain on the old fork.

Not the question is what the miners will do, without miners there's no blocks and no security. Then there is ETFs with buying power, they have to legally choose the chain most economically viabile chain. My bet is that miners and ETFs will move to the new fork as they don't care about ideological absurd ideas and won't like to see their business lose 90% of value. In time the new chain will become BTC and the old BTC classic, same how it happened with ETH classic and the "code is low" crowd.

I think would be good some preemptive move to avoid all the above, but don't think will be possible. The loud naysayers minority is impossible to reason with. They stalled btc development and we became complacent, bitching about any small change, they got rid of the tripwire which was a good yet still not satisfied, they choose something else to complain about now, sole 256 leaf.

-------------------------

jonathanbulkeley | 2026-12-20 05:43:40 UTC | #3

[quote="Danblitz, post:2, topic:3834"]
Anyway, without a preemptive move, if old addresses start being cracked, price will drop over 80%, and don’t believe it wont, 100k - 200k drops the price noe 30%

[/quote]

Thanks for jumping in. I think you're right that the market reaction is an important factor, and that's exactly where good data could help with the next decisions. Do you have a source for the 30% figure on 100k–200k BTC? The closest data point I've seen is early December, when early miners moved about 3,000 BTC to safer addresses while the price was in free fall. That's far too small to move the price through supply, so whatever drove the fall was more likely confidence, which would be worth pinning down either way.

If anyone has studies on how large dormant-coin movements have affected price, they'd be a great addition here.

-------------------------

Phlebas | 2026-12-20 09:29:21 UTC | #4

It’s very difficult to predict what would happen to the price if vulnerable coins started being stolen by AI or quantum hackers.

I do think a chain split would be likely in that scenario.

* `freezeAndRecoverAsMuchAsPossible` chain
* `letAIhackersStealAsMuchAsPossible` chain

If a large holder like Strategy sold its million coins on `letAIhackersStealAsMuchAsPossible` and used the proceeds to buy on `freezeAndRecoverAsMuchAsPossible`, the price on the latter could actually rise in dollar terms. I suspect some people who oppose a freeze today would reconsider their position if they saw that happen.

The proposed U.S. [HOLD Act (S. 5885)](https://www.govinfo.gov/content/pkg/BILLS-119s5885is/xhtml/BILLS-119s5885is.html) would generally bar spot Bitcoin ETFs from selling coins from the competing fork for 180 days, and they would still need SEC authorization to sell those coins after that if the fork qualifies as significant.

Past security incidents have produced surprising price reactions.

| Coin and incident | USD price around the event |
|----|----|
| **Bitcoin Gold (January 2020)** — Two 51% attacks resulted in about $72,000 in double-spends. | **Up about 18%** in the 24 hours after the news broke. [Brookings research appendix](https://www.brookings.edu/wp-content/uploads/2022/03/16265-BPEA-Sp22_MakarovSchoar_WEB-Appendix.pdf#page=65) |
| **Litecoin (April 2026)** — An attack on its privacy feature led to a 13-block rollback and affected third-party swap services. | **Down less than 1%** on the day, from $56.54 to $56.05. It closed at $55.39 a week later. [Litecoin postmortem](https://litecoin.com/news/litecoin-mweb-security-incident-postmortem) · [Price history](https://coinmc.org/currencies/litecoin/historical-data/2026/) |
| **Bitcoin (September 2018)** — Developers patched a critical inflation bug two days before fully disclosing it. They reported no known attempts to exploit it. | **Up about 5%** from the close before disclosure to the close the day after, from roughly $6,399 to $6,735. [Bitcoin Core disclosure](https://bitcoincore.org/en/2018/09/20/notice/) · [Price history](https://www.statmuse.com/money/ask/bitcoin-price-day-by-day-september-2018) |
| **Zcash Sprout (February 2019)** — A bug that could have allowed counterfeit ZEC had already been patched when it was disclosed. | **Flat on disclosure day**, down about **3%** the next day, and back above its pre-disclosure price three days after the announcement. [Zcash Foundation](https://zfnd.org/concerning-the-sprout-vulnerability-cve-2019-7167/) · [Price history](https://cryptopapi.dev/en/coins/zcash/history/2019) |
| **Zcash Orchard (June 2026)** — A bug could have allowed counterfeit ZEC to be created inside the Orchard shielded pool. Developers patched it before disclosure. **Whether anyone exploited it remains unknown**. | **Roughly halved within two days** of disclosure, then traded near **$850 in August**, above its pre-disclosure level of about $630. [Shielded Labs disclosure](https://shieldedlabs.net/the-orchard-counterfeiting-vulnerability/) · [June sell-off](https://www.theblock.co/news/ecosystems/2026-06-05-zcash-selloff-extends-past-50-amid-bug-disclosure-as-liquidations-top-100-million-403791) · [August recovery](https://www.theblock.co/news/ecosystems/2026-08-22-zcash-hits-eight-year-high-near-850-with-futures-volume-near-10-billion-amid-grayscale-etf-push-412528) |
| **Ethereum Classic (August 2020)** — Three 51% attacks. Coinbase documented about $9 million in double-spends across the first two. | **Up about 2%** in the first 24 hours after the third attack, then **down about 23%** a week after it. [Coinbase incident report](https://www.coinbase.com/en-gb/blog/coinbases-perspective-on-the-recent-ethereum-classic-etc-double-spend) · [eToro and The Tie market report](https://www.etoro.com/wp-content/uploads/tie_reports/eToro_The_TIE_Q4_2020_Quarterly_Report.pdf#page=64) |

-------------------------

Danblitz | 2026-12-20 12:38:04 UTC | #5

[quote="jonathanbulkeley, post:3, topic:3834"]
Do you have a source for the 30% figure on 100k–200k BTC?

[/quote]

More like a few hundred millions dollars flash sale, dropped the price from 60k to 40k range once it triggered the stop loses.

-------------------------

jonathanbulkeley | 2026-12-20 14:13:32 UTC | #6

[quote="Phlebas, post:4, topic:3834"]
Past security incidents have produced surprising price reactions.

[/quote]

Thanks, this is exactly the kind of evidence this thread needs. There seems to be a pattern in the data. Each of these was either a small theft or a bug patched before disclosure, and reactions still ranged from up 18% to down 50%. So they tell us how markets price disclosed, contained risk, but nothing yet about ongoing theft at scale.

That's one of several gaps. To keep the thread broad, here are the areas where data would help most:

* **Market reaction at scale.** Large thefts where the coins kept moving afterwards, such as Bitfinex in 2016 or Bybit in 2025, and large releases of long-dormant coins, such as the Mt. Gox repayments in 2024. The weeks after matter as much as the first day.
* **How fast migration happens.** Adoption curves for past upgrades like SegWit and Taproot, and any public migration plans from exchanges, custodians and wallet makers.
* **Who holds the exposed coins.** How many distinct holders sit behind the dormant supply, how much exposure exists only off-chain through shared xpubs and similar, and how many coins are held up by insolvency, lost cosigners or inheritance rather than lost keys.
* **How holders respond.** Beyond the warnings study, any evidence on what actually gets people to move, such as wallet-specific notices, exchange prompts or fee incentives.

Sources with everything, please, so it can all be checked.

Here are two more related data points. In the Litecoin case, the recovered 85,034 LTC from the March exploit was pegged back into MWEB and the resulting output frozen, with little price impact (postmortem: https://litecointalk.io/t/litecoin-mweb-security-incident-postmortem/81584). And a warning alone can move positioning fast. On 3 December, our MSXI positioning index fell 48 points in one hour with nothing stolen, and 7-day BTC implied volatility ran 63% above 77-day implied volatility the next day. I can share the underlying series if anyone wants to check it.

-------------------------

jonathanbulkeley | 2026-12-21 11:04:20 UTC | #7

[quote="Phlebas, post:4, topic:3834"]
I do think a chain split would be likely in that scenario.

[/quote]

@Phlebas, one more thought on your chain-split scenario. 

Your Third Option post from last December, separating proof of ownership from moving coins, goes a long way toward answering it. It's timely too, given Adam Back's comment on X today about Satoshi moving his coins. If owners can commit to a rescue before a break without moving anything, the early holders people worry about most, Satoshi's included, never have to move coins ahead of time, so there's nothing for the market to react to. And if a break does come, every committed coin is one an attacker can't take, which shrinks the pool the two chains would be fighting over. Leo Wandersleb's poison-pill proposal and Paradigm's PACTs rest on the same idea, and ES8's pre-trigger evidence is one way to make such commitments count at consensus. It only helps owners who still hold their keys, so the lost coins remain the hard core of the freeze question.

-------------------------

