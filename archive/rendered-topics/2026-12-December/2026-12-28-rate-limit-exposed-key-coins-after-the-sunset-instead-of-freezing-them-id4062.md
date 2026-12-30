# Rate-limit exposed-key coins after the sunset instead of freezing them

overdoingism | 2026-12-28 15:45:22 UTC | #1

The post-quantum migration debates keep getting stuck on the same question: what do we do with coins whose public keys are already exposed, Satoshi's coins being the obvious case? I'd like to propose a simpler framing.

**1. Stop treating Satoshi's coins as a blocker.**

Unless we're prepared to subtract those coins from the market cap, the market already counts them as part of the supply. Whether they get frozen or not shouldn't hold up the migration for everyone else. We keep circling this question, and it costs time we may not have.

**2. After the sunset deadline, rate-limit instead of freeze.**

Once the legacy-signature deadline passes, any address that has ever revealed its public key could be limited to moving 0.1 BTC per 100 blocks, or some similar rate limit. Nobody is locked out: anyone with a valid signature can still spend. They just have to do it slowly, and in full public view.

(These parameters are illustrative. A per-address limit could also be combined with a global cap across all exposed addresses, so an attacker can't drain thousands of addresses in parallel.)

**3. Keep the chain neutral and leave judgment to accountable institutions.**

The rate limit doesn't try to decide who the rightful owner is. The chain shouldn't make that call. What the limit buys is time and visibility. While those coins trickle out in public view, the off-chain world can do its job:

* the market has time to absorb the supply instead of facing a sudden dump;
* exchanges can decide whether to accept deposits from those addresses;
* courts and claimants can act if they choose to.

The protocol enforces one uniform rule for everyone. Judgment stays with the institutions that are actually accountable for it.

Freezing is the chain making a value judgment. Doing nothing leaves a known-broken door open forever. A neutral rate limit sits between the two: no confiscation, no instant drain, and full transparency.

Feedback welcome, especially on the parameters and on how the rate limit would interact with BIP 361's phases.

-------------------------

overdoingism | 2026-12-28 16:14:57 UTC | #2

**Follow-up: handling never-exposed legacy addresses after the deadline**

My first post only covered addresses whose public keys are already exposed. Here's how I'd handle legacy addresses whose public key has never appeared on chain (e.g. unspent P2PKH) when they move for the first time after the deadline.

The problem: a signature reveals the public key. Once the spend is broadcast, an attacker who can recover keys fast enough could race it with a conflicting transaction. And "first broadcast wins" can't be enforced, because mempool order isn't part of consensus.

So the safety has to be established **before** the key is revealed, not after. That's the commit–reveal pattern:

1. **Commit.** Publish an on-chain commitment to the spend: the hash of the intended transaction moving coins from legacy address A to a new PQ address B, tagged with the outpoint being spent. No signature and no public key appear at this step.
2. **Reveal within a window.** Once the commitment has a few confirmations (say 6, for reorg safety), the holder has until 100 blocks after the commitment to broadcast the actual legacy spend. Consensus rule: after the deadline, a spend from a never-exposed legacy output is valid only if it matches a live commitment for that outpoint. If there are several live commitments, the earliest one wins.
3. **Expiry.** A commitment not revealed within the 100-block window expires. Nodes can forget it, and the holder can simply commit again. This keeps the commitment set bounded instead of growing forever.

An attacker who recovers the key after the reveal is too late. Stealing would require a live commitment older than the holder's, and they couldn't have made one before seeing the key.

**Paying for the commitment.** The legacy coins can't pay the commit fee without exposing the key. Simple answer: buy a small amount of BTC to a fresh PQ address and use that to fund the commitment. The total cost is two transaction fees plus whatever it costs to acquire that small amount, so a few dollars to a few tens of dollars. If your legacy coins are worth more than that, it's worth doing. If they aren't, they're dust anyway. As in the first post, that's the holder's call, not the protocol's.

**Prior art.** This is close to Tadge Dryja's "Post-Quantum commit / reveal Fawkescoin variant as a soft fork" on bitcoindev (May 2025), which he notes is similar to an earlier proposal by Tim Ruffing. I'm not claiming the mechanism is new. My point is that it fits naturally next to the rate limit as the second half of a neutral sunset.

**Putting the two together:**

* **Exposed-key addresses:** after the deadline, rate-limited withdrawals in full public view.
* **Never-exposed legacy addresses:** commit–reveal with a bounded window, with the holder paying the commit fee.

Neither rule decides who the rightful owner is, and neither confiscates anything. The chain enforces uniform rules, and holders and off-chain institutions handle the rest.

One assumption worth stating explicitly: the rate limit assumes per-key recovery stays slow (hours rather than seconds). A precomputation-style classical break, where a large one-time effort makes each individual key cheap, would put far more pressure on exposed-key coins. The commit–reveal step doesn't depend on that assumption.

-------------------------

LearnBitcoin.com | 2026-12-28 17:03:16 UTC | #3

Some numbers for the parameters, from ChainQuery's weekly count of exposed coins (snapshot of December 27, block 981,799: 5,453,376 BTC at 14,108,134 addresses whose key or script is public).

**For an owner**, a limit of 0.1 BTC per 100 blocks depends entirely on the balance.

| Address holds | Time to empty |
|---|---|
| 50 BTC (a 2009 or 2010 block reward) | 50,000 blocks, about a year |
| 1,000 BTC | 1,000,000 blocks, about 19 years |
| 10,000 BTC | about 190 years |

42% of the exposed BTC sits at addresses holding 1,000 BTC or more, so for that part the limit is close to a freeze. Another 38% sits at addresses holding 10 to 100 BTC, much of it early block rewards paid straight to a key, where it is ten weeks to two years.

**For a thief**, the limit is per address, and there are many addresses. About 525,000 exposed addresses hold 0.1 BTC or more, so roughly 52,000 BTC could leave them in each 100-block window, plus about 36,000 BTC at smaller addresses that the limit never touches. That is around 88,000 BTC in the first 17 hours and about 52,000 BTC per window after that, until addresses run dry. The early P2PK coins alone are 39,049 addresses: about 3,900 BTC per window.

So the per-address limit slows a large honest holder far more than it slows someone holding many keys, which makes the global cap in your parenthesis the part that does the work. A cap then has to say who goes first when a window is full, and that is the judgment the proposal wants to keep off the chain.

These are rough. They come from the report's balance buckets, and they count addresses, not owners: https://chainquery.com/reports/quantum-exposure

-------------------------

overdoingism | 2026-12-28 17:48:08 UTC | #4

Thanks, these numbers are really useful, and they make a good case that a flat per-address limit is the wrong shape. I'm happy to switch to a proportional limit, e.g. each exposed output may move at most 0.5% or 1% of its balance per 100 blocks, with a minimum of something like 0.1 BTC so small outputs don't crawl. All of these values are open for discussion. The floor in particular should stay small, since a large one would bring back the many-keys effect you pointed out.

That said, I should be clearer about what I actually care about, because it isn't the exact drain speed.

**The rate limit only applies after a long, pre-announced runway.** Crossing the deadline won't be a matter of days or months; it would be years of public notice. It's hard to imagine someone holding tens or hundreds of BTC, or more, ignoring that for years and doing nothing. By the time the limit kicks in, I'd expect the remaining exposed coins to be mostly the "family finds the keys among someone's belongings" kind of story. Active holders, exchanges included, would have migrated at full speed long before. Your report seems consistent with this: 47.5% of the at-risk supply has already been exposed for 5+ years.

So whether a 1,000 BTC address takes ten months or several years to empty isn't really the point for me. What I care about is three things:

1. **These coins stay part of the circulating supply.** They aren't frozen or written out of existence by a consensus rule. Anyone with a valid key can still move them, under the same rule as everyone else.
2. **The market isn't dumped on by large-scale thieves.** If someone holding many recovered keys starts draining exposed coins, the proportional limit caps the aggregate outflow per window, so it turns into a slow, visible trickle the market can absorb instead of a sudden crash.
3. **The dispute gets settled early.** If we agree now that the answer is "neither freeze nor leave the door wide open, but a neutral, slow, public exit," we can stop relitigating Satoshi's coins in every migration thread and move on to the parts that actually need engineering.

The exact parameters can then be tuned however people prefer, without changing the principle.

-------------------------

Danblitz | 2026-12-28 18:04:02 UTC | #5

I guess this a compromise, you could argue that who doesn't move the coins before the time-cut is not really in a hurry. 

The bad part is that a lot of thieves will get a lot of coins, Satoshi's million, maybe the market might not accept those coins, I won't buy them just because I don't want to give money to a hacker, but there ways to wash coins, otherwise NK would not bother with BTC. 

The best option would Satoshi to move them if he cares about his baby. Maybe another option we put them in a sort of conditional freeze, is someone comes forward and proves is Satoshi, and show his evidence the chain will give it to them.

-------------------------

overdoingism | 2026-12-28 18:23:36 UTC | #6

Thanks, I think we agree on the compromise part. People who haven't moved by the deadline probably weren't in a hurry.

On the conditional freeze, the problem is that after a break there's no way left to prove someone is Satoshi. The only cryptographic evidence is a signature from those keys, and once the curve is broken, an attacker can produce that same signature. The 2009-era wallet used independently generated random keys rather than an HD seed, so there's no pre-committed secret that could be proven with a ZK proof either.

That leaves only off-chain evidence, which means courts. The Craig Wright case shows how that goes: years of litigation just to establish that one claimant wasn't Satoshi. And even after a ruling, something would have to feed that ruling into consensus: an oracle, a committee, or a miner vote. At that point the chain enforces court orders, which is exactly the kind of judgment I'd like to keep out of the protocol.

So in practice a conditional freeze is either a permanent freeze or a trusted third party. The rate limit avoids having to answer "who is the owner" at all. Thieves may get some coins, yes, but slowly and in public, and what exchanges and buyers do with them stays their call, which is where your own point about not wanting to buy hacked coins already fits.

-------------------------

jonathanbulkeley | 2026-12-28 18:44:49 UTC | #7

[quote="overdoingism, post:1, topic:4062"]
The post-quantum migration debates keep getting stuck on the same question: what do we do with coins whose public keys are already exposed, Satoshi’s coins being the obvious case? I’d like to propose a simpler framing.

[/quote]

There are a number of proposals out there already, some of which relate to yours. I'm including them here for you and anyone else following along. The good news is that the unprotected coins need to be addressed soon after the signing discussion is resolved, so more ideas is a good thing. Here's where we are as far as I can tell.

* BIP-361 ([Post Quantum Migration and Legacy Signature Sunset](https://github.com/bitcoin/bips/blob/79c931ea252c154f3afee2e2ca2c174f329e97cc/bip-0361.mediawiki), Lopp et al.): sends allowed only to post-quantum outputs about three years after activation, legacy signatures disabled about two years later, and an optional later recovery path by zero-knowledge proof of the seed.
* BQP (Bitcoin Quantum Parachute, [3958](https://delvingbitcoin.org/t/3958)): a dormant emergency rule, with registration in place and a dual-signature requirement once triggered.
* PACT (Dan Robinson): provable address-control commitments made now and redeemable after a break.
* ES8 ([3615](https://delvingbitcoin.org/t/3615)): evidence-graded settlement, where spends after the trigger settle according to the evidence they carry, with an escrow and challenge path (my proposal).
* OP_UTXOEXISTS tripwire ([3995](https://delvingbitcoin.org/t/3995)): a canary that fires the transition when a bounty output is spent.
* PWLR (Doug Ellsley): post-quantum settlement with its own recovery design.
* Commit–reveal (Dryja's Fawkescoin soft-fork variant, after Ruffing), as cited above.

Three quick points on your commit–reveal half.

1. ES8's E3 class is this mechanism, fully specified. A post-trigger commitment must sit at least k blocks deep before the spend that reveals the key. Conflicts are settled by a declared bound, and a spend without the right evidence goes to escrow rather than being refused, so the owner can still challenge it. The spec and its test vectors are reproduced by an independent implementation, which may save some work.
2. "If there are several live commitments, the earliest one wins" can be read two ways. If a spend must match the earliest commitment, anyone can block any outpoint without a key by posting a junk commitment, letting it expire and posting another, at one fee per outpoint every 100 blocks. If the earliest commitment that is actually revealed wins, junk commitments carry no weight. The second reading seems intended, and stating it explicitly would close the hole.
3. The census at block 981,699 sizes the two halves. 5.46M BTC sit at keys already revealed, which the rate limit would govern. About 14.67M BTC sit behind hashes whose keys have never appeared, which commit–reveal would govern. BIP-361 would freeze both after its sunset, so this pairing is an alternative to the freeze for each. Figures by type and coin age are in [3834](https://delvingbitcoin.org/t/3834).

-------------------------

overdoingism | 2026-12-28 18:57:55 UTC | #8

Thanks for the map of related proposals, that's very helpful, and I'll read ES8 more carefully.

On point 2, yes, the second reading is what I meant: the earliest commitment that is actually followed by a valid reveal wins, and unrevealed commitments carry no weight. Thanks for pointing out the ambiguity.

That raises one more thing I should make explicit. If the commitment were only a hash of the transaction, an attacker could pre-commit a blind "A → attacker" skeleton for every outpoint and keep renewing it. After the owner reveals the key, they would recover it, sign the pre-committed skeleton and reveal, and their commitment would be the earlier one. So the commitment has to bind the public key itself, e.g. H_tag(pubkey ‖ tx) with a tagged hash distinct from the address hash, as in Dryja's design. Since only HASH160(pubkey) is on chain, nobody can compute that commitment before the owner reveals the key.

And thanks for the census split. Framing it as "an alternative to the freeze for each half" is exactly how I'd like it to be read.

-------------------------

Danblitz | 2026-12-28 21:15:05 UTC | #9

I agree, a conditional "consortium" hold won't work, yeah, a rate limiting, is in my optionion a generous compromise, the other way to go would be a sort of "deprecation" after 5 years on the idea who doesn't migrate can stay on the old fork, so is not technically a "freeze", his coins are there, un-frozen, just on a different fork.

-------------------------

LearnBitcoin.com | 2026-12-28 21:20:31 UTC | #10

Glad they help. Three numbers for the proportional version.

**How long an output takes.** If the 1% is of the balance at the deadline, every output empties in 10,000 blocks, about ten weeks, whatever its size; at 0.5% it is twenty weeks. If it is 1% of what is left each time, it never quite empties: half is gone in about seven weeks and 90% in about five months. Worth saying which you mean.

**The ceiling on what can leave.** 1% of today's exposed supply is about 54,500 BTC per 100-block window, or about 78,500 BTC a day. For comparison, in the busiest week we have recorded, holders moved 830,248 BTC off exposed addresses by choice, about 118,600 a day. So a 1% limit is slower than the pace coins moved at in December.

**Who is left at the deadline.** The coins that took no part in December's rush are the old ones. Outputs more than ten years old hold 2,023,164 BTC of the exposed supply, in about 6 million outputs, and the P2PK row moved by 1 BTC last week. If that is the population at the deadline, 1% is about 20,000 BTC per window.

-------------------------

overdoingism | 2026-12-28 22:33:15 UTC | #11

@LearnBitcoin.com thanks again, these numbers keep making the proposal better.

**Which reading.** I mean 1% (or 0.5%) of what is left, checked per output. It's the simpler rule for consensus: when an exposed output is spent, at most that share of its value may go to a non-restricted destination, the rest must go back to the same restricted script, and that output can't be spent again for 100 blocks. Nodes don't need to remember anyone's balance at the deadline. The floor is what makes it finish instead of trickling forever.

**Your third number shows my floor is too high.** With about 6 million old outputs averaging around 0.34 BTC each, a 0.1 BTC floor would let almost every one of them move 0.1 BTC in the first window. That is up to roughly 600,000 BTC per window, far above the 20,000 BTC the percentage alone would allow. The floor needs to be something like 0.001 BTC (at most about 6,000 BTC per window across 6 million outputs), just enough to clear dust, not enough to dominate. So I'd revise my earlier suggestion: percentage of the remainder, plus a very small floor.

**The ceiling.** I find it reassuring that a 1% limit is slower than the pace holders moved coins at voluntarily in December. If the community is more worried about a thief with many keys, 0.5% halves the ceiling again. Either way it's a choice of parameter, not of principle.

@Danblitz on the fork idea: I think the old fork has the same problem as the freeze, just moved somewhere else. On the main chain those coins would be frozen. On the old fork they'd be the first thing drained by whoever can break keys, so for their owners they aren't really "un-frozen" in any useful sense. A planned split also brings back the dispute over which chain is "Bitcoin", which is exactly the kind of fight I'd like the sunset to settle early.

-------------------------

overdoingism | 2026-12-28 22:37:43 UTC | #12

**A per-block aggregate cap, because per-output limits don't bound the total**

Thinking about @LearnBitcoin.com's numbers again, I realised a percentage limit only constrains each output, not the network as a whole. If every exposed output moves 1% per window at the same time, the aggregate is 1% of the whole exposed supply: about 54,500 BTC per 100 blocks, or 78,500 BTC a day. Even if only the old coins are left at the deadline, that's still around 20,000 BTC per window.

Comparing that with December's voluntary pace isn't quite the right test either. Holders moving their own coins are mostly changing addresses, not selling. Someone draining recovered keys is moving coins to sell them. The question that matters is how much selling the market can absorb in a day, not how much coin normally moves.

So I'd add a second rule: **a per-block cap on the total value leaving restricted outputs.** Consensus would check that, within a block, the sum of value moved from exposed-key outputs to unrestricted destinations doesn't exceed a fixed amount C. It's a block-local check like the weight limit, and nodes don't have to track anything across blocks for it.

For illustration, against the roughly 2 million BTC in outputs older than ten years:

| Cap per block | Max outflow per day | Time to drain ~2.02M BTC |
|---|---|---|
| 100 BTC | 14,400 BTC | about 140 days |
| 10 BTC | 1,440 BTC | about 3.8 years |

However many keys get broken and however many outputs move at once, the total outflow now has a ceiling. That's the property I actually care about: the market isn't dumped on by large-scale thieves.

The per-output percentage can stay, so that a single large output can't take a whole block's quota in one spend. And since the aggregate cap now bounds everything, the floor only needs to be big enough to clear dust.

**The trade-off.** Block space under the cap gets allocated by fee. A thief holding many coins can bid high for it, and a legitimate owner who shows up late pays more to get in. I think that's acceptable. Anyone who hasn't moved after a multi-year runway is, by then, mostly the lost-key and heirs-found-the-seed case. The cost protects the market as a whole, and the chain stays neutral: the same rule applies to everyone, and miners include whatever pays.

The specific C is a parameter for the community to choose. The principle is to bound the aggregate rather than just each output.

-------------------------

jonathanbulkeley | 2026-12-29 05:37:48 UTC | #13

First, "exposed" has to be judged per key, not per output. The same key can sit behind P2PKH, P2WPKH and wrapped outputs, compressed or uncompressed, and once its point has appeared anywhere, H_tag(pubkey ‖ tx) is computable for all of them, and their value should count against C. At block 981,699, outputs that look hash-only but whose key is exposed through another format hold about 223k BTC (P2PKH 162k, P2WPKH 53k, P2WSH 7.5k).

Second, under a binding cap, block space goes to the highest bidder, and a thief's coins cost him nothing. The exposed supply is not mostly lost coins either. Of the 5.46M BTC, 3.60M is exposed by a past spend (active and reused addresses), and only 1.86M by output type, 1.69M of it early P2PK. Exempting from C any spend that carries pre-trigger ownership evidence (a pre-signed rescue or a registered commitment, as in ES8's E1 and E2) would keep the cap on thieves without making late owners bid against them.

-------------------------

overdoingism | 2026-12-29 06:48:42 UTC | #14

@jonathanbulkeley Thanks, both points are useful.

**1. Exposure per key, not per output.** Agreed. What I meant by "exposed" is that the key has appeared on chain in any form, and your 223k BTC figure shows why the definition has to be per key. So: once a key's point has appeared anywhere (P2PK, P2PKH, P2WPKH, wrapped, compressed or uncompressed), every output locked to that key falls under the rate limit and the aggregate cap. The commit–reveal path is only for keys that have never appeared in any form, since for an exposed key anyone can compute H_tag(pubkey ‖ tx). It also means that when a never-exposed key is revealed through commit–reveal, the holder should move all of that key's outputs in the same transaction, because any output left behind becomes exposed at that moment.

This needs an exposed-key index. It can be computed deterministically from the chain: take every public key that has appeared, derive each script form it can lock, and match against the UTXO set. A snapshot at the trigger height plus incremental updates would do, and block explorers already keep this kind of index. Pruned nodes would have to maintain it too, which is a real but bounded cost. Keys leaked off-chain (signed messages, xpubs handed to wallet services) can't be seen by consensus and would have to count as never-exposed, with that risk on the holder.

**2. Exempting spends with pre-trigger evidence.** I agree with the direction, with one restriction: only evidence signed by the key before the trigger should count, such as a pre-signed rescue. For an exposed key, a bare hash commitment proves nothing. Anyone can compute it from the public key, so a thief could register commitments for Satoshi's coins today and claim the exemption after the trigger. A signature made before the trigger can't be forged without the attack it guards against, as long as the trigger fires before a capable machine exists. That's one more reason to set the trigger early.

**3. On the fee auction.** I'm honestly not too worried about thieves outbidding others. If they spend a large share of what they take on fees, that value goes to miners as security budget instead of onto the market. I'd go further and make it explicit in consensus: count every input spending an exposed-key output at, say, 10× its normal weight. A thief paying 1,000 sats then competes like someone else paying 100. This doesn't rely on miner policy, it works like the witness discount in reverse, and it makes every stolen coin moved more expensive. Spends carrying pre-trigger signed evidence would be exempt from both the multiplier and the cap.

The multiplier is a parameter like C. The principle is that moving coins from an exposed key should cost more, and the extra cost should go to miners.

-------------------------

jonathanbulkeley | 2026-12-29 08:09:16 UTC | #15

This tightens it a lot, and the same-transaction sweep is a good catch.

Two notes on some of the specifics. Most of the exposed-key index can't be rebuilt from the UTXO set, because the 3.60M BTC exposed by past spends became exposed through inputs that are already spent. Pruned nodes would need a snapshot committed in consensus. Since a signature carries no timestamp, pre-trigger evidence has to be anchored on chain before the trigger, as ES8's E1 class requires, or a later key-breaker can backdate a "pre-signed" rescue.

On the multiplier, a thief and a late owner both pay the same 10×, so it doesn't change who wins, and a miner who is the attacker gets his fees back. The cap is what carries the protection.

Applying the cap to the aggregate across all exposed keys, building on the per-block limits in Hourglass and PWLR, is a genuinely useful idea. I will look at a per-block cap on escrow settlements for ES8 as an open design question, with credit to you and this thread.

For your proposal, a precise spec with explicit tests would be the natural next step: someone filling C with their own coins, a miner who is the attacker, a reorg across the trigger, and the index snapshot. When a second, independent implementation was written from the ES8 spec, differential testing between the two found an ambiguity that neither would have caught alone.

-------------------------

cykros | 2026-12-29 14:45:03 UTC | #16

This does not even make sense. When you move a utxo, you move the whole utxo. You can't limit it to 0.1 BTC -- spending 0.1 BTC from a 50 BTC utxo means you create a change output of 49.9 BTC, as the whole 50 coins move.

Rate limiting in general isn't something I'd ever get behind, but at the very least previous discussions of it have revolved around either transaction count per block or even number of outputs per block, which are the only realistic units that can be used.

-------------------------

overdoingism | 2026-12-29 14:56:13 UTC | #17

Of course the whole UTXO moves. The change just has to go back to the same restricted script (see #11).

-------------------------

