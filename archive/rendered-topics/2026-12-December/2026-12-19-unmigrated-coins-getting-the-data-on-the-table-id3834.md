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

