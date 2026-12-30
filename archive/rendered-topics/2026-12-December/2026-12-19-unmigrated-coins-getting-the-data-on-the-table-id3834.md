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

Phlebas | 2026-12-21 12:14:26 UTC | #8

I don’t want to hijack your thread with this very controversial topic, but since you asked specifically :-)

To me, there are only two real options.

1. Freeze the coins and recover as much as possible.
2. Do nothing and let quantum attackers steal the coins.

All the options in between are just smoke and mirrors so their authors don’t have to mention the taboo word “freeze” in their proposals. In practice, I see them as a freeze nonetheless. One example is Bitcoin Core developer Cory Fields’s proposal, [Quantum Landmines and Vulnerable Coin Auctions](https://groups.google.com/g/bitcoindev/c/ARMwWdWcz9A/m/PqBgAbWXBAAJ).

Under the freeze option, people with HD wallets could recover their coins later, with no time limit.

My proposal also covers the “Satoshi” coins and coins that may be lost. Owners can make a private commitment before the freeze. Coins covered by such a commitment could also be recovered with no time limit.

In other words, even if some coins are never recovered or even have no such commitment, the mere existence of pre quantum commitments preserves long term ambiguity about ownership. This ambiguity itself has value, as it removes the incentive to design protocol changes around the expectation that quantum attackers should ultimately be allowed to claim those coins.

My proposal works for more than just the owners who are active today. It also helps in the case of coins that may be lost (or not provably burned), because the ambiguity is preserved post quantum.

I have not had much positive feedback, but recent developments made me revisit, and maybe I will just code [phase 1](https://groups.google.com/g/bitcoin-dev-moderation/c/nedIwLRiFgI/m/nbVSn3FdAQAJ) anyway.  No change to bitcoin needed for that one.

Here some satoshi quotes relevant to this topic:

| Date | Context | Satoshi’s words | Source |
| --- | --- | --- | --- |
| Dec. 13, 2009 | **Lost coins and supply.** He expected payment mistakes and lost wallet data to reduce the spendable supply over time. | “Yes, there will be natural deflation due to payment mistakes and lost data.” | [A few suggestions](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/22/) |
| Feb. 5, 2010 | **Loss of access to a private key.** Asked whether an unclaimed payment could revert to the sender, he compared losing the recipient’s key to losing the password to an encrypted file. | “You've handed control of the money over to the recipient's keypair. Only that key can control it.” | [Questions about Addresses](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/44/) |
| June 14, 2010 | **Complete SHA-256 break.** He proposed agreeing on the last trustworthy chain history and using it as the starting point for recovery. | “… lock that in and continue from there with a new hash function.” | [Dealing with SHA-256 Collisions](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/119/) |
| June 14, 2010 | **Gradual SHA-256 weakening.** He proposed switching hash functions at a specified block height. | “Everyone would have to upgrade by that time.” | [Dealing with SHA-256 Collisions](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/119/) |
| June 21, 2010 | **Lost wallet.** A user asked what happens to their coins if a disk crash destroys their wallet. | “Lost coins only make everyone else's coins worth slightly more. Think of it as a donation to everyone.” | [Dying bitcoins](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/131/) |
| July 10, 2010 | **Break in Bitcoin’s signatures.** He agreed that settling on the last valid block would be insufficient after a sudden break. With enough warning, he proposed upgraded wallets sending coins back to their owners under stronger signatures. | “True, if it happened suddenly. If it happens gradually, we can still transition to something stronger.” | [Major Meltdown](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/177/) |
| Aug. 15, 2010 | **Actual inflation incident.** He warned users about transactions during the incident. | “DO NOT TRUST ANY TRANSACTIONS THAT HAPPENED AFTER 15.08.2010 17:05 UTC (block 74638) until the issue is resolved.” | [Mailing-list alert](https://satoshi.nakamotoinstitute.org/emails/bitcoin-list/32/) |
| Aug. 15–16, 2010 | **Recovery from the inflation incident.** He released Bitcoin 0.3.10 and updated the announcement after the patched chain pulled ahead. | “The good block chain has overtaken the bad block chain, so you can just upgrade and it'll automatically reorg away the bad block chain.” | [Version 0.3.10 patch announcement](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/376/) |

-------------------------

jonathanbulkeley | 2026-12-21 12:33:54 UTC | #9

[quote="Phlebas, post:8, topic:3834"]
To me, there are only two real options.

1. Freeze the coins and recover as much as possible.
2. Do nothing and let quantum attackers steal the coins.

All the options in between are just smoke and mirrors so their authors don’t have to mention the taboo word “freeze” in their proposals. In practice, I see them as a freeze nonetheless. One example is Bitcoin Core developer Cory Fields’s proposal, [Quantum Landmines and Vulnerable Coin Auctions](https://groups.google.com/g/bitcoindev/c/ARMwWdWcz9A/m/PqBgAbWXBAAJ).

[/quote]

Thanks, that's a clear statement of the case, and the Satoshi quotes are a great collection. Don't worry about hijacking the thread. It's quiet, so it can go wherever it's useful, and the data request still stands for anyone reading.

My [ES8 proposal](https://github.com/jonathanbulkeley/pq-settlement/blob/a5025b892548f5687d5f25eb23b33c306dbb7fbf/ES8.md) is not a freeze, and I hope it doesn't qualify as smoke and mirrors. :wink:  A coin nobody claims stays claimable, and an attacker can still take one whose owner never shows up. What it adds is owner priority, so an owner with earlier evidence wins any contest. So I agree the honest fork in the road is freeze or no freeze, and ES8 is an answer to the second.

Where I think we agree completely is on commitments. A private commitment made before any break is useful whichever branch Bitcoin takes, so your phase 1 seems worth building either way. It also has one practical advantage over ES8's rescue, which is that it can be made today, since it doesn't need a post-quantum output to point at. If you have time, I'd encourage you to code it. Everyone is focused on the signature scheme battle right now, but the question of what happens to these coins is right behind it. If you do code it, I'd like to look at whether one commitment format could count under both a freeze-and-recover rule and ES8's pre-trigger evidence, so owners only have to act once.

-------------------------

AntPower | 2026-12-21 12:52:05 UTC | #10

Good point on why exposed-supply estimates diverge depending on definitions.

While cross-checking a BIP-362 v0.8.1 classifier against `known-answers-975019` (103 mainnet outputs across 40 scripts) and the reference `test_vectors.json`, four concrete classification differences showed up right away that can move the numbers between indexers:

1. **Key-level vs. script-level matching:** A never-spent P2PKH output whose underlying key was previously exposed in an early P2PK output (like `p2pkh-block-7-key`) counts as `EXPOSED_AT_REST` under key-level BIP-362 indexing, but stays `UNDETERMINED` or unexposed in address/script-only scanners (including Bitcoin Core's wallet-local `reused: false` flag).
2. **On-curve public key checks:** Scanners that only match `scriptPubKey` templates miscount off-curve P2TR programs (e.g. all-zero) and invalid-parity hybrid P2PK keys (`0x06`/`0x07`) as exposed, whereas BIP-362 v0.8.1 puts them in `UNDETERMINED` since no valid secp256k1 key exists.
3. **Mixed bare multisig (Counterparty):** A 1-of-2 bare multisig with one valid secp256k1 key and one data-embedding slot is `EXPOSED_AT_REST`, while scripts with zero valid keys (like embedded whitepaper outputs) are `UNDETERMINED`. Parsers that require all slots to be valid keys undercount the former.
4. **How `UNDETERMINED` is bucketed:** Outputs with incomplete history, `OP_RETURN`, or unexamined spent P2MR scripts fall into `UNDETERMINED` under v0.8.1. Whether a dashboard drops `UNDETERMINED` or rolls part of it into "unexposed" also shifts the headline BTC total.

Calling out whether each source in your table uses key-level BIP-362 matching plus on-curve key validation (vs. address/template heuristics) should make comparing the arXiv, Glassnode, and CryptoQuant figures much cleaner.

-------------------------

jonathanbulkeley | 2026-12-21 13:03:02 UTC | #11

[quote="AntPower, post:10, topic:3834"]
Calling out whether each source in your table uses key-level BIP-362 matching plus on-curve key validation (vs. address/template heuristics) should make comparing the arXiv, Glassnode, and CryptoQuant figures much cleaner.

[/quote]

Thanks for chipping in! :smiley: 

Your first point already explains part of the spread. The arXiv BIP-362 count is key-level, while Darkfost's count from today, 5.61M ([post](https://x.com/Darkfost_Coc/status/2134613081607279051)), leaves out other addresses derived from the same key, by his own description, so it's address-level. I haven't found Glassnode's or CryptoQuant's choices on any of your four points, so I'll add a method column to the table, filled in only where a source states it, and ask them. If your classifier could produce a full mainnet total with UNDETERMINED reported separately, that would give the thread a great reference point the others could be checked against. Let's keep digging.

-------------------------

AntPower | 2026-12-21 15:30:44 UTC | #12

Glad that helped clarify the Darkfost vs. arXiv gap. Adding a method column to the table is a great move.

To be upfront about scope on our side: `qw-btc-cli` / `qw-risk-engine` is built as an offline wallet and custody auditor (working on `listunspent` JSON, output descriptors, and raw scripts), not a full archival chain indexer. Producing a full mainnet census with key-level matching requires joining a full UTXO set snapshot (`dumptxoutset`) against a full-history public-key disclosure index.

If you want a BIP-362 v0.8.1 mainnet census that already separates `UNDETERMINED` cleanly, `duncan0k/btc-exposure-index` (CC0-1.0) paired with `btcmigrationkit`'s block 975,019 census is probably the closest reproducible baseline available right now. I am happy to cross-check any smaller exported UTXO slices or edge-case samples through our classifier if that helps verify specific buckets.

-------------------------

Phlebas | 2026-12-21 15:34:29 UTC | #13

[quote="jonathanbulkeley, post:9, topic:3834"]
My [ES8 proposal](https://github.com/jonathanbulkeley/pq-settlement/blob/a5025b892548f5687d5f25eb23b33c306dbb7fbf/ES8.md) is not a freeze, and I hope it doesn’t qualify as smoke and mirrors. :wink: A coin nobody claims stays claimable, and an attacker can still take one whose owner never shows up. What it adds is owner priority, so an owner with earlier evidence wins any contest. So I agree the honest fork in the road is freeze or no freeze, and ES8 is an answer to the second.
[/quote]

I see the distinction you’re making. I’d still consider the escrow period a temporary freeze for the coins it applies to.

Maybe the smoke and mirrors are in the \(W\) of \(e + W\). Make \(W\) big enough and you’ve got yourself a freeze. :wink:

Since we’d already be changing the rules for how these coins can be spent, why not go all the way and freeze all vulnerable coins, while letting their owners recover them whenever they can prove prior control?

-------------------------

jonathanbulkeley | 2026-12-21 16:13:46 UTC | #14

[quote="AntPower, post:12, topic:3834"]
I am happy to cross-check any smaller exported UTXO slices or edge-case samples through our classifier if that helps verify specific buckets.

[/quote]

Thanks for pointing me to duncan0k's census. It's the most careful count I've seen so far, and it breaks the total down by script type, which is exactly what this thread has been missing. His write-up is here: https://delvingbitcoin.org/t/how-much-btc-sits-behind-keys-or-scripts-already-on-chain-block-975-019/3088

His figure is fixed at block 975,019, so I spun up a server and set up his tools from the repo to run it again at a current height. The build passes his test suite and all 128 of his test vectors, and an archival node is syncing now. It will take a while.:rofl: 

I'll reproduce his 975,019 result first and check it against his published checksums. Then I'll run the same census at a current height and post both here, with the type breakdown and the exact commit and command, so anyone can repeat it. Let me know if you think I've missed something.

@duncan0k, if you see this, I'd welcome your eyes on the rerun before I post it. I didn't want to ask you to redo the work when we haven't met, so I'm running it myself. If you'd rather publish the new height yourself, I'm glad to hand it over.

-------------------------

LearnBitcoin.com | 2026-12-21 17:43:48 UTC | #15

@jonathanbulkeley for the table, here is one more weekly series with its method stated: ChainQuery's count, taken from a walk of the whole UTXO set each Sunday (https://chainquery.com/reports/quantum-exposure).

| Snapshot | Exposed BTC | Always exposed | Exposed by a spend |
|---|---|---|---|
| December 6 | 7,185,508 | | |
| December 13, block 979,930 | 6,355,260 | 1,866,398 | 4,488,862 |
| December 20, block 980,886 | 5,623,418 | 1,863,660 | 3,759,758 |

That agrees with the fall you quote from Glassnode and CryptoQuant, and with Darkfost's 5.61M.

**Method**, on @AntPower's points:

- Address-level for the hashed types. A P2PKH, P2SH, P2WPKH or P2WSH address counts once a spend from that same address has put its key or script on chain, nested SegWit included.
- P2PK, bare multisig and P2TR outputs always count.
- Compressed P2PK keys are matched to their legacy address. No other linking between the forms of one key or script. Against @duncan0k's census at block 975,019, which does link them, this count ten blocks later comes out 5,036 BTC lower, and most of that gap is the linking. So the two pipelines agree to within 0.1% at that height.
- Off-curve keys and data slots in bare multisig: not checked yet how the walker treats them.
- Not counted: keys that are public only on another chain. At block 979,179 about 129,653 BTC sat behind keys that have signed elsewhere but never on Bitcoin, nearly all of it on Bitcoin Cash, from holders at the August 2017 split. That belongs in your row for exposure that exists off the Bitcoin chain.

**By type**, December 13 to December 20 (BTC):

| Type | Dec 13 | Dec 20 | Change |
|---|---|---|---|
| P2WPKH, key revealed by a spend | 2,158,370 | 1,494,726 | -663,644 |
| P2PKH, key revealed by a spend | 979,585 | 932,253 | -47,332 |
| P2SH, script revealed by a spend | 583,820 | 555,308 | -28,512 |
| P2WSH, script revealed by a spend | 767,087 | 777,472 | +10,385 |
| P2TR | 171,923 | 169,284 | -2,639 |
| P2PK | 1,694,476 | 1,694,376 | -100 |

For "how fast migration happens": 1.56M BTC left exposed addresses in two weeks, and last week 91% of the fall was reused P2WPKH. The P2PK supply moved by 100 BTC, two block rewards.

**On the early miners.** You mention about 3,000 BTC moved in early December. Our count is larger. Reading the first output of every coinbase from heights 0 to 59,999 on the Bitcoin Core node powering ChainQuery: 400 rewards from blocks 14,050 to 33,945 were spent between December 3 and 9. Together 20,000 BTC, paid to 402 addresses, 18,479 BTC of it to P2WSH and 1,521 to P2WPKH. When we looked again on December 12 none of it had moved on and none of the 402 addresses had ever spent. Whose coins they are we did not try to establish.

**The inflow side.** The stock is falling while ordinary payments keep landing on revealed keys: over the same month 42% of the addresses that got paid had already shown their key ([count and data here](https://delvingbitcoin.org/t/3802/10)). So the fall so far is large holders moving, not a change in how people pay.

No view from us on the freeze question. If a column or a height would help the table, say which and we'll read it off the node.

-------------------------

jonathanbulkeley | 2026-12-21 18:02:00 UTC | #16

[quote="LearnBitcoin.com, post:15, topic:3834"]
If a column or a height would help the table, say which and we’ll read it off the node.

[/quote]

Thanks for all this, and I'm glad you had it handy. I'll keep our census run going, but it's now a cross-check rather than the main data. 

Here is everything we've sourced so far, with the method where the source states it, followed by the other figures with their updates. Everyone please vet it.

**Exposed supply**

| Source | Snapshot | Exposed BTC | Method |
|----|----|----|----|
| duncan0k census | block 975,019 (Nov 8) | 7,164,754 | Key-level, links every form of a key |
| arXiv 2612.26891 | Nov 30 | 7.24M | Key-level, BIP 362 rules; matches duncan0k per type at 975,019 |
| ChainQuery | Dec 6 | 7,185,508 | Address-level; compressed P2PK linked to its legacy address only |
| Glassnode, CryptoQuant | Dec 3 → Dec 13 | ≈7.27M → ≈6.35M | Not published; may not be independent |
| ChainQuery | Dec 13, block 979,930 | 6,355,260 | As above |
| ChainQuery | Dec 20, block 980,886 | 5,623,418 | As above |
| Darkfost | Dec 21 | 5,612,930 | Address-level, by his description |

The methods agree more than the headline numbers suggest. ChainQuery's address-level count comes within 0.1% of duncan0k's key-level census at nearly the same height, so most of the spread is timing, given how fast the stock fell in December. Outputs exposed by their form alone (P2PK, P2TR, bare multisig) are stable at about 1.86M in both ChainQuery's and Glassnode's counts, and all of the fall is in addresses exposed by a spend.

**Other figures**

* **Who moved.** CryptoQuant attributes about three quarters of the early-December fall to Binance (506,400 BTC) and Upbit (200,000), and labels 1.39M exposed BTC still at exchanges on December 13. ChainQuery finds 91% of the December 13–20 fall was reused P2WPKH, which points to large holders still moving.
* **The hardest core.** P2PK holds 1,714,619 BTC at 975,019 (duncan0k) and 1,694,376 on December 20 (ChainQuery). It moved by 100 BTC in that last week.
* **Dormant is not lost.** Early miners moved 20,000 BTC from 400 coinbase rewards between December 3 and 9 (ChainQuery), in line with the 20,250 in my opening post. I put it at about 3,000 in a later reply, and I'm not sure how I missed that.
* **Exposure off the Bitcoin chain.** About 129,653 BTC sits behind keys that have signed only on another chain, nearly all on Bitcoin Cash (ChainQuery, block 979,179).
* **Dormant holdings and warnings.** These are unchanged from my opening post (Bitcoin Magazine, CryptoQuant, Chainalysis and arXiv 2612.23015).

**Still missing:** distinct holders behind dormant coins, exposure through xpubs and similar off-chain leaks, and coins held up by insolvency, lost cosigners or inheritance. Any ideas where to source this?

Since you offered a column, the one I'd most like is exposed BTC by coin age (under 1 year, 1 to 5, 5 to 10, over 10 years) on the same weekly snapshots. That would show whether what remains exposed is dormant coins or active wallets. I'll add the key-linked census at a current height when our run finishes in a few days.

-------------------------

LearnBitcoin.com | 2026-12-21 18:45:51 UTC | #17

@jonathanbulkeley thanks for folding it in. On the age column: our weekly walk doesn't record coin age today, so we can't give you those four buckets yet. What it does record is how long each key has been public (snapshot height minus the height where the key first appeared on chain). For the December 20 snapshot, block 980,886:

| Key public for | Always exposed | Exposed by a spend | Total BTC | Share |
|---|---|---|---|---|
| 5 years or more | 1,694,598 | 920,578 | 2,615,176 | 46.5% |
| 1 to 5 years | 74,546 | 2,246,958 | 2,321,503 | 41.3% |
| 30 days to 1 year | 69,859 | 473,113 | 542,972 | 9.7% |
| Under 30 days | 24,657 | 119,110 | 143,767 | 2.6% |

That is not coin age. An address whose key went public three years ago and that was paid yesterday sits in the 1 to 5 row, so the table can't separate dormant coins from active wallets on its own. Two things it does show: the 5-year row on the always-exposed side is the P2PK supply almost to the coin, and 143,767 BTC sits behind keys that became public in the last 30 days, so new exposure is still being made while the stock falls.

Coin age on the same snapshots would need a new column in the walk. If we add it, it starts with a coming Sunday's snapshot and we'll post it here.

-------------------------

jonathanbulkeley | 2026-12-21 19:09:27 UTC | #18

[quote="LearnBitcoin.com, post:17, topic:3834"]
On the age column: our weekly walk doesn’t record coin age today, so we can’t give you those four buckets yet.

[/quote]

No worries. It's nice to see the five-year row lining up with P2PK almost to the coin. The 143,767 BTC behind keys revealed in the last 30 days deserves a row of its own, since it shows new exposure being created while the stock falls.

Yes, please add coin age to the thread when you have it. Our census snapshot also records each coin's creation height, so once our run finishes in a few days I'll try a coin-age split at the same bands. If both land near the same height, we'll have a cross-check on age as well as on totals.

Love the manifesto, btw, especially publishing corrections in public. Seems to be the theme of this thread today :wink:

-------------------------

jonathanbulkeley | 2026-12-21 20:31:53 UTC | #19

[quote="Phlebas, post:13, topic:3834"]
I see the distinction you’re making. I’d still consider the escrow period a temporary freeze for the coins it applies to.

[/quote]

I'd call it a pause rather than a freeze. :smiley: It ends on its own after W blocks, and owners with pre-trigger evidence skip it entirely. You're right that W is where the judgement lies. Make W large enough and it's a freeze in all but name. I concede that. I think W should be long enough for an owner to contest and no longer. How long that should be is worth its own discussion.:wink: 

On going all the way, the real difference is the owner who can't prove prior control. A freeze locks their coins along with the attacker's chance. ES8 leaves the coins spendable by both and gives priority to whoever has evidence. That trade-off is the decision this thread is meant to inform with correct data, so I'd like to get the numbers settled before we argue it too much.

-------------------------

Danblitz | 2026-12-21 20:44:05 UTC | #20

Problem with this proposal is that a lot of coins will get into thieves hands, I think would be sad for bitcoin to hear that satoshi's coins got into the hands of nord korea. My point of view is that if he cares about his coins he will move them, in a reasonable timeframe, eg 5 years, if not let them be burned than pay for goddamn nukes. Bitcoiners in their naive idealism think they live in a vacuum and practicality doesn't apply to them.

-------------------------

jonathanbulkeley | 2026-12-21 20:50:48 UTC | #21

[quote="Danblitz, post:20, topic:3834"]
Problem with this proposal is that a lot of coins will get into thieves hands

[/quote]

I know you feel strongly about this. I listened, thought about it and came up with an option I'm still working through. Anyone claiming a coin without evidence from before the break would get only a share of it, rising with time since the break, and the rest would be burned. A thief racing in right after a break keeps little, while an owner with a rescue signed before the break still gets everything. The cost is that honest owners without evidence who move early lose part too. It's an open question, not part of ES8 yet, but the write-up is here: https://github.com/jonathanbulkeley/pq-settlement/blob/a5025b892548f5687d5f25eb23b33c306dbb7fbf/docs/TIME_GRADED_SHARE.md

-------------------------

panicfarm | 2026-12-22 00:05:40 UTC | #22

Both Waystone (with no Tripwire) and Hashstone allow ECC-only P2MR outputs, and before spend you cannot tell on-chain which `bc1z` UTXOs include a SHRINCS fallback. If both `secp256k1` and `P-521` get broken, that leaves a hard choice for any freeze soft fork:

1. If you only freeze legacy outputs and leave ECC leaves enabled inside P2MR, then any `bc1z` UTXO with a reused address or leaked xpub is still lootable at rest, and ECC-only `bc1z` UTXOs are vulnerable on spend in mempool.

2. If you also freeze ECC leaves inside P2MR, you brick every ECC-only `bc1z` output, so unlike legacy outputs, you can't inspect the UTXO beforehand to know how many coins you're confiscating (maybe that was the rationale of modifying Waystone, to make any future freeze less rational).

Without a mandatory SHRINCS leaf and the tripwire, P2MR only adds more potentially frozen addresses to the political freeze dilemma.

-------------------------

AntPower | 2026-12-22 01:34:23 UTC | #23

@LearnBitcoin.com Thanks for publishing the full method breakdown alongside the weekly series. Seeing an address-level walker land within 0.1% of @duncan0k's key-level census at 975,019 is a very useful sanity check for the thread.

On the bare multisig and off-curve point you left open: when cross-checking our BIP-362 v0.8.1 classifier against `btcmigrationkit`'s block 975,019 sample, the main edge cases were mixed Counterparty-style `OP_CHECKMULTISIG` outputs (for example `1-of-2` or `1-of-3` with one real secp256k1 key and the rest data payloads, which BIP-362 classifies as `EXPOSED_AT_REST` if at least one key is valid on-curve, and `UNDETERMINED` if none are), plus hybrid `0x06`/`0x07` keys with mismatched parity bits and non-canonical `OP_PUSHDATA1` key pushes. In BTC terms those dust/data outputs barely move the 5.62M BTC headline, so it mostly matters for UTXO counts rather than total supply.

@jonathanbulkeley Your plan in post #14 looks solid. Reproducing the 975,019 checksums first before running a current height is the right sanity check, and keeping ChainQuery's 129,653 BTC cross-chain (BCH) bucket on a separate row in post #16 avoids mixing it into a Bitcoin-only archival census.

-------------------------

jonathanbulkeley | 2026-12-22 05:43:03 UTC | #24

[quote="panicfarm, post:22, topic:3834"]
Both Waystone (with no Tripwire) and Hashstone allow ECC-only P2MR outputs, and before spend you cannot tell on-chain which `bc1z` UTXOs include a SHRINCS fallback. If both `secp256k1` and `P-521` get broken, that leaves a hard choice for any freeze soft fork:

[/quote]

That's definitely a "gotcha", and it applies to ES8 too. ES8 treated every spend of the new output type as post-quantum, whatever key its leaf uses, so an ECC-only `bc1z` coin had no protection after a break. I've added it as an open question in ES8 and will work through it with review: https://github.com/jonathanbulkeley/pq-settlement/commit/34745b7

A settlement rule doesn't face your second option, though, because it decides at spend time, when the path is revealed. Post-trigger spends through ECC-only paths could go into the same escrow as legacy coins, where earlier evidence wins. Letting the holder of a SHRINCS path in the same output reclaim the coin would need a new kind of evidence, which ES8 doesn't have yet.

For the data table, the number of ECC-only `bc1z` outputs is one more thing nobody can measure until they're spent.

-------------------------

shridlock | 2026-12-22 13:19:56 UTC | #25

one source to fix, in "exposure off the bitcoin chain". the 129,653 BTC at block 979,179 is from [my list](https://delvingbitcoin.org/t/3255/12), and ChainQuery's report credits it too. at block 980,869 (20 dec) it's 123,091 BTC on 111,152 addresses

it counts P2PKH and P2WPKH addresses whose key was used on another chain and never shown on bitcoin. Bitcoin Cash was read once by my own node, to 6 dec. Litecoin, Dogecoin, Dash and Zcash are from public datasets that end earlier. other forks are not read, so it's a lower bound

-------------------------

jonathanbulkeley | 2026-12-22 13:26:28 UTC | #26

[quote="shridlock, post:25, topic:3834"]
one source to fix, in “exposure off the bitcoin chain”. the 129,653 BTC at block 979,179 is from [my list](https://delvingbitcoin.org/t/3255/12), and ChainQuery’s report credits it too.

[/quote]

Thanks for the correction, and sorry for the wrong credit. I'll update the row to your list, with the newer figure of 123,091 BTC on 111,152 addresses at block 980,869 (20 December), when I post the data from the census run, which is chugging along now.

-------------------------

LearnBitcoin.com | 2026-12-22 14:09:46 UTC | #27

@jonathanbulkeley @AntPower three things: a correction to our post 15, the edge cases we left open there, and the coin-age column.

**Correction.** In post 15 we wrote that P2PK, bare multisig and P2TR outputs always count. For bare multisig that is wrong, and thanks to Jonathan for catching it. The report has the rule that applies: the walker records a bare multisig output as exposed from the moment it is created, but its balance never reaches the BTC total. So the 5,623,418 BTC at block 980,886 is:

- Always exposed, 1,863,660 BTC: P2PK (1,694,376) and P2TR (169,284), nothing else.
- Exposed by a spend, 3,759,758 BTC: P2PKH, P2WPKH, P2SH and P2WSH addresses.

**Bare multisig at block 980,886**, every key slot checked against the curve. That is 2,568,398 outputs holding 60.1 BTC, and none of it is in our total.

| Key slots | Outputs | BTC |
|---|---|---|
| Every slot a valid key | 1,653,845 | 43.77 |
| Some valid, some not | 895,154 | 16.26 |
| No valid key | 19,384 | 0.08 |
| Malformed | 15 | 0.0001 |

The mixed row by shape: 1 valid of 2 is 118,238 outputs and 9.95 BTC, 1 valid of 3 is 258,075 and 2.09 BTC, 2 valid of 3 is 518,841 and 4.21 BTC. A caution on the top row: a curve check passes random data about half the time, so it includes data-carrying outputs whose payload happens to be a valid x-coordinate.

**Keys that are not valid points**, same block:

| Case | Outputs | BTC | In our total |
|---|---|---|---|
| P2TR, x not on the curve | 74 | 0.0844 | Yes |
| of which all-zero | 12 | 0.00009 | Yes |
| P2PK, compressed key, x not on the curve | 5 | 0.00027 | Yes |
| P2PK, hybrid key (0x06/0x07) | 5 | 0.00003 | No |
| P2PK, 0x04 key not on the curve | 22 | 0.00099 | No |

The walker does no curve check of its own. One of the five hybrid keys is a valid point (2,817 sats), so we miss that output. Against a rule of "at least one valid key", we count about 0.085 BTC too much on these and up to 60 BTC too little on bare multisig. On 5.62M BTC that is 0.001%.

**Coin age.** The column will be in the walk starting with Sunday's snapshot, December 27. So your census can use the same bands: coin age is the snapshot's block height minus the height of the block that created the output, counted in blocks, with a year taken as 52,560 blocks. The bands are under 52,560 blocks, 52,560 to 262,799, 262,800 to 525,599, and 525,600 or more. Each band is split into always exposed and exposed by a spend, and the four bands sum to the snapshot's total. We'll post the table with its block height after Sunday's walk.

-------------------------

jonathanbulkeley | 2026-12-22 14:19:09 UTC | #28

[quote="LearnBitcoin.com, post:27, topic:3834"]
three things: a correction to our post 15, the edge cases we left open there, and the coin-age column.

[/quote]

@LearnBitcoin.com That settles it. Thanks for the speedy response, and for the curve breakdown. @AntPower, it answers the edge cases you raised: together they come to about 0.001% of the total, so the method question is closed for the BTC figures.

Our 981,048 census runs with its own curve check on, so I'll post its breakdown next to yours with the updated table hopefully this afternoon (it took a while to run). It's a key-level count rather than an address-level one, so any differences should show where the two methods part ways.

-------------------------

jonathanbulkeley | 2026-12-23 11:39:54 UTC | #29

**December 21-22 Census Summary**

**In brief**

The total of about 5.6M exposed BTC and the broad story of the December drop are already public from Glassnode, ChainQuery and Darkfost. This census, run for this thread, confirms them at block 981,048, with 5.62M BTC exposed, 27.9% of the value in the UTXO set. The net fall of 1.55M BTC since November 8 combines about 2.53M less exposed value in coins created before November 8 with 0.98M of new exposure in coins created since. Three things here look to be new.

* **Coin age and cohort, from an open tool.** Net exposed value in coins created in roughly the 11 months before November 8 fell 58% in six weeks, while in coins ten years or older it fell 1.6%. Anyone can rerun the split with duncan0k's tools and the patch below.
* **Concentration by script.** 428 scripts holding at least 1,000 BTC each account for 43% of all exposed value, and in coins under a year old, 289 scripts hold 71% of it. In coins ten years or older, 1.88M exposed scripts hold 2.02M BTC, mostly P2PK by value, and it takes about 100,000 of them to reach 99.5% of that value. Scripts are not holders in either cohort, and old P2PK coins may sit with far fewer holders than scripts, as the Satoshi-era coins suggest.
* **A match against exchanges' own published addresses.** Addresses on the lists Binance, OKX and Bitfinex publish hold at least 418,400 exposed BTC on December 21, and none of that matched value is in coins ten years or older. The lists predate the snapshot, and Coinbase publishes no list. Coinbase is being asked to share its data, so the age bands can be filled in.

A fair read is that migration by the controllers of a few hundred large scripts, to output types not exposed by form and without reusing revealed keys or scripts, could remove much of the young exposure. The harder protocol question is coins whose controllers cannot or will not act, though this census cannot identify those coins or say why they remain exposed.

The details follow in that order, with the census checks and the updated table of all sources after them.

**Coin age at 981,048**

Coin age here is the snapshot height minus the height of the block that created the output, with a year taken as 52,560 blocks. The bands are under 52,560 blocks, 52,560 to 262,799, 262,800 to 525,599, and 525,600 or more. This is the definition and the bands ChainQuery (@LearnBitcoin.com) gave in post 27 for the coin-age column it will add from its December 27 snapshot, and it differs from their exposure-age measure, which counts from the block that first revealed the key. Each band is split into outputs exposed by their form (P2PK, P2TR, bare multisig) and outputs exposed because their key or script appears elsewhere on chain, whether through a spend or in another output:

| Coin age | Exposed by form | Exposed by a revealed key or script | Total | Share |
|----|----|----|----|----|
| Under 1 year | 113,288 | 2,031,574 | 2,144,862 | 38.2% |
| 1 to 5 years | 54,710 | 1,071,236 | 1,125,946 | 20.0% |
| 5 to 10 years | 225 | 321,814 | 322,040 | 5.7% |
| 10 years or more | 1,694,146 | 330,024 | 2,024,170 | 36.0% |

The four bands add up to the full census to the satoshi, in coin count, total value and exposed value. About 58% of exposed BTC is in outputs less than five years old. Exposed outputs ten years or older account for 2.02M BTC, of which about 1.69M is P2PK.

All figures and changes are rounded independently to the nearest BTC from exact satoshi results, so displayed parts, totals and changes can differ by 1 BTC from arithmetic on the rounded figures.

**How exposed value changed by creation cohort**

The unspent outputs at each snapshot are grouped by the height that created them, with the cohort boundaries fixed between snapshots:

| Coins (age on Dec 21) | Nov 8 | Dec 21 | Change |
|----|----|----|----|
| Created in the 11 months before Nov 8 | 2,803,531 | 1,167,303 | −1,636,227 |
| 1 to 5 years old | 1,637,652 | 1,125,946 | −511,706 |
| 5 to 10 years old | 666,979 | 322,040 | −344,940 |
| 10 years or more | 2,056,592 | 2,024,170 | −32,423 |
| Created since Nov 8 | — | 977,559 | +977,559 |

Across the cohorts created before November 8, exposed value was 2.53M BTC lower on December 21, while outputs created since then held 0.98M BTC of exposed value. These are net changes, not a tracing of individual coins. A spent output disappears, and an older output can become exposed when its key or script is revealed by another spend or appears in another output.

Of the 3.91M BTC in outputs created since November 8 and still unspent, 25% is classified as exposed:

| Type | Exposed | Created since Nov 8 | Share |
|----|----|----|----|
| P2WPKH | 479,195 | 2,690,539 | 18% |
| P2WSH | 193,758 | 581,954 | 33% |
| P2PKH | 136,345 | 210,819 | 65% |
| P2SH | 119,872 | 375,779 | 32% |
| P2TR | 48,389 | 48,389 | 100% |

About 75% of this value is not classified as exposed under the census rules. The exposed quarter consists of P2TR outputs, exposed by form, and outputs whose key or script appears elsewhere on chain, through a spend or another output, whether before or after the coins arrived. The 65% for P2PKH and about a third for P2WSH and P2SH are consistent with continued address and script reuse in new outputs. They do not prove it, because the census is key-level, so a key revealed by another output type, by a spend or simply by appearing in an output script, also counts. P2TR's 100% is structural.

**How concentrated it is, and how much sits at published exchange addresses**

Here a "script" is one distinct locking script (scriptPubKey). The census groups coins by output type and program, which identifies the script exactly: the hash for the hashed types, the output key for P2TR, the public key for P2PK, and a hash of the whole script for bare multisig. For P2PK, the compressed and uncompressed encodings of the same public key count separately, because they are different scripts and the census keys them by the serialized script bytes. Scripts are ranked by their exposed value within each row of the table. Grouping exposed value by script shows that exposure in young coins sits in a small number of very large scripts, while old exposure is spread thinly:

| Coin age | Exposed scripts | Share in the 100 largest scripts | Scripts holding at least 1,000 BTC | At published exchange addresses |
|----|----|----|----|----|
| Under 1 year | 3.10M | 57.8% | 289, holding 71.3% | 267,857 |
| 1 to 5 years | 9.73M | 58.8% | 77, holding 56.9% | 150,495 |
| 5 to 10 years | 2.65M | 50.7% | 37, holding 39.2% | 49 |
| 10 years or more | 1.88M | 7.0% | 35, holding 5.0% | 0 |
| All | 16.68M | 33.2% | 428, holding 43.2% | 418,400 |

A script can hold outputs in more than one age band, so the band rows overlap and do not add to the All row, which counts each script once across the census.

The 428 scripts holding at least 1,000 BTC each account for 2.43M BTC, and the 44 holding at least 10,000 BTC account for 1.54M (27.5%). In the under-one-year cohort, 289 scripts of that size hold 71.3% of the exposed value, so if whoever controls them can and chooses to move those balances to output types not exposed by form (so not P2TR) without reusing revealed keys or scripts, most of that cohort's exposure could be removed. A script is not a holder, and one holder can control many scripts. That applies to the oldest cohort too. Early P2PK outputs are single-key scripts. Glassnode's dashboard, as of December 22, attributes 1.10M BTC in P2PK outputs to Satoshi, against 1.69M BTC of P2PK in this census. That attribution is Glassnode's, not this census's, and the outputs it covers have not been checked here. It illustrates why a script count should not be read as a count of holders, since many old P2PK scripts could belong to far fewer controllers. In coins ten years or older, the 1,000 largest scripts hold only 12%, and, ranked within that cohort, it takes about 100,000 scripts to reach 99.5% of its exposed value, most of it P2PK by value.

To see how much of this is at exchanges, the census was matched against the addresses three exchanges publish in their proof-of-reserves files:

| Exchange (list date) | Listed addresses still exposed | BTC on the list at its date | Exposed at those addresses on Dec 21 |
|----|----|----|----|
| Binance (Dec 1, block 978,255) | 35 of 71 | 633,637 | 134,664 |
| OKX (Nov 1, block 973,994) | 3,772 of 6,724 | 162,592 | 115,326 |
| Bitfinex (published list) | 3 of 3 | not stated | 168,410 |

The lists predate the snapshot (OKX November 1, Binance December 1, Bitfinex undated), and Binance was moving coins in early December, so the figures describe these addresses on December 21, not each exchange's position. These are minimum identified balances at the published addresses, not estimates of each exchange's total exposed holdings, and a published address shows what the exchange listed at its date, not proof of control on December 21. Binance's deposit-address file lists no BTC on the Bitcoin network. No address appears in more than one list, so the 418,400 BTC total counts each once. Together the listed addresses hold 49 BTC of exposed coins aged five to ten years and none ten years or older. Of the 1.86M BTC in the 100 largest exposed scripts, 368,110 is at these published addresses. Coinbase publishes no address list, so its share cannot be measured this way. Gate, Bitget and Kraken publish proof-of-reserves reports, but no public BTC address list for them turned up on December 23.

If exchanges can manage migration through their own custody systems, as they have every reason to, the harder protocol question is exposed coins outside them, especially where their controllers cannot or will not act. Assuming the matched balances are still exchange-controlled, the published-address match gives an upper bound on the exposed value outside those addresses:

| Coin age | Exposed | At published exchange addresses | Outside published exchange addresses |
|----|----|----|----|
| Under 1 year | 2,144,862 | 267,857 | 1,877,005 |
| 1 to 5 years | 1,125,946 | 150,495 | 975,451 |
| 5 to 10 years | 322,040 | 49 | 321,991 |
| 10 years or more | 2,024,170 | 0 | 2,024,170 |
| Total | 5,617,017 | 418,400 | 5,198,617 |

Removing the published exchange addresses leaves 5.20M BTC. This is not a measure of holdings outside exchanges, since the lists are incomplete and Coinbase publishes none. Glassnode labels 1.62M exposed BTC as held at exchanges on December 21, and subtracting that from its 5.59M leaves about 4.0M, though its labels are not public and not split by coin age. In the published-address match, none of the 2.02M BTC in exposed outputs ten years or older is at a listed exchange address. Glassnode's labels cannot show the same for that cohort.

**The census at 981,048, and how it was checked**

The first step was an independent reproduction of duncan0k's 975,019 result. A freshly synced archival node and his published tools at commit 85be9f3 matched all six of his table checksums and his stats hash byte for byte, and his exposed total to the satoshi. The same tools were then run at block 981,048, changing only the height and block hash the census tool has built in. On that one method, exposed value fell by 1,547,737 BTC in six weeks, from 7,164,754 (35.6% of the value in the UTXO set) to 5,617,017 (27.9%).

| Type | Nov 8 (975,019) | Dec 21 (981,048) | Change |
|----|----|----|----|
| P2WPKH | 2,137,832 | 1,494,061 | −643,771 |
| P2SH | 1,177,705 | 555,755 | −621,950 |
| P2PKH | 1,162,511 | 925,688 | −236,823 |
| P2TR | 222,545 | 168,191 | −54,355 |
| P2PK | 1,714,619 | 1,694,119 | −20,500 |
| P2WSH | 749,474 | 779,144 | +29,670 |
| Bare multisig | 68 | 60 | −8 |
| Total | 7,164,754 | 5,617,017 | −1,547,737 |

The 20,500 BTC net fall in P2PK is numerically close to the 20,250 and 20,000 BTC early-miner movements CryptoQuant and ChainQuery reported, which is a useful cross-check rather than a tracing of the same coins. ChainQuery's address-level count 162 blocks earlier is 6,401 BTC (0.1%) above this census, with a different method. Split by form and by revealed key or script, the census figures at 981,048 are 1,862,370 and 3,754,647 BTC, against Glassnode's 1.86M structural (P2PK and Taproot) and 3.73M from address reuse for December 21. The categories are close but not identical, since the census's by-form figure also includes 60 BTC of bare multisig.

**Exposed supply, all sources**

| Source | Snapshot | Exposed BTC | Method |
|----|----|----|----|
| duncan0k census | block 975,019 (Nov 8) | 7,164,754 | Key-level, links every form of a key |
| arXiv 2612.26891 (published Dec 16) | Nov 30 | 7.24M | Key-level, BIP 362 draft 0.8.1 with one exception the paper names; matches duncan0k per type at 975,019 |
| ChainQuery | Dec 6 | 7,185,508 | Address-level: an address registry joined to a UTXO walk; compressed P2PK linked to its legacy address, no other linking across forms; bare multisig recorded but left out of the BTC total (their correction, post 27) |
| Glassnode, CryptoQuant | Dec 3 → Dec 13 | ≈7.27M → ≈6.35M | Headline estimates; methods not fully published; may not be independent |
| arXiv 2612.26891 | Dec 13 | 6.36M | Same method as its Nov 30 count |
| ChainQuery | Dec 13, block 979,930 | 6,355,260 | As above |
| ChainQuery | Dec 20, block 980,886 | 5,623,418 | As above |
| Darkfost | Dec 21 | 5,612,930 | Address-level, by his description |
| Glassnode | Dec 21 | 5.59M | 1.86M structural (P2PK, Taproot) and 3.73M from address reuse; method not published |
| duncan0k's census, rerun | block 981,048 (Dec 21) | 5,617,017 | Same tools and method as at 975,019 |

**Other figures**

* **Who moved.** CryptoQuant attributes about three quarters of the early-December fall to Binance (506,400 BTC) and Upbit (200,000), and labels 1.39M exposed BTC still at exchanges on December 13. ChainQuery finds 91% of the December 13–20 fall was reused P2WPKH (post 15).
* **How long keys have been public** (ChainQuery, December 20). 46.5% of exposed BTC sits behind keys public for five years or more, and 143,767 BTC became exposed within the last 30 days. This is exposure age, not coin age.
* **Dormant is not lost.** CryptoQuant reported 20,250 BTC moved from 405 early block rewards between December 3 and 10. ChainQuery's own read of the coinbase outputs finds 20,000 BTC from 400 rewards between December 3 and 9.
* **Exposure off the Bitcoin chain.** 123,091 BTC on 111,152 addresses at block 980,869 (December 20) sits behind P2PKH and P2WPKH keys that have signed on another chain but never on Bitcoin. Source: @shridlock (post 25), from his list (Delving 3255), which ChainQuery's report also uses. It is a lower bound, since only Bitcoin Cash, Litecoin, Dogecoin, Dash and Zcash are read.
* **Edge cases in counting.** The curve check at 981,048 agrees with ChainQuery's: P2TR keys not on the curve come to 74 outputs and 0.0844 BTC in both, and bare multisig with no valid key to 19,379 outputs and 0.081 BTC in this census (19,384 in theirs). This census finds 472 P2PK outputs (0.0017 BTC) with invalid keys where ChainQuery lists 32, duncan0k traced 394 of the 472 to one 2013 transaction (657aecaf…) whose P2PK-shaped outputs carry 25,600 bytes of embedded data; the census classifies by shape and counts them. Together these edge-case outputs hold about 0.17 BTC. A further known classification difference is bare multisig. This census includes about 60 BTC in outputs with a valid key in a multisig slot, while ChainQuery excludes bare multisig from its BTC total (post 27).
* **Dormant holdings and warnings.** Unchanged from the opening post (Bitcoin Magazine, CryptoQuant, Chainalysis and arXiv 2612.23015).

**Still missing.** Distinct holders behind dormant coins, exposure through xpubs and similar off-chain leaks, coins held up by insolvency, lost cosigners or inheritance, and elliptic-curve-only spending paths inside new output types, which may not be visible until a spend reveals them (raised by @panicfarm in post 22). Age-band data from Coinbase and the other exchanges is missing too. Any ideas for sourcing any of the above would be very helpful.

Thanks to @Danblitz, @Phlebas, @AntPower, @LearnBitcoin.com, @panicfarm and @shridlock for the discussion and data so far.

@duncan0k, the 981,048 runs used your tools with only the height and block hash changed, plus a filter on coin age for the age split; the patch is below. A second pair of eyes from you would be very welcome.

For full disclosure, this took a lot to put together and leaned heavily on LLM help to get it done in a timely fashion.

\[details="The two patches to tools/utxo-census/src/lib.rs"\] Height: `HEIGHT` 975019 → 981048, `BASE_HASH` → 00000000000000000001bc05beb684ece1fece3177f5ac9cdb44244e9d10425c, and the two strings that name the height.

Age filter (unset, the tool behaves exactly as before; your 23 tests pass):

```
+    let min_age: u64 = std::env::var("CENSUS_MIN_AGE").ok().and_then(|v| v.parse().ok()).unwrap_or(0);
+    let max_age: u64 = std::env::var("CENSUS_MAX_AGE").ok().and_then(|v| v.parse().ok()).unwrap_or(u64::MAX);
...
             let script = decompress_script(&mut reader)?;
+            let age = HEIGHT - (code >> 1);
+            if age < min_age || age > max_age { parsed += 1; continue; }
```

Bands were run as inclusive ranges 0–52,559, 52,560–262,799, 262,800–525,599 and 525,600 or more. Malformed values fall back to the defaults, so each run's startup log line is the record of the band actually used. All four runs use the same snapshot and the same scan tables. The filter selects coins by creation height only and does not touch the tables or the exposure test, and each coin's exposure depends only on its own key or script and those tables, so the four disjoint bands partition the full result. Their coin counts, values and exposed values each sum exactly to the full census, and the startup log of every run prints the band it used, all as listed here. Address dump (for the concentration and exchange tables): an optional `CENSUS_DUMP=<file>` writes one line per exposed script (class, program or key in hex, coin count, satoshis) from the existing join, without changing any total. In each band the dump's coin count and satoshis equal that run's exposed totals exactly. Exchange lists: Binance PR01DEC26 hot and cold wallets plus its additional BTC list (BTC network rows, 71 addresses, sha256 ec226cc8…0cab8); OKX reserves report 508756245 (BTC network rows, 6,724 addresses, sha256 c4fd3ad7…4c5759); Bitfinex's wallets.txt in bitfinexcom/pub (the three BTC lines, sha256 b5136c5b…64bc8b). The matching script decodes each address to the census's class and program and warns on any address listed twice; none was. \[/details\]

---

## How each number was produced, and the checks

**Environment.** GCP VM `btc-census`. Bitcoin Core v32.1.0 (official tarball, SHA256SUMS verified), full archival sync from genesis, `blocksxor=0`. duncan0k/btc-exposure-index at commit 85be9f3: btc-indexer 59 tests pass (1 ignored), self-test "All 128 test vectors verified", utxo-census 23 tests pass.

**975,019 reproduction.**

* Chain list exported to 975,019; last line = his block hash 0000…a1dae6.
* Scan phase 1: 975,020 blocks, 1,476,123,483 transactions (his README's expected line). Unique published x-coordinates 1,776,932,637 = his `btc-indexer-stats.json`.
* All six table SHA-256 values in his docs/extraction-rules.md §5.5: OK. Normalised `stats.json` hash: 2757785e8c344efc49e6ea4e632063eda0c0498031e6d8896e5cf21cf792cd3c, as published.
* `dumptxoutset rollback=975019`: 163,658,747 coins, base hash 0000…a1dae6, nChainTx 1,476,123,483; txoutset_hash 4331da7969c9357813729a743849f577cb056fedd87babf89d44ad0b29cc5026.
* utxo-census over these: exposed 7,164,754.11893473 of 20,109,207.36373994 BTC. Field-by-field diff against his `results/975019/utxo-census-stats.json`: identical except `tool_version` and the curve-check fields (he ran with `--check-curve`, our reproduction did not). Since every exposed figure matched his with-curve-check output, the flag does not change exposed totals; the 981,048 run used `--check-curve`, as he did.

**981,048 run.**

* H = tip − 100 at the time (tip 981,148). Block 981,048 hash 00000000000000000001bc05beb684ece1fece3177f5ac9cdb44244e9d10425c, block time 2026-12-21 09:43:46 UTC.
* `dumptxoutset rollback=981048`: 161,007,216 coins; txoutset_hash 51ca3f1f5379410aa4308d19a08d9d2bda1d13db0efe5337fea8415e2be8b586; nChainTx 1,500,429,825.
* Scan to 981,048: phase 1 = 981,049 blocks, 1,500,429,825 transactions (equals the snapshot's nChainTx). Unique published x-coordinates 1,791,313,471.
* Census tool patch: in `tools/utxo-census/src/lib.rs`, `HEIGHT` 975019 → 981048, `BASE_HASH` → the 981,048 hash, and the two strings naming the height. Nothing else. Run with `--check-curve`.
* Result: exposed 5,617,017.05968381 of 20,128,047.94153371 BTC (27.91%). Supply increase 18,840.58 BTC over 6,029 blocks, consistent with a 3.125 BTC subsidy.

**Coin-age split.**

* Patch (about 10 lines): two optional environment variables `CENSUS_MIN_AGE` and `CENSUS_MAX_AGE`; in parse, after reading each coin, coins whose age (`HEIGHT − creation height`) is outside the band are skipped. Unset, the tool behaves exactly as before (23 tests pass with the patch).
* Why this is valid: in utxo-census, a coin's exposure is decided only by looking up its own key or script hash in the scan's tables (function `join`), or by its class for P2PK, P2TR and bare multisig. It never depends on other coins in the UTXO set. The cross-program step (`cross_program`) only reports keys found in both P2PKH and P2WPKH and does not change any exposed total. So running the census once per band partitions the result.
* Checks: the four bands' coin counts sum to 161,007,216, their amounts to 2,012,804,794,153,371 sats, and their exposed amounts to 5,617,017.05968381 BTC, each equal to the full census.

**Movement by cohort.**

* Cohorts are fixed creation-height ranges: ≥928,489; 718,249–928,488; 455,449–718,248; ≤455,448 (the 981,048 bands translated to heights). At 975,019 they are ages 0–46,530; 46,531–256,770; 256,771–519,570; ≥519,571, run with the age-patched original tool (built-in height 975,019).
* Check: the four 975,019 cohorts sum to 7,164,754.11893473 BTC, equal to duncan0k's total.
* "Created since Nov 8" = ages 0–6,028 at 981,048 (creation heights 975,020–981,048), run against the 981,048 tables.
* Interpretation limits: (1) each change is net, since an older unexposed coin can become exposed when its key or script is revealed by a spend or appears in another output; (2) the census does not identify holders, so "who moved" comes only from CryptoQuant's labels; (3) for the hashed types, a coin created after November 8 and unspent at 981,048 is exposed because its key or script appears elsewhere on chain, by a spend from the same address or key or in another output script, before or after the coin arrived; the census cannot say which. For P2TR it is exposure by form.

**Claims in the post that are interpretation, not measurement.**

* "about 75% is not classified as exposed": a classification of outputs created since Nov 8 and still unspent, not a tracing of the coins that moved and not proof that no key was ever disclosed elsewhere.
* "the P2PK fall is close to the early-miner movement": −20,500 BTC versus 20,250 (CryptoQuant) and 20,000 (ChainQuery); not a traced match.
* "6,401 BTC (0.1%) above ours": different methods and 162 blocks apart; no claim about which part is method and which is movement.
* "consistent with continued address and script reuse": exposure of new P2PKH, P2SH and P2WSH outputs fits reuse, but a key revealed through another output type also counts.
* "1.10M BTC attributed to Satoshi": Glassnode's attribution, not ours; we did not check which P2PK outputs it covers.
* "A fair read" in the brief: opinion. The census shows scripts, not controllers, and cannot show whether keys are lost or owners will act.

---

*Edited after duncan0k's review (post 30): "exposed by a spend" corrected to "exposed by a revealed key or script", since the census tables also take keys from output scripts; the P2PK edge case and the arXiv row's draft version clarified.*

-------------------------

duncan0k | 2026-12-23 11:29:40 UTC | #30

@jonathanbulkeley Sorry, I should have answered on Monday. Thanks for running 981,048 and the age split yourself. An independent run is worth more than another one from me.

I read both patches against 85be9f3 and didn't find any counting errors. All four places in lib.rs tied to the height are updated, and your reasoning on the age bands holds. In a band run, count_matches_header comes out false only because it compares the filtered count with the whole snapshot. I haven't run 981,048. On the numbers, I only checked that your tables agree where they overlap, within rounding.

Agreed on the P2PK gap. Most of the difference between 472 and ChainQuery's 32 is one transaction from 2013, [657aecaf…](https://mempool.space/tx/657aecafe66d729d2e2f6f325fcc4acb8501d8f02512d1f5042a36dd1bbd21d1). 394 of its outputs look like P2PK but carry 25,600 bytes of somebody's data, with a length and a checksum in front. The census goes by shape and counts them all.

One caveat on "exposed by a spend" and limit (3): the tables also take keys from output scripts, so a P2PKH coin can count because its key sits in a P2PK output, with no spend.

In the arXiv row, "BIP 362 rules" means draft 0.8.1, with one exception the paper names. The draft changed on December 23.

-------------------------

jonathanbulkeley | 2026-12-23 11:43:07 UTC | #31

[quote="duncan0k, post:30, topic:3834"]
One caveat on “exposed by a spend” and limit (3): the tables also take keys from output scripts, so a P2PKH coin can count because its key sits in a P2PK output, with no spend.

In the arXiv row, “BIP 362 rules” means draft 0.8.1, with one exception the paper names. The draft changed on December 23.

[/quote]

@duncan0k Thanks for checking, and good catch on "exposed by a spend". The tables also take keys from output scripts, so it's now "exposed by a revealed key or script". The whole post is updated, with your 657aecaf trace and the draft 0.8.1 note. The numbers are unchanged. :smiley:

-------------------------

jonathanbulkeley | 2026-12-23 16:18:57 UTC | #32

**A follow up to Post #29**

**Concentration and early targets, what has been published and what the census adds**

The post #29 gathered the headline exposure counts. This follow-up gathers what has been published on the next question, which is how concentrated the exposed coins are and which of them an early attacker would go after, and then sets out the parts the census at block 981,048 adds. Figures from other sources are as reported by them and not re-checked here.

**The new finding is that the exposed supply splits into two very different populations. About 90% of the value in large scripts (1,000 BTC or more within their coin-age band) is in coins under five years old, while about 90% of the exposed value in coins ten years or older sits in scripts holding under 100 BTC.** The large young balances are concentrated in a few hundred scripts, while reaching 99.5% of the oldest cohort's exposed value takes roughly 100,000 scripts, most of that value being P2PK. They are different migration problems.

**Published work on concentration and targets**

| Source | Snapshot | Unit | Findings |
|----|----|----|----|
| [Chaincode Labs, Bitcoin and Quantum Computing](https://chaincode.com/bitcoin-post-quantum.pdf) (May 2025) | Project Eleven data, Jan 2025 (6,262,905 BTC exposed) | Qualitative | Address reuse by exchanges and institutions has concentrated vulnerable coins in a small number of addresses, high-value targets likely to be prioritised by attackers ([summary on Delving](https://delvingbitcoin.org/t/bitcoin-and-quantum-computing/1730)) |
| [Project Eleven, 2026 report](https://report.projecteleven.com/section-2/elliptic-curve-digital-signatures), from its [Bitcoin Risq List](https://bitcoin-risq-list.projecteleven.com/) | Block 936,882 (Feb 2026) | Address | 6.9M BTC across 13.9M addresses; address reuse 4,994,044 BTC (72.3%) |
| Project Eleven Bitcoin Risq List, live snapshot as displayed by [bitcoin-supply.com](https://bitcoin-supply.com/quantum) (retrieved Dec 23) | Block 981,050 | Address | 5,611,118 BTC exposed: P2PK 1,694,542, P2TR 168,215, bare multisig 391, revealed by a spend 3,747,969 |
| Coinbase Independent Advisory Board on Quantum Computing and Blockchain, as [reported by The Block](https://www.theblock.co/post/404685/coinbase-quantum-report-flags-exchange-cold-wallets-among-millions-of-bitcoin-exposed-by-address-reuse) (June 2026) | Not stated in the coverage | Category | About 7M exposed, about 5M of it tied to reused keys, including active exchange cold wallets |
| [Quantum Horizon](https://arxiv.org/abs/2606.14484) (arXiv 2606.14484) | Reconciles 2025–26 analyses | Category | Of about 6M exposed, about 2.3M dormant and "irreducibly at risk"; the rest migratable |
| [Wicked, Bitcoin Magazine, The Quantum Issue](https://bitcoinmagazine.com/print/the-quantum-issue-bitcoin-quantum-exposure-at-block-950000) (Oct 7) | Block 950,000 | "Group", not defined in the piece, so not comparable with scripts | 6,900,573 BTC raw across 16.05M groups. With known entities removed and Satoshi coins kept, never-spent and inactive groups of at least 1 BTC hold 2,277,978 BTC (73,658 groups), at least 10 BTC 2,187,481 (39,897), at least 100 BTC 351,654 (675). Active groups of at least 1 BTC hold 3,331,639 (46,163). Largest active exposures look like exchanges, brokers and custodial multisig |
| [bitcoin-supply.com, quantum research](https://bitcoin-supply.com/research/quantum) | Research page; date not stated, 7.17M exposed, so before the December drop | Address, plus one per addressless P2PK or multisig output | 71 addresses hold 19.9% of exposed BTC, 188 hold 30%, 711 hold 40%, 2,116 hold 50%, 4,668 hold 60%, across 16,766,558 in all. Largest output 130,010 BTC. Top addresses look like custodians and exchanges |
| [bitcoin-supply.com live tracker](https://bitcoin-supply.com/quantum) | Block 981,317 (Dec 23) | Output, with a key-level ledger | 5,489,761 BTC exposed: P2PK 1,694,119, P2TR 168,858, bare multisig 60, P2PKH/P2WPKH key revealed by a spend or at another address of the same key 2,703,254, P2SH/P2WSH script revealed 923,471. Lists the top exposed addresses by balance. Its attack-capture tool assumes a rational attacker breaks the largest exposed keys first; 318 keys capture 1,646,928 BTC (30% of exposed), smallest output worth breaking 647.9 BTC. These are outputs of the site's assumed largest-first attack model, not estimates of the actual cost or feasibility of breaking those keys |
| CoinShares, as [summarised by Cointribune](https://www.cointribune.com/en/quantum-risk-8-to-35-of-bitcoin-exposed/) | Not stated | P2PK holdings | About 10,200 BTC of P2PK is the share that could noticeably disrupt the market if stolen (CoinShares' own framing; original not checked) |
| CryptoQuant, as [reported by The Block](https://www.theblock.co/news/macro/2026-12-16-bitcoin-supply-exposed-to-quantum-risk-drops-cryptoquant-455839) | Dec 13 | Exchange labels | Exposed supply fell 919,000 BTC from Dec 3 to Dec 13, largely from Binance and Upbit transfers; 1.39M exposed BTC still at exchanges on Dec 13 (opening post) |
| [Glassnode quantum dashboard](https://quantum.glassnode.com/) | Dec 21 | Exchange labels | 1.62M exposed BTC labelled as held at exchanges |
| [Glassnode quantum dashboard](https://quantum.glassnode.com/) | Dec 22 | P2PK attribution | 1.10M BTC in P2PK outputs attributed to Satoshi |

Component figures and totals are as published and may differ from their sums by 1 BTC, since each is rounded from exact satoshi values.

**What the census adds**

The census groups exposed value by distinct scriptPubKey, with the tools and patches in the opening post. This is broadly comparable to bitcoin-supply.com's address-based grouping, although the treatment of addressless outputs and script forms may differ.

First, the totals agree closely. Project Eleven's Risq List, as displayed by bitcoin-supply.com at block 981,050, counts 5,611,118 BTC exposed, within 5,899 BTC (0.1%) of this census's 5,617,017 two blocks earlier, by a different method, and bitcoin-supply.com's P2PK figure matches this census's to the nearest BTC. bitcoin-supply.com's total at block 981,317 is about 127,000 BTC lower. Almost all of the difference lies in the spend-revealed categories, which are about 128,000 BTC lower, while its by-form total is slightly higher. This is consistent with substantial migration over the intervening 269 blocks, but differences in method may also contribute. Thirteen of this census's 25 largest scripts also have an entry of the same type and the same balance, to the nearest BTC, in bitcoin-supply.com's top-100 list at block 981,317. That is a useful consistency check, although matching balances alone do not prove they are the same scripts.

1. **Concentration after the December drop.** At block 981,048, 44 scripts of at least 10,000 BTC hold 27.5% of exposed value, the 428 of at least 1,000 BTC hold 43.2%, and the 1,000 largest hold 49.3%, out of 16.68M exposed scripts. Before the drop, bitcoin-supply.com reported that about 2,116 addresses were needed to reach 50% of exposed value. The units and snapshots differ, so this is not a like-for-like comparison, but it shows that substantial concentration remains after the drop. bitcoin-supply.com's live tracker, which ranks by output and counts keys, shows a similar picture at block 981,317, with 318 keys capturing 30% of exposed value. Its split by form at that block (1,863,036 BTC) is within 666 BTC of this census's figure 269 blocks earlier (1,862,370).
2. **Concentration split by coin age**, which none of the sources above publishes. Size thresholds are applied within each band, so the rows overlap.

| Coin age | Scripts of 1,000+ BTC | BTC in them | Share of the band's exposed BTC in scripts under 100 BTC |
|----|----|----|----|
| Under 1 year | 289 | 1,528,269 | 12.5% |
| 1 to 5 years | 77 | 641,059 | 23.2% |
| 5 to 10 years | 37 | 126,132 | 39.2% |
| 10 years or more | 35 | 100,774 | 89.8% |

**Of the value in scripts holding at least 1,000 BTC within their coin-age band, about 90% (90.5%) is in coins under five years old, while about 90% (89.8%) of the exposed value in the oldest band sits in scripts holding under 100 BTC.** In the oldest band, about 100,000 scripts, mostly P2PK by value, are needed to reach 99.5% of its 2.02M BTC. Only one script of 10,000 BTC or more sits in that band.

3. **A match against exchanges' own published addresses** rather than third-party labels. The lists Binance, OKX and Bitfinex publish cover at least 418,400 exposed BTC, none of it in coins ten years or older (details in the opening post).

Taken together, the published work and this census show that exposed value is highly concentrated in large addresses or scripts. The new finding here is the coin-age dimension. Large scripts are overwhelmingly weighted towards younger coins, while the oldest cohort is far more dispersed and mostly P2PK by value. These are different migration problems. The large young balances may offer a more tractable migration opportunity if they are controlled by custodians or other entities able to coordinate movement. The census does not identify their owners or establish whether they are operational. The older residue is more dispersed and may be harder to coordinate. Scripts are not holders, and the figures do not establish how many independent keys or controllers are involved, or how quickly a quantum attacker could compromise them.

Ranked lists of the largest exposed addresses are already public on bitcoin-supply.com. This census does not attach custodian labels to individual scripts beyond the exchanges' own published lists, since a ranked list carrying exposure, coin age and labels together would read as a target list.

-------------------------

Ali.Mizani | 2026-12-26 08:39:48 UTC | #33

[quote="jonathanbulkeley, post:9, topic:3834"]
A private commitment made before any break is useful whichever branch Bitcoin takes
[/quote]

Agreed, and your coin-age split in #32 shows where the real difficulty is. In the oldest band it takes about 100,000 scripts to reach 99.5% of the exposed value, most of it P2PK, and those keys are already on the chain.

That's also the hardest case for [BQP](https://delvingbitcoin.org/t/bitcoin-quantum-parachute-bqp-a-dormant-emergency-plan-for-the-quantum-transition/3958). For early P2PK coins the paper finds no known path at all, since no ownership proof exists for them today, and many of them may never be registered. Exposed coins without a timely registration freeze with no end date. ES8 handles them without a freeze, which is where the two designs part ways.

Where they could meet is the evidence. ES8 reserves E2 for PACT. A BQP registration is designed to follow the PACT construction with one added field, the second key, so a wallet could produce a standard PACT in the same step. That still has to be shown in a working prototype, and we don't assume it. Our prototype also can't register P2PK yet, because that needs BIP-322's full variant and it only produces the simple one.

So one question on E2. ES8 lists it as reserved until the post-quantum recovery-key scheme is chosen. Is that tied to whatever scheme the new output type uses for E0, or could E2 accept an independently specified recovery key, such as SLH-DSA?

If it could, I'd be glad to work on a common evidence format with you and the PACT authors, so holders prepare once and it counts under either design.

-------------------------

jonathanbulkeley | 2026-12-26 15:37:08 UTC | #34

[quote="Ali.Mizani, post:33, topic:3834"]
So one question on E2. ES8 lists it as reserved until the post-quantum recovery-key scheme is chosen. Is that tied to whatever scheme the new output type uses for E0, or could E2 accept an independently specified recovery key, such as SLH-DSA?

If it could, I’d be glad to work on a common evidence format with you and the PACT authors, so holders prepare once and it counts under either design.

[/quote]

That's a fair statement of where the two designs part. ES8 doesn't freeze early P2PK coins, but that cost is stated openly in the spec. An undefended coin settles after the window to whoever can sign for it. ES8's open list also carries a time-graded share for exactly this case. An escrow without evidence pays its claimant only a share that rises with time since the trigger, and the rest is burned, so a thief who claims early gets little of a coin he could not have spent before the break.


On E2, the answer is that it isn't tied to E0. ES8 specifies the E2 rule, a PACT anchored before the trigger whose recovery key signs the spend settles at once, and reserves its encoding until the recovery-key scheme is chosen. The carrier's SHRINCS check is a separate requirement, and nothing in the rules makes the recovery key use the same scheme. An independently specified key such as SLH-DSA fits as written. The cost is that consensus must verify it, so the fork would need an SLH-DSA verifier too, and its signatures, 7,856 bytes at the smallest standard parameter set, bear on ES8's open bundle size limit. Its statelessness suits a key that may sit unused for years, which is a real argument for it.


A common evidence format, so holders prepare once and it counts under either design, would be worth the work, and ES8 would welcome joining it with you and Dan Robinson (if he's in contact), whose PACT construction both designs extend with a recovery key. Starting from that construction with BQP's second-key field, plus shared test vectors, seems the natural first step. Let me know how you want to proceed.

-------------------------

LearnBitcoin.com | 2026-12-27 14:07:30 UTC | #35

@jonathanbulkeley the coin-age column is in. Snapshot of December 27, block 981,799, total 5,453,376 BTC. Same definition and bands as post 27: coin age is the snapshot's block height minus the height of the block that created the output, counted in blocks, with a year taken as 52,560 blocks.

| Coin age | Always exposed | Exposed by a spend | Total BTC | Share | Coins |
|---|---|---|---|---|---|
| Under 1 year | 110,130 | 1,936,676 | 2,046,805 | 37.5% | 10,710,025 |
| 1 to 5 years | 55,102 | 1,017,878 | 1,072,980 | 19.7% | 67,583,277 |
| 5 to 10 years | 257 | 310,169 | 310,426 | 5.7% | 10,721,705 |
| Over 10 years | 1,694,346 | 328,819 | 2,023,164 | 37.1% | 6,017,049 |
| All ages | 1,859,835 | 3,593,542 | 5,453,376 | 100% | 95,032,056 |

The four bands sum to the total to the satoshi, and so does each type within them. Figures are rounded independently, so a column can be 1 BTC off its rounded parts.

By type (BTC):

| Coin age | P2PK | P2TR | P2PKH | P2SH | P2WPKH | P2WSH |
|---|---|---|---|---|---|---|
| Under 1 year | 0 | 110,130 | 292,321 | 169,384 | 939,148 | 535,823 |
| 1 to 5 years | 0 | 55,102 | 136,654 | 185,120 | 463,773 | 232,331 |
| 5 to 10 years | 29 | 228 | 165,996 | 86,874 | 54,028 | 3,271 |
| Over 10 years | 1,694,346 | 0 | 325,091 | 3,728 | 0 | 0 |

Next to your census at block 981,048 (post 29), 751 blocks earlier:

| Coin age | Census, 981,048 | ChainQuery, 981,799 | Difference |
|---|---|---|---|
| Under 1 year | 2,144,862 | 2,046,805 | -98,057 |
| 1 to 5 years | 1,125,946 | 1,072,980 | -52,966 |
| 5 to 10 years | 322,040 | 310,426 | -11,614 |
| 10 years or more | 2,024,170 | 2,023,164 | -1,006 |
| Total | 5,617,017 | 5,453,376 | -163,641 |

The shares are 38.2 / 20.0 / 5.7 / 36.0 in yours and 37.5 / 19.7 / 5.7 / 37.1 in ours. The two runs are at different heights, so the band edges sit 751 blocks apart and the table mixes a week of movement with any difference in method. We have not separated the two.

Three places where ours is higher than yours even though the total is lower, all on the by-form side: 1 to 5 years (55,102 against 54,710), 5 to 10 years (257 against 225) and over 10 years (1,694,346 against 1,694,146). Your by-form column includes about 60 BTC of bare multisig and ours has none, so the gap on our rules is a little wider than those figures show. We have not traced it.

For the weekly series: the total fell 170,042 BTC from December 20 (5,623,418 at block 980,886). P2SH accounts for 110,201 of that and P2WPKH for 37,777. P2PK moved by 1 BTC.

The table is on the report page and will update with each Sunday snapshot: https://chainquery.com/reports/quantum-exposure#coin-age

-------------------------

jonathanbulkeley | 2026-12-27 14:55:50 UTC | #36

[quote="LearnBitcoin.com, post:35, topic:3834"]
Snapshot of December 27, block 981,799, total 5,453,376 BTC. Same definition and bands as post 27: coin age is the snapshot’s block height minus the height of the block that created the output, counted in blocks, with a year taken as 52,560 blocks.

[/quote]

@learnbitcoin.com, the coin-age column is a big help. I also did another census run this morning, so we have two independent checks. At block 981,699, 100 blocks before your snapshot, the totals are within 0.15% (5,461,501 against your 5,453,376), with most of the gap in the youngest band.

The P2SH fall is concentrated. Three scripts account for 92,159 BTC of it, 84%. One is 39eYrpgAgDhp4tTjrSb1ppZ5kdAc1ikBYw, which held 26,062 exposed BTC at 981,048. On 23 December those coins moved through one intermediate address to 33KBCqwSQrw5P3ibrgk57GWdiksv89ec5K (blocks 981,305 and 981,308), where they sit unspent behind a key that has never been revealed.

The by-form gap looks like a steady difference in P2PK of about 256 BTC. Your P2PK total is 1,694,375, and the census has 1,694,119, unchanged since 981,048. The census counts 44,549 P2PK outputs on 37,657 keys, including 472 outputs with keys that are not valid curve points (0.0017 BTC), and puts 2.8 BTC of P2PK in 5 to 10 years against your 29. Could you share your P2PK output count? That would show whether the difference is in which outputs count as P2PK or in their amounts.

Split by creation height, coins already exposed at 981,048 fell by a net 380,505 BTC over the week, and coins created since then added 224,988 newly exposed.

-------------------------

LearnBitcoin.com | 2026-12-27 15:07:17 UTC | #37

@jonathanbulkeley thanks for the second run. Two pipelines within 0.15% a hundred blocks apart is a good place to be, and your three scripts explain our P2SH row better than we could: it fell 110,201 BTC in the week, 65% of the whole fall.

On P2PK, both numbers are on ChainQuery, and together they answer your question.

- By output: 44,082 P2PK outputs holding 1,694,119 BTC (the output-type page, same snapshot of December 27). That is your census total to the bitcoin. Your 44,549 outputs less the 472 with invalid keys is 44,077, so we differ by five outputs, which we have not traced.
- In the exposure report: 1,694,375 BTC on 39,049 addresses, 256 BTC more.

So the gap is in what the report's P2PK row holds, not in the amounts of the P2PK outputs. Our reading: that row is by key, and the report matches a compressed P2PK key to its legacy address, so coins paid to that address in P2PKH form are counted with the key. That would also give 29 BTC against your 2.8 in the 5 to 10 year band. We'll check that reading against the walker before calling it settled.

-------------------------

LearnBitcoin.com | 2026-12-29 22:14:20 UTC | #38

@jonathanbulkeley we checked the walker and read the December 27 snapshot (block 981,799) against the registry, as promised in post 37. The reading holds with one correction: the P2PK row is by address, and a compressed P2PK key is filed under its legacy address, so the 256 BTC is P2PKH-form coins at those addresses: 215.68 BTC at 1,865 addresses that hold no P2PK output today and 40.19 BTC at 381 that do, less 0.04 BTC in compressed P2PK outputs that sit in our P2PKH row. That closes the gap to the satoshi; uncompressed keys are not linked. The five outputs are outputs 2 and 4 of 41a3e9ee1910a2d40dd217bbc9fd3638c40d13c8fdda8a0aa9d49a2b4a199422 and outputs 3, 4 and 5 of b778cbec808c6c2f7c74a0684fd3caf581d33c9aa5fc08d7aa40d66ae2f9ce43: compressed-form keys whose x is not on the curve, which the snapshot from the Bitcoin Core node powering ChainQuery stores as P2PK without a curve check. With the 467 P2PK-shaped outputs it does not store as P2PK, they make your 472.

-------------------------

jonathanbulkeley | 2026-12-30 10:19:21 UTC | #39

[quote="LearnBitcoin.com, post:38, topic:3834"]
we checked the walker and read the December 27 snapshot (block 981,799) against the registry, as promised in post 37.

[/quote]

Thanks for running the walker against the registry. That explanation fits what the census test found. The test linked only keys that still hold a P2PK output, and it linked uncompressed keys as well, which gave 40.26 BTC on compressed keys and 95.49 BTC on uncompressed ones. The compressed figure is close to your 40.19 BTC at 381 addresses, given the 100 blocks between the snapshots, and the 215.68 BTC at addresses with no P2PK output today is the part the test could not see. The two sets of figures agree on the outputs and differ only in where P2PKH coins at a compressed key's legacy address are filed.

The five outputs check out on a node as well. Each is a compressed-form key whose x is not on the curve, 5,376 sats apiece and unspendable. The census checks every key against the curve, so it puts those five with the other 467 invalid outputs, while the snapshot files them as P2PK. Both totals are right for what they count, and neither exposed total changes, since the census already counts those P2PKH coins as exposed under P2PKH.

-------------------------

