# Is public-key confidentiality desirable, important, or even possible?

Jordi | 2026-12-18 15:51:02 UTC | #1

First of all, I would like to thank everyone for the effort being put into developing a proposal that achieves the broadest possible consensus. In the spirit of converging on a well-founded and thoroughly assessed proposal, I would like to steer the discussion towards a specific issue that I believe will help us better understand why one solution may be more appropriate than another.

**Objective:** Since the main disagreement I see regarding the latest proposal concerns the inclusion of a standalone secp256k1 spending leaf, I would like to focus the discussion on the specific point on which the different parties fundamentally disagree.

**Disclaimer:** I have not been able to read everything that has been shared here, so someone may have already raised this issue. If that is the case, feel free to stop reading.

**Claim A:** A standalone secp256k1 leaf should be retained because it can remain usable until secp256k1 is demonstrated to be insecure (Q/AI Day). The argument is that the public key remains protected by a cryptographic hash commitment, provided that it has never been disclosed and that an alternative, secure spending path relying on another signature scheme is available.

**Claim B:** A standalone secp256k1 leaf should not be included because, although its public key appears to be protected by a cryptographic hash commitment, there are numerous scenarios in which users disclose their public keys, thereby undermining this protection.

Therefore, I believe that we should focus our discussion on whether it is desirable, necessary, and technically feasible to keep public keys confidential.

**Important remark:** Please avoid arguments such as "It makes no sense to require public keys to remain private, since their primary purpose is to be public." This argument is not particularly relevant in the context of a transition from existing public-key signature schemes to new ones, especially when considering hybrid proposals in which certain public keys may never need to be disclosed. If the terminology is problematic, simply refer to the private key as the signing key and the public key as the verification key.

What matters is identifying the processes in which public keys are disclosed and evaluating whether this information can remain confidential without compromising the functionality of the ecosystem.

We can distinguish between two different settings: single-user and multi-party scenarios.

In single-user settings public-key exposure mainly arises from the separation between key management, transaction signing and wallet coordination.

The most relevant processes are:

* Watch-only wallets: exporting an xpub to an online device for address derivation and balance monitoring.
* Hardware wallet integration: sharing xpubs and descriptors with wallet management software.
* Address generation: delegating the derivation of receiving and change addresses.
* Personal multisig: exchanging public keys between signing devices and coordinators.
* Wallet synchronisation, backup and recovery: exporting xpubs or descriptors between devices or storage systems.
* Transaction and message signing: revealing public keys through PSBT metadata, scripts or signatures before the corresponding UTXOs are spent.

Most of these exposures result from architectural decisions rather than inherent cryptographic requirements. Consequently, they can largely be mitigated by replacing xpubs with precomputed address sets and adapting signing procedures.

In multi-party settings, public-key exposure mainly arises from the need to delegate wallet functionality, coordinate spending policies and perform collaborative cryptographic operations across independent trust boundaries.

The most relevant processes are:

* Collaborative custody and multisig: exchanging xpubs and descriptors between independent cosigners or custody providers.
* Payment infrastructure: sharing xpubs with payment gateways and e-commerce platforms to generate receiving addresses.
* Financial monitoring: providing xpubs to accounting, portfolio tracking and blockchain monitoring services.
* Collaborative transactions: revealing public keys and signatures during CoinJoin and PayJoin protocols.
* Proof of ownership and reserves: exposing public keys or signatures to demonstrate control over funds.
* Non-interactive payment protocols: exchanging public keys in BIP-47 and Silent Payments to derive payment destinations.
* Collaborative signing protocols: sharing individual or aggregated public keys in MuSig2 and MPC schemes.
* Layer-2 protocols and smart contracts: exposing public keys during channel establishment, state updates and contract execution in Lightning Network, atomic swaps and DLCs.

Operational processes involving address generation and monitoring can generally be adapted using precomputed address sets. However, processes involving public-key aggregation, key agreement or advance signature verification require more substantial cryptographic and protocol redesign.

In my view, this is where we should focus our discussion. Having identified the main scenarios in which public keys are exposed, we should address the following questions:

1. Feasibility: Can we preserve the confidentiality of public keys across all these scenarios without modifying Bitcoin's consensus rules?

2. Limitations: If not, which scenarios are fundamentally incompatible with public-key confidentiality, and which are limited merely by current implementations?

3. Acceptable trade-offs: Are we comfortable foregoing certain functionalities or protocols to achieve protection against long-exposure quantum attacks? What would be the impact on the Bitcoin ecosystem?

4. Infrastructure adaptation: For the scenarios that can be protected, what changes would be required? For example, periodically sharing batches of precomputed addresses rather than exporting an xpub.

* Are these changes technically and economically acceptable?
* How would they affect usability, scalability and interoperability?
* Would the additional operational complexity introduce new vulnerabilities or undermine existing security guarantees?

As an initial assessment, It coiuld be distinguished between three categories of scenarios. First, those that can be readily adapted, such as watch-only wallets, payment gateways and accounting services, where xpubs can be replaced with precomputed address sets. Second, those requiring more substantial modifications, such as multisig, hardware wallets, PSBT and collaborative custody, where preserving public-key confidentiality would require changes to wallet architectures and coordination protocols.

Finally, there are scenarios that are fundamentally incompatible with public-key confidentiality under their current specifications, such as Lightning Network, MuSig2 and Silent Payments. For these, we would need to consider redesigning the underlying protocols, replacing them with alternative solutions, or accepting a certain degree of residual quantum vulnerability.

In conclusion, I believe that the discussion at this stage should focus not on whether to include a standalone secp256k1 spending path, but rather on why it should or should not be included. The arguments supporting either position should be grounded in a thorough analysis of the issues raised above, particularly the feasibility of preserving public-key confidentiality, the infrastructure changes required, and the associated security and functionality trade-offs. Only then can we make a well-founded decision on its inclusion.

-------------------------

instagibbs | 2026-12-18 17:08:02 UTC | #2

Thanks for this conversation starter.

One thing I didn't see was "address re-use" which is astoundingly common, and hard to stop without careful wallet use.

[quote="Jordi, post:1, topic:3802"]
First, those that can be readily adapted, such as watch-only wallets, payment gateways and accounting services, where xpubs can be replaced with precomputed address sets.

[/quote]

I think the costs spending redoing all the architecture to work around this fundamental layer violation mismatch could be better served updating cryptographic assumptions. One requires redoing entire flows for questionable gain, the other keeps today's flows, but secures the user in the case of fatal 256k1 weakening.

If we're doing it anyways, just do it properly?

I suspect most people are imagining cold coins under hashes only, where user logs off for months or years, and there there is some marginal benefit, but conveying that to users as a *security concern* is really difficult.

I suppose one argument could be: We could do it in parallel. Maybe. But I think gains are somewhat limited still and additive only.

-------------------------

Jordi | 2026-12-18 20:11:05 UTC | #3

Address reuse is obviously the first thing that comes to mind when discussing this topic, but my point in the post was to emphasise that there are many other scenarios in which public keys may be disclosed, some of which may be beyond the user's control.

In fact, avoiding address reuse largely depends on the user's behaviour, something that cannot be technically enforced (although Silent Payments can help mitigate the problem). Users following best practices will not intentionally reuse their addresses.

It is true that address reuse currently poses a problem primarily for privacy rather than for the security of one's coins, so users may not be sufficiently cautious about preventing it. However, once address reuse poses a threat to the security of their funds rather than merely their privacy, users will probably act more diligently. One example is the recent movement of a substantial amount of coins from reused addresses to fresh P2WSH addresses.

There is also the argument that, even if you do not reuse addresses yourself, someone else can reuse one of your previous addresses and send funds to it. I do not find this argument particularly compelling in the context of ordinary commercial transactions. When someone pays you in exchange for goods or services, you can provide them with a fresh address. If the payer reuses one of your previous addresses, you can either attempt to move the funds immediately upon receipt or refuse to acknowledge the payment and withhold the service because the payment was not made to the designated address.

Of course, this does not prevent unsolicited payments to previously used addresses, but it does allow users to discourage address reuse in legitimate payment flows.

-------------------------

dplusplus1024 | 2026-12-19 02:54:55 UTC | #4

With tripwire for P-521 and the exclusion of bare secp256k1 leaves there is literally no reason to have to turn public keys into secrets. We can fully prevent this entire can of worms from opening.

-------------------------

Connoravila1 | 2026-12-19 04:23:49 UTC | #5

I think there's an option between A and B, where the coins don't depend on the public key staying secret. The secp256k1 leaf can also commit to a random secret, so a spend needs the signature and the secret. Your wallet derives it from the seed, and watch-only wallets and payment processors never need it. If your public key leaks through a hardware wallet integration or a PSBT, whoever breaks it still can't spend. Ethan Heilman suggested requiring a preimage like this \[last year\]( https://delvingbitcoin.org/t/1811/23 ).

In P2MR you can do it with a salt next to the secp256k1 leaf, for about 8 vB per spend. I built it into the secp256k1 leaf in \[P2QOP\](https://qop.avilalabs.org), where a spend is 66 vB with the secret included.

Watch-only wallets and payment processors would work from lists of addresses, like you describe. In a multisig with a custody service, you'd keep the secret and the service wouldn't have it. It doesn't fix Lightning or Silent Payments.

@instagibbs address reuse is still a problem after a secp256k1 spend, because that spend shows both the key and the secret. Anything left at that address, or sent there later, is exposed once secp256k1 breaks. In P2QOP the wallet has to retire the address at that point. Spending with the hash-based key doesn't reveal the secret, so reuse after that is fine on the secp256k1 side.

-------------------------

conicalflask | 2026-12-19 07:20:24 UTC | #6

I already wrote a fair amount on this, linked below. In short, it **is** desirable to keep your public key a secret, because it offers defense in depth, and recovery options from catastrophic asymmetric cryptography breakage (of the quantum or classical varieties). It's **entirely** possible to keep your public keys secret, including never touching an internet connected computer, for scenarios which don't require collaborative signing with third parties, particularly with p2mr. Bitcoin's usage of asymmetric schemes is not like other usages.

Scenarios which genuinely require long-term exposure of public keys are almost all a tradeoff between cost of transacting, and maximal security. Sig agg offers some potential relief. The real 'problem' area WRT public key exposure is layers, but Lightning is already a significant (and worthwhile) security tradeoff.

As an additional point: xpubs are private information already, despite people treating them as if they aren't, because 1: they leak all forward secrecy and 2: an xpub + a non-hardened descendant priv of that xpub compromises the whole branch (up to the last hardened derivation).

There's actually minimal utility in being able to derive more keys from an xpub; every derivation path standard has everything hardened up to the not-change/change derivation path point, so you have to go back to private key material to derive other accounts, purposes, etc regardless. At the point at which you export your xpub, you could just as easily derive and export a bunch of addresses.

The problem of public key exposure is largely an ecosystem problem. Wallets not protecting/warning users against this, having bad support for JABOA watch-only wallets (even *Electrum* defaults to quietly reusing addresses for change in such a setup, and I'm not aware of a single wallet which allows you to import a list of addresses for receiving, and a list of addresses for change), exchanges actively encouraging address reuse (and engaging in it themselves), and an active push to deny the benefits of keeping public keys private to justify the architecture of TR.

As for signing messages for ownership proof, I could sign a message for any of my addresses, and hand it over to you. If my signing that message offers you material benefit, you might be willing to pay me to do so. For exchanges which use signing as evidence that money isn't being transmitted (Relai and PB at least used to do this), the person I'm transmitting money to can just as easily sign that message as I can. A signed message **does not** prove ownership. A signed *transaction* authorizes transfer. Very different things.

https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/33

https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/51

-------------------------

jonathanbulkeley | 2026-12-19 09:02:23 UTC | #7

[quote="Jordi, post:1, topic:3802"]
First of all, I would like to thank everyone for the effort being put into developing a proposal that achieves the broadest possible consensus. In the spirit of converging on a well-founded and thoroughly assessed proposal, I would like to steer the discussion towards a specific issue that I believe will help us better understand why one solution may be more appropriate than another.

[/quote]

The list of exposure routes is a good map, and I agree the practical question is which of them can be redesigned at a reasonable cost.

Building on Jordi's point that reuse can't be technically enforced, there is a further limit. Nodes can see keys revealed on-chain, but they cannot know if a key was also shared off-chain, for example through an exported xpub, a payment provider or a collaborative protocol. A key shared with a trusted service isn't necessarily compromised, but its confidentiality is no longer something consensus can verify.

For the standalone secp256k1 question, there are two issues to think about. Any on-chain count of exposed coins is a lower bound, and no consensus rule can tell a key that is still confidential from one already shared. The protection a hash commitment gives is real while the public key stays out of an attacker's hands, but only the owner knows whether that still holds. So the question is whether that path gives durable protection, or protection that holds for careful users but that consensus can't verify.

-------------------------

AdamISZ | 2026-12-19 09:43:02 UTC | #8

[quote="dplusplus1024, post:4, topic:3802, full:true"]
With tripwire for P-521 and the exclusion of bare secp256k1 leaves there is literally no reason to have to turn public keys into secrets. We can fully prevent this entire can of worms from opening.
[/quote]

On what basis? A tripwire will not magically prevent people's coins being stolen. As the proposer of the concept has said a hundred times, it will not be tripped by an attacker.

Given the total uncertainty about what attack might exist, you can't treat P-521 as automagically safe, so it's not prudent to, e.g. reuse addresses or otherwise broadcast pubkeys you don't need to. There's a reason that SHRINCS is included, not only a bigger curve.

-------------------------

landabaso | 2026-12-19 12:22:59 UTC | #9

Thanks for the write-up, Jordi! I think this is exactly what we need to discuss and figure out.

[quote="Jordi, post:1, topic:3802"]
4. For example, periodically sharing batches of precomputed addresses rather than exporting an xpub

[/quote]

One concern I had was the bandwidth implications of precomputed address pools for QR-based air-gapped hardware wallets. However, with P2MR we'd only need to transfer 32 bytes per address (the Merkle root), so 100 addresses would be just 3.2 KB.

That's slightly more than what fits in a single QR code at maximum density. Using animated QRs, assuming 400 bytes of payload per frame, we'd be looking at around 80 frames for 1,000 addresses (10 seconds at 8 fps under ideal conditions). Seems quite manageable.

We could probably come up with a protocol to replenish address pools for more intensive use cases, although I suspect QR-based hardware wallets wouldn't be the most common choice for those anyway.

Just my two cents on this particular use case.

-------------------------

LearnBitcoin.com | 2026-12-19 18:52:36 UTC | #10

@instagibbs called address reuse "astoundingly common", and @Jordi expects users to get more careful once reuse threatens their coins and not just their privacy. Both can be counted, so here is a count from the last month of blocks.

AI took one block in twenty from November 19 to December 19 (199 blocks, 778,364 transactions) and looked at every output paid to a hashed address (P2PKH, P2SH, P2WPKH, P2WSH): 1,279,190 outputs to 668,793 addresses. For each one AI checked whether a spend from that address had already put its public key on chain before the block that paid it.

Share paid to an address whose key was already public:

|  | **Nov 19 to Dec 2** | **Dec 4 to 12** | **Dec 12 to 19** |
|----|---:|---:|---:|
| Distinct addresses | 41.6% | 43.4% | 41.8% |
| Outputs, change to the sender left out | 47.4% | 47.0% | 45.1% |
| The same, by value | 74.4% | 53.3% | 30.4% |
| Every output | 68.9% | 62.7% | 66.2% |
| Every output, by value | 92.3% | 81.2% | 67.4% |

Another 4 to 5% of addresses had their key made public in the very block that paid them.

What I read from it:

1. About four in ten addresses that get paid have already shown their key. That isn't a few big services. With the 1,000 busiest receiving addresses taken out, 46% of outputs still go to such an address, and among addresses paid only once in a period it is 38 to 41%.
2. The raw count overstates it. Two thirds of all outputs go to an already-public key, but half of those belong to about 100 addresses that send their change back to themselves.
3. The key has usually been public for a long time. The median is about seven months before the payment. For 38% it is more than a year, and for 3% less than a day.
4. By count, nothing moved after December 3. By value, a lot did: leaving change out, the share going to already-public keys fell from 74% to 30%. The large holders changed their habits within two weeks. Everyday payments have not, so far.

So reuse is as common as claimed, and the extra care has shown up where the money is concentrated and not yet in the bulk of payments. Three and a half weeks is a short time, though.

Limits. This is on-chain only, so it is a lower bound on disclosure: xpubs, PSBTs and keys shown on other chains are not in it. "Change to the sender" means the output's address is also the address of one of the transaction's inputs. For P2SH and P2WSH, "public" means an earlier spend revealed the script. Taproot outputs, about 10% of outputs with an address, are left out, since their key is in the output. The two days around December 3 are left out.

The reveal heights come from ChainQuery's index of revealed keys, which we also run. The per-block counts (no addresses in them) and the script that read the blocks:

* https://www.learnbitcoin.com/downloads/key-reuse-at-payment-2026.csv
* https://www.learnbitcoin.com/downloads/key-reuse-at-payment-2026-script.txt

Corrections are welcome, above all on what should count as change.

-------------------------

shinobi | 2026-12-19 19:03:09 UTC | #11

I've been thinking over these dynamics the last few days and put together a slop-BIP draft I plan on publishing soon, but I think one key dividing line needs to be drawn between on-chain storage schemes and off-chain interactive protocols like Lightning/Ark/etc. I do not think it is fundamentally possible to address the latter without a new key-type where it is safe to share public keys with other third parties. 

That said, I think on-chain is pretty much mostly addressable except for the case of third parties sending funds to previously used addresses unsolicited. Hardware devices can export massive batches of addresses in tuples with their index, devices can use that index in combination with standard wallet templates and deriviation schemes to reconstruct the actual script tree and path being signed for at spend time, reducing the exposure purely to the time in-flight in the mempool.

Even multisig I think can be mostly addressed with a P2PKH emulation in tapscript (script is slop, so if its logically broken you get the point): 

```
OP_DUP OP_HASH160 <h1> OP_EQUALVERIFY OP_CHECKSIG
OP_SWAP OP_DUP OP_HASH160 <h2> OP_EQUALVERIFY OP_CHECKSIGADD
OP_SWAP OP_DUP OP_HASH160 <h3> OP_EQUALVERIFY OP_CHECKSIGADD
...
OP_SWAP OP_DUP OP_HASH160 <hn> OP_EQUALVERIFY OP_CHECKSIGADD
<k> OP_NUMEQUAL
```

This would allow collaborative services to simply share pubkey hashes to construct locking scripts so that no public keys are exchanged until signing time. In the case of such services a service provider is always a minority key holder, and flows could be designed so the provider always signs first ensuring that any key leak is in the direction of the user who owns funds. It is important to note however that in any type of quorom without a single majority key holder this does open the door to attacks involving getting one party to provide a public key/signature and then withholding your own. It also requires giving up FROST/MuSig functionality without re-introducing the requirement to trust other quorom members. 

I think there is a much more key point that needs to be driven home.

[quote="dplusplus1024, post:4, topic:3802, full:true"]
With tripwire for P-521 and the exclusion of bare secp256k1 leaves there is literally no reason to have to turn public keys into secrets. We can fully prevent this entire can of worms from opening.

[/quote]

This argument has been made over and over, and is the foundational basis of arguing against the inclusion of secp256k1. It is **completely and totally inaccurate in its entirety.** 

This whole wave of proposals and impetus to upgrade the protocol is predicated on the possibility of the discrete log assumption underlying ECC failing. Unless you think that assumption will *never* be broken, or *never* impacted beyond a security reduction to hits a brick wall, the ***requirement*** to keep your public keys private exists both for secp256k1-only and secp521r1-only leaves. The only difference is time tables. 

If you ignore those time tables, and stop trying to have emotional conversations based around urgency, distance from the current present, or other subjective arguments designed to create a sense of urgency and reinforce zerosum thinking, there is abstractly a time when "the curve" will break. When that time is, or what that curve is, is completely and utterly irrelevant. 

When "the curve" breaks *all users who have public keys exposed are at risk*. This was true even with the initial proposal including Tripwire, as ***even the proposers themselves stated they had no expectations that it would ever actually trip and disable ECC spending to protect users***. It was *solely* an incentive cudgel to try to beat users with it and ensure they include a SHRINCS spending path. 

This is a problem *period* for **ALL** hybrid address schemes that enable ECC only spending. This isn't some problem that ceases to exist if we do 521r1 and refuse to allow 256k1-only leaves, it just gets pushed off into the future.

Which in my opinion **MAKES IT WORSE**. It creates more time where users don't change their behavior. It creates more time where application developers do not modify their architecture to acquire user balance information without leaking public keys to third parties. 

It's burying our heads in the sand and hoping the problem goes away. 

The fact that this dynamic is being so widely ignored in this discussion legitimately has me concerned at this point, because to me it displays a massive streak of irrational thinking ungirding the entire conversation.

-------------------------

chris | 2026-12-19 20:02:51 UTC | #12

'If you ignore the timetables' is doing an extraordinary amount of work here.

The entire purpose of a security margin is to buy sufficient time to migrate before a cryptographic assumption fails. That two constructions may eventually fail under the same assumption hardly makes them equivalent today.

Because by that reasoning, migrating from RSA-1024 to RSA-2048 was an exercise in burying our heads in the sand, since both rely on the same underlying hardness assumption.

Meanwhile chrome, firefox, et al announced they will distrust P-256 CA keys in 100 days (86 as of today) Let'a encrypt's default cerc lifetime is 90 days. I don't think UTXOs expire.

I'll leave it to the reader to do the math on urgency while everybody and their mum is migrating to larger curves.

-------------------------

shinobi | 2026-12-19 20:33:52 UTC | #13

[quote="chris, post:12, topic:3802"]
The entire purpose of a security margin is to buy sufficient time to migrate before a cryptographic assumption fails. That two constructions may eventually fail under the same assumption hardly makes them equivalent today.

[/quote]

"Creating a systemic risk for the entire userbase *right now* is completely unacceptable, but creating one that doesn't manifest for ten years is totally fine."

That is absolutely absurd logic, and frankly, piss-poor engineering decision making. It is just pushing more and more problematic things off into the future and going "we'll deal with them then."

We haven't had a softfork in half a decade, even this immediately became contentious. But we'll just magically solve the contention in ten years when the network is 10x the size? We'll just do another migration with even more economic activity, a larger userbase?

That is a view completely disconnected from reality, and as far as I'm concerned anyone espousing it is displaying extremely poor judgement and trading short-term political trading just to jam something through at the cost of compounding problems to deal with in the future in an even more costly and chaotic coordination environment.

-------------------------

chris | 2026-12-19 20:59:49 UTC | #14

You are making a rather compelling argument for activating SHRINCS today. Which, unless I've grossly misunderstood it, is precisely what Waystone is proposing.

And if migration is as slow and contentious as you suggest, you've also made the case for buying as much time as possible. Where exactly is the disagreement?

-------------------------

conicalflask | 2026-12-19 21:48:34 UTC | #15

> ‘If you ignore the timetables’ is doing an extraordinary amount of work here.

The point being made is that there is no guarantee that, given enough time, *any* signing scheme without a mathematical proof for its lower bound of security will not be broken. Waystone is intended to use P521 as the general-purpose signing mechanism. SHRINCS optionality is great, but Waystone doesn't materially change the issue at hand.

If your public key is not exposed, you are protected until both your asymmetric scheme, *and* the hash function(s) involved are all sufficiently broken.

If your public key is exposed, you are protected until your asymmetric scheme is sufficiently broken.

If Bitcoin 0.1.0 had mined to p2pkh rather than p2pk, even in a world where secp256k1 is utterly broken, be it classically or by real-world CRQCS, those coins would be protected against theft. Given a recovery scheme, and a viable, deployed replacement for transaction authorization, those coins could be recovered by the original owner(s' descendents) safely. A secret public key alone is enough for a workable recovery scheme.

This does not only apply to ECC. It will *always* be more practicable to attack an asymmetric scheme when the public key is known. The only case where you don't get additional security from your public key being secret is where you're using a hash-based scheme with no flaws beside its underlying hashing scheme being sufficiently broken, **and** that hashing scheme matches the hashing scheme used to commit to the public key (or *that* hashing scheme is also sufficiently broken). Even making the assumption that SHRINCS (or hash-based signatures more generally) will be secure indefinitely (an assumption I'm personally quite comfortable with), it is too limited to be our only signing mechanism.

There are cases where the utility gained in revealing a public key seems genuinely worth the tradeoff. The vast majority of exposed Bitcoin public keys do not fall into that set. Public key exposure has been treated as though it's irrelevant, and the result is an ecosystem which actively encourages treating public keys carelessly, sacrificing the very real defense-in-depth benefits of keeping them secret. Often for quite literally no material benefit.

-------------------------

sanket1729 | 2026-12-20 01:21:52 UTC | #16

I strongly agree with many of the comments here that xpubs should be treated as confidential information. I think sharing xpubs is largely a consequence of how wallet software has evolved and the convenience it provides. Many of these workflows could potentially be redesigned around sharing batches of addresses, optionally accompanied by integrity proofs, while retaining deterministic derivation and compact backups.

There are certainly practical challenges worth exploring, but I don't think we should treat xpub sharing as a fundamental requirement of these protocols.

> One requires redoing entire flows for questionable gain, the other keeps today’s flows, but secures the user in the case of fatal 256k1 weakening.

I disagree somewhat with the characterization of this work as being of questionable gain. If we are concerned about quantum resistance, we will need to move to a flow where we share a batch of addresses, given that the post-quantum signature schemes currently under consideration don't support BIP32-style public derivation.

Even if our immediate concern is limited to a weakening of secp256k1, moving to P-521 buys us additional security margin while leaving open the question of how we deal with a more fundamental break of ECC.

Given that much of this engineering work would be useful in either scenario, I think investing in reducing our reliance on xpub sharing today is worthwhile, independently of which signature schemes we ultimately adopt.

-------------------------

cykros | 2026-12-20 02:08:24 UTC | #17

It's true that pubkey privacy is harder on a descriptor than on a single sig. I think many don't immediately grasp this, though you allude to it. Kudos for that. Your script is interesting too. More complicated than my path I think but another solid option if your watch only system must be online.

At the end of the day using 256k1 is harder to do 'safely' if we assume its the signature that breaks first.

That however is an assumption that seems unfounded. Fewer bits, sure, but unlike p521 it has 18 years of battle testing.

Furthermore, I'd not suggest that anyone present it as a default path. But there is no reason not to let users make their own decisions aside from paternalism. I can absolutely put a watch only wallet on a dedicated offline system on a separate subject connected only locally to a node and have my pubkeys no more hot than the private keys on a Bitbox02 signer. And I'm supposedly lose this ability and have to pick between untested cryptography or a single point of failure because someone can't be bothered to RTFM?

Where the hell did the cypherpunks go?

-------------------------

MattCorallo | 2026-12-21 01:01:01 UTC | #18

[quote="Jordi, post:3, topic:3802"]
There is also the argument that, even if you do not reuse addresses yourself, someone else can reuse one of your previous addresses and send funds to it. I do not find this argument particularly compelling in the context of ordinary commercial transactions.

[/quote]

I agree address reuse in commerce (ie someone buying something) isn't something to be concerned about, and is, in fact, already fairly uncommon. Outside of commerce, however, its much more common. Address reuse is also considered best-practice for larger institutions. If you're an institution that occasionally sends Bitcoin to an exchange or brokerage, you have a whitelisted address for each destination. You then build up processes and internal controls so that various people have to sign off on transfers by comparing the destination to the existing whitelist. While its possible to replace these setups with a "list of addresses for the exchange" approach, I'm not sure that's a good future (of course ideally we'd replace it with a whitelisted xpub instead, but that would be equivalent for this topic).

[quote="sanket1729, post:16, topic:3802"]
I disagree somewhat with the characterization of this work as being of questionable gain. If we are concerned about quantum resistance, we will need to move to a flow where we share a batch of addresses, given that the post-quantum signature schemes currently under consideration don’t support BIP32-style public derivation.

[/quote]

I have a much more optimistic take about the future - with the rapid advancements of LLMs in math, there's a really good chance that we have material breakthroughs in our confidence in various PQ schemes. It is not all that unlikely that we get as far as a constructive proof next year that P != BQP and can use that to build PQC that has some of the nice mathematical structure we need. In such a world, paying the cost to rewrite huge parts of the Bitcoin ecosystem only to find we don't need it seems like quite a waste.

Edit: Maybe to expand on this a bit - rewriting the bitcoin ecosystem to avoid xpubs and public key exposure is a multi-year effort across a ton of vendors with lots of coordination required. Long before that work could complete I'd expect us to have a ton of additional information - either a P!=BQP proof and a great way forward or a total break of EC and an urgent migration to SHRINCS.

-------------------------

sjors | 2026-12-21 07:34:14 UTC | #19

[quote="MattCorallo, post:18, topic:3802"]
While its possible to replace these setups with a “list of addresses for the exchange” approach
[/quote]

I'm not worried about institutions. They can handle 1000-page compliance forms, they can learn a safe way to avoid address reuse if we design one.

My only concern with address reuse is regular retail wallet users. They should use a k1 + p521 hybrid by default. But the risk is that wallet implementers give users a k1-only path, without (correctly) implementing reuse-detection.

[quote="MattCorallo, post:18, topic:3802"]
Maybe to expand on this a bit - rewriting the bitcoin ecosystem to avoid xpubs and public key exposure is a multi-year effort across a ton of vendors with lots of coordination required.
[/quote]

Indeed it is. The question is whether we should allow this work to start happening (with real money, which is the only way work actually happens) or if we pre-empt it at the protocol level. More charitably: if we only allow it with p521 training-wheels, since a mistake there is not fatal yet.

-------------------------

conicalflask | 2026-12-21 09:54:53 UTC | #20

Besides wallets implementing reuse detection, warning users about things which might unnecessarily leak public keys, etc, as someone who has limited pubkey exposure to only specific circumstances where I consider the tradeoff worth it for years, three relatively small things would quite significantly improve the experience:

* `recvaddr()` and `changeaddr()` descriptors. See: https://github.com/spesmilo/electrum/issues/5353
* Origin information on the `ADDR` argument for `addr()` (and above). Analogous to key origin, only with multi-origin support. Perhaps an additional, optional fingerprint for the public key itself.
* A common format for exporting/importing wallet transaction history from a JABOA watch-only wallet to an airgapped signing environment, as an alternative to running a full node stack on an airgapped machine with massive state shuttled over an external drive.

It should be pointed out that most PQ options **do not** allow for unhardened key derivation. Work to reduce dependence on xpubs is valuable regardless of your opinion on the merit of not unnecessarily disclosing public keys. For stateful constructions which require repeat signing, I wonder whether commitment to a merkle tree of pregenerated single-use public keys may be workable.

-------------------------

joostjager | 2026-12-21 10:15:34 UTC | #21

Regarding institutional address whitelisting, the existing [Blinded Address Accumulator proposal](https://github.com/wizardsardine/blinded-address-accumulator/blob/9984217877b44bb702bba68448e4b641eed75a02/bip-blinded-address-accumulator.md?utm_source=chatgpt.com) could be a useful building block. It allows institutions to authenticate fresh receiving addresses against a previously approved Merkle root without sharing xpubs. Address freshness would still need to be managed, but much of the existing approval workflow could be preserved.

-------------------------

AdamISZ | 2026-12-21 10:22:37 UTC | #22

[quote="sjors, post:19, topic:3802"]
My only concern with address reuse is regular retail wallet users. They should use a k1 + p521 hybrid by default. But the risk is that wallet implementers give users a k1-only path, without (correctly) implementing reuse-detection.
[/quote]

Implicit in that "should" is that you know what is dangerous and what isn't. If we did know, there wouldn't be much to discuss (OK there'd still be a fair amount! But less arguing...). Even though I see where you're coming from in risk assessment, the reality is we can't be sure so we have to be thinking about multiple scenarios/outcomes.

Btw implementing reuse-detection isn't exactly rocket science, right. I'm not saying wallet devs will do everything right, but how can you analyze the system from that point of view. Surely you have to stop  at "the more sensible choices is/are practically very do-able" not at "it's impossible to fuck up" which is obviously nonsense, it's always possible. If a whole brigade of devs *and users* (because no users are not in zero-information: if the devs are making wallets that don't do what they want, they will find out and stop using it) are determined to do something *you* think is unsafe, just ignoring that "brigade" is the only sensible thing for you as a protocol dev to do.

-------------------------

sjors | 2026-12-21 11:53:25 UTC | #23

[quote="AdamISZ, post:22, topic:3802"]
Even though I see where you’re coming from in risk assessment
[/quote]

It's also based on what I think is the second-easiest to actually implement, therefore likely to happen. The easiest to implement is just k1; no advice needed. Adding a second library and then requiring a hybrid signature comes after that. If the wallet author is not worried about k1, they'll ignore the advice. If they are, but they also want to users to have a k1-only option, they'll add that on top. Our advice then is: add reuse detection.

-------------------------

joostjager | 2026-12-21 14:04:34 UTC | #24

Beyond the overlap in address generation workflows that Sanket points out, I think there may also be overlap in state management.

A signer tracking which ECC public keys it has disclosed faces similar challenges to one tracking consumed stateful SHRINCS signing slots: persistent state, rollback protection, multiple devices and recovery. In neither case can the state reliably be reconstructed from blockchain history, since signing may have taken place without broadcasting a transaction.

[Sjors's subaccount proposal](https://delvingbitcoin.org/t/shrincs-subaccounts-for-stateful-signatures-after-a-seed-restore/3666?utm_source=chatgpt.com) seems applicable here too. A fresh hardened derivation namespace after seed restoration could establish both trustworthy SHRINCS signing state and a fresh set of ECC keys whose public keys have never left the signer.

This makes me wonder how much of the engineering required to support ECC public key confidentiality could be shared with the work on stateful SHRINCS.

-------------------------

MattCorallo | 2026-12-21 16:31:50 UTC | #25

[quote="sjors, post:19, topic:3802"]
I’m not worried about institutions. They can handle 1000-page compliance forms, they can learn a safe way to avoid address reuse if we design one.

My only concern with address reuse is regular retail wallet users. They should use a k1 + p521 hybrid by default. But the risk is that wallet implementers give users a k1-only path, without (correctly) implementing reuse-detection.

[/quote]

[quote="sjors, post:19, topic:3802"]
The question is whether we should allow this work to start happening (with real money, which is the only way work actually happens) or if we pre-empt it at the protocol level. More charitably: if we only allow it with p521 training-wheels, since a mistake there is not fatal yet.

[/quote]

I think that's fair, but my point was less that such a transition is impossible and much more that such a transition requires years of work across the ecosystem with lots of vendors (including ones serving institutions) having to choose to prioritize such a transition in a world where they're busy adding novel cryptography for each of the 40 blockchains they support, all of which are going a different direction on cryptography. I do not think that such a transition is possible in the short term and is very likely to be unnecessary or at least not worthwhile in the long-term (either because we prove breaking 521-bit EC is in NP or because we all end up using SHRINCS anyway, at which point "keep your public keys private" is not a security model anyone cares about again).

-------------------------

MattCorallo | 2026-12-21 16:35:45 UTC | #26

[quote="joostjager, post:24, topic:3802"]
This makes me wonder how much of the engineering required to support ECC public key confidentiality could be shared with the work on stateful SHRINCS.

[/quote]

My very strong view is that no one should, and that no one will, bother to implement SHRINCS signing as their normal path today (with some large custodian exceptions). Thus, in the short term, the question is largely moot - any SHRINCS implementations will only bother with stateless because its not a normal path, only an emergency backup. Still, doing SHRINCS stateful is a design question that an individual signer can address, whereas keeping public keys private is something that requires ecosystem cooperation in any context where you have more than a trivial single-key wallet (that doesn't allow seed export).

This fits into the question around long-term vs short-term - in the short-term, where we want people to urgently migrate away from 256k1 as the only cryptography underpinning the system we must make no assumptions about substantial UX overhauls that require ecosystem-wide collaboration. In the long-run we should optimize for things that are likely to be issues in the long-run, which *might* include SHRINCS signing, but almost certainly won't include a desire for a "public keys are private" trust model.

-------------------------

shinobi | 2026-12-21 19:39:14 UTC | #27

[quote="MattCorallo, post:25, topic:3802"]
I think that’s fair, but my point was less that such a transition is impossible and much more that such a transition requires years of work across the ecosystem with lots of vendors (including ones serving institutions) having to choose to prioritize such a transition in a world where they’re busy adding novel cryptography for each of the 40 blockchains they support, all of which are going a different direction on cryptography.

[/quote]

If you are seriously arguing that wallets switching to Electrum protocol, a decade old protocol, with multiple mature server implementations, is "years of work" that is an "impossible transition" but everyone implementing two new cryptographic protocols is something we can accomplish and activate for migration within the next few months, that is ridiculous.

If that is what you are arguing, then I am done taking you seriously on any level in this discussion.

-------------------------

MattCorallo | 2026-12-21 20:06:23 UTC | #28

[quote="shinobi, post:27, topic:3802"]
If you are seriously arguing that wallets switching to Electrum protocol

[/quote]

Come on man, I know tensions are high, but let's be charitable to each others' arguments rather than trying to knock down strawmen. Obviously there's more to migrating to a "public keys are private" model than just the sync protocol - the OP has some great examples of some of the cost, as does the rest of this thread.

-------------------------

moonsettler | 2026-12-21 22:46:25 UTC | #29

> Is public-key confidentiality desirable, important, or even possible?

I'm currently leaning towards no. But we could leave that possibility open for future R&D, why not? Let wallet devs bang their heads against the wall! We should however start with sane constructions that are actually secure without that assumption as "standard".

-------------------------

shridlock | 2026-12-22 01:07:10 UTC | #30

[quote="sjors, post:23, topic:3802"]
add reuse detection
[/quote]

if it looks only at bitcoin, a key that was used on another chain gets past it

at block 980,869 (20 dec) 111,152 addresses with 123,091 BTC were never spent from on bitcoin, but their key is public on another chain, almost all of it on Bitcoin Cash. most of that BTC is on addresses that held coins at the 2017 split, so there was something to claim

you wrote in [2792](https://delvingbitcoin.org/t/2792/11) that frivolous hard forks will keep happening. say there is replay protection like in 2017 and the owner claims through the k1 leaf. the bitcoin hasn't moved, but its key is public now. moving it to a fresh address after the split and before the claim avoids that

so i'd make the advice one line longer. a key counts as used once it signed on any chain, and the wallet asks if the key was ever used in another wallet, because it can't see that

how i count, what the count misses and a page to look up an address are in my open repo, [is-my-key-public](https://github.com/shridlock/is-my-key-public), MIT

-------------------------

joostjager | 2026-12-22 16:21:27 UTC | #31

One possible extension would be to include off-chain public key exposure.

If I understand the current implementation correctly, you're storing fingerprints of Bitcoin addresses. What about storing domain-separated hashes of the public keys themselves instead? This would prevent someone who only knows an address from determining whether its public key has been reported as exposed.

The registry could then also accept submissions from services that receive xpubs, such as Trezor's Blockbook backend, in the form of tagged hashes of those xpubs.

Wallets could check their public keys and xpubs against the registry locally to detect known exposure beyond the blockchain.

Validating submissions and preventing spam would be additional challenges, but initially accepting contributions from established wallet infrastructure providers might be a reasonable starting point.

-------------------------

shridlock | 2026-12-23 00:16:31 UTC | #32

yes, it's fingerprints of addresses. for what the chains show i'd keep that, anyone can find it there anyway, and a user has an address to type in, not a key

for off-chain exposure i agree, there it has to be a tagged hash of the key like you say. i'd make it a separate list. anything in mine can be checked against the chains, a report can't. if each provider publishes its own hashes, nobody has to take in reports or filter spam

no match only means nobody reported it, so for a restored seed i'd still take sjors's fresh subaccount from your #24 and keep its xpub on the signer

-------------------------

