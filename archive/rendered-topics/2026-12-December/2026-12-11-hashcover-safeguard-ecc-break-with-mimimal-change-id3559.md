# Hashcover: safeguard ECC break with mimimal change

jamesob | 2026-12-11 20:04:02 UTC | #1

Hashcover is a proposal that a few of us have been working on that prepares Bitcoin for the possibility of an ECC weakness in the least invasive way.  It is a subset of [an earlier proposal](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade).

Our view is that Bitcoin would be better served by a smaller, simpler proposal that
gives users more flexibility to manage a potential migration to new crypto systems.

A chief goal is to retain the existing security guarantees and functionality of Bitcoin in a new context where hash-based signature schemes can be used in an opt-in manner for **additive security**.

## Philosophy

1. The right approach is the most minimal change that solves for a possible ECC failure.
2. secp256k1 could still be very useful even under weakened security.
3. P2MR is a useful concept in its own right.
4. Other cryptographic schemes can be considered over time, and shouldn't be included
   into this "fix" without very clear rationale.
5. Making use of a hash-based signature scheme should not require users to adopt new
   assumptions or rules unrelated to the use of that new scheme.

## Details

Hashcover is a simple proposal that implements two changes in Bitcoin:

1. Pay-to-merkle-root (`P2MR`)
2. [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/9a04e765197b8699ba694a9e4be7e29d257aae34/SHRINCS.md) signature verification
   * The specific opcode format and execution semantics are TBD, but drafted in the linked BIP.

There will be no other major changes included in the proposal.

## Roadmap

* Develop initial implementation and any accompanying BIPs
  * BIPs: [`bitcoin-hashcover/bips`](https://github.com/bitcoin/bips/compare/master...bitcoin-hashcover:bips:p2mr-checkshrincs)
  * Implementation: [`bitcoin-hashcover/bitcoin`](https://github.com/bitcoin-hashcover/bitcoin/tree/p2mr-checkshrincs),
    [`rbitcoin`](https://github.com/rbitcoin-org/rbitcoin)
* Test comprehensively
* Wait for more information / community consensus

## What's wrong with the other proposal?

The authors believe that the first proposal to introduce SHRINCS spending suffers from a few shortcomings, even after [the restoration of secp256k1](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/6).

### The tripwire

The "tripwire" is a complex, novel design with unclear motivations.

Even if secp256k1 suffers a weakness and the tripwire is broken, it doesn't necessarily mean that secp is useless. On the contrary, the likely case is that even large amounts can still be kept under that scheme safely, as well as existing systems that rely on its use like MuSig2 or layer 2 constructs.

The witness size for SHRINCS is very large, making it expensive to use. If the tripwire falls, users will be forced into that regime in many cases unnecessarily. Scripting ability with hash-based signatures is also limited.

The tripwire's purpose is also unclear; authors indicate that it is actually just a motivational tool used to try to get wallet authors to build in SPHINCS spend paths, rather than actually be used. Yet it represents a concrete mechanism that could be abused to disable secp256k1 wholly for P2MR coins.

The authors believe that the tripwire approaches a controversial "freeze/burn coins" style debate that is ultimately separable from new functionality, and best left to other venues.

### P-521 ECC

The inclusion of P-521 ECC seems unnecessary at this time, and can be done separately if needed.

It may also not be the right ECC primitive to "upgrade" to. Thought should be put into [potentially generalizing](https://x.com/GrapheneOS/status/2130889592043929944) the Koblitz curve that we have now to a larger field size.

### Why not just stay on existing output types?

One response from advocates from the original proposal is "if you don't like the new proposal, why not just continue to use existing output types?"

There are real penalties in "staying behind," especially if a given user is concerned about the potential for weakened ECC, but doesn't agree with the original proposal's philosophy.

Staying on segwit v0 means staying on ECDSA, and losing all Taproot's benefits for Arks, security vaults, inheritance, and so on. ECDSA also has much weaker security proofs than Schnorr.

Staying on taproot while others move to the new output type splits the anonymity set in two, worsening privacy for everybody. It almost means being more exposed to steady-state ECC weaknesses, since the top-level key is not covered by a hash.

Bitcoin development discussion also has also historically favored only adding new script capabilities to the latest output types. It is possible that segwit v0 and v1 will be considered "legacy" after a proposal like this merges, which would force users onto highly constrained usage semantics if they want to benefit from future improvements.

### A simpler path

We believe that simply giving users a new SHRINCS verification opcode in the familiar Bitcoin script context has a number of benefits: it simplifies this change, wallet implementers retain optionality, and any number of existing scripting capabilities can make use of P2MR.

## Implementation philosophy

We will prepare an implementation of the proposal based upon the Bitcoin Core repository. We're interested in remaining a minimal, rebaseable code diff until -- and if -- the proposal is adopted more broadly.

## Get involved

If you are an engineer with strong PoW on (or near) a Bitcoin implementation, we'd love your help editing BIPs, testing implementations, and building infrastructure.  Get in touch.

* @jamesob 
* @reardencode 
* @jonatack 
* @rijndael 
* @portlandhodl 

hashcover.org

-------------------------

Danblitz | 2026-12-11 20:13:48 UTC | #2

[quote="jamesob, post:1, topic:3559"]
On the contrary, the likely case is that even large amounts can still be kept under that scheme safely,

[/quote]

What are you basing this, on economic cost? A competing crypto or corporation could break into secp256k1 just to take down btc or to appear in the news, or to test their systems, their AI, or just to challenge themselves, do you think ANT is doing math for their desire of advancing math, their are trading thier models, and publicity. Would be insane to keep secp256k1 once broken.

-------------------------

dr-orlovsky | 2026-12-11 20:44:20 UTC | #3

I do agree with simplicity approach to the upgrade. Also it may be modular.

1. Please consider switching from P2MR to P2ST which I posted few hrs ago here: https://delvingbitcoin.org/t/bip-draft-pay-to-script-tree-p2st-outputs-consensus-layer/3552 . It does things with lower algorithmic complexity.
2. Read BIP draft on CHECKSHRINCS. Not sure I am getting how multisgs work. Do I get it right they are using just same thresholding approach as OP_CHECKMULTISIG?

-------------------------

jamesob | 2026-12-11 20:48:54 UTC | #4

[quote="Danblitz, post:2, topic:3559"]
Would be insane to keep secp256k1 once broken.

[/quote]

What is "broken?" 

If a bad actor grinds for months and spends $50M to break a tripwire, but most users of secp256k1 are holding \~$10,000 in value and only experience a few hours of pubkey exposure, does that make secp256k1 "broken?" I would argue it's still very useful, and should be available. 

A "break" is almost certainly not going to be a binary event in terms of usefulness.

-------------------------

dr-orlovsky | 2026-12-11 20:52:53 UTC | #5

Few comments on CHECKSHRINCS design.

1. I do not see any sense adding this opcode to P2TR: it does not harden anything at all, since *if* ECC is broken, it would be spent via output_key spent path without even touching scripts.
2. You say that adding dedicated opcode for SHRINCS helps to combine them with a Secp256k1. For me it looks opposite: by re-using the same OP_CHECKSIG(VERIFY) and differentiating basing on the key size (32 bytes for Secp256k1 Shnorr and 48 for SHRINCS) at runtime you allow both: (a) to re-use the same wallet construction and descriptor for switching from ECC to SHRINCS or (b) using both at the same time, just supplying two different types of signature.

Overall while I like the idea, I find the current text of BIP-CHECKSHRINCS a bit obscure and unreadable. For instance, some terms appear in the spec out of nowhere, without clear definition and use, like "validation weight budget". This prevents from peer-reviewing the proposal, since the spec is incomplete and ambivalent.

-------------------------

Citrullin | 2026-12-12 00:56:59 UTC | #6

[quote="jamesob, post:4, topic:3559"]
If a bad actor grinds for months and spends $50M to break a tripwire, but most users of secp256k1 are holding \~$10,000 in value and only experience a few hours of pubkey exposure, does that make secp256k1 “broken?” I would argue it’s still very useful, and should be available.
[/quote]

That's really where all these other approaches outside of PQSB hit a wall tbh. 
Not, because it wouldn't be better to have a clean greenfield approach. 
I think we all agree it would be better to not expose users to this risk.
Yet, that necessary migration until EOY 2030 would be pure chaos.
The amount of users that have BTC stored in cold wallets.
They would all have to get mobilized, and even then, it's hard to say.
How many people just lost their access to the cold wallet? 
Meanwhile their keys are technically not exposed. . . yet.
Not to mention, NIST-Curves are a hard sell in this ecosystem any way, considering the Snowden leaks. 

On a personal note, if your goal is really minimal changes, PQSB needs help when it comes to guarding user funds properly. The whole ct timeline is already on it, while we leave users exposed to common edge cases we have seen in 2018 IOTA. Covering and proving that they won't happen in BTC too, is something we can actually get reasonably done until 2030. The core changes are, compared to any other approach here, very minimal. Since BIP-119 and BIP-348 have been around for a while, they also have more known variants. I would really like people to take a look at the clock, it's almost 2027. The deadline is closer than many think.

-------------------------

oren-z0 | 2026-12-11 21:40:46 UTC | #7

It feels like there are some ego clashes over how P2MR should be implemented in the future - with or without tripwire features.

But given the uncertainty surrounding the security of ECs and the novelty of SHRINCS, I see no reason to rush into a decision on P2MR. A simple opcode to verify SHRINCS signatures in P2WSH would be enough for Bitcoiners who want to protect their digital gold behind both secp256k1 **and** SHRINCS.

Sure, P2MR could improve privacy and reduce fees when spending conditions involve "OR" branches (e.g., m-of-n multisig or Lightning channels), but that's not the top priority right now.

Just add SHRINCS.

-------------------------

reardencode | 2026-12-11 22:31:22 UTC | #8

Adding the opcode to P2TR isn't so much a design goal as a simplification. By keeping script 0xc0 validation the same in both P2MR and P2TR we keep wallets, and nodes simpler.

-------------------------

Specter1 | 2026-12-11 22:46:47 UTC | #9

Thanks for putting this together. The point about the cost of staying on older outputs is fair, but I have a few concerns with the rest.

The first is secp256k1 as the everyday curve. The whole reason we're doing this is the doubt around secp256k1, and Hashcover itself says the goal is to stop relying on a single crypto system. But if it stays the cheapest option, with code wallets already have, that's what everyone will use. If the protocol allows it on its own, people will assume it's fine. And the longer nothing happens, the more funds pile up behind it. If the rumored attack on 256-bit curves turns out to be real, everyday spends have no margin left.

Then SHRINCS being optional. Yes, you can build hybrids with Hashcover, but nothing pushes anyone to. SHRINCS is heavy and it's real work for wallets, with state management and no xpub derivation. Taproot is a good example of how optional upgrades go: almost every wallet supports it, and it's still under 10% of spent inputs after five years. SHRINCS is basically insurance, nobody cares about it until they need it. And backup code that nobody uses is where bugs hide.

What worries me most is the day ECC breaks. secp256k1 leaves stay valid until a new soft fork is agreed on. In the meantime, every key that's already exposed (reused addresses, shared xpubs, multisig cosigners) can be stolen, and if your secp256k1 key is exposed, even moving through SHRINCS can be RBF through that leaf. Luke Childs said it well: cold wallets become hot wallets.

And since SHRINCS is optional, coins whose wallet never added a SHRINCS leaf just have no way out. I don't think that's really the user's choice. Most people never touch these settings, their wallet decides, and the fallout wouldn't stay individual. Then the soft fork gets debated in the middle of a crisis, with nobody knowing how many coins are at stake. We'd be back to the steal-or-freeze debate.

The original design avoids most of this. In a P-521 + secp256k1 leaf, P-521 covers a secp256k1 break, and secp256k1 covers a problem with P-521 or its new code. The tripwire covers everyone else: it only kicks in if something is actually broken, and since every wallet is pushed to include a SHRINCS backup, coins stay spendable, so cutting ECC is planned and isn't confiscation. It also gives wallets years to get SHRINCS and P-521 right, instead of rushing it at the last minute. That's the real difference: with Hashcover, a secp256k1 break is a disaster. With the original design, it's something the system already planned for.

Someone sets the default for most users either way. Without the tripwire it's each wallet, based on cost and simplicity. With it, the protocol sets a safe baseline. I'd rather that come from the people looking at the whole system.

So yes, Hashcover is simpler. But it keeps the dependency we're trying to get rid of, leaves the hard decisions for the worst possible moment, and lets risky options look as safe as the others to users who don't have the time or background to tell the difference.

Some will call this paternalism. Users can still choose, individually. The difference is that the default is safe, and riskier choices come with known conditions. When you drive, you're probably glad your brakes were designed and tested by the manufacturer, not left up to whoever sold you the car.

-------------------------

darioAnongba | 2026-12-11 22:50:13 UTC | #10

cACK.

This is a no-brainer because it is a strict, minimal subset of the initial proposal, containing only the two pieces that already have broad consensus and require zero speculation to justify: P2MR and SHRINCS.

Everything contentious in the original design (P-521 or another larger curve, Tripwire, etc.) is additive and can be debated and shipped in separate follow-up BIPs if and when actual facts come.

The only real trade-off with taking this minimal path first is that any user who later wants to adopt a future curve or output feature will need to make an additional on-chain migration transaction. Given how much faster and cleaner this can reach consensus today, that seems like a very reasonable trade-off.

-------------------------

pyth | 2026-12-12 00:24:31 UTC | #11

I'm very aligned with the general approach, I'm fine to have a hash  based signature sheme **if we take the time to do this correctly**. Count me in.

-------------------------

gmaxwell | 2026-12-12 04:58:00 UTC | #12

> The inclusion of P-521 ECC seems unnecessary at this time, and can be done separately if needed.

I'm unhappy with the initial proposal for a number of reasons:

1. a non-opt-in-tripwire\* is an unacceptable concession to tokenomics fulled freeze proposals which adds needless technical and political complexity

2. it must enable hybriding with k1 (to assuage reasonable fears (which I don't share) that k1 is secretly the strong one)

3. it must enable in a hidden branch k1 with a recourse to alternatives (to assure that users retain funds in freezerforks as well not losing small outputs to tx fees when attacks are not yet material-- if you have a $20 output, and migration congestion would result in a $20 fee your funds are just as gone as if a crypto break got them...)

...but the quoted point is absolutely not one of them and **I believe inclusion of a larger curve as an option is critical** and 521r is the obvious choice:

The smaller stateful shrincs will be relatively unsafe to use for some time because it requires HSM (/hardware wallet) support to not be a phenomenal footgun.  This means initially almost all shrincs usage will (and should) be the stateless kind. But the stateless kind are HUGE.

The effect of rapidly switching to stateless shrincs for ongoing transactions (e.g. exchange withdraws and other high volume activity) would be to deprive the network of capacity needed to migrate users to safe outputs.  521r is only twice the size of k1, or 3x if hybrided with it... Stateless shrincs is \~29 times larger than 521r (or 20 times larger than a 521r/256k1 hybrid).

Given existing public statements no meaningful commercial enterprise (or prudent person) would make transactions with security that depends on k1 unless they were of irrelevant value once it was possible to do otherwise-- it would be negligent.  If their only option is giant stateless shrincs then that's what they'll use.

This extra capacity by having 521r-available will be utterly essential for migration.  Completing migration 20 times slower is not a reasonable choice, and it can be easily avoided.  Even people that are wary of 521r because the NSA likes it too could combine it with k1 while still being a fraction of stateless much less stateful shrincs.  There is little point to making the proposal faster to deploy if the result is a much slower time-to-security for many users, and 521r is actually much easier to integrate in many applications because things like BIP32 derrivation just work for it.

\[\*\] opt-in tripwire designed for protecting users that have leaked their scripts is trivial: 521 is congruent to 1 mod 8, with a sign there is 6 bits remaining for flags, so a key could indicate if its owner wants it disabled e.g. by a nums DLOG. Or potentially a separate bit that says it's disabled if and only if there are no other non-ECC signatures authenticating (which would allow reduced security for thresholds but a strong 1 of N for the group). Similar could be done for a bip340 pubkey particularly if a sign flag byte is reintroduced.

```
Thought should be put into potentially generalizing the Koblitz curve that we have now to a larger field size
```

As one of the authors of libsecp256k1 I would strongly recommend against this.  The K1 curves are a very special degenerate kind of elliptic curve which has MUCH more algebraic structure. It ***provably*** reduces security against generic attack, and only gives a small fixed (20%-ish) performance improvement in return (which one could get by just choosing a slightly smaller curve, esp as sizes grow because of how the scaling works).  Other kinds of special case curves such as supersingular curves, and curves over extension fields have analogous "bonus" algebra and in all those cases it has resulted in catastrophic breaks-- it's a minor miracle that nothing similar has arose for K1 thus far.

Because k1-family is so different and weird it might turn out to be accidentally strong against some attack, but it's inherently weaker against generic attacks and I'd place a bigger bet on catastrophically weak. It would not be a conservative choice.  It would especially not be conservative to design a yet again new cryptosystem here since the curve is itself partially a hedge against the new schrincs construction. ... and it may be increasingly hard to design curves in the future in any case as serious cryptographers have largely abandoned that research in favor of schemes which are believed to be strong against conjectural quantum computers too. Certainly no one credible is going to be designing new curves while the recent advances are not yet disclosed and thoroughly digested.  And use of an existing widely deployed solution has benefits beyond security evaluation, there are implementations, and less risk of actually shooting yourself in the foot with an IPR problem.

If you're worried that someone is is trying to trick you to abandon a secure k1 in favor of something insecure, the obvious solution is to hybrid with k1 rather than cook up something new with who knows what security properties.

I have for some time refused to use this forum because the forum owner refused to do anything about posters working for patent trolls like nchain salting the forum with covertly patented proposals (e.g. by requiring a royalty free for bitcoin declaration to participate).  But unfortunately it looks like important discussions are happening here, so I don't see a better option:

**IMPORTANT NOTICE**: By responding to my message you hereby grant a nonexclusive, irrevocable (except as below), royalty-free, fully paid-up, worldwide patent license to make, have made, use, sell, offer for sale, and import implementations of Bitcoin (defined as any open and public system stemming from the Bitcoin genesis block) under any patent claims that you or your employer(s) have the authority to license and that are necessarily infringed by implementing any technique you have proposed on this forum, the Bitcoin development list, or in the Bitcoin Core repository. You may, at your option, terminate this license for any party that brings or threatens claims over any implementation of Bitcoin. You further certify that if you have actual knowledge of any patent encumbrance relevant to your proposals, you will disclose it, and agree that concealment of such an encumbrance as part of these standard-setting discussions constitutes serious misconduct.  If you do not wish to accept these terms you do not need to respond to this post.

-------------------------

Citrullin | 2026-12-12 01:23:28 UTC | #13

The whole discussion is really upsetting to see for someone who isn't even deep into BTC in the first place.
You would assume the OG crypto cypherpunk people to understand their responsibility here. The adults in the room when it comes to Cryptography, at least you would think so. Instead, a comparable noob like myself, has keep reminding people what is at play here. No reasonable discussions around how we can make sure users don't shoot themselves in the face, once PQ is actually here or they migrate their wallets. (Which is already legally binding in NA and EU by EOY 2030 any way. Yes, I'd like to remind everyone of it) Instead of discussions around how we harden PQSB, we get EULA notices in what looks like an email footer, and discussions around stronger NIST- or new esotheric-curves/crypto. You really couldn't make this up. About the whole stronger curve discussion. At best, you are talking about stalling a Quantum Computer to break the crypto, but the fact remains it's broken. If it's weeks instead of days, doesn't change the fact it's broken at that point. the testing matrix for all of these new approaches is pure madness and won't get done in 4 years. Let alone, the whole ecosystem of wallets, exchanges, apps etc. has to adopt it too. Once BTC has the bare minimum to be PQ, we can still discuss all these academic and technical dreams. Guess someone has to be party pooper here. Meanwhile ct celebrates the PQ BTC Block Explorerer. . .  Well, but what do I really know any way, right?

-------------------------

gmaxwell | 2026-12-12 01:48:19 UTC | #14

[quote="Citrullin, post:13, topic:3559"]
No reasonable discussions around how we can make sure users don’t shoot themselves in the face, once PQ is actually here or they migrate their wallets.

[/quote]

The original proposal has been criticized as byzantine mess of paternalistic bullshit specifically because they tried to engineer it so that incompetents couldn't screw themselves.  The end results has been to *delay* getting a secure option.  And the goal of making it so people can't screw themselves CAN NOT be achieved at the protocol level-- as the recent repeated breaks in HWW have shown (e.g. Ledger with bad randomness even though BIP340 directs randomness free signing, Ledgers with cellmodems in them, Coldcard with fake randomness).

Setting up anti-footgunning (to the extent that it can be done) happens at a different layer of the stack, -- it's not your fault for not knowing this, but this isn't really a forum targeted for random noobs and responses like yours push these discussions out of public view.  You're not entitled to anyone else's time or effort-- if you don't like what someone is doing you can do your own thing and absolutely no one here has a responsibility to you. They have a responsibility to themselves, but are usually happy to accept help if you're interested.

Re: The terms on my post: There is a material risk that in the rush to introduce new schemes someone slips in something patent encumbered. What good would the 'improved' security be if you need permission or a licensing fee to use it or face ruinous costs?  And in this case it's isn't conjectural since a paten-trolls has been posting "ideas" on this forum previously. The risk of damage comes from many avenues and it's prudent to take what mitigations we can.

It would be best if venues where standard setting discussion occurred adopted protective participation policies like proper SDOs do, but failing that I can only do what I can do.

-------------------------

dr-orlovsky | 2026-12-12 07:07:05 UTC | #15

Leaf version is unrelated to whether the opcode is present in P2TR. Leaf version is “namespeced” within segwit version. At the end of the day you do not need leaf version at all.

-------------------------

darioAnongba | 2026-12-12 10:26:38 UTC | #16

[quote="gmaxwell, post:14, topic:3559"]
The original proposal has been criticized as byzantine mess of paternalistic bullshit specifically because they tried to engineer it so that incompetents couldn’t screw themselves. The end results has been to *delay* getting a secure option. And the goal of making it so people can’t screw themselves CAN NOT be achieved at the protocol level

[/quote]

Exactly true. Thank you for saying this.

Wallet and lib devs are the target of the proposals, not directly users crafting transactions. The mistake was believing that users could be protected directly within the consensus rules instead of being protected by the wallet devs proper implementation of the BIPs, like it has always been.

-------------------------

AdamISZ | 2026-12-12 10:50:51 UTC | #17

[quote="gmaxwell, post:12, topic:3559"]
As one of the authors of libsecp256k1 I would strongly recommend against this. The K1 curves are a very special degenerate kind of elliptic curve which has MUCH more algebraic structure. It ***provably*** reduces security against generic attack, and only gives a small fixed (20%-ish) performance improvement in return (which one could get by just choosing a slightly smaller curve, esp as sizes grow because of how the scaling works). Other kinds of special case curves such as supersingular curves, and curves over extension fields have analogous “bonus” algebra and in all those cases it has resulted in catastrophic breaks-- it’s a minor miracle that nothing similar has arose for K1 thus far.
[/quote]

I'm curious about this: are you saying that there are other structural features or 'degeneracies' that are distinct from the single non-trivial endomorphism that has always been understood to shave a sqrt(6) factor off the security?. Is it about there being a small CM discriminant? Should we all have given DJB a bit more credit and paid attention to SafeCurves after all, then?

I think I agree at a high level with your general perspective. (on tripwires, i find it difficult to reason about but I *do* agree that, as you put it, 'tokenomics' should never be in the reasoning).

Thanks for contributing, btw!

-------------------------

moonsettler | 2026-12-12 11:04:15 UTC | #18

[quote="gmaxwell, post:14, topic:3559"]
There is a material risk that in the rush to introduce new schemes someone slips in something patent encumbered. What good would the ‘improved’ security be if you need permission or a licensing fee to use it or face ruinous costs? And in this case it’s isn’t conjectural since a paten-trolls has been posting “ideas” on this forum previously. The risk of damage comes from many avenues and it’s prudent to take what mitigations we can.
[/quote]

An other point for generic script (GSR or RVM) and maximum freedom to innovate in user space. Go ahead! Try to sue a bitcoin script!

-------------------------

reardencode | 2026-12-12 17:31:02 UTC | #19

Correct. BIP360 adopts BIP342 tapscript c0 and we adopt BIP360. Having one script version in both output types is a simplification for ecosystem developers including custodians, wallets, nodes, and script meta libraries like miniscript and descriptors.

-------------------------

zipadoodlez | 2026-12-12 15:56:26 UTC | #20

let wallet devs worry about that, and let holders worry  about what wallet they choose. thank you.

-------------------------

Specter1 | 2026-12-12 16:20:14 UTC | #21

> let wallet devs worry about that, and let holders worry about what wallet they choose. thank you.

I get the point and partly agree. The goal is just to keep risks individual instead of systemic. Sure, everyone makes their own choice, but if millions of people make the same weak choice because the protocol allowed a standalone secp256k1 path, and that reads as "safe", the fallout isn't individual anymore: trust in Bitcoin, the steal-or-freeze fight, emergency soft forks. That hits everyone. And anyone who wants to take that risk can still stay on current addresses, they're not going anywhere.

-------------------------

jamesob | 2026-12-12 16:23:34 UTC | #22

[quote="gmaxwell, post:12, topic:3559"]
**I believe inclusion of a larger curve as an option is critical** and 521r is the obvious choice

[/quote]

After some informal discussion with the other contributors to this proposal, I think it's fair to say that our current position is:

* there's vigorous (and credible) debate over which ECC curve should "come after" secp256k1, if any, and meanwhile
* there's seemingly universal support to add a SHA-256 based signature scheme to get us out of the very uncomfortable "secp256k1 is an existential risk" territory.

My strong suspicion is that the addition of P-521 to this proposal would open up a level of ensuing controversy and debate that would jeopardize a timely resolution to the main mission, which is to address the potential for some kind of existential ECC-related threat.

---

If others want to come up with supplementary proposals as to which curve to introduce alongside SHRINCS, I am very supportive of that. But (at least at the moment) I think that effort should remain separate.

It isn't out of the question that if there blessedly winds up being strong consensus convergence, the two initiatives could be either deployed together, or maybe more likely in rapid sequence.

-------------------------

shinobi | 2026-12-12 16:30:20 UTC | #23

[quote="Specter1, post:21, topic:3559"]
The goal is just to keep risks individual instead of systemic.

[/quote]

That is just not entirely possible. Bitcoin is a distributed system, that only exists as a singular coherent system due to the cumulative individual choices and actions of those who voluntarily interact with each other. 

It's systemic fate is *inherently decided cumulatively by the individual*. It is just not axiomatically possible to "protect the system as a whole from existential risk" without crossing the line of restricting individual action and autonomy. 

Bitcoin as a whole axiomatically rests on the assumption that individuals will cumulatively decide and act rationally to protect their own self-interests. It is not possible for this system to escape that assumption. Everything rests on it.

-------------------------

Specter1 | 2026-12-12 16:50:48 UTC | #25

[quote="shinobi, post:23, topic:3559"]
That is just not entirely possible. Bitcoin is a distributed system, that only exists as a singular coherent system due to the cumulative individual choices and actions of those who voluntarily interact with each other.

It’s systemic fate is *inherently decided cumulatively by the individual*. It is just not axiomatically possible to “protect the system as a whole from existential risk” without crossing the line of restricting individual action and autonomy.

Bitcoin as a whole axiomatically rests on the assumption that individuals will cumulatively decide and act rationally to protect their own self-interests. It is not possible for this system to escape that assumption. Everything rests on it.

[/quote]

I fully agree with that. But isn’t that already what happens? A lot of protocol rules were added to protect the system, and some of them before anything went wrong. Satoshi disabled OP_CAT and a bunch of other opcodes in 2010 just as a precaution. BIP66 fixed a chain-split bug before anyone used it. And when the fix came after, like with the value overflow bug, it was fine because the damage could be undone. With an ECC break you don’t get that: once coins are stolen, no patch brings them back.

Wallets do the same, they put the safe options first, hide the risky ones in advanced settings, and show a warning when something’s known to be risky. But if the protocol puts a standalone secp256k1 path in the new output type, nothing tells wallets it’s risky. It’s fine for now, sure, but this output type is meant to last, and the whole debate right now is whether secp256k1 is becoming fragile. Allowing it there basically says it’s safe long term, so it could easily end up as the default with no warning.

So we already draw that line all the time, I just think this is one of the cases where it should be drawn.

-------------------------

reardencode | 2026-12-12 17:37:19 UTC | #26

[quote="gmaxwell, post:12, topic:3559"]
The K1 curves are a very special degenerate kind of elliptic curve which has MUCH more algebraic structure.

[/quote]

Hi gmax, thanks for your thoughts!

I think it's not quite fair to say that K curves have "MUCH" more algebraic structure. They have more, in one specific way. The real question is whether that additional structure reduces verification cost or attacker cost more. To date it's been pretty clear that it reduces verification cost per bit more than it reduces attacker cost - losing about 1 bit of security while reducing verification cost by between 20 and 40%. Assuming 20%, you can add 10% more bits at the same verification cost with a K curve than an R curve, which is much more than 1.

Has that changed in the age of AI? We don't know, so I don't think it's an open and shut case that we should move to an R curve.

Myself and others have estimated that validating P521 costs about 7x more than validating secp256k1. In my own benchmarking (thanks to Neon), I've been able to get validation of my bk511 curve down to 3.9x secp256k1 with portable C code.

This is a material difference in the CPU burden on nodes for a given security level and should not be ignored.

-------------------------

conduition | 2026-12-12 18:51:46 UTC | #27

@jamesob Thank you for the tidy proposal. To clarify: Does Hashcover enable the legacy (secp256k1-supporting) leaf version `0xC0` on P2MR?

-------------------------

jamesob | 2026-12-12 19:05:05 UTC | #28

It does - you can see that in [the draft BIP](https://github.com/bitcoin-hashcover/bips/blob/a38ff544a5ccfe96fea45fcbaf6b53d0b0e5ddbd/bip-checkshrincs.md).

-------------------------

conduition | 2026-12-12 19:35:55 UTC | #29

Ah thanks, I did not see the link. 

https://github.com/bitcoin-hashcover/bips/blob/a38ff544a5ccfe96fea45fcbaf6b53d0b0e5ddbd/bip-checkshrincs.md

I realize this is a very early draft, but I'll point out some flaws anyway:

- Doesn't attempt to assuage the very real performance/DoS impact of large stack elements (see discussion [here](https://delvingbitcoin.org/t/handling-pq-signatures-on-the-stack/3128) and [here](https://github.com/bitcoin/bitcoin/pull/36721)).
- Doesn't generalize to let us add new schemes later. 
- Adding new CHECKSIG-like opcodes later (e.g. CHECKSIGFROMSTACK) would require a new SHRINCS-specific version of that opcode. In general with `m` signature schemes and `n` signature-checking opcodes, we need `n * m` distinct opcodes. That could get pretty tight.
- Doesn't mention or address the sigops budget.
- Comingling SHRINCS and secp256k1 in the same leaf version makes it impossible to safely disable secp256k1 leaves later without confiscation. (Though I suspect you see this as a feature, not a bug).
 
Shameless plug and disclaimer: besides the SHRINCS team, I'm also part of an overlapping team that has been working for many months on a proposal to activate SHRINCS using a new script leaf version, which addresses all the points above (except for stack element size limit DoS risks, [we're actively working on that](https://github.com/pqc-workgroup/CHECKSIGMUX/issues/6))

https://github.com/pqc-workgroup/CHECKSIGMUX/blob/81bcdb2182341e15ad38089888eac635d4da228413d8a03e904558b90e5d54b6/leaf-version-0xc2.mediawiki

it would be better to work together rather than construct competing proposals in parallel :slight_smile:

-------------------------

xstoicunicornx | 2026-12-12 20:11:24 UTC | #30

I like this proposal, but I think gmax convinced me addition of P-521 would be good to have.

[quote="jamesob, post:22, topic:3559"]
My strong suspicion is that the addition of P-521 to this proposal would open up a level of ensuing controversy and debate that would jeopardize a timely resolution to the main mission, which is to address the potential for some kind of existential ECC-related threat.

[/quote]

The addition of R-521 in the core proposal did not cause any controversy, why would it cause controversy here?

There is a very reasonable scenario where k1 breaks but R-521 holds, and only having SHRINCS spending path as an option would suck. I think the amount that situation would suck outweighs guaranteed additional CPU burden on nodes, its a reasonable cost to pay, but this is just my subjective opinion.

R-521 could come in a later softfork, but anyone who wants the middle ground protection of R-521 will have to wait until that later softfork before they start their (final) migration. This delays/lengthens the migration effort and makes two distinct migration waves.

Secp256k1, R-521 and SHRINCS all address different threat models and in uncertain times its good to have optionality. Put the op-codes in the bag right?

-------------------------

zipadoodlez | 2026-12-12 20:19:09 UTC | #31

I support this, especially the omission of the tripwire and keeping secp256k1.

I have one suggestion about the ordering , and I think it follows from your own philosophy. SLH-DSA is FIPS 205, with a parameter set that is actually standardized. SHRINCS's proof is in progress and its parameters have moved twice in eight months. 

Why not ship SLH-DSA and leave SHRINCS to a later BIP? SLH-DSA verification is the first half of SHRINCS' stateless path anyways. And the size objection is smaller than it looks: 548 needs secure state most signers won't have at first, and without it the spend is 5,777, which is 26% under SLH-DSA's 7,856. Most of the size advantage is a reward for HSM support rather than for the scheme.

Concretely: same proposal, one reordering — SLH-DSA verification first or in the same window, SHRINCS afterwards.

-------------------------

zipadoodlez | 2026-12-13 09:17:44 UTC | #32

What are we comparing here though? Exposed public keys sure, those are the first targets, as whatever attack on them can already be assumed to have begun. Pretty sure there's going to be a huge gap between a 17 year long attack and a 10 minute attack that gives time to move off. Even then, every proposal I've seen has aimed to give options and strengthen security. 

It's my belief that we should start with the simplest fork. While the block space savings of stateful SHRINCS is nice, I think merkle trees that support both a SPHINCS+ spend path and an secp256k1 spend path make the most sense as a first fork. 

SHRINCS and/or a larger curve can get merged after that, giving adequate time and space for discussion and consensus.

In either case nobody needs to worry, as the PQ spend path exists, and if a real attack on ECC occurs, people will know, and won't move coins through the ECC leaf and opt for the PQ leaf instead.

People who choose to self-custody are the minority, and should realize what it means to do so. Wallet developers are the intermediary, and the ones who lag on this front are the ones that will lose customers/credibility. 

The worst thing we can do is rush a larger change with several moving parts that are simply unnecessary. Protocol should provide options, not coerce user behaviour. And those options should be ergonomic and easy to use.

-------------------------

KaixuanZ | 2026-12-13 09:36:19 UTC | #33

I agree that economic considerations matter, but I think they lead to a different conclusion:

1. If ECC remains economically viable for certain users, they can simply continue using existing ECC addresses. There is no need to preserve ECC spending paths in the new output type just to accommodate them.
2. We have no idea how long ECC will remain practically secure or how quickly quantum capabilities will advance. Spending significant effort optimizing an ECC transition period seems like a poor use of development resources.
3. The whole point of this upgrade is to introduce post-quantum security. PQC should therefore be mandatory for new output types, not optional. ECC or P-521 can be included as transitional safeguards in a hybrid construction, but users who want to rely solely on ECC can remain with existing addresses.

**New addresses should be designed for the post-quantum era, not to extend the lifespan of ECC.**

-------------------------

gmaxwell | 2026-12-15 05:12:03 UTC | #34

> I think it’s not quite fair to say that K curves have “MUCH” more algebraic structure. They have more, in one specific way.

I wouldn't quite say that, curves with j-invariant zero have many additional algebraic characteristics including that they're all isomorphic over an extension, they form an exact hexagonal lattice (due to the endomorphism ring).  Rather, all this extra structure allows one specific optimization: in a scalar multiply you can do half the doubling operations.

But as curve size grows that gives a diminishing return, particularly since for validation the G side of the multiexp is can be folded with a precompute table (and that is faster than using the endo, so a sane implementation wouldn't)-- and the e side is properly only 256 bits anyways.  So validation already only needs half the doublings once you're up to 512 bit curves endomorphism or not.  Creating further diminishing returns.

[quote="reardencode, post:26, topic:3559"]
Assuming 20%, you can add 10% more bits at the same verification cost with a K curve than an R curve

[/quote]

Doubtful. ECC operations scale in the field size N^4.

> This is a material difference in the CPU burden on nodes for a given security level and should not be ignored.

If it's a material difference then why has batch validation for k1 never been implemented in a node? We did the hard part of it, adjusted the protocol to allow it.  Answer is, I think, because the actual validation is seldom to never the limiting ingredient. Particularly since scriptsig validation parallelizes perfectly.   Scaling consideration in bitcoin are primarily driven by worst case concerns.

[quote="jamesob, post:22, topic:3559"]
timely resolution to the main mission, which is to address the potential for some kind of existential ECC-related threat

[/quote]

You seem to have entirely failed to engage with the substantive argument in my post: Which is that providing people with resource to only a multikilobyte hash based signature, with no more space efficient alternative, will have the effect of *blocking* the vast majority of users from obtaining their mitigation because they will be unable to move their coins in a timely manner.

You also have failed to engage with other points that many use cases including public derivation, remotely efficient multisig (all the more important considering the non-stop failures in single device wallets), -- all which can't be done with hash based signatures leave hash based signatures without a practically secure ECC option (or other way of accommodating) a problematically incomplete solution to the needs of Bitcoin users.

The recent claims are not merely "ecc related" they are related to smaller curves, P521r is a mitigation available and one that does not present the same congestion concerns (even if hybridize with k1). Of course, it would be wasteful to merely deploy P521r but if you really had to narrow the scope to address the Latest Thing (tm) the move would be to drop the hash based signature, not the curve-- as the latter covers both the Latest Concern and all existant use cases and does so without the capacity issues that would moot the change.

[quote="Specter1, post:25, topic:3559"]
Satoshi disabled OP_CAT and a bunch of other opcodes in 2010 just as a precaution.

[/quote]

What? No it wasn't "just as a precaution" the script 1 OP_SHA256 OP_DUP OP_CAT OP_DUP OP_CAT OP_DUP OP_CAT \[...\] to the op limit, would make nodes try to use petabytes of ram and crash.  He disabled it because it was a critical system killing bug, and certainly not a precaution that some users might use it "wrong".  Things that break the system are excluded, sure, but this is not the same thing as being paternalistic about how users control their own money.

[quote="conduition, post:29, topic:3559"]
* Comingling SHRINCS and secp256k1 in the same leaf version makes it impossible to safely disable secp256k1 leaves later without confiscation. (Though I suspect you see this as a feature, not a bug).

[/quote]

That's only true on a literalistic sense that makes me question your judgement and level of consideration that went into your prior proposal. ... and maybe it's a bit revealing of the faulty thinking there that made the proposal needlessly complex.

An tokenommics supply reduction confiscation fork that wanted to disable "insecure" outputs would disable them if they were protected exclusively by k1 and not by conditions they considered secure (esp since once cannot "checksig not" in tapscript). The only reason to not continue to allow the composition would be irrelevant crap like removing the cryptosystem from the codebase. And even if k1 was rather insecure it could continue to provide value in combination with shrics, since stateless shrincs is very fragile and also adding a cryptosystem that took work (even if not that much) would give the user some chance to recover. Also k1 nicely supports efficient multisig, so under the assumption that your cosigners or anyone that hacks them don't have access to a k1 breaker one can 1-of-n shrincs (by sharing the key) while n-of-m-ing the k1.

There are also *very* good reasons for them to not, -- say someone has a presigned txn with k1+shrincs, and then its determined k1 is busted. If that spend is invalidated merely because it also contains a k1 then that spend is invalidated too and someone gets robbed or some coins are destroyed (because the spend was a backup and the original wallet is lost). ... even if there *was* a shrincs-alone path originally.

Requiring users to have separate leaves for shrincs + k1 hybrid and shrincs alone would aso just waste network capacity (for the extra tree size) and achieve no useful purpose.

Imposing these conditions at the top is a layering violation, reduces efficiency, and isn't necessary for paternalistic forks that disable 'insecure' outputs.

[quote="zipadoodlez, post:31, topic:3559"]
548 needs secure state most signers won’t have at first,

[/quote]

History says people will not begin any implementation until the consensus rule is in the bag, so if you wait for hardware that does the state management to do the consensus you'll never get it.

[quote="KaixuanZ, post:33, topic:3559"]
3. The whole point of this upgrade is to introduce post-quantum security. PQC should therefore be mandatory for new output types, not optional. \[...\] but users who want to rely solely on ECC can remain with existing addresses.

[/quote]

That might be the whole point for you (/proposal authors) but right now the Current Drama is about a claimed classical attack on smaller curves.  The fact that we can do something about other concerns at a same time is good but it would be an error to substitute one concern for another.

Users are also very concerned with the proposals of tokenomics fans that see destroying other people's coins under pretext as a useful way to increase their own coins' value by reducing the supply of bitcoin below the original design.  Because of that, they want to maximize the odds that their coins will be spendable in confiscation forks (if only to dump them and recover the value that split off).  In light of the earnest confiscation threats this is a reasonable concern even for users whose usecases and bitcoin-amounts wouldn't justify signing with a hashbased signature today (but would justify another 32-bytes or less for an extra branch).

Furthermore, mandating a particular usage serves no legitimate public interest.  It cannot and will not make the users outputs meet any particular definition of "secure" (after all they can just set a private key to 0 if its required).  From day one bitcoin has allowed users to make outputs which were insecure in an almost uncountable number of ways, and it has done us no harm (as the insecure outputs that have caused issues have almost always been forms that no one could have structurally prevented). So mandating is just a needlessly coercive and paternalistic step which doesn't fit within the bitcoin ethos.

It's fine that you don't wan't people to do certain things, -- please advocate for good security. But advocacy and prudence in wallet software and so on is where that belongs, not in Bitcoin's consensus rules.

-------------------------

reardencode | 2026-12-15 05:20:56 UTC | #35

[quote="gmaxwell, post:34, topic:3559"]
Doubtful. ECC operations scale in the field size N^4.

[/quote]

Hmm, in recent benchmarks that myself and @jeffg have been doing, we get closer to N^2 - bk511 being 3.5-3.9x slower than secp256k1 and P521 being \~5.2x slower than secp256k1. I've done much less optimization work on bk384 and it sits at \~2.2x slower than secp256k1.

[quote="gmaxwell, post:34, topic:3559"]
But as curve size grows that gives a diminishing return, particularly since for validation the G side of the multiexp is can be folded with a precompute table (and that is faster than using the endo, so a sane implementation wouldn’t)-- and the e side is properly only 256 bits anyways. So validation already only needs half the doublings once you’re up to 512 bit curves endomorphism or not. Creating further diminishing returns.

[/quote]

That doesn't seem entirely true based on our benchmarks so far. Both P521 and bk511 optimized by the same LLM still leaves P521 \~31% slower per bit than bk511.

[quote="gmaxwell, post:34, topic:3559"]
It’s fine that you don’t wan’t people to do certain things, – please advocate for good security. But advocacy and prudence in wallet software and so on is where that belongs, not in Bitcoin’s consensus rules.

[/quote]

Thank you.

-------------------------

misa | 2026-12-15 10:06:52 UTC | #36

[quote="gmaxwell, post:12, topic:3559"]
This extra capacity by having 521r-available will be utterly essential for migration. Completing migration 20 times slower is not a reasonable choice, and it can be easily avoided.

[/quote]

Exactly this. Without the option of a larger curve this proposal actually leads to many users unable or unwilling to migrate at all. Add that curve so we can protect ourselves against weakened 256k1 now and worry about potential quantum threat later

-------------------------

Nuh | 2026-12-15 11:11:55 UTC | #37

[quote="gmaxwell, post:34, topic:3559"]
What? No it wasn’t “just as a precaution” the script 1 OP_SHA256 OP_DUP OP_CAT OP_DUP OP_CAT OP_DUP OP_CAT \[…\] to the op limit, would make nodes try to use petabytes of ram and crash. He disabled it because it was a critical system killing bug, and certainly not a precaution that some users might use it “wrong”. Things that break the system are excluded, sure, but this is not the same thing as being paternalistic about how users control their own money.
[/quote]

Now that we know how to fix this bug (and we know it can wildly enhance users ability to react to "emergencies" like the current one); isn't keeping them disabled a form of being paternalistic about how users control their own money.

-------------------------

jeffg | 2026-12-15 11:09:19 UTC | #38

[quote="gmaxwell, post:34, topic:3559"]
But as curve size grows that gives a diminishing return, particularly since for validation the G side of the multiexp is can be folded with a precompute table (and that is faster than using the endo, so a sane implementation wouldn’t)-- and the e side is properly only 256 bits anyways. So validation already only needs half the doublings once you’re up to 512 bit curves endomorphism or not. Creating further diminishing returns.

[/quote]

I was curious about this so tried it out with p-521. It's a bit faster, but not massively, and it doesn't really matter as was previously said, we never used batch verification in the wild because verification time isn't the bottleneck.

| Verification Variant | Time | Notes |
| --- | ---: | --- |
| **512-bit `e`** (current: Antipa Half-GCD + `R` decompress + 4-way Strauss) | **87.7 µs** | Decompresses `P` & `R` (2 sqrts), Half-GCD, 2 odd-mult tables, 4-way 261-bit loop |
| **256-bit `e`** (no Half-GCD, no `R` decompress, 3-way Strauss + final `Z⁻¹`) | **75.7 µs** | Decompresses `P` only (1 sqrt), 1 odd-mult table, 3-way 261-bit loop |
| **Difference** | **−12.0 µs (−13.7%, 1.16× faster)** | Skipping `R` sqrt alone saves **6.7 µs**; dropping Half-GCD + `R` table + 4th Strauss term saves another **5.3 µs** (net of 1 final `Z⁻¹`) |

[quote="gmaxwell, post:12, topic:3559"]
**I believe inclusion of a larger curve as an option is critical** and 521r is the obvious choice
[/quote]

I'm in agreement here. I'm pretty uncomfortable with the idea of pulling a new k curve out of the air. Track record matters. And if we allow easy hybrids via opcodes then we can completely sidestep the concern of a hypothetical NSA backdoor with simple hybrids combining p-521 with secp256k1 or shrincs.

-------------------------

darioAnongba | 2026-12-15 12:45:47 UTC | #39

[quote="gmaxwell, post:34, topic:3559"]
That’s only true on a literalistic sense that makes me question your judgement and level of consideration that went into your prior proposal. … and maybe it’s a bit revealing of the faulty thinking there that made the proposal needlessly complex.

[/quote]

[quote="gmaxwell, post:34, topic:3559"]
It’s fine that you don’t wan’t people to do certain things, – please advocate for good security. But advocacy and prudence in wallet software and so on is where that belongs, not in Bitcoin’s consensus rules.

[/quote]

Thanks for joining the conversation! This is what we've been saying [since day 1](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/25). Initial proposal is needlessly complex. Let's focus on hashcover instead.

[quote="gmaxwell"]
You seem to have entirely failed to engage with the substantive argument in my post: Which is that providing people with resource to only a multikilobyte hash based signature, with no more space efficient alternative, will have the effect of blocking the vast majority of users from obtaining their mitigation because they will be unable to move their coins in a timely manner.

[/quote]

The argument is sensible. Having secp256k1, p521, and SHRINCS as optional primitives covers these:

1. Mempool-level break of k1 while p521 holds (precomputation or flaw in Koblitz structure): Use a k1 + p521 hybrid (with a SHRINCS leaf) to safely exit to p521.
2. k1 weakens without mempool-level interception: Use standalone k1 (with a SHRINCS leaf) to avoid hybrid overhead today, and still have p521 ready to migrate to without clogging the chain with SHRINCS.
3. All ECC breaks together: Use k1 + SHRINCS and fall back to SHRINCS.

Case 2 in particular is what makes adding optional p521 while keeping standalone k1 sensible. Something the initial proposal dismisses and only proposes case 1, forcing everyone on to p521.

-------------------------

conduition | 2026-12-15 15:44:03 UTC | #40

[quote="gmaxwell, post:34, topic:3559"]
That’s only true on a literalistic sense that makes me question your judgement and level of consideration that went into your prior proposal. … and maybe it’s a bit revealing of the faulty thinking there that made the proposal needlessly complex.
[/quote]

@gmaxwell Pieter explains why separate leaf versions are needed, much better than I can, in this thread: https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288

[quote="sipa, post:1, topic:3288"]
Consider the following strawman proposal:

* A new output type (P2MR or P2TRv2, doesn’t matter) is added, whose script tree and leaf version (0xc0) is identical to P2TR today. Its only difference is the introduction of a new opcode `OP_CHECKSHRINCS`(\*) that mimics `OP_CHECKSIG`, but takes as input a SHRINCS public key and a SHRINCS signature instead of ECC keys/signatures.
* Narrow ECC disabling (limited to the new output type), if it comes to pass (through tripwire, miner lockdown, or a separate softfork), would then make all uses of ECC `OP_CHECKSIG` illegal; only `OP_CHECKSHRINCS`-based spending would be allowed anymore.

Now imagine that someone who is perhaps extra paranoid constructs a “manual hybrid” script of the form `<ECC_pubkey> OP_CHECKSIGVERIFY <SHRINCS_pubkey> OP_CHECKSHRINCS`, which implements an “and” policy between ECC and PQC. Sadly, this does not work as intended. Under the semantics above, just executing the `OP_CHECKSIGVERIFY` instantly fails the script after ECC disabling, possibly burning the funds, despite the intent of really being secured by both. It’s a user error, but possibly a scenario that will be very undertested.
[/quote]

-------------------------

jamesob | 2026-12-16 03:10:03 UTC | #41

[quote="gmaxwell, post:34, topic:3559"]
You seem to have entirely failed to engage with the substantive argument in my post: Which is that providing people with resource to only a multikilobyte hash based signature, with no more space efficient alternative, will have the effect of *blocking* the vast majority of users from obtaining their mitigation because they will be unable to move their coins in a timely manner.

[/quote]

I'd just like to point out that this isn't strictly correct. *Sending* to a P2MR address is the same cost whatever is in the script tree, so whether or not we have 521r available, "moving your coins to safety" is the same cost, and remains viable.

---

But your more general point of course is that once we're there, it's expensive to do anything without ECC.

My belief is that the right move at that point is circumstantial, and requires assessing facts on the ground.

I must admit that I have a hard time believing that we will find ourselves in a situation where, say, 5 hours of mempool exposure to a pubkey allows some attacker to obtain the private key. In which case, non-address-reused k1 spend paths under a P2MR cover are still very practical.

If some wild attack like that *does* materialize, then I think there are a few options.

Chief among those things would be a \~8x blocksize increase to compensate for the stateless SPHINCS sigs. I presented [back in 2025](https://www.youtube.com/watch?v=27Qs31E80cA) that this likely wouldn't have any appreciable effect on decentralization, which I still believe.

I think the practically riskier thing is rushing in new cryptography on a few weeks' notice in the fog of what pretty clearly feels like an information war, especially when we have viable options short of that, and can take gradual steps.

-------------------------

show1225 | 2026-12-16 08:52:42 UTC | #42

[quote="jamesob, post:4, topic:3559"]
What is “broken?”

If a bad actor grinds for months and spends $50M to break a tripwire, but most users of secp256k1 are holding \~$10,000 in value and only experience a few hours of pubkey exposure, does that make secp256k1 “broken?” I would argue it’s still very useful, and should be available.

A “break” is almost certainly not going to be a binary event in terms of usefulness.

[/quote]

Assuming “as long as pubkey is not exposed “ is not a valid argument. In an emergency, it might help to evacuate to unused address for a limited amount of time, but that assumption should not be the norm.

Knowing true attack cost is difficult. If an attacker targets many keys, marginal cost could be very small even if attacking a single key costs 50M. Attack cost could decrease suddenly if a better algorithm is found. An attacker is not always financially motivated. Price of your coin could go up drastically.

Forcing users to take everything into consideration under their responsibilities is big departure from current design philosophy of Bitcoin IMO.

That is why we should pursue security no one on the earth can crack with wide margin.

-------------------------

LearnBitcoin.com | 2026-12-16 14:40:45 UTC | #43

[quote="jamesob, post:41, topic:3559"] Chief among those things would be a ~8x blocksize increase to compensate for the stateless SPHINCS sigs. [/quote]

I can put this year's traffic next to that number. I've been counting 2026's fees for an article, and the same data bears on this. I took one block in ten of 2026, to December 15 (4,997 blocks), and re-weighed each transaction as if every input were spent from a P2MR output, keeping its real number of inputs, outputs and multisig keys.

Share of the 4M weight limit, average per block:

| **Leaf** | **Plain** | **Plain and sweeps** | **All traffic** |
|----|---:|---:|---:|
| As they were | 38% | 57% | 95% |
| secp256k1 | 42% | 59% | 99.5% |
| P-521 | 50% | 72% | 120% |
| P-521 + secp256k1 | 57% | 85% | 139% |
| SHRINCS, 548 B | 78% | 123% | 196% |
| SHRINCS, 548 B, one signature per transaction | 63% | 78% | 148% |
| SHRINCS, 5,777 B | 448% | 787% | 1,205% |
| SHRINCS, 5,777 B, one signature per transaction | 294% | 313% | 699% |

A sweep has ten or more inputs and one or two outputs. The last column adds Runes, inscriptions and other OP_RETURN transactions. Plain is everything else, including payouts, channel opens and some token trades that carry no marker. P-521 isn't part of Hashcover; it's here because of #12 and #34.

In the case you describe, with ECC out of use and everything on the 5,777-byte signature, \~8x is about what this year's plain transactions and sweeps would need on average (7.3x to 9.6x by month). That leaves almost nothing for migration, or for tokens and data. Everything together would need about 12x.

One signature per transaction would bring the 8x down to about 3x if every input could share it. Hashcover as posted has no rule for that, and Connor Avila found only 21.5% of inputs spending the same script as an earlier input in their transaction (900 blocks, bitcoin-dev, December 14).

[quote="gmaxwell, post:12, topic:3559"] The effect of rapidly switching to stateless shrincs for ongoing transactions (e.g. exchange withdraws and other high volume activity) would be to deprive the network of capacity needed to migrate users to safe outputs. [/quote]

The count bears that out. If this year's plain transactions and sweeps kept their volume and moved first, on stateless signatures they would leave nothing. On other leaves they would leave 41% of today's limit with secp256k1, 28% with P-521 and 15% with the two together. On compact SHRINCS there would be 22% left, and only without the sweeps. As @jamesob says, sending to a P2MR address costs the same whatever is in the tree. What changes is how much room is left for those sends, and a migration would still have to outbid the tokens and data to use it.

Limits: this is today's demand, not a forecast. At these sizes people would send and sweep less. 548 bytes is the smallest the stateful signature gets. A MuSig2 or FROST key-path spend counts as one key. This is weight only, not validation cost.

The script and per-block numbers are below (P-521 as a 132-byte signature and 67-byte key, SHRINCS keys 48 bytes, control block at depth 1). Corrections are welcome, above all on the leaf layout.

https://www.learnbitcoin.com/downloads/pq-block-weight-2026.csv

https://www.learnbitcoin.com/downloads/pq-block-weight-2026-script.txt

-------------------------

gmaxwell | 2026-12-16 17:11:41 UTC | #44

[quote="jamesob, post:41, topic:3559"]
I’d just like to point out that this isn’t strictly correct. *Sending* to a P2MR address is the same cost whatever is in the script tree, so whether or not we have 521r available, “moving your coins to safety” is the same cost, and remains viable.

[/quote]

I'd just like to point out that my comments comprehensively address this, as LearnBitcoin's AI post notes-- the issue is that all the traffic *using* it will consume the capacity needed to move.   To avoid that we need only to offer sufficiently secure small options for these hot wallets.

[quote="jamesob, post:41, topic:3559"]
I must admit that I have a hard time believing that we will find ourselves in a situation where, say, 5 hours of mempool exposure to a pubkey allows some attacker to obtain the private key

[/quote]

The ecosystem is full of systems that depend on handing third parties xpubs/scriptpubkeys, including most HWW stacks. "airgapped" systems keep them online on insecure scanning hosts for input tracking etc.  But also as I explain in my post, even if you can armwaive that something might be secure "enough" most traffic (particularly that of high volume users) will not take the liability of those assumptions.

[quote="jamesob, post:41, topic:3559"]
Chief among those things would be a \~8x blocksize increase to compensate for the stateless SPHINCS sigs.

[/quote]

So what happened to "minimial change"?  In lieu of granting people a large curve which many (if not all!) want to use, you'd prefer to force all concerned with k1's security onto gigantic signatures and then propose to patch up the catastrophe that would create with yet another high impact controversial change.

It may well be that more weight is needed for the equilibrium use of hash signatures in the long run, but forcing users onto huge sigs to escape k1 now doesn't follow.

-------------------------

jamesob | 2026-12-16 15:51:15 UTC | #45

[quote="gmaxwell, post:44, topic:3559"]
So what happened to “minimial change”?

[/quote]

The whole point is a minimal change *now*, in an environment where there's no good information.

I'm not ruling out 521r later, or really anything else. I'm ruling out rushing cryptography into bitcoin solely on the basis of rumors from NYT reporters, government employees, and self-interested tech oligarchs.

-------------------------

gmaxwell | 2026-12-16 16:11:44 UTC | #46

[quote="jamesob, post:45, topic:3559"]
I’m ruling out rushing cryptography into bitcoin solely on the basis of rumors from NYT reporters, government employees, and self-interested tech oligarchs.

[/quote]

Ah, I had missed that you'd withdrawn your 'hashcover' proposal. Fair enough.

-------------------------

jamesob | 2026-12-16 16:17:55 UTC | #47

[quote="gmaxwell, post:46, topic:3559"]
Ah, I had missed that you’d withdrawn your ‘hashcover’ proposal. Fair enough.

[/quote]

I haven't! It still seems like the most sensible path forward in the short term to me.

If there's overwhelming consensus outside of me to add, e.g., 521r, I'd be happy for that. Personally I don't think that's the most wise path forward given the information (or lack) that we have right now, but I wouldn't fight it.

-------------------------

gmaxwell | 2026-12-16 17:07:38 UTC | #48

[quote="jamesob, post:47, topic:3559"]
I haven’t! It still seems like the most sensible path forward in the short term to me.

[/quote]

But you just said you're ruling out rushing cryptography into bitcoin on the basis of rumors, -- so presumably that means you are not going to support deploying an alternative to k1 and certainly not  bespoke novel cryptosystem. Right?

I don't view inclusion of a stronger curve as requiring any justification based on rumors. Cryptosystems break-- and the stability of prime field ecc has been a total abnormality--, Bitcoin should have added a stronger option LONG ago selected from the strongest well researched options, since there are plenty of high value infrequently moved coins that could benefit from it.  It's justified without any of the recent rumors and was advocated by some experts *long* ago.

Before I first wrote about taproot I'd strongly considered predicating it on a stronger curve, but because segwit limited the output to 40 bytes that would have had particularly high deployment overhead.

I think it's prudent to add a hash based option at the same time, to be clear, but its the less urgent of the changes particularly given the usage constraints of stateful hash based signatures and the resources of the stateless ones.

-------------------------

jamesob | 2026-12-16 19:22:19 UTC | #49

[quote="gmaxwell, post:48, topic:3559"]
But you just said you’re ruling out rushing cryptography into bitcoin on the basis of rumors, – so presumably that means you are not going to support deploying an alternative to k1 and certainly not bespoke novel cryptosystem. Right?

[/quote]

The point of this proposal is to provide a minimum-viable set of changes to allow bitcoin to mitigate some kind of existential break to ECC, which seems to be the prevailing fear right now.

"ECC vs.non-ECC" is a difference of category, not degree, and so diversifying along those lines has higher value (and urgency) than simply bumping up the ECC size.

P2MR is an idea older than Taproot that has obvious demonstrable value outside of the current discussion -- nobody's debating that. What is the most suitable, vetted, non-ECC cryptosystem that could be chosen for a "minimum-viable diversification" away from ECC? I haven't heard any answers aside from "SHRINCS."

If the market, and indeed the current ruling class of Bitcoin developers, insist on a rushed change to Bitcoin on the basis of a possible deficiency in ECC, this seems to me to be the most appropriate course of action. It (once again) does not rule out additions now or in the future.

-------------------------

Danblitz | 2026-12-16 20:06:32 UTC | #50

let's do them both. Problem is SHRINCS is not battle tested.

-------------------------

Phlebas | 2026-12-17 09:04:33 UTC | #51

[quote="jamesob, post:49, topic:3559"]
The point of this proposal is to provide a minimum-viable set of changes to allow bitcoin to mitigate some kind of existential break to ECC, which seems to be the prevailing fear right now.
[/quote]

SHRINCS only makes sense as a fallback or for specific use cases. Bitcoin needs a larger curve like P521 for everyday spending from the start.

If P-521 also becomes unsafe, a SHRINCS leaf would provide a fallback. If we need that fallback at scale soon, we may have to revisit the block size limit, as you suggested. If P521 holds up for years, we’ll have time to review and hopefully deploy a more efficient post quantum scheme that can stand on its own.

So I think it’s too soon to deploy HashCover on its own. We’re still missing a post-quantum scheme that’s practical for everyday Bitcoin spending at scale.

-------------------------

gmaxwell | 2026-12-18 16:42:34 UTC | #52

[quote="Phlebas, post:51, topic:3559"]
we’ll have time to review and hopefully deploy a more efficient post quantum scheme

[/quote]

This isn't a conjectural point either, shrincs itself embeds both an inefficient (but very easy to safely use) stateless hash based scheme as well as a fairly efficient stateful hash based scheme which is extremely unsafe to use without more or less not-yet-existing state management hardware security modules. (Stateful shrinks *requires* you to keep a use counter and if you sign twice without incrementing or replaying a old counter because you loaded a backup it becomes trivial to forge signatures -- like R reuse for ECC.)

It's possible that there will be future PQ schemes which are more efficient or are as efficient as stateful shrincs without the liability... but even if nothing new is invented the ecosystem will still need a few years to flesh out and harden solutions for using the smaller stateful shrincs signatures.

-------------------------

