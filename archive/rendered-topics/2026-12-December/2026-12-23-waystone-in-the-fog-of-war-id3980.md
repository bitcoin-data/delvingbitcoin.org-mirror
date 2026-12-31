# Waystone in the Fog of War

7d5x9 | 2026-12-23 19:13:11 UTC | #1

I'm writing this post in an attempt to defuse some of the tensions surrounding Waystone.

We're in what I would call an information-asymmetric, cryptokinetic environment. That is, we're [seeing](https://github.com/anthropics/crypto-notes) [meaningful](https://eprint.iacr.org/2026/1593) [advances](https://hexagonmath.org/2612.05516v1) in cryptanalysis over a remarkably short time horizon. There have been publications concerning cryptosystems [adjacent](https://blog.ethereum.org/2026/12/06/bn254-security-warning) to Bitcoin, alongside claims of significant advances against ECC that are not presently subject to independent public verification.

This is unsettling. In the best case, the immediate implications for Bitcoin amount to a total nothingburger. In the worst case, we're at the beginning of a very steep descent into a cryptographic winter.

In response to the emergence of novel advanced cryptanalytic adversaries (ACA) and the unverified claims about ECC, many community members are accelerating work on proposed protocol upgrades intended to mitigate some of the more immediate risks. ^[I note that folks have been thinking about cryptographically relevant quantum computers (CRQCs), a subcategory of ACA, and designing output types and cryptosystems in anticipation of them for some time. See, among others, BIP360 and the discussions concerning P2TRv2.]

Given the information asymmetry, the uncertainty surrounding the threat landscape, and the consequences of getting this wrong, it's no surprise that different design goals and risk mitigation strategies have emerged.

I also suspect that a considerable amount of the reasoning underpinning Waystone proposal remains implicit. There is a great deal of intuition baked into it, and communicating the technical details of a proposal does not necessarily communicate the totality of the judgments that informed them.

Unfortunately, parts of the discussion have devolved into speculation concerning the character and motivations of individual contributors. This further fuels tensions and doesn't support a resolution.

I believe considered and thoughtful dialogue can soften these tensions. Ideally, we reduce the proposals to their foundational assumptions, risk judgments, and design principles. From there, I think we're more likely to punch through the fog and collectively find a way through this. ^[There are, of course, those who think the above is a big nothingburger. I would hope that, insofar as the proposed mitigations do not have deleterious effects on those who choose not to adopt the new primitives, skepticism concerning their necessity need not translate into opposition to their availability. This is very much in the spirit of soft forks.]

Before arguing over the conclusions, I'd like to establish whether we're even reasoning from the same premises. My contention is that, if we provisionally grant Waystone's underlying premises, its design choices constitute a coherent response to them. This does not, however, establish that those premises are correct. Correctness is left to the reader.

Disclaimer: I am not a co-author of Waystone, I don't speak for the group. I am doing my best to distill the components of the discussion that I think are most divisive at this time.

I am however a proponent of Bitcoin introducing non-ECC cryptographic assumptions in preparation for ACAs. While not a cryptographer, I am co-author of PRAWNS, NAEST, and have spent some time thinking about how to design output types that serve Bitcoin in the context of CRQCs.

### Waystone

Waystone rests on the premise that a sudden and significant reduction in secp256k1's security is sufficiently plausible. While cryptographic failures exist on a spectrum, Waystone gives [considerable weight](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588) to the possibility of a substantial failure rather than assuming that a manageable security margin will remain. ^[What constitutes a significant versus a mild degradation in security is itself a matter of considerable debate. I am deliberately avoiding drawing a quantitative distinction here. The relevant consideration is not simply the economic feasibility of an attack at the time of its discovery, but the confidence we have in the durability of whatever security margin remains. The time horizon over which we must make protocol design decisions is considerably longer than the time horizon over which we can reasonably expect our present information to remain current.]

The corresponding design principle is that widespread adoption of a new output type intended to improve Bitcoin's cryptographic resilience should itself result in an explicit reduction in the network's dependence on standalone 256-bit ECC.

The design follows from that principle.

To use secp256k1 within Waystone's P2MR construction, users must hybridize it with secp521r1 and/or SHRINCS.^[Why P2MR and not P2TRv2? A Taproot construction requires an output key. Having ruled out standalone secp256k1, Waystone is left without a suitable replacement that fits within SegWit's 40-byte witness program limit. Accommodating larger output keys would require considerably more invasive changes to the protocol.] secp521r1 is introduced to provide additional near-term security margin, while SHRINCS offers a longer-term, non-ECC alternative to Bitcoin's historical dependence on elliptic curve cryptography.

By omitting a standalone secp256k1 path, the output type's assumptions are visible on-chain. ^[To be precise, what is observable is adoption of an output type with a particular set of natively supported cryptographic primitives, not the security properties of any individual output. This is not a guarantee that every bc1z output is securely constructed, nor that every such output is quantum-resistant. It is a constraint on the cryptographic capabilities supplied by the output type, not an attestation concerning their use.]

### Hashstone

Hashstone's underlying design principle is that in the absence of a known weakness in Bitcoin's existing ECC scheme, any attempts at cryptographic diversification should be additive and minimally prescriptive, preserving unconstrained access to existing cryptographic primitives while introducing new ones.

The design follows from that principle.

Hashstone pairs P2MR with composable SHRINCS and secp521r1 verification while preserving standalone secp256k1. Because P2MR commits to script leaves under a hash, users that don't reuse addresses or share their pubkeys with third parties can preserve their secp256k1 workflows while keeping secp521r1 or SHRINCS leaves as automatic fallbacks against a sudden break. ^[Many caveats here which we'll get into later.]

---

Let's first spend time on the arguments of paternalism and optionality.

Broadly, many argue that the new output type must remain neutral and permissive. Protocol developers should provide the new primitives, keep the old ones available, and let wallets and users manage their own cryptographic risk.

This position is motivated by the fact that a wallet developer can simply lock coins behind an OP_TRUE, put coins behind a weak hashlock, or pair a real secp256k1 key with a trivially known secp521r1 key. If consensus cannot stop users from constructing insecure scripts, the argument goes, why treat standalone secp256k1 any differently?

When observed through the lens of Waystone's design premise, this is a false equivalence. It conflates misusing a sound primitive with supporting a potentially weakened/broken one.

Said differently: consensus is not designed to police user entropy or script design. We do however entrust the protocol to supply us with primitives that can be used correctly. If one believes secp256k1 has seen a fundamental weakening, barring hybridization, it cannot be used "correctly."

Counter to this argument is that cryptographic failure is a gradient. It is possible for someone to have small value UTXOs that are uneconomical to attack. This is true, there are such failure modes by which funds could be used within some economic attack safety margin.

To this, I would say two things:

First, there is precedent for Bitcoin selecting the security margin of a new output type independently of the economic value of individual UTXOs. When SegWit introduced P2WSH, it abandoned 160-bit HASH160 script commitments for 256-bit SHA256 because 80 bits of collision resistance was no longer an acceptable margin, even though no 80-bit collision had ever been executed and small outputs were under no practical economic threat. ^[Tapscript's retention of OP_SHA1 is not necessarily a counterexample here. The distinction is between the security properties a cryptographic primitive possesses and those upon which a particular construction relies. A conventional hashlock relies on preimage resistance, not collision resistance.]

Second, Waystone is a conservative proposal. It is optimizing for the possibility that a structural break whose cost does not scale per key, and whose strength improves rapidly once found, may be on the horizon. While the rumors indicate a more "polite" break, wherein a manageable economic gradient remains, we should not assume the initial security margin will be durable. We cannot rely on this assumption holding.

There are a number of reasonable counter-counterarguments here.

The first is that drawing the conservative line at a 256 elliptic curve is arbitrary conservatism theater. secp521r1 depends on ECC and may soon itself be subject to failure. Allowing bare secp521r1 is not maximally conservative and its security reduces to pre-spend commitment hiding, in the same way as secp256k1.

This is a reasonable point and is why I believe the original pre-Waystone construction isolated bare hybrid EC spends and included a tripwire. Dropping tripwire to win broader consensus weakens that posture: without a built-in exit hatch, incomplete information carries far more weight in the decision to preserve any ECC at all, leaving the protocol with much less flexibility to excise a cryptographic bet made under imperfect information.

That imperfect compromise also reflects a broader limitation in the current cryptographic landscape: among schemes resting on minimal, unstructured hardness assumptions, the available primitives remain severely constrained. Hash-based constructions such as SHRINCS offer strong conservatism, but mandating them as Bitcoin's exclusive authorization layer today would drastically handicap Bitcoin's utility (e.g. no watch-only wallets, large signatures, no efficient DKG, complex thresholdization). If a maximally flexible, compact, and conservative cryptosystem existed, the conversation we are having now would be quite different.

This is precisely why some post-quantum migration discussions have supposed a phased roadmap: introducing a conservative but operationally rigid primitive in the near term as a fallback within a transitional output type (P2TRv2), while reserving a dedicated, ECC-free output type (such as P2QR) for a more flexible post-quantum scheme as cryptographic research matures over the medium to long term.

My point here is that protocol design cannot satisfy every constraint simultaneously, even under the more forgiving horizon of preparing for a still-unproven CRQC. I would also note that we should consider ourselves lucky. Assuming only 256 bit curves are broken, the alternative universe is quite worse: if all of ECC is broken, we would have to make a network-wide migration to SHRINCS and begin using it for all economic activity until a more compelling scheme is adopted. **This is the nightmare scenario.**

So, the relevant premise is not that secp521r1 is immune to the developments motivating Waystone, but that the additional security margin it offers is sufficiently meaningful to warrant treating the two curves differently over the relevant time horizon.

The second counter-counterargument rests on the shoulders of paternalism. That is, judging risk and drawing this specific conservative line on a network-wide basis with incomplete information is paternalistic.

To be clear, paternalism is a normative stance about authority: restricting someone's autonomy for their own good. Waystone's core premise is a descriptive claim about cryptography and network dynamics. A threat assessment can be mistaken, overstated, or insufficiently evidenced, but it cannot be paternalistic. Nor can protocol designers abstain from judging risk under incomplete information (e.g. all cryptographic primitives are adopted with incomplete proofs of hardness).

The specific question network participants should ask themselves is: if secp256k1 had a significant degradation in its security and it was backed up by verifiable evidence, would you still feel comfortable adding it to this new output type?

My own answer is that I would be extremely hesitant to do so.

This reflects my understanding of the development philosophy Bitcoin has historically adopted and which I hope it preserves going forward: the fact that a cryptographic primitive is supported in an existing output type does not, in and of itself, entitle it to inclusion in a new one if we no longer have sufficient confidence in the security properties it supplies. **If one wants to make the charge of paternalism, let it stand here.**

What remains here are a few things:

* It's unreasonable to think secp256k1 is broken in this low-information environment. Are we going to soft fork over a rumor?
* Even if secp256k1 is broken we have the cover-of-hashes. If an individual wants to accept this risk, they should be able to. Allowing this behavior does not expose systemic risk.

To the first point: it is true, we have imperfect information. We have the statements from a few companies and the NSA, the actions of some of those companies, and some additional rumors in news articles.

What we do know is that a credible and novel threat actor has emerged. That is, the LLM-assisted ACA. This is undeniable. LLMs have proven themselves to be good at math in a way that is particularly useful to cryptanalysis. We all need to update our priors on this. Even where public results have not yet yielded a practical break of secp256k1, the longstanding assumption that classical cryptanalysis advances slowly, \[largely\] transparently, and primarily through human publication no longer holds.

So yes, we all must be principled in our skepticism. But we cannot be complacent. In the balance of some credible but unverified rumors and the rise of the LLM-assisted ACA, I believe we owe it to ourselves to be reasonably conservative.

This also gets back to the charge of optionality. Waystone removes optionality. In the narrow sense, this is true. Bare secp256k1 is no longer available. However, for those who appreciate the flexibility and power of the soft fork, adding new spending paths via a new leaf version in a follow-up soft fork is always a possibility. In fact, I believe holding the position of re-introducing bare secp256k1 at some point in the future is entirely reasonable. And we can **always** do that.

Say for example, we (as a community) re-established confidence in secp256k1 though some means. I would find it quite hard to see a credible reason to not re-introduce bare secp256k1 in some output type that also supported fallback cryptosystems.

I understand that soft forks are hard, and I do not mean to trivialize it. I also understand that for those who want the security of Waystone's new cryptosystems in the mean time would have to meaningfully change their workflows to adopt it, and this has a cost. Going back to bare secp256k1 after hybridizing seems unusual and costly. But again, we have to calculate risk here, and that risk calculation is one which possibly holds Bitcoin in the balance.

My last sentence here carries an assumption. That allowing bare secp256k1 in a script path holds some measure of systemic risk to Bitcoin. This is a significant point of contention and brings me to the second point regarding the cover-of-hashes.

I think a protocol analogy is useful here. As others have said, protocol upgrades always account for systemic risk. It's why many were against unbounding or significantly increasing the block size, for example.

But let's use a more specific example. Let us pretend as though we introduced some novel encumberance (e.g. introspective covenant) to Bitcoin. A non-trivial portion of UTXOs moved to it. Thereafter, it was somehow broken and users were wiped out. And to be clear, this is not an application-level implementation failure (e.g. the ETH DAO bug). This is a bug in the encumberance itself. Such a bug could create systemic uncertainty about the Bitcoin protocol and the assumptions on which it is developed. Is this a recoverable scenario? I daresay it's unclear, especially if it wiped out a large custody or ETF provider.

I believe this concern holds for secp256k1 in the bare. I understand this is not a perfect analogy. P2MR enables bare secp256k1 to remain secret through pre-spend commitment hiding. Thus, a singular and total wipe out is implausible.

I also understand that with the correct discipline, pre-spend commitment hiding can offer meaningful security in the context of P2MR. I also understand that secp521r1 could fail in the same way as secp256k1 (but again, we cannot solve for every failure at once, and without tripwire we have less flexibility in that scenario).

The question I pose is this: if you were to imagine yourself as a non-technical Bitcoin user who used Bitcoin in the historically acceptable paradigm and suddenly lost funds, how would you feel?

To this, I understand folks have said: well, more people will lose Bitcoin through nonce reuse, bad RNGs, and the like. But again, this is a **category error**. If I was a user who lost money through one of these, I could clearly qualify this as an implementation error on the part of an application developer. However, if I was robbed of my Bitcoin even when I used the encumberances "correctly, it is not unreasonable to think that Bitcoin is incapable of offering a security floor. In fact, faulting users for failing to maintain pre-spend commitment hiding holds them to an operational standard that the industry has neither established nor built the tooling to support.

So yes, it is possible to redefine **correctness** to include the hiding of script leaves. But that is a redefinition of security in primary Bitcoin workflows. Is that the right thing to do here? I cannot say I feel confident in that in a short timeline. Perhaps we would have to reduce ourselves to that in an emergency (as has long been discussed in various PQ "lifeboat" schemes), and with a long enough timeline perhaps the entire ecosystem could change its workflows into a new standard of handling this material.

Certainly some users can and already do. But again, this is not a standard we have set. We derive great value from watch-only wallets, for example. People reuse exchange deposit addresses. L2 users share public keys. These are deeply deeply embedded assumptions.

I am not saying they can't change. But to build a new output type with the assumption that they will or must change workflows in short order changes the shape of the migration. Compare this to the introduction of hybridzation in your workflow. Which do you think is harder to change?

**Hybridization is mostly a bounded engineering and upgrade problem that is concentrated to developers, hardware vendors, and a discrete migration. Pre-spend hiding requires an ongoing, ecosystem-wide change in operational discipline from every wallet, custodian, and end-user. There is a fundamental asymmetry here.**

So let's step back.

Between the pre-Waystone proposals and Waystone itself, I still think pre-Waystone v2 is the most structurally sound and logically consistent (i.e., secp256k1 supported only as a hybrid, paired with a tripwire). I have not ventured into the details of opt-in versus mandatory tripwires, since that mechanism has been dropped from the proposal. I have plenty of thoughts there, but we can save that ink for another time.

It is also not lost on me that migration speed matters. The removal of bare secp256k1 could make the migration slower (and some may never migrate). This argument is difficult to pin down one way or the other, as it's more vibes based. My personal belief is that those responsible for other's money will rise for this occasion, even at the cost of some implementation complexity born from hybridization. I have no proof of that. Again, just vibes.

But, if you take away anything from this writeup, it is the following:

* Waystone starts from a specific risk assessment and makes a logically consistent set of design decisions from that premise. It is completely reasonable to disagree with the risk assessment itself, or with the evidence behind it.
  * Again ask yourself: if you genuinely believed secp256k1 were seriously compromised, you would likely hesitate to carry standalone support for it into a brand-new output type. And if you genuinely would still want it supported even under that premise, we are likely starting from fundamentally different philosophies of protocol design, or substantially different expectations concerning how a migration would play out.
* It's in the name: Waystone. It is not the final destination. Just as post-quantum discussions have long assumed a multi-phase upgrade path, we should treat this the same way. If confidence in secp256k1 holds up, we still have the flexibility to re-add bare secp256k1 later; if things get worse, we will need further cryptographic upgrades anyway. Don't get caught up in the idea that this is the final word. **Clearly, this is just the beginning.**

-------------------------

real-or-random | 2026-12-23 09:02:48 UTC | #2

This is a great post, thank you.

[quote="7d5x9, post:1, topic:3980"]
Said differently: consensus is not designed to police user entropy or script design. We do however entrust the protocol to supply us with primitives that can be used correctly. If one believes secp256k1 has seen a fundamental weakening, barring hybridization, it cannot be used “correctly.”
[/quote]

This is exactly why I prefer Waystone (though I'd say "securely" instead of "correctly").

People can use Bitcoin insecurely. Nobody can rule this out, and I think nobody wants to rule this out it. But no concrete upgrade proposals falls out of this rule. We still need to design an upgrade. And Bitcoin should be designed to be used securely.

If ones accepts that the sudden and significant reduction in secp256k1’s security is sufficiently plausible, allowing bare secp256k1 is not a secure design. I don't feel comfortable proposing something that appears shaky. This follows well-established practices in cryptography engineering. In some sense, cryptography is always designed to overkill: Pick solid cryptographic assumptions and make the keys large enough to avoid any worries that the core of the cryptography could be broken. This moves us from the "we're concerned about some attacks" terrain into the "these attacks are way out of reach" terrain.[^line] This costs cycles and bytes but the simplicity and security we get in return is worth it.

[^line]: This rule alone doesn't tell us where that line is. This is your "first counter-counterargument".

[quote="7d5x9, post:1, topic:3980"]
Counter to this argument is that cryptographic failure is a gradient. It is possible for someone to have small value UTXOs that are uneconomical to attack. This is true, there are such failure modes by which funds could be used within some economic attack safety margin.
[/quote]

And these usage modes give up exactly the simplicity, so I don't think allowing this should be a design goal. Relying on economic safety pushes all the shakiness and complexity to the users and the ecosystem instead of simply letting the cryptography handle it. Putting a price tag on an attack and determining a reasonable safety margin is an incredibly hard problem. Then security is no longer a property of the design of the system itself. It becomes a property of the attacker you have in mind. Also, it assumes a rational attacker that will go for the largest UTXOs. But what if the attacker wants to hurt specific users? A solid design can avoid all of these concerns by making the cryptography good enough so that breaks are entirely out of reach.

-------------------------

zkchesterton | 2026-12-23 21:17:11 UTC | #3

First, as someone currently in the Hashstone camp, I can't tell you how much I appreciate this, this is precisely the view into this situation that I think a lot of people have been frustrated hasn't been focused on enough in this debate.

At this point I actually disagree with the premise that Waystone is the more conservative proposal, the most obvious indication of this is that it takes more assumptions re: whether, and under what timelines these various breaks may occur, and the upshot of which is that for as long as we remain in the fog of war where 256k is not demonstrably unsafe, Waystone places increased pressure on blockspace in a world in which we are all rooting for blocks to fill up with migration txs.

But the main contention I have at this point with Waystone and what it's proponents are advocating is that I do not think it is responsible at this time in the fog of war to be promoting the assumption that 521r address reuse / xpubs should be considered safe for the forseeable future once we get this address type.

[quote="7d5x9, post:1, topic:3980"]
So, the relevant premise is not that secp521r1 is immune to the developments motivating Waystone, but that the additional security margin it offers is sufficiently meaningful to warrant treating the two curves differently over the relevant time horizon.

[/quote]

One of the points I have been trying to make for the last days is in examining that load-bearing "sufficiently meaningful" in closer detail. I think this is **probably** correct in the sense of

"if both 256k and 521r both fall eventually, there will **probably** be some amount of time between when they fall"

Now those 'probably's are extremely load-bearing, and if all the people in the waystone camp could in fact sleep at night after publicly and authoritatively recommending to all of the Bitcoin users that it is safe to operate under this assumption (reading between the lines I think this is not universally the case), then I have to question where they are getting this level of confidence from in a world where even the top theoreticians intuitions on estimating timelines of new breakthroughs has been demonstrably worth \~0.

But lets assume that is in fact correct, even in that world, any users that do address reuse / xpubs for 521r during the safe interim are going to be at **severe risk if and when 521r does in fact fall** (an event which both sides are conceding as possible implicitly by advocating a SHRINCS branch).

For this reason, which ever address we get, I will personally be recommending to anyone that will listen to consider address reuse / xpubs for both 256k AND 521r as an existential risk, and will be advocating for a ecosystem-wide migration to a set of practices and standards that help to minimize this behaviour. I am very confused as to why so many people in the Waystone camp are so loath to agree with this position as it seems to me to be obviously the maximally responsible thing to do.

As best I can tell, the reason why those people are loath to agree is something like

"acting on that position is going to be extremely difficult, and it probably wouldn't be able to be done under short timelines anyway"

[quote="7d5x9, post:1, topic:3980"]
So yes, it is possible to redefine **correctness** to include the hiding of script leaves. But that is a redefinition of security in primary Bitcoin workflows. Is that the right thing to do here? I cannot say I feel confident in that in a short timeline.

[/quote]

This is I think emerging as a fundamental disagreement between the camps, most of the proponents of Hashstone including myself are banging the drum that, although it will suck tremendously, this is something we really need to bite the bullet on and assume we are going to need to do anyway, for me personally, this assumption is more important from a perspective of what is the maximally responsible position than it is because it dramatically weakens any arguments for why we should be drawing a hard line between 256k and 521r in the new address type.

-------------------------

zkchesterton | 2026-12-23 09:36:00 UTC | #4

[quote="7d5x9, post:1, topic:3980"]
The specific question network participants should ask themselves is: if secp256k1 had a significant degradation in its security and it was backed up by verifiable evidence, would you still feel comfortable adding it to this new output type?

[/quote]

Forgot to respond to this, yes there is a level of verifiable degradation where I and afaict nearly everyone else in hashstone would cross the aisle.

-------------------------

AdamISZ | 2026-12-23 10:51:43 UTC | #5

What @zkchesterton said.

Also, one thing that got lost in the argument that was mentioned early on: empirical evidence does not trump a published attack, and it does not trump, even, a heavily rumored attack, but dismissing it entirely is dubious. Here is the empirical evidence: libsecp256k1 has worked successfully against probably the realistically largest bounty in the history of cryptosystems (monetarily, anyway). Irrelevant for a new attack? Sure, no doubt, but new code which has not survived such attacks has to at least be treated with caution. This is very different from a corporate setting - there are no take-backs. You get it wrong first time, it's kind of sort of over.

So it's not only that we don't know what the attack is (that is the main point, including the (remote) possibility it's all an elaborate falsehood and there is no attack) but also we have new algorithms never used before in this 17 year running system (as Adam Back used to put it "it's like doing maintenance on an airplane while it's still in the air). I do believe conservative advocates for having the "no dependence on new algos" fallback.

None of the above is "scientific", but it's not a scientific argument. It's a heuristics one. It's not only about your assessment of probabilities, it's also about your assessment of other people's assessment (you can try to place that a bit lower but you shouldn't ignore it, because we need consensus).

-------------------------

Phlebas | 2026-12-23 13:03:04 UTC | #6

[quote="AdamISZ, post:5, topic:3980"]
I do believe conservative advocates for having the “no dependence on new algos” fallback.
[/quote]

That is what the hybrids are for in Waystone and even its predecessor.

-------------------------

moonsettler | 2026-12-23 13:30:46 UTC | #7

[quote="7d5x9, post:1, topic:3980"]
By omitting a standalone secp256k1 path, the output type’s assumptions are visible on-chain.
[/quote]

I have thought about this a lot, and I sympathize with the position, that secp256k1 could indeed be too broken to continue rely on it from a cryptographer's point of view. I don't think we should just roll with that without any evidence whatsoever, but I won't tell people not to migrate off of k1. However, any consensus restriction on script and tree composition beyond what script needs to operate in general is a red line for me.

[quote="7d5x9, post:1, topic:3980"]
The specific question network participants should ask themselves is: if secp256k1 had a significant degradation in its security and it was backed up by verifiable evidence, would you still feel comfortable adding it to this new output type?
[/quote]

Even if it was, I still don't like the Waystone approach. Hashstone is the least wrong one from what's on the table realistically. But we could certainly strive to do better.

-------------------------

AdamISZ | 2026-12-23 13:22:47 UTC | #8

Well but the risk is not only forgery, it is also bricking your coins. Pretty whacky one, but just for a moment: unforgeability is a computational property, but correctness (the formal term for can you make the proof if you have a valid "thing", here, private key) is "unconditional": there's no subcondition, mathematically, where it can fail. But *implementations* are not pure mathematics, and they can fail.

New algos is more "new code", then, in that framing.

I'd agree that one's quite "out there". But consider the issue of key management, too: extra client side code, extra state to maintain. That's why the "private key of 3" suggestion by some people was not just a joke. There are more things that *I* can screw-up using an extra signing algo.

-------------------------

Phlebas | 2026-12-23 13:29:58 UTC | #9

[quote="AdamISZ, post:8, topic:3980"]
I’d agree that one’s quite “out there”
[/quote]

I agree with that :wink:

-------------------------

AdamISZ | 2026-12-23 13:30:09 UTC | #10

[quote="AdamISZ, post:8, topic:3980"]
I’d agree that one’s quite “out there”. But consider the issue of key management, too: extra client side code, extra state to maintain. That’s why the “private key of 3” suggestion by some people was not just a joke. There are more things that *I* can screw-up using an extra signing algo.
[/quote]

To expand on that: grug brain version: "more code more bad".

You could make some long list of risks that come from a scenario of "here's a chunk of code that does A and here's a chunk of code that does B and they're supposed to be perfectly separate but I put them all together in my software and they affect each other in ways I didn't expect". Side channels, shared libraries, I don't know, make your own list :laughing:

-------------------------

shinobi | 2026-12-23 16:24:17 UTC | #11

I'm going to try to find some time in the next few days to write up a long form response to some of your points, but I want to thank you for taking the time to write this and make explicit all of the buttressing assumptions underlying the proposal rather than leaving them unaddressed as implicit assumptions that are not clearly stated.

-------------------------

shinobi | 2026-12-23 16:40:43 UTC | #12

[quote="zkchesterton, post:3, topic:3980"]
This is I think emerging as a fundamental disagreement between the camps, most of the proponents of Hashstone including myself are banging the drum that, although it will suck tremendously, this is something we really need to bite the bullet on and assume we are going to need to do anyway, for me personally, this assumption is more important from a perspective of what is the maximally responsible position than it is because it dramatically weakens any arguments for why we should be drawing a hard line between 256k and 521r in the new address type.

[/quote]

Could not agree more. :heart:

-------------------------

Phlebas | 2026-12-23 17:33:32 UTC | #13

[quote="zkchesterton, post:3, topic:3980"]
This is I think emerging as a fundamental disagreement between the camps, most of the proponents of Hashstone including myself are banging the drum that, although it will suck tremendously, this is something we really need to bite the bullet on and assume we are going to need to do anyway, for me personally, this assumption is more important from a perspective of what is the maximally responsible position than it is because it dramatically weakens any arguments for why we should be drawing a hard line between 256k and 521r in the new address type.
[/quote]

If we're going to make public keys and xpubs private, we should probably rename them first. :slight_smile:

Indeed, the Waystone authors, especially Matt Corallo, don't think it's feasible to get the whole ecosystem to do this in the next few years. My reading is that they see P-521 as a way to buy time, with the option of a SHRINCS fallback.

I think part of why they were willing to drop the Tripwire so quickly is that Waystone is an intermediate step anyway. The ultimate goal, as I see it, is one compact signature scheme that has the properties Bitcoin needs and can hold up against quantum and AI-assisted attacks, ideally with a security proof checked in Lean.

Maybe AI will help us get there before the whole industry can make public stuff private.

-------------------------

zkchesterton | 2026-12-23 18:34:04 UTC | #14

[quote="Phlebas, post:13, topic:3980"]
If we’re going to make public keys and xpubs private, we should probably rename them first.

[/quote]

You’re entirely right, I hadn’t thought of that.

-------------------------

Danblitz | 2026-12-23 18:47:44 UTC | #15

[quote="zkchesterton, post:3, topic:3980"]
“if both 256k and 521r both fall eventually, there will **probably** be some amount of time between when they fall”

Now those 'probably’s are extremely load-bearing, and if all the people in the waystone camp could in fact sleep at night after publicly and authoritatively recommending to all of the Bitcoin users that it is safe to operate under this assumption

[/quote]

Isn't a "load bearing" mathematical fact that 512 has more bits/qbits of security, 256 lost bits of security, wasn't fundamentally broken. All its attacks shave at the bits. Qbits are not that easy to add, is not linear, they struggle now to go past 100 and had to go back to 70 when the factored 15. There is no reason to believe there won't be a lead time between, actually quantum breaking 256 could be the proof needed for moving off 512.

-------------------------

pzafonte | 2026-12-23 19:01:04 UTC | #16

[quote="zkchesterton, post:4, topic:3980"]
Forgot to respond to this, yes there is a level of verifiable degradation where I and afaict nearly everyone else in hashstone would cross the aisle.

[/quote]

Are you sure about this? Many implicit assumptions end up getting absorbed when people throw their support behind a proposal. When people support Hashstone are they agreeing about the likelihood and severity of the threat, about which proposal would more effectively mitigate that threat, or about whether mitigating systemic cryptographic risk is an appropriate function of Bitcoin’s consensus rules in the first place?

For example:

[quote="moonsettler, post:7, topic:3980"]
Even if it was, I still don’t like the Waystone approach.

[/quote]

Quoting James from the [Hashcover discussion](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/4)⁠

[quote="jamesob, post:4, topic:3559"]
What is “broken?”

If a bad actor grinds for months and spends $50M to break a tripwire, but most users of secp256k1 are holding \~$10,000 in value and only experience a few hours of pubkey exposure, does that make secp256k1 “broken?” I would argue it’s still very useful, and should be available.

A “break” is almost certainly not going to be a binary event in terms of usefulness.

[/quote]

He is explicitly arguing that even in the event of a demonstrable break of the sort he describes, he’d still be in favor of retaining secp256k1. In practice, I imagine everyone has *some threshold* at some point and where that line is different for everyone, and for some it seem to be even after it’s verified. If we woke up tomorrow to independently verifiable evidence of precisely the scenario James describes it seems he would still not be moved to drop standalone secp256k1 in P2MR?

So I have two questions for the authors and proponents of Hashstone:

**a)** What degree of verifiable degradation in the security of secp256k1, if any, would be sufficient for you to support introducing a new output type that excludes standalone secp256k1? Would you apply a different standard to disabling an existing spending path?

**b)** Under what circumstances, if any, would you consider widespread reliance on a compromised cryptographic primitive to constitute a systemic risk to Bitcoin, even if every individual relying on it had knowingly and voluntarily accepted that risk?

To me that’s the question, if we can’t establish even rough consensus on what would constitute a break or what we ought to do in the event of one, I’m curious what gives us confidence that we’ll be able to do so once it happens.

-------------------------

moonsettler | 2026-12-23 19:05:43 UTC | #17

[quote="pzafonte, post:16, topic:3980"]
What degree of verifiable degradation in the security of secp256k1, if any, would be sufficient for you to support introducing a new output type that excludes standalone secp256k1?
[/quote]

The more it degrades verifiably, the less important this question is. Because nobody is incentivized to put their coins at risk. SHA1 is still in script, it's only used for collision games.

Feels like people miss the point of cryptographic agility. It means the users can move ten thousand times faster than protocol changes. They can change their mind overnight, then learn better next week.

-------------------------

shinobi | 2026-12-23 19:17:33 UTC | #18

[quote="pzafonte, post:16, topic:3980"]
Are you sure about this? Many implicit assumptions end up getting absorbed when people throw their support behind a proposal. When people support Hashstone are they agreeing about the likelihood and severity of the threat, about which proposal would more effectively mitigate that threat, or about whether mitigating systemic cryptographic risk is an appropriate function of Bitcoin’s consensus rules in the first place?

[/quote]

Yes. If there was definitive proof of a break say below 80 bits of security, there isn't even an argument. The entire basis of the demand for retaining secp256k1 is that all indications we have suggest there is a reasonable length of time where, even with the security degradation current public speculation/attacks indicate is possible, that it will remain perfectly secure for retail value use for transacting, using existing Layer 2 systems without having to port them to a new curve, etc.

If there was definitive proof that the security degradation plunged significantly below 80 bits, I can say definitively I would not be arguing for retaining 256k1.

-------------------------

Danblitz | 2026-12-23 19:20:56 UTC | #19

Doubt it, hardly see any reason here, mostly fanaticism, it may as well be under 80, or get there in 6 months with how good AI is getting.

-------------------------

shinobi | 2026-12-23 19:22:59 UTC | #20

Yeah, if you are going to sit here and try to tell *me* what thought processes are going through *my head* informing my decision making, I am completely dismissing everything you have to say from this point forward as totally unserious.

-------------------------

conicalflask | 2026-12-23 19:39:31 UTC | #21

[quote="Phlebas, post:13, topic:3980"]
If we’re going to make public keys and xpubs private, we should probably rename them first. :slight_smile:

[/quote]

This argument has been done to death , so I'll keep it short:

[xpubs are, and have always been, sensitive information.](https://github.com/bitcoin/bips/blob/79c931ea252c154f3afee2e2ca2c174f329e97cc/bip-0032.mediawiki#implications) They are also simply not possible in most PQ schemes, and unless our plan is to cross our fingers and hope, we will need to reduce our dependence on them regardless. The only scenario in which sharing them provides any **real** benefit is multi-party multisig. They are *not* required for watch-only wallets in general, including complex descriptors.

Public keys are public because they are required to verify signatures, or encrypt data. Bitcoin does not generally involve asymmetric encryption. They do not need to be public if there is not yet a signature to verify. There is **real** advantage to not revealing them until that time in certain contexts (at least until we have a scheme with a proven lower security bound), and Bitcoin is one of them. Addresses are, both by design **and in practice** (despite recent, repeated claims) single-use. \~90% of all addresses ever funded were sent from exactly once.

-------------------------

zkchesterton | 2026-12-23 19:35:28 UTC | #22

[quote="real-or-random, post:2, topic:3980"]
If ones accepts that the sudden and significant reduction in secp256k1’s security is sufficiently plausible, allowing bare secp256k1 is not a secure design.

[/quote]

Skipping the problems with that load-bearing “sufficiently”, how is the following not also true: “if one accepts that the sudden and significant reduction in 521r’s security is sufficiently plausible (as the inclusion of SHRINCS concedes), allowing bare 521r is not a secure design.”

This is not just whataboutism gotchas, this is about highlighting the fundamental error in the Waystone’s set of principles and dare I say philosophy.

The Hashstone camp en masse hold that it is true both that a sudden and significant reduction in 521r’s security is sufficiently plausible AND it makes sense to have it as a branch, and we also apply the exact same assumptions to 256k as of this moment.

if tomorrow you get verifiable evidence that all EC is cooked I can only assume that you would advocate to amend the Waystone proposal to only include SHRINCS, analogously if tomorrow we get verifiable evidence that 256k is cooked but 521r is safe, we would simply be advocating waystone - the 256k branch.

I’ll say it again, at this point I am actually less concerned with the fact that removing 256k from the proposal is a bad mistake practically and philosophically, as I am with the fact that at this point NOT taking the assumption that both 256k and 521r naked pubs are dangerous and advocating/educating to that effect immediately is EXTREMELY irresponsible.

-------------------------

Danblitz | 2026-12-23 19:50:52 UTC | #23

[quote="zkchesterton, post:22, topic:3980"]
load-bearing

[/quote]

What don't you write yourself, load-bearing is such a claudism giveaway. For 521 is not true because AI didn't weakened it and is exponentially harder to since it has more bits.

-------------------------

zkchesterton | 2026-12-23 20:44:18 UTC | #25


[quote="Danblitz, post:23, topic:3980"]
What don’t you write yourself, load-bearing is such a claudism giveaway. For 521 is not true because AI didn’t weakened it and is exponentially harder to since it has more bits.

[/quote]

great rebuttal and contribution to the discussion, liking for visibility

-------------------------

zkchesterton | 2026-12-23 22:02:31 UTC | #27

[quote="pzafonte, post:16, topic:3980"]
Are you sure about this? Many implicit assumptions end up getting absorbed when people throw their support behind a proposal. When people support Hashstone are they agreeing about the likelihood and severity of the threat

[/quote]

I am not 100% sure but based on the many conversations I have had with a lot of the key members and people in my circle who are in this camp I am sufficiently certain to justify my claim of "afaict nearly everyone". 

[quote="pzafonte, post:16, topic:3980"]
He is explicitly arguing that even in the event of a demonstrable break of the sort he describes, he’d still be in favor of retaining secp256k1.

[/quote]

You found the key "nearly" in my "nearly everyone". Personally, I fundamentally disagree with the position that it makes sense to think about a world in which any cryptosystem is safe for small amounts but not for large ones. 

[quote="pzafonte, post:16, topic:3980"]
**a)** What degree of verifiable degradation in the security of secp256k1, if any, would be sufficient for you to support introducing a new output type that excludes standalone secp256k1? Would you apply a different standard to disabling an existing spending path?

[/quote]

Personally it depends on the specifics but to give you a concrete but not particularly useful example for which I am **certain** I would advocate for dropping the branch for either EC key would be the publication of a "practical" classical algorithm that brings us down to 80 bits of security, I would start seriously start questioning somewhere around 115 bits, with my breaking point being somewhere in the middle. 

Can you clarify what you mean by applying a difference standard to disabling an existing spend path? If you mean for disabling a spend path that is already being used by people it depends on the specifics but to at least some degree yes probably. 

[quote="pzafonte, post:16, topic:3980"]
**b)** Under what circumstances, if any, would you consider widespread reliance on a compromised cryptographic primitive to constitute a systemic risk to Bitcoin, even if every individual relying on it had knowingly and voluntarily accepted that risk?

[/quote]

I would consider widespread reliance on a compromised cryptographic primitive to constitute a systemic risk to bitcoin full stop. 

[quote="pzafonte, post:16, topic:3980"]
To me that’s the question, if we can’t establish even rough consensus on what would constitute a break or what we ought to do in the event of one, I’m curious what gives us confidence that we’ll be able to do so once it happens.

[/quote]

I think that the consensus will be less rough than it appears right now, but regardless, there isn't an objective answer to when a scheme should be considered unsafe, and the **real point** is that we don't currently have sufficient information to even approximate that answer. What we DO have the ability to do right now is attempt to map out all of the possible worlds we might find ourselves in, and start making plans for covering our bases in as many of them as possible.

-------------------------

zkchesterton | 2026-12-23 22:54:12 UTC | #28

[quote="shinobi, post:18, topic:3980"]
If there was definitive proof that the security degradation plunged significantly below 80 bits, I can say definitively I would not be arguing for retaining 256k1.

[/quote]

not a response to shinobi but I wanted to point something out. He is confidently bounding his line below at "significantly below 80 bits" I am confidently drawing my line somewhere between 80-115, I am not sure what James' line is, ultimately it doesn't matter if we all agree on this. We are all inside the Hashstone camp **at this time** not because we are somehow exactly unified in how we would assess security degredations **once they become known** but because it matches our philosophy of what is the correct response to today's current level of fog-of-war uncertainty, namely to recognize that nobody knows anything, everyone's intuitions on timelines should be thrown out the window, and that we should prepare for the worst, but hope for the best.

And the best illustration of why I think this philosophy is correct is the fact that we are the ones advocating for the assumption that naked 521r pubs should not be assumed safe (which the existence of the SHRINCS path **logically implies)** while the waystone camp is advocating that they should be.

-------------------------

dplusplus1024 | 2026-12-23 22:31:51 UTC | #29

I'd consider anything under 112 bits of security to be "broken" today. Even if an attack is currently unfeasible, it doesn't provide a wide enough security margin.

-------------------------

zkchesterton | 2026-12-23 22:46:09 UTC | #30

[quote="dplusplus1024, post:29, topic:3980, full:true"]
I’d consider anything under 112 bits of security to be “broken” today. Even if an attack is currently unfeasible, it doesn’t provide a wide enough security margin.

[/quote]

Completely reasonable, to clarify I picked 80 bits as my "no brainer" bottom range-bound off the top of my head but I chose my upper range-bound of 115 because that's when it starts bumping into academic ECDLP attacks that there is existing precedent for. I edited my last reply to make this more clear.

-------------------------

Rob1Ham | 2026-12-24 00:43:48 UTC | #31

Up until now, I have avoided posting on Delving during the latest conversations around a possible soft fork to allow the serious substantive debates to take place and avoid contributing to the noise while folks work through the serious challenges that lay ahead for Bitcoin. I was asked to visit this post specifically so I'll swing by.

[quote="7d5x9, post:1, topic:3980"]
Unfortunately, parts of the discussion have devolved into speculation concerning the character and motivations of individual contributors. This further fuels tensions and doesn’t support a resolution.
[/quote]

I 100% agree with this and find threads going down this road are not only counter productive, but undermine the ability for good actors in the Bitcoin ecosystem to work on these hard problems in a transparent and collaborative way. This will be far from our last challenge in Bitcoin, especially if you are of the mind (as most of us are) that this will not be the last time we will need to come together for consensus for the growth and protection of the protocol.

I’m incredibly grateful for the thousands of hours in just a matter of weeks spent on this across everyone in the ecosystem. The reality is, regardless of what comes next, the protocol and consensus level decisions are just the start with a wave of work across wallets, signing devices, and applications to follow. I'm optimistic that we will get to the other side of all of this promptly, and that while AI is the terror bringing these conversations to a head, it will also allow us to quickly rebuild infrastructure to accommodate the risks it is presenting.

[quote="7d5x9, post:1, topic:3980"]
Disclaimer: I am not a co-author of Waystone, I don’t speak for the group. I am doing my best to distill the components of the discussion that I think are most divisive at this time.

I am however a proponent of Bitcoin introducing non-ECC cryptographic assumptions in preparation for ACAs. While not a cryptographer, I am co-author of PRAWNS, NAEST, and have spent some time thinking about how to design output types that serve Bitcoin in the context of CRQCs.
[/quote]

100% agreed on this, I believe introducing non-ECC (or "post curve" as I've been calling it instead of "post quantum") is the most urgent action we need to take within Bitcoin right now.

To share my own personal underwriting of the risk environment, I need no convincing that AI has fundamentally changed the work done in mathematics, number theory, and its downstream applications like cryptography. My own guess is we are likely going to see a break in secp256k1's cryptography to fall below Pollard's Rho in the coming years. This is based on the "vibes" that are expressed by many of the proponents of the Waystone proposal.

As of today I fall closer to Hashstone than Waystone, while I haven't signed the statement on their website, I will not in a personal or professional capacity be using lone secp256k1 to secure my Bitcoin of large quantities once this new output type is activated.

I take everyone at their word that they haven’t had a special briefing. So I am operating under the assumption there is no asymmetry of information within the Bitcoin community. Further, I won't dwell on prior proposals from the community, as I want to be forward looking on next steps instead of litigating the past.

[quote="7d5x9, post:1, topic:3980"]
The specific question network participants should ask themselves is: if secp256k1 had a significant degradation in its security and it was backed up by verifiable evidence, would you still feel comfortable adding it to this new output type?
[/quote]

[quote="zkchesterton, post:4, topic:3980"]
… there is a level of verifiable degradation where I and afaict nearly everyone else in hashstone would cross the aisle.
[/quote]

Speaking for myself, I agree with this. If there was a significant break in secp256k1 (far below Pollard's Rho), I too would be for the deprecation of secp256k1 as a lone cryptographic primitive to secure coins upon it being verifiable evidence.

**With the information we have today, even if Hashstone & Waystone had equal guarantees of migration of funds, I'd still support Hashstone.**

For me it’s a question of governance. I need considerably less evidence to convince me to diversify a risk for UTXOs I manage than I do to decide in consensus that you can’t take that same risk in P2MR.

[quote="7d5x9, post:1, topic:3980"]
Say for example, we (as a community) re-established confidence in secp256k1 though some means. I would find it quite hard to see a credible reason to not re-introduce bare secp256k1 in some output type that also supported fallback cryptosystems.
[/quote]

We could add standalone secp256k1 in a later soft fork. This introduces a problem though, because the position many on the Hashstone side make is that we have this functionality today, and it requires a higher standard prior to removal. Once it has been removed, this argument no longer holds. Further, what would reestablish confidence in it to allow it back?

In my evaluation of Bitcoin's consensus, the "tiebreaker" goes to facilitating existing functionality. That is lost once a fork activates removing it. Further, I'm unsure what heuristics could be applied once it is removed that would then make it acceptable to reintroduce. Is it a year with no change in the state of play? A fork with just this functionality on its own is weak, and many are opposed to omnibus fork proposals in the past, leaving this a tough one to put back in by my estimate.

[quote="7d5x9, post:1, topic:3980"]
It is optimizing for the possibility that a structural break whose cost does not scale per key, and whose strength improves rapidly once found, may be on the horizon.
[/quote]

I concur with this being a likely outcome. Even with us all in a fog of war, it is in my opinion you have to be maximally pessimistic when making your own risk assessments. This extends to P-521 and xpubs (more on that below).

[quote="7d5x9, post:1, topic:3980"]
First, there is precedent for Bitcoin selecting the security margin of a new output type independently of the economic value of individual UTXOs. When SegWit introduced P2WSH, it abandoned 160-bit HASH160 script commitments for 256-bit SHA256 because 80 bits of collision resistance was no longer an acceptable margin, even though no 80-bit collision had ever been executed and small outputs were under no practical economic threat.
[/quote]

I understand this perspective, but I think there is important context which can clearly disambiguate the differences of circumstances to show that there are very material differences. 

Four things about the P2WSH decision stand out to me in the context you mention.

1. **The cost tradeoff between the different approaches was known exactly.** This is cited in BIP 141 explicitly: "The scriptPubKey occupies 34 bytes, as opposed to 23 bytes of BIP16 P2SH. The increased size improves security against possible collision attacks, as 2<sup>80</sup> work is not infeasible anymore (By the end of 2015, 2<sup>84</sup> hashes have been calculated in Bitcoin mining since the creation of Bitcoin). The spending script is same as the one for an equivalent BIP16 P2SH output but is moved to witness." [^1]

2. **The better security option was close to free.** The scriptPubkey had a small increase of 11 bytes (34 instead of 23). The added cost was negligible when you consider the next point.

3. **Segwit Lowered Transaction Cost** - the cost of added security was offset by putting data in the witness which was discounted.

4. **The margin was designed with an explicit known threat model instead of being applied universally.** P2WSH's use of SHA256 was to mitigate a known possibility that an attacker could provide a hash which has two known preimages (with two separate scripts), which costs about 2<sup>80</sup> work to find against a 160-bit hash and about 2<sup>128</sup> against SHA256. Since scripts have a design space of supporting multi party transactions, a consequence of this is that the person funding the script hash could be a different party than the generator of the hash. P2WPKH could keep HASH160 because the receiver chooses the key, so the attacker needs a second preimage, which costs about 2<sup>160</sup> work. You make a similar point in footnote 7 around SHA-1 hashlocks.

I would make the case that the higher the margin, the greater the justification required. Waystone's margin is not almost free. 

Waystone is placing a minimum ~200% increase in transaction size if you want to retain existing security assumption parity with secp256k1 by using P-521 & secp256k1. Many in the Hashstone camp have apprehensions of using only novel cryptography in this transitionary picture, so to compare the cost of lone secp256k1 keys and p-521 keys misses this point.

Further, to be required to use P-521 if they want a smallest transaction overhead as it relates to P2MR now requires confidence in that curve being secure, which while having widespread enterprise adoption, has no battle testing in cryptocurrency, a hard disparity to reconcile when you compare it to the ~$180 Trillion secp256k1 has secured up to this point in Bitcoin's history. 

For these reasons, I think the P2WSH comparison is insufficient to lend to the argument about the removal of bare secp256k1.

[quote="7d5x9, post:1, topic:3980"] 
My point here is that protocol design cannot satisfy every constraint simultaneously, even under the more forgiving horizon of preparing for a still-unproven CRQC.
[/quote]

Nor should it! Protocols have an easier time making its functionality available to everyone at the edges to make their own decisions regarding their risk assessment and threat modelling.

[quote="7d5x9, post:1, topic:3980"] 
This is precisely why some post-quantum migration discussions have supposed a phased roadmap: introducing a conservative but operationally rigid primitive in the near term as a fallback within a transitional output type (P2TRv2), while reserving a dedicated, ECC-free output type (such as P2QR) for a more flexible post-quantum scheme as cryptographic research matures over the medium to long term.
[/quote]

Fully supportive of all of this in the medium/long term. My suspicion is general crypto agility will be required for ongoing maintenance of Bitcoin, and this will not be the final migration. Charitably I could extend that this migration in particular is the most important because we are porting 17 years of Bitcoin's history and cryptographic assumptions into this new output, but I believe both proposals sufficiently enable this migration. Any migration is the most important next step.

[quote="7d5x9, post:1, topic:3980"] 
If all of ECC is broken, we would have to make a network-wide migration to SHRINCS and begin using it for all economic activity until a more compelling scheme is adopted. **This is the nightmare scenario.**
[/quote]

While I agree it is the nightmare scenario, it is the one in which I am personally assuming is in our not too distant future until shown otherwise. My risk tolerance for Bitcoin as a protocol is too low to just hope that P-521 is sufficient, and why once we get to the other side of this immediate migration, I'd make the case that different crypto primitives are the chief research concern within the ecosystem. Scaling, functionality, programmability, etc takes a far distant second tier of priority for the time being (in my personal opinion).

[quote="7d5x9, post:1, topic:3980"] 
To be clear, paternalism is a normative stance about authority: restricting someone’s autonomy for their own good. Waystone’s core premise is a descriptive claim about cryptography and network dynamics. A threat assessment can be mistaken, overstated, or insufficiently evidenced, but it cannot be paternalistic. Nor can protocol designers abstain from judging risk under incomplete information (e.g. all cryptographic primitives are adopted with incomplete proofs of hardness).

The specific question network participants should ask themselves is: if secp256k1 had a significant degradation in its security and it was backed up by verifiable evidence, would you still feel comfortable adding it to this new output type?

My own answer is that I would be extremely hesitant to do so.

This reflects my understanding of the development philosophy Bitcoin has historically adopted and which I hope it preserves going forward: the fact that a cryptographic primitive is supported in an existing output type does not, in and of itself, entitle it to inclusion in a new one if we no longer have sufficient confidence in the security properties it supplies. **If one wants to make the charge of paternalism, let it stand here.**
[/quote]

As an observation, the changing of our Elliptic Curve is unprecedented. While Taproot switched out ECDSA for Schnorr, there are reasonable tradeoffs between both (such as HSM support vs Security Proofs & Key/Signature Aggregation). We are in unprecedented territory in my view.

Every participant of the network joined it under the premise that secp256k1 is secure. While yes, threats can not be paternalistic, the prescription in what to do to respond to a threat can be seen as this. To update that assumption network wide without sufficient observable evidence is where this entire disagreement rests, and where the calls of paternalism (which I personally have not used to my knowledge) come from. 

[quote="7d5x9, post:1, topic:3980"] 
So yes, we all must be principled in our skepticism. But we cannot be complacent. In the balance of some credible but unverified rumors and the rise of the LLM-assisted ACA, I believe we owe it to ourselves to be reasonably conservative.
[/quote]

I don’t think there is complacency. In support of this I would point to the fact that in just over 3 weeks Bitcoin has coalesced around such a narrow remaining open design decision. Both new cryptographic primitives of SHRINCS and P-521 aren't being contested by the hashstone proposal, there is agreement to add new schemes for the optional protection of coins. I would say most of the AI skeptics rest in the Hashstone side, with myself probably being more wary of LLM Assisted ACA than even most Waystone proposers given my concern of P-521 & sharing XPUBS (still coming below).

(As my own aside, all else being equal I would rather we as a community rolled our own curve instead of P-521. I respect that in the short order this activation is to occur, we are looking for curves which are standardized and have strong general support of libraries to facilitate an easier migration. My preferences are not sufficient to block an upgrade)

I'm going to sound like a broken record, but it's the main disagreement here so I'll just repeat it. I just don't think my personal risk assessments should sit within consensus with the current information landscape present today.

[quote="7d5x9, post:1, topic:3980"] 
I understand that soft forks are hard, and I do not mean to trivialize it. I also understand that for those who want the security of Waystone’s new cryptosystems in the mean time would have to meaningfully change their workflows to adopt it, and this has a cost. Going back to bare secp256k1 after hybridizing seems unusual and costly. But again, we have to calculate risk here, and that risk calculation is one which possibly holds Bitcoin in the balance.

My last sentence here carries an assumption. That allowing bare secp256k1 in a script path holds some measure of systemic risk to Bitcoin. This is a significant point of contention and brings me to the second point regarding the cover-of-hashes.

I think a protocol analogy is useful here. As others have said, protocol upgrades always account for systemic risk. It’s why many were against unbounding or significantly increasing the block size, for example.

But let’s use a more specific example. Let us pretend as though we introduced some novel encumberance (e.g. introspective covenant) to Bitcoin. A non-trivial portion of UTXOs moved to it. Thereafter, it was somehow broken and users were wiped out. And to be clear, this is not an application-level implementation failure (e.g. the ETH DAO bug). This is a bug in the encumberance itself. Such a bug could create systemic uncertainty about the Bitcoin protocol and the assumptions on which it is developed. Is this a recoverable scenario? I daresay it’s unclear, especially if it wiped out a large custody or ETF provider.
[/quote]

First, I would not put the ETH DAO bug and introspection in the same category of problem. The DAO bug only had deeper systemic consequences because of the "irregular state change" the protocol did to undo that transaction. That was the credibility kill shot, not the hack itself. As for covenants, the nature of bitcoin script and the op codes proposed with it up to this point show a much more narrowly defined space of security and threat modeling that allow us to conceptually wrap our arms around those concepts. It's also not on the table today for discussion, so I'll drop it for now.

This is an interesting thought process though, I've encountered it multiple times as these conversations go deep enough. I am of the mind that the only thing needed for long term credibility of the protocol is to have a new output type activated on short order, as the longer the window for migration is available, the more users of Bitcoin will be able to update their security to match their preferences. The credibility of Bitcoin today is strictly a function of how long a new output type is available prior to some possible break of secp256k1 in the (maybe not so distant) future.

It's important enough I think it bears repeating: **In my opinion, the continual integrity of Bitcoin as a protocol is a function of providing the longest migration window possible before a possible break is introduced.**

There will be millions of bitcoin which won't make the migration, purely based on vibes, the amount of bitcoin that would be lost due to P2PK/reused addresses on existing output types will dwarf the amount of marginal users who migrated to P2MR, or had reused secp leafs.

[quote="7d5x9, post:1, topic:3980"] 
I also understand that with the correct discipline, pre-spend commitment hiding can offer meaningful security in the context of P2MR. I also understand that secp521r1 could fail in the same way as secp256k1 (but again, we cannot solve for every failure at once, and without tripwire we have less flexibility in that scenario).

The question I pose is this: if you were to imagine yourself as a non-technical Bitcoin user who used Bitcoin in the historically acceptable paradigm and suddenly lost funds, how would you feel?

To this, I understand folks have said: well, more people will lose Bitcoin through nonce reuse, bad RNGs, and the like. But again, this is a **category error**. If I was a user who lost money through one of these, I could clearly qualify this as an implementation error on the part of an application developer. However, if I was robbed of my Bitcoin even when I used the encumberances "correctly, it is not unreasonable to think that Bitcoin is incapable of offering a security floor. In fact, faulting users for failing to maintain pre-spend commitment hiding holds them to an operational standard that the industry has neither established nor built the tooling to support.
[/quote]

The disagreement I have here is fundamentally three fold:

1. Under my own risk assessment, I have no extra reason to discern why P-521 is going to be secure in the medium/long term short of vibes everyone else is drawing their own risk assessment. All which can be said to counter this point is vibes prevailing in another direction, if we had certainty in the future this entire debate would not be taking place and we'd all be operating from shared heuristics. If we had shared heuristics, we wouldn’t be having this narrow debate.

2. This carries within it an assumption that every existing user of Bitcoin up to this point who has used secp256k1 and has reused addresses, used P2PK, shared their descriptor/xpub, etc is currently under threat, and the moving of their coins without migrating to a non secp spending condition had the protocol "fail them". Self custody of Bitcoin is a serious responsibility, and no amount of putting up guardrails is going to prevent harm to users in all circumstances. In an ECC break which is of the category we are all gravely concerned about (batchable with precompute lowering the marginal cost for each key to be in reach with practical hardware constraints), there will be millions of coins lost, and I do not think that this impacts the integrity of the protocol.

3. Responsibility is always ultimately belonging to the user. If we want to semantically guarantee every time someone uses Bitcoin (in actuality, Bitcoin Script) it will reach some standard of security, we should go back to a pure whitelist system in which scripts of a certain construction are allowed.

**I see no sustainable way of credibly continuing the Bitcoin experiment without laying ultimate responsibility for the safeguarding of UTXOs in the hands of the user.**

[quote="7d5x9, post:1, topic:3980"] 
**Hybridization is mostly a bounded engineering and upgrade problem that is concentrated to developers, hardware vendors, and a discrete migration. Pre-spend hiding requires an ongoing, ecosystem-wide change in operational discipline from every wallet, custodian, and end-user. There is a fundamental asymmetry here.**
[/quote]

I concur with the first half of this assessment. The latter part though I disagree with. @zkchesterton brings it up as a reply:

[quote="zkchesterton, post:3, topic:3980"]
For this reason, which ever address we get, I will personally be recommending to anyone that will listen to consider address reuse / xpubs for both 256k AND 521r as an existential risk, and will be advocating for a ecosystem-wide migration to a set of practices and standards that help to minimize this behaviour. I am very confused as to why so many people in the Waystone camp are so loath to agree with this position as it seems to me to be obviously the maximally responsible thing to do.
[/quote]

I agree with this. By my own judgement, this has to be the appropriate risk posture to take going forward as it relates to xpubs/address reuse (unless you have a required SHRINCS key on each leaf). Since we are all working off imperfect information, I see no limiting principle today that can let us confidently say P-521 remains safe while secp256k1 falls on a long enough time frame.

Once the xpub/descriptor is shared, you have to be able to underwrite until a migration off that wallet that the information shared does not impact the security of the funds, which I have a hard time saying is the correct position to take. It goes back to one person's risk heuristics with imperfect information being advocated for over someone else's. Everyone is welcome to make their own assessment. Maybe it speaks to my own paranoia in the acceleration of cryptanalysis with AI, but I don't feel comfortable long term saying that it is ok let p-521 xpubs float around with the security assumptions we have had up to this point.[^2]

You can see this risk posture starting to already take form prior to any activation. [Galaxy tracked](https://www.galaxy.com/insights/research/bitcoin-migrations-distort-onchain-metrics) 1.59 million BTC moving from addresses with exposed pubkeys to fresh addresses across six migrations between late October and December 18. Binance (526,000 BTC) and River (32,000 BTC) accounted for roughly **558,000 BTC** between them.[^3] We’ve even seen 407 individual P2PK coinbase UTXOs from 2009 and 2010, representing 20,350 BTC, migrate to hash-protected outputs after sitting dormant for upwards of 16 years.[^4]

[quote="7d5x9, post:1, topic:3980"]
It is also not lost on me that migration speed matters. The removal of bare secp256k1 could make the migration slower (and some may never migrate). This argument is difficult to pin down one way or the other, as it’s more vibes based. My personal belief is that those responsible for other’s money will rise for this occasion, even at the cost of some implementation complexity born from hybridization. I have no proof of that. Again, just vibes.
[/quote]

I think this is the correct assessment, I have a bit more than vibes from informal conversations I've had amongst custodians in the ecosystem. Every large custodian will face economic pressure to use the most robust cryptographic tools available. Further, the unit economics of operating omnibus accounts will make the extra transaction size overhead trivial parts of the transaction economics.

As a small player, I can share that it's certainly AnchorWatch's plan regardless of the proposal to move away from lone secp256k1. We will provide migration services for any existing customer. It is too premature to talk details as the proposals have not been finalized, but I'll be contributing a lot of time and resources to help facilitate the development and review of rust-bitcoin, rust-miniscript, and bitcoindevkit which we rely on to not only help our migrations, but the larger wallet ecosystem.

There’s a limit to what we can take on for a customer. We underwrite our ability to help safeguard their bitcoin. Our insurance [expressly excludes losses from a break in Bitcoin’s cryptography](https://www.anchorwatch.com/blog/standing-on-our-business-anchorwatch-insurance-policies). A homeowners insurer can underwrite the risk of a fire in your kitchen while excluding a nuclear blast that destroys homes across hundreds of square miles, we follow the same principle.

Custodians have a duty of care to their customers. We also have dedicated teams working on Bitcoin infrastructure full time. Even allowing for [the hardware constraints we face](https://delvingbitcoin.org/t/sok-waystone-hashcover-and-hsm-support/3833), I think the people we ought to spend the most time thinking about here are **those who custody their own bitcoin**. Those who use custodians will have the problem managed for them.

Above all else, I think a new output type being activated is the most important thing we can do in short order. I think the biggest factor in reducing the systemic risk outlined in this post is how much time people have to migrate before they need to.

[quote="zkchesterton, post:3, topic:3980"]
At this point I actually disagree with the premise that Waystone is the more conservative proposal, the most obvious indication of this is that it takes more assumptions re: whether, and under what timelines these various breaks may occur, and the upshot of which is that for as long as we remain in the fog of war where 256k is not demonstrably unsafe, Waystone places increased pressure on blockspace in a world in which we are all rooting for blocks to fill up with migration txs.
[/quote]

This is a common disagreement I've seen as it relates to the different proposals. Some open questions I have.

In peacetime, before we see a break in secp256k1, how much does the expected cost of *spending from* this new output type factor into their willingness to migrate today?

In wartime, where secp256k1 has been shown to be practically attacked, there will be a flood for the exit no matter how hard we push migration efforts ahead of time (people procrastinating is not something we can design around). At this time, if you have not migrated, you are secured only by secp256k1 alone. Are publicly broadcasted funds at risk? Will we see a spike in private mempools as a result? I'd argue in some ways this is actively disenfranchising bitcoin users explicitly because of design decisions made by the Waystone proposal.

We got a preview during the Coldcard entropy bug on private mempools being picked up as a security hedge.[^5]

Alternatively, if funds were already migrated under Hashstone, people are able to spend from that other leaf using additional cryptography, without undue pressure of a migration transaction and using private mempools to protect their funds. 

[quote="real-or-random, post:2, topic:3980"]
Putting a price tag on an attack and determining a reasonable safety margin is an incredibly hard problem. Then security is no longer a property of the design of the system itself. It becomes a property of the attacker you have in mind. 
[/quote]

I agree it is a difficult problem to assess at a protocol level, because there is no one right answer, especially given no one knows the details of the alleged weakness. I very much empathize with the extending of the maximally paranoid and conservative approach by not letting it be an option at all. The issue I still see is the assignment of any one person's risk calculations on imperfect information and that being the boundaries that are settled in consensus. 

To distribute the risk making decisions to the individual end users enables the ability to let each person make their own risk calculus, which is a solution which scales much easier, with maximal flexibility going into the uncertain future we all face.

To further add to your point on the untenable nature of trying to have design considerations around an amorphous "attacker" versus protocol assurances, what might be a "low value" UTXO today may not be one in the future while price appreciates, or more efficient hardware gets cheaper.

As you acknowledge in [your footnote](https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/2), where to draw the line is still a judgment call. As I've shared above, I'm already moving away from lone secp256k1 upon the new output type being activated. **My case is to preserve a choice within the protocol even if I have no intention of using it for cold storage. I do not profess to understand someone else's risk assessment better than they do.**

I wanted to get this post out before the holidays, excuse me if it takes me a couple days to step away and be with family before picking it back up.

Mery Christmas Everyone 🎄


[^1]: [BIP 141](https://github.com/bitcoin/bips/blob/79c931ea252c154f3afee2e2ca2c174f329e97cc/bip-0141.mediawiki)

[^2]: [BIP 32](https://github.com/bitcoin/bips/blob/79c931ea252c154f3afee2e2ca2c174f329e97cc/bip-0032.mediawiki) was designed with express intent of sharing XPUBs to third parties. [BIP 360](https://github.com/bitcoin/bips/blob/79c931ea252c154f3afee2e2ca2c174f329e97cc/bip-0360.mediawiki) makes almost the opposite case here, and the P2MR proposals to my understanding are close to the design of BIP 360, so I think it is difficult to reconcile going to a P2MR construction while saying public keys/xpubs are still public.

[^3]: [Glassnode](https://quantum.glassnode.com/) reports a net decrease of 1.61 million BTC with exposed pubkeys in the past month. This leaves 3.72 million BTC still exposed through address reuse.

[^4]: [Mempolitics’ on-chain analysis](https://mempolitics.com/story/satoshi-era-p2pk-two-more-2010-rewards-moved-dec-16-mined-oct-and-dec-2010-first-405-unspent-at-980869-2026-12-19/) identified 407 coinbase txs from 2009-2010 being spent between December 3–16, 2026. See also [ChainQuery’s independent analysis here on Delving](https://delvingbitcoin.org/t/unmigrated-coins-getting-the-data-on-the-table/3834/15).

[^5]: [MARA reported](https://foundation.mara.com/articles/10k-bitcoin-rescued-out-of-coldcard-multisigs) that over 10,000 BTC moved out of affected multisig wallets through Slipstream. This was localized to one hardware wallet vendor's issue, there is no reason to believe this would not surface again with a secp256k1 level degradation of security.

-------------------------

hugomofn | 2026-12-24 01:38:12 UTC | #32

Appreciate the thoughtful breakdown of the underlying premises here.

[quote="7d5x9, post:1, topic:3980"]
this is not a standard we have set. We derive great value from watch-only wallets, for example. People reuse exchange deposit addresses. L2 users share public keys. These are deeply deeply embedded assumptions.

I am not saying they can’t change. But to build a new output type with the assumption that they will or must change workflows in short order changes the shape of the migration. Compare this to the introduction of hybridzation in your workflow. Which do you think is harder to change?

[/quote]

One premise I want to challenge is the assumption that bad operational practices can't be fixed. Address reuse is a good example.

For years, the community framed address reuse almost exclusively as a **privacy** issue, not a **security** one. Terminology didn't help either: Bitcoin borrowed the term "public key" from general cryptography, where "public" implies it's harmless to broadcast to the world. In the context of Bitcoin, however, keeping public keys hidden behind a hash provides a meaningful layer of defense, despite the name.

As a result, many users and services (notably exchanges) operated under the wrong mental model, shaped in large part by the community's own framing.

This year's security incidents changed that, showing clearly that address reuse weakens security for both single-sig and multisig wallets. Coldcard's weak RNG let attackers match exposed public keys on spent multisig addresses against cracked seeds, while Ledger's biased Taproot nonces allowed private key recovery when repeated spends accumulated on the same address. Even before factoring in classical ECC weakening or quantum threats, these incidents made two things clear: address reuse is a **security** issue, and keeping public keys hidden is a clear net positive for security.

Once users and custodians see a direct threat to their funds, they act quickly. **In December alone, nearly 1.6M BTC moved out of reused addresses.** That directly challenges the assumption that bad practices are unfixable. The pessimism around user habits treats past behavior as permanent, ignoring that people only recently learned this is a real threat to their funds rather than just a privacy preference.

The same applies to the concern around xpub sharing in multisig. Sharing xpubs with trusted cosigners is a very different threat model from broadcasting public keys to the entire world on-chain, and I have seen many people make this category mistake. Going forward, multi-party multisig setups can treat xpub privacy as a shared responsibility across the quorum and raise every cosigner's operational security, such as running the wallet coordinator on a dedicated, locked-down device and keeping descriptor backups in encrypted, tamper-resistant storage. That significantly cuts down the attack surface and lowers the odds of leaked xpubs.

More broadly, I expect these habits to improve quickly: more wallets adding loud warnings and safe migration tools for reused addresses, exchanges rotating funds to fresh addresses more regularly, and a wider baseline understanding that keeping "public" keys hidden is good security hygiene. On our end at Nunchuk, we just shipped local [reused-address warnings, migration tooling, and BIP-138 encrypted descriptor backups](https://nunchuk.io/blog/reused-address-warning) to help push these practices forward, and I expect other wallets to do the same.

-------------------------

xstoicunicornx | 2026-12-24 04:13:32 UTC | #33

[quote="pzafonte, post:16, topic:3980"]
**a)** What degree of verifiable degradation in the security of secp256k1, if any, would be sufficient for you to support introducing a new output type that excludes standalone secp256k1? Would you apply a different standard to disabling an existing spending path?

[/quote]

I would never consider disabling an existing spending path, and as such I don't quite see the benefit to excluding secp256k1 only path on a new output type either. If secp256k1 was trivially broken then I wouldn't fight to keep it on the new output type, but in that scenario bitcoin is pretty much dead already because secp256k1 broke before we decided on a pq softfork design.

[quote="pzafonte, post:16, topic:3980"]
**b)** Under what circumstances, if any, would you consider widespread reliance on a compromised cryptographic primitive to constitute a systemic risk to Bitcoin, even if every individual relying on it had knowingly and voluntarily accepted that risk?

[/quote]

I may be getting a bit too specific, or maybe not quite answering the question you asked, but I don't consider widespread usage of secp256k1 as one spend path among other pq spend paths in hashstone to be a systematic risk in any way. Unless the secp256k1 spending path is revealed, these outputs are not vulnerable to the secp256k1 break. Any users that use secp256k1 exclusively in hashstone would have never migrated to pq schemes under waystone anyway. The only truly systemic risk I see to bitcoin is if secp256k1 breaks before either waystone or hashstone are activated.

[quote="pzafonte, post:16, topic:3980"]
To me that’s the question, if we can’t establish even rough consensus on what would constitute a break or what we ought to do in the event of one, I’m curious what gives us confidence that we’ll be able to do so once it happens.

[/quote]

I think one of the reasons I align with hashstone is specifically because it recognizes that establishing rough consensus on what would constitute a break is nearly impossible and instead opts to allow each user to judge that for themselves. Moreover, the moment in time when this question becomes relevant is after we confirm an actual break of some sort, by which point we ideally should have already activated pq softfork. We have to make the decision on how to move forward blindly. And thats the best case scenario, because the alternative is that we acted too late.

-------------------------

Phlebas | 2026-12-24 07:54:02 UTC | #34

[quote="conicalflask, post:21, topic:3980"]
They do not need to be public if there is not yet a signature to verify.
[/quote]

Exactly. By all means, keep them private for as long as possible. That’s good advice at the moment.

But I don’t want people to have to send a tx and hope an AI won’t crack the key while the tx is in flight. Some low-fee txs can go weeks without confirming.

If Bitcoin in the end has to rely on a key being safe to reveal for ten minutes when it could be cracked in two weeks or a month, I’m out.  It should take trillions of years.

[quote="conicalflask, post:21, topic:3980"]
They are also simply not possible in most PQ schemes, and unless our plan is to cross our fingers and hope, we will need to reduce our dependence on them regardless.
[/quote]

I hope we can keep something like xpubs in a future PQ scheme. I see Waystone as an intermediate step, with P-521 for everyday spending and SHRINCS as a fallback, until we have a compact PQ scheme with the wallet features we need.

-------------------------

AntoineP | 2026-12-24 09:54:58 UTC | #35

Good writeup. I agree with you it would be more productive to discuss the goals rather than keep arguing about specific designs that are downstream of these goals.

In particular, i believe much of the disagreement with Waystone is rooted in a rejection of the premise that the security of cryptographic primitives widely relied upon is a shared property of the system. Unfortunately, this is also the line of reasoning used by coin grabbers to try and justify a misguided freezecoin, which leads some to reject it outright on that basis alone.

But accepting that framing does not force one to accept the freezecoin conclusion, quite the opposite. One can recognize that weakening the cryptography securing every single user of the currency could trigger a spiraling loss of confidence in the system, while recognizing that confiscation would have precisely the same effect.

Conversely, rejecting that framing merely because others use it to justify a conclusion we reject risks jeopardizing our chances of addressing an existential threat.

[quote="7d5x9, post:1, topic:3980"]
By omitting a standalone secp256k1 path, the output type’s assumptions are visible on-chain.
[/quote]

I'd like to comment on that, since many have interpreted onchain observability as a design goal of our proposal, or as the primary reason for not including a standalone secp256k1 option.

The design goal was always to provide a means of averting a catastrophic loss of confidence in Bitcoin should the security of secp256k1 weaken. Being able to measure migration onchain helps achieve that goal but is not strictly necessary.

I personally believe the stronger reason for not including a standalone secp256k1 option is the risk of a sham migration. Adopting the new output type with a secp256k1-only spending path would be the path of least resistance, while actually addressing the systemic risk would require migrating again to the same output type, this time without that spending path. Each individual user would be incentivized to delay that second migration, potentially well past the point at which Bitcoin’s continued reliance on secp256k1 could trigger a spiraling loss of confidence in the system.

This is why i find baffling responses like "but i personally just want to keep using secp256k1". Yes, that's the point! We are all individually incentivized to do so, while having an interest in everyone else not doing so. And this is precisely why we agree to constrain ourselves through consensus rules.

In response, some have pushed back on "output discrimination" grounds: onchain observability would strengthen the case for freezing old coins by making them identifiable as "legacy". That's plausible, but I think it's imprecise. What strengthens that case is not observability itself, but the migration of economic activity away from reliance on secp256k1. In other words, the very migration necessary to address the systemic risk.

We can't refuse to address an existential threat to Bitcoin just to spite freezecoin enjoyers. Moreover, that same migration weakens the freezers' case by reducing the very risk they would invoke to justify a freeze.

-------------------------

zkchesterton | 2026-12-24 10:48:38 UTC | #36

[quote="zkchesterton, post:22, topic:3980"]
The Hashstone camp en masse hold that it is true both that a sudden and significant reduction in 521r’s security is sufficiently plausible AND it makes sense to have it as a branch, and we also apply the exact same assumptions to 256k as of this moment.

[/quote]

I am a broken record at this point, but IMO the most important distinction between Hashstone<>Waystone when it comes to positions that could mean people either losing or keeping their coins is that Waystone folks are refusing to accept the fact that the maximally responsible thing to do here is operate under the assumption that 256k AND 521r key reuse are in the same qualitative risk category as key reuse for stateful SHRINCS, seemingly purely because "it's going to suck to actually act on this position".

Conceding the possibility that SHRINCS will be necessary but recommending that 521r naked pubs are safe is not just an obvious logical contradiction that signals incompetence in clear thinking, it is one that is **massively irresponsible** to people that delegate their security assumptions to the kinds of people promoting it.

The two "steel men" positions you highlighted of "waystone helps freezers" and "screw you I like 256k" are in fact complete straw mans of our position at this point, and it's been several days since I have seen anyone serious in our camp try to use them, in fact I think it may have been you that convinced me on twitter that the freezing argument is illogical and caused me to drop it.

Please take the time to read some of our arguments in this thread closely and engage, in particular Rob's thesis that I happen to know he spent 6 hours on:

[quote="Rob1Ham, post:31, topic:3980"]
Up until now, I have avoided posting on Delving during the latest conversations around a possible soft fork to allow the serious substantive debates to take place and avoid contributing to the noise while folks work through the serious challenges that lay ahead for Bitcoin. I was asked to visit this post specifically so I’ll swing by.

[/quote]

We have all been desperate for this debate to start actually being had at a serious and careful level where we actually try to understand each other's arguments, which is why I'm so relieved that this new thread exists, thanks again to the **[7d5x9](https://delvingbitcoin.org/u/7d5x9)** for getting us started.

-------------------------

AntoineP | 2026-12-24 11:11:20 UTC | #37

[quote="AdamISZ, post:5, topic:3980"]
So it’s not only that we don’t know what the attack is (that is the main point, including the (remote) possibility it’s all an elaborate falsehood and there is no attack) but also we have new algorithms never used before in this 17 year running system (as Adam Back used to put it "it’s like doing maintenance on an airplane while it’s still in the air). I do believe conservative advocates for having the “no dependence on new algos” fallback.
[/quote]

As another commenter said, i don't think that, narrowly interpreted, it is a valid an argument against Waystone, or even our earlier proposal, since both offered an option with "no dependence on new algos".

But a broader interpretation of that argument points to what i consider the strongest criticism of Waystone. Since this thread is for discussing goals, i think it would be worthwile to lay it down plainly.

In earnest, i think a push back against addressing the P-521 risk with the hybrid option would be the following.

> Waystone authors propose addressing a potential weakening of secp256k1 as a systemic risk. The goal is to migrate economic activity away from secp256k1, potentially in the near term. SHRINCS is not a near term solution for the vast majority of users. Their proposed output type offers both a standalone secp521r1 and a secp521r1+secp256k1 hybrid option. In all likelihood, the standalone secp521r1 option will be the one adopted by the vast majority of the economy. Therefore it's unfair to present the hybrid as mitigating the secp521r1 risk for some isolated users: its risk would be systemic, like secp256k1's today.

Our [earlier proposal](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) addressed this with the narrow disabling (enshrined in consensus via Tripwire): coins were expected to mirror their P-521 spending paths with equivalent SHRINCS paths. If a few years down the road P-521 turned out to create a systemic risk, the 521 leaf version could be disabled. That mechanism is far from infallible, but it's the best one we know to address this risk without getting into confiscation territory (which brings its own set of systemic risks anyways).

Unfortunately, we had to [drop](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) that part of our proposal in what became Waystone, which made this criticism much more salient. The introduced cryptographic assumption now requires action from each individual user to remove, and the migration of the economy becomes a bet between the security of secp256k1 versus that of secp521r1.

In fact, i believe arguing for dropping the standalone P-521 option at the same time we dropped the Tripwire would have been a much more compelling criticism than the various strawman arguments about paternalism we've seen. This would, provided the economy does migrate, swap the systemic assumption from secp256k1 to secp521r1+secp256k1, at some migration and bandwidth cost over doing solely secp521r1. I think it's a reasonable tradeoff to argue for, especially from someone skeptical of a secp256k1 break, or skeptical of the security of secp521r1.

That being said, we need to keep in mind that there are no good options here. We have good reasons to believe the security of secp256k1 may already be severely weakened, or may be very soon. Rushing the economy to migrate to secp521r1 without definitive proof is far from ideal, but we cannot count on an attacker to kindly provide us with that proof while leaving us enough time to deploy a soft fork and have the vast majority of users migrate before confidence in the system collapses.

One may argue we should stay on secp256k1, but i think @real-or-random made a compelling case against this in [his post](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588). Others may argue we should instead migrate to secp256k1+secp521r1, as discussed above. But ultimately, we need to pick *something*. Any option is a gamble, which is forced on us by external factors.

I believe the worst outcome would be for Bitcoin to become systemically vulnerable to a break of *either* curve, whether through a persistently incomplete migration of economic activity or through a migration output type that encourages the creation of pseudo-migrated outputs vulnerable to either break. We would fail to address the existing systemic risk, and introduce a new one on top.

-------------------------

Specter1 | 2026-12-24 12:17:25 UTC | #38

[quote="AntoineP, post:37, topic:3980"]
Others may argue we should instead migrate to secp256k1+secp521r1, as discussed above. But ultimately, we need to pick *something*. Any option is a gamble, which is forced on us by external factors.

[/quote]

What I struggle to see is how much additional protection we actually gain from requiring secp256k1 alongside P-521, unless we consider it reasonably likely that P-521 could become vulnerable before secp256k1, whether due to the curve itself or its implementation.

If we're concerned about a breakthrough that affects both curves regardless of their size, the hybrid wouldn't help us much in that scenario either. But so far, I haven’t seen any evidence suggesting that curves larger than 256 bits face the same immediate threat. I’m all for being paranoid when it comes to Bitcoin security, but even paranoia should have some basis in evidence.

I was initially quite supportive of the tripwire, but one thing that has always bothered me is that we have no guarantee that anyone capable of triggering it would actually do so before funds start being stolen.

I would expect the first actors capable of compromising both curves to have considerable resources at their disposal, potentially a frontier AI lab or a nation state. Hopefully, that would leave us some time to migrate through the SHRINCS path, although there's obviously no guarantee of that either.

What I have in mind is essentially a "manual" Tripwire, limited to P2MR. Wouldn't it make sense to have a soft fork proposal to disable ECC spending paths in P2MR fully specified, reviewed and broadly agreed upon in advance, with activation only considered once we have conclusive evidence of a practical break?

Assuming most of the groundwork has already been done, how quickly could such an emergency soft fork realistically be deployed and activated? Are we talking days, weeks or months? The idea would be to minimise the window between the first public disclosure of a practical break and the disabling of the affected ECC spending paths, hopefully before malicious actors have the opportunity to exploit it.

That would of course require wallets to provide equivalent SHRINCS spending paths from day one.

Given how long it's already taking us to agree on this migration, I'd rather have that discussion now than when we're actually facing an emergency.

-------------------------

darioAnongba | 2026-12-24 12:39:22 UTC | #39

Thanks for writing this out @7d5x9 ! helps a lot.

I want to bring an angle that hasn't really been discussed yet (not directly) as I think it could help see things from a new perspective: game theory and capital economics, rather than pure cryptography.

In an earlier thread, @sipa made a point that IMO is at the core of the debate: "*The matter is not what things people can do, but what they will*." He meant it in the context of address reuse and pubkey exposure, which is a fair point. But if you apply that exact same idea to migration incentives under a "fog of war" it gives real strength to Hashstone over Waystone.

The premise is that rational actors do not immediately abandon existing infrastructure the moment a theoretically superior technology appears. Existing tools, hardware, and workflows are specialized, nonconvertible capital goods. Throwing them away is only economically rational when the expected benefit of the new system outweighs both the ongoing utility of the current system and the full capital cost of migrating (sorry for bringing Mises here as I know not everyone adheres to austrian economics). And this is assuming r1 is superior to k1, which a lot of people don't even agree with.

In Bitcoin, 17 years of hardware wallets, HSMs, Lightning infra, cold-storage workflows, and audited libraries are nonconvertible capital built around k1. This is also why the segwit HASH160 vs SHA256 comparison doesn't hold, moving to SHA256 had near-zero capital replacement cost as the entire ecosystem already ran SHA256.

In an environment without proof that k1 is broken, different actors will rationally assign different probabilities to the threat. For a huge share of the ecosystem, the expected benefit of abandoning k1 over unverified warnings does not justify the switching cost.

That is the behavioral reality. Designing around what users *will* do means recognizing as a fact that a massive chunk of the network will not ditch k1 without proof. Trying to force that by banning it at consensus treats their rational calculation as flawed, which is the very definition of paternalism (so saying Waystone is non-paternalistic was incorrect).

Under imperfect information, the "incentive aligned" move is to add p521 and SHRINCS for everyone who prices the risk high enough to switch today, while keeping standalone k1 in P2MR so everyone else has a hidden fallback ready if proof ever arrives and they were wrong. As long as it is rational to stay on k1, you can't force remove it.

-------------------------

zkchesterton | 2026-12-24 14:29:26 UTC | #40

[quote="Specter1, post:38, topic:3980"]
What I struggle to see is how much additional protection we actually gain from requiring secp256k1 alongside P-521

[/quote]

AFAICT nothing if you accept the assumptions that I am ascribing to Waystone camp. I don’t know how else to explain why this was even added other than an attempt to dangle 256k in front of the unwashed masses and hope they don’t notice that it might as well not be there? Personally if we had some confirmation that 521r was safe and 256k was not I would be advocating for Waystone with the 256k branch removed entirely.

[quote="Specter1, post:38, topic:3980"]
I was initially quite supportive of the tripwire, but one thing that has always bothered me is that we have no guarantee that anyone capable of triggering it would actually do so before funds start being stolen.

I would expect the first actors capable of compromising both curves to have considerable resources at their disposal, potentially a frontier AI lab or a nation state. Hopefully, that would leave us some time to migrate through the SHRINCS path, although there’s obviously no guarantee of that either

[/quote]

If you look at what @sipa et al have been saying recently they are being explicit that the tripwire was intended to never actually go off, in other words not actually be used as an actual low-latency defense mechanism. Instead they are saying that the intention was to incentivize (or coerce depending on your POV) people to actually generate the SHRINCS side. There are currently a bunch of proposals being thrown around for how to achieve an actual low-latency defensive tripwire-like thing that works in an opt-in manner with either scheme as proposed today, and it sounds like your “manual tripwire” is roughly in this ballpark.

[quote="Specter1, post:38, topic:3980"]
Assuming most of the groundwork has already been done, how quickly could such an emergency soft fork realistically be deployed and activated? Are we talking days, weeks or months? The idea would be to minimise the window between the first public disclosure of a practical break and the disabling of the affected ECC spending paths, hopefully before malicious actors have the opportunity to exploit it.

[/quote]

This entire issue is addressed by actually accepting the brute fact that Hashstoners are beating the drum on: namely that we must get as deadly serious about address reuse for all EC pubs right now, just as we are already in total agreement that we have to do with the stateful side of SHRINCS.

Once you accept this, two things follow:

1. it is COLOSSALLY irresponsible to recommend to users that 521r reuse is safe before we know to what extent and under what timelines that is actually true, and is in fact so OBVIOUSLY illogical to do so while simultaneously promoting a SHRINCS path that it is signaling to the world that we aren’t capable of basic first principles thinking. I already am getting DMs from relatively untechnical people who began as totally agnostic on this debate who are now worried that bitcoin core devs are capable of such obvious cognitive dissonance.

2. the entire argument for arbitrarily drawing the line between 256k and 521r without a concrete knowledge of the degradation in security COLLAPSES, because if you assume all blocks are full of txs to and from new address (which we both hope for), then removing the possibility for 256k sigs (enforcing bigger sigs) in the interim (of unknown duration) between activation and when 256k hypothetically becomes concretely unsafe SIGNIFICANTLY INCREASES THE MIN TIME IT WILL TAKE TO MIGRATE TO THE NEW ADDRESS TYPE.

It’s the holidays and I want to give guys like @AntoineP the benefit of the doubt here, but IF guys like him continue to so obviously just ignore these points and selectively respond only to points they think they have better arguments against, then I’m asking all of the fence-sitters and people in Waystone I see inching in that direction to PAY ATTENTION to this behavior, and to ask yourself if this is the kind of behavior that you would want to see in someone you delegate trust to during this unprecedented time of uncertainty and paranoia.

-------------------------

btchodler | 2026-12-24 14:44:59 UTC | #41

This is not how I understood the tripwire. From the earliest threads mentioning tripwire, it was already clear that the tripwire is there to make a future ECC disabling non-confiscatory. The idea was that the tripwire didn't have to get triggered but its presence would allow a softfork disabling ECC if it was deemed necessary. So there was indeed an idea for a low-latency disabling.

-------------------------

ajtowns | 2026-12-24 14:50:24 UTC | #42

[quote="AntoineP, post:35, topic:3980"]
This is why i find baffling responses like “but i personally just want to keep using secp256k1”. Yes, that’s the point! We are all individually incentivized to do so, while having an interest in everyone else not doing so.
[/quote]

Huh? The incentive for personally not using secp256k1 is that your funds aren't vulnerable to theft if it's broken. Having the price of BTC stay high if all your BTC is stolen isn't a winning situation.

The disincentive is that switching to p2mr/P-521 (with a hidden shrincs path) is about a 50% increase in tx size/fees. But switching to p2mr/secp256k1 (with a hidden shrincs path) is still about a 25% increase in tx size/fees (so 17% cheaper vs P-521). That's not a very compelling saving, particularly when a significant number of txs are still paying >1 sat/vb while the block min fees are frequently sitting at 0.2sat/vb. (p2mr/P-521+secp256k1 hybrid would be an additional 22% on to of P-521)

I don't think it's likely that many would transition to a p2mr/secp256k1-only path (with no hidden shrincs option) vs staying with p2wpkh or p2tr, given that both requires significant wallet upgrades, costs more, and likely provides no actual benefit. For those who do pay the wallet upgrade cost and include the hidden shrincs path, I'd expect use of P-521 or P-521/secp256k1 hybrid paths would be vastly more common, even if secp256k1-only is an option.

-------------------------

zkchesterton | 2026-12-24 14:51:32 UTC | #43

https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/139

https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/3

just a few examples I could find quickly

-------------------------

btchodler | 2026-12-24 14:56:14 UTC | #44

\>It isn’t expected to trigger; the disabling should be done by the future ecosystem when they judge the threat to be too severe.

Well that's my point. ECC was supposed to be disabled by a softfork if it is deemed too risky/close to broken.

-------------------------

zkchesterton | 2026-12-24 14:57:51 UTC | #45

In that case I’m not sure what you’re disagreeing with how I described it unless you meant to reply to @Specter1

-------------------------

btchodler | 2026-12-24 15:11:21 UTC | #46

Fine. Your paragraph read as if waystone devs never intended to have ECC disabled and the claim that they view P-521 reuse as safe added to that. I agree that the removal of the tripwire makes things seem somewhat inconsistent.

-------------------------

AntoineP | 2026-12-24 16:39:45 UTC | #47

[quote="ajtowns, post:42, topic:3980"]
Huh? The incentive for personally not using secp256k1 is that your funds aren’t vulnerable to theft if it’s broken.
[/quote]

As i say in the post, this is not about having no incentive to move at all, this is about having an incentive to delay your own migration past the point where confidence in the network would be lost if the vast majority of users hasn't moved yet.

As for the snarky comment about the price: nobody here is concerned about "fixing the price". Indeed the short term price may reflect the long term loss of confidence in the currency, but it's merely a symptom, whereas we should concern ourselves here with the cause.

-------------------------

shinobi | 2026-12-24 22:28:57 UTC | #48

[quote="Phlebas, post:34, topic:3980"]
But I don’t want people to have to send a tx and hope an AI won’t crack the key while the tx is in flight. Some low-fee txs can go weeks without confirming.

If Bitcoin in the end has to rely on a key being safe to reveal for ten minutes when it could be cracked in two weeks or a month, I’m out. It should take trillions of years.

[/quote]

What on Earth are you talking about? If a key is crackable in 10 minutes, people would stop using those spending paths. That is literally the entire point of having optionality at spending time...

-------------------------

shinobi | 2026-12-24 22:35:01 UTC | #49

[quote="AntoineP, post:35, topic:3980"]
I personally believe the stronger reason for not including a standalone secp256k1 option is the risk of a sham migration. Adopting the new output type with a secp256k1-only spending path would be the path of least resistance, while actually addressing the systemic risk would require migrating again to the same output type, this time without that spending path. Each individual user would be incentivized to delay that second migration, potentially well past the point at which Bitcoin’s continued reliance on secp256k1 could trigger a spiraling loss of confidence in the system.

[/quote]

This is either a fundamental misunderstanding of, or mischaracterization of, the entire Hashstone model. The entire point of having all spending paths hidden until spend time and doing the work to migrate wallets away from using public keys for balance querying *is so that you **do not** have to migrate on-chain immediately upon some scheme breaking*.

Your coins are safe, at rest, until *you reveal a particular spending path*. Users can just stop using those spending paths (HWWs could even implement an option flag to stop signing for certain paths), and migrate leisurely at their own pace. Generate a new set of addresses and remove the broken scheme, receive all new funds into them. Slowly rotate existing UTXOs change into your new addresses as you spend them. 

This is literally ***the entire point*** of the Hashstone model. Doing away with the dynamic of schemes breaking necessitating a mass network wide on-chain migration to new output types.

-------------------------

Danblitz | 2026-12-24 23:01:10 UTC | #50

[quote="shinobi, post:48, topic:3980"]
What on Earth are you talking about? If a key is crackable in 10 minutes, people would stop using those spending paths. That is literally the entire point of having optionality at spending time…

[/quote]

do you think an attacker will be that stupid to show his hand for a small wallet, he will wait until a big wallet makes one transaction, and sweep binance wallet for example. Btc will crash. Do I have to explain this to you, no wonder your arguments are nonsensical.

-------------------------

Phlebas | 2026-12-25 08:20:24 UTC | #51

[quote="shinobi, post:48, topic:3980"]

What on Earth are you talking about? If a key is crackable in 10 minutes, people would stop using those spending paths. That is literally the entire point of having optionality at spending time…

[/quote]

Of course they will stop using those spending paths, but by then Bitcoin will have lost all my trust. We will never agree on that, but that is the difference for me.

It’s the same point Greg made in the other [thread](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/229).

Hashstone proponents seem to be OK with 
**“some small coins might get stolen, and I’m OK with that.”** 
I am not, even if they are your coins and even if it would not affect the price.

-------------------------

shinobi | 2026-12-25 13:51:30 UTC | #52

[quote="Phlebas, post:51, topic:3980"]
Hashstone proponents seem to be OK with **“some small coins might get stolen, and I’m OK with that.”** I am not, even if they are your coins and even if it would not affect the price.

[/quote]

Here's the neat thing: what happens to my coins is none of your business.

-------------------------

Danblitz | 2026-12-25 14:24:52 UTC | #53

[quote="shinobi, post:52, topic:3980"]
Here’s the neat thing: what happens to my coins is none of your business.

[/quote]

It does, because I might buy your stolen/hacked coins, and I don't want that. Btc loses fungibility without security.

-------------------------

Specter1 | 2026-12-25 14:50:02 UTC | #54

[quote="shinobi, post:49, topic:3980"]
This is literally ***the entire point*** of the Hashstone model. Doing away with the dynamic of schemes breaking necessitating a mass network wide on-chain migration to new output types.

[/quote]

Your model can work for a careful user with a good wallet. But for it to protect the network, software wallets, hardware wallets, exchanges, block explorers and every service that asks for an xpub today would all have to change how they work, and users would have to drop habits they've had for years. Who's going to make that happen? Unless someone is policing bad practices across the whole ecosystem, a lot of users will think their coins are safe at rest when they aren't.

I'm willing to believe you, but then show that it can work now. Can you get the other wallets on board? It would be good to see the major ones say publicly what they think about this and whether they'd actually make these changes. For now, most of this discussion is happening on Delving, and the wallets that would have to do the work have barely been heard.

-------------------------

AntoineP | 2026-12-26 14:17:26 UTC | #55

[quote="shinobi, post:49, topic:3980"]
This is either a fundamental misunderstanding of, or mischaracterization of, the entire Hashstone model. The entire point of having all spending paths hidden until spend time and doing the work to migrate wallets away from using public keys for balance querying *is so that you **do not** have to migrate on-chain immediately upon some scheme breaking*.
[/quote]

It's neither. What you describe requires treating public keys as cryptographic secrets. As i've said multiple times, this assumption may hold for a select few individuals in an emergency situation (though it's a lot harder to achieve than many people here and on X seem to realise), but it is not a reasonable assumption on which to rest confidence in a trillion-dollar system.

-------------------------

zkchesterton | 2026-12-26 14:36:36 UTC | #56

If we had Waystone today, would you **really** be comfortable at this point in time making a public recommendation to all bitcoiners that address reuse and xpubs for 521r should be considered safe?

If so how do you square this with the fact that the inclusion of SHRINCS explicitly assumes the possibility of a world where anyone who trusts you enough to act on this advice will be at extreme risk until they migrate yet again?

-------------------------

zkchesterton | 2026-12-26 14:40:38 UTC | #57

[quote="AntoineP, post:55, topic:3980"]
it is not a reasonable assumption on which to rest confidence in a trillion-dollar system.

[/quote]

a follow on to my above question: this assumption is actually implied by the existence of the SHRINCS path. If SHRINCS ever becomes strictly necessary, a large number of coins/users who did not take this assumption might as well have used p2pk.

-------------------------

AntoineP | 2026-12-26 14:58:37 UTC | #58

[quote="AntoineP, post:55, topic:3980"]
What you describe requires treating public keys as cryptographic secrets. [...] it is not a reasonable assumption on which to rest confidence in a trillion-dollar system.
[/quote]

[quote="zkchesterton, post:56, topic:3980"]
If we had Waystone today, would you **really** be comfortable at this point in time making a public recommendation to all bitcoiners that address reuse and xpubs for 521r should be considered safe?
[/quote]

"I like pancakes"

"So you hate waffles?"

[quote="zkchesterton, post:57, topic:3980"]
this assumption is actually implied by the existence of the SHRINCS path.
[/quote]

No. The motivation for including a SHRINCS signature scheme is to let users migrate to a SHRINCS-only spending policy without being blocked on yet another consensus change. I believe it is the right choice considering we still don't know about the specifics of the attack. For all we know it may threaten all EC and P-521 may itself become weak a few years down the road.

-------------------------

zkchesterton | 2026-12-26 15:10:42 UTC | #59

[quote="AntoineP, post:58, topic:3980"]
“I like pancakes”

“So you hate waffles?”

[/quote]

Come on man...
This is is a completely serious and sensible rhetorical question to ask in this discussion, and one that I might add I have yet to get a single person in Waystone camp to give a non-dodging answer to.

It's a simple question: would you feel comfortable making that public recommendation and if so how can you justify that given the assumptions of the larger proposal?

If you have a good answer to it I would greatly appreciate you telling me what it is.


[quote="AntoineP, post:58, topic:3980"]
For all we know it may threaten all EC and P-521 may itself become weak a few years down the road.

[/quote]

Would seem to imply you are at least somewhat sympathetic to the position of saying the maximally responsible thing to do is to assume all naked EC pubs as unsafe.

-------------------------

conicalflask | 2026-12-26 18:21:43 UTC | #60

[quote="AntoineP, post:58, topic:3980"]
No. The motivation for including a SHRINCS signature scheme is to let users migrate to a SHRINCS-only spending policy without being blocked on yet another consensus change. I believe it is the right choice considering we still don’t know about the specifics of the attack. For all we know it may threaten all EC and P-521 may itself become weak a few years down the road.

[/quote]

Both Waystone and Hashstone support migrating to a SHRINCS-only path without yet another consensus change. You're right that we don't yet know the specifics of the attack. You're right that it *could* be bad enough to threaten P521. That's the exact point being made by zkchesterton.

The *only* practical difference between Waystone and Hashstone is that the former denies those who want to continue to use secp256k1 a fallback SHRINCS spend path. Maybe you *aren't* arguing for Waystone over Hashstone here. If that's the case, saying as much would probably end the arguments you're having immediately.

It seems from the above (correct me if I'm wrong) that you want people to be using SHRINCS as their primary spend path, in which case I'd argue Waystone is worse than Hashstone. The entire argument for disallowing secp256k1-only spend paths on Waystone implies the available constructs (one of which is P521) on Waystone ought to be considered secure. Plenty of the people in these threads arguing for Waystone seem to believe as much, and seem to intend on using P521 without a care for exposed public keys.

I'll be perfectly honest, I don't think such a goal is at all realistic under either Waystone or Hashstone. People will continue to use EC until they have absolutely no other choice. Stateless SHRINCS simply will not function as a primary signing mechanism for Bitcoin unless we massively increase the block size. Stateful SHRINCS is more plausible, but pretty much relies on the same mitigations as secp256k1 under a practical cube root attack, with additional implementational pitfalls for RBF; people aren't going to be rushing to use it without proof they need to.

[quote="AntoineP, post:55, topic:3980"]
As i’ve said multiple times, this assumption may hold for a select few individuals in an emergency situation (though it’s a lot harder to achieve than many people here and on X seem to realise)

[/quote]

Can you explain *why* you believe it's so hard to achieve? Because the vast majority of both coins and addresses are secured behind single-key spend paths for which using a JABOA watch-only wallet for the internet connected side of things is legitimately trivial. Nor is address reuse remotely as large an issue as people have been claiming it to be; the vast majority of addresses in Bitcoin's history were sent from exactly once, and the address-reuser set is dominated by institutions who absolutely *could* avoid address reuse, but have chosen not to (in part, I suspect, because they've been told time and time again that address reuse is purely a privacy concern, and they don't care about privacy).

For single-party multisig, using a single airgapped general purpose computer as one of your signers makes it trivial to avoid ever needing to put your public keys on an internet connected computer. For timelocked recovery and inheritance spend paths, the security model relies on you rotating addresses before the timelock expires already, and in a taproot-like construction, does not require revealing standard spending paths.

It **is** legitimately more difficult (sometimes, potentially even impossible) to avoid exposing public keys in multi-party multisig setups, but that it's difficult in a minority of cases says nothing about the majority. Those engaging in muti-party multisig can, under either Hashstone or Waystone, opt for a pure SHRINCS-only (or hybrid) construction, and *nobody* is telling them they can't. The same is true for simpler constructions for anyone who doesn't feel like they can avoid unnecessarily leaking public keys.

Those supporting Hashstone want the ability to prepare for an EC break right now, regardless of how likely they think it is that secp256k1 will be attackable tomorrow. Waystone denies them that ability, unless they switch to a new EC path, with weak and self-contradictory arguments defending that decision.

-------------------------

shinobi | 2026-12-26 19:56:09 UTC | #61

[quote="AntoineP, post:55, topic:3980"]
It’s neither. What you describe requires treating public keys as cryptographic secrets. As i’ve said multiple times, this assumption may hold for a select few individuals in an emergency situation (though it’s a lot harder to achieve than many people here and on X seem to realise), but it is not a reasonable assumption on which to rest confidence in a trillion-dollar system.

[/quote]

Public keys are inherently no different than private keys in this discussion, they are a piece of material that must be handled a certain way. You are claiming that it is not possible "except for experts users". That is patently absurd, and destroys any logical consistency in your argument.

Private keys must be treated as sensitive data, they must not be leaked or shared with others, they must be handled securely and software designed to make it as unlikely as possible a user mishandles them. ***This is a perfectly functional and tenable reality right now, as without it Bitcoin would have already completely failed***. 

All of that is perfectly tenable, *because software was designed with that goal in mind and crafted the user experience accordingly*. You have not claimed here that the development time to build that is untenable, or a large amount of work (which ***ANY***  of these proposals requires regardless by introducing two new signatures schemes, one of which already inherently necessitates a large departure from the current user experience!!!!), you continue simply claiming *this is not a reasonable expectation for users*. 

I reject that completely as utterly absurd. This fork, regardless of Waystone or Hashstone, already will require a large amount of work from software developers and retooling around a signature scheme that will *already* require a new user experience, a new interface, new behaviors for users to adapt to.

Your line of where that is reasonable and then shifts into being unreasonable is totally arbitrary and ridiculous. 

Through this entire debate, you and many other advocates of Waystone have continuously made inconsistent, logically self-contradictory, and arbitrary arguments like this.

-------------------------

Danblitz | 2026-12-26 20:12:59 UTC | #62

[quote="shinobi, post:61, topic:3980"]
I reject that completely as utterly absurd. This fork, regardless of Waystone or Hashstone, already will require a large amount of work from software developers and retooling around a signature scheme that will *already* require a new user experience, a new interface, new behaviors for users to adapt to.

[/quote]

That's not true, code is cheap now.

[quote="shinobi, post:61, topic:3980"]
Through this entire debate, you and many other advocates of Waystone have continuously made inconsistent, logically self-contradictory, and arbitrary arguments like this.

[/quote]

I don't even know what you are arguing for, but I do recognize the LLM self confident, self assured gaslighting tone.

-------------------------

cykros | 2026-12-26 22:08:27 UTC | #63

[quote="7d5x9, post:1, topic:3980"]
Said differently: consensus is not designed to police user entropy or script design. We do however entrust the protocol to supply us with primitives that can be used correctly. If one believes secp256k1 has seen a fundamental weakening, barring hybridization, it cannot be used “correctly.”

[/quote]

Valid enough. But there's a big "If" there that has not at all been satisfied. As well as what that fundamental weakening looks like. If we're talking about n/3, a secp256k1 leaf behind a private hash is plenty secure. If if is on the other hand an attack with an expensive pre-computation and then nearly free individual key attacks, it of course would be worth abandoning altogether.

As of right now that has been no demonstrated relevant weakening at all let alone substantial weakening.

Waystone may be a fine hypothetical response to a situation we imagine, but it is not an appropriate upgrade in the situation we find ourselves in.

-------------------------

Danblitz | 2026-12-26 23:49:26 UTC | #64

[quote="cykros, post:63, topic:3980"]
As of right now that has been no demonstrated relevant weakening at all let alone substantial weakening.

Waystone may be a fine hypothetical response to a situation we imagine, but it is not an appropriate upgrade in the situation we find ourselves in.

[/quote]

Why don't we proceed with caution then, in a year open models with catch to frontier, we will find out the weakness, then we can add secp256k1 as a leaf for lower fees, especially if fees are high. But once you have it you cannot remove it.

-------------------------

7d5x9 | 2026-12-29 02:13:44 UTC | #65

Thank you all for the replies, I really appreciate the good faith engagement. I still have more replies to sort through and plan to do so in the coming days.

> This is a great post, thank you.

Thanks @real-or-random that means a lot. 

> Putting a price tag on an attack and determining a reasonable safety margin is an incredibly hard problem. Then security is no longer a property of the design of the system itself.

Very well said.

cc @zkchesterton

> I do not think it is responsible at this time in the fog of war to be promoting the assumption that 521r address reuse / xpubs should be considered safe for the forseeable future once we get this address type.

This position has merit. I believe that Waystone is structurally weakened by the loss of a tripwire like construction (TLC).

While TLCs are an imperfect tool, they can offer network participants a mechanism to manage this risk (and it can be used in-depth by those who wish the additional protection of the cover-of-hashes). I genuinely hope both camps reconsider the inclusion of a TLC. I do grant that better designs may very well emerge and I've been thinking about them myself (more below).

> I will personally be recommending to anyone that will listen to consider address reuse / xpubs for both 256k AND 521r as an existential risk, and will be advocating for a ecosystem-wide migration to a set of practices and standards that help to minimize this behaviour.

> As best I can tell, the reason why those people are loath to agree is something like...

Well, I think there are at least two reasons.

One that I didn't touch on is that flexibility of allowing pubkeys to "roam free" is a powerful primitive. It is what inspired taproot and enables many cool protocols. To drop them on the floor and sweep them under the rug would be a tragedy.

I think we can find ways around some of the loss here, but others not. But in times of war, we may need to relinquish our luxuries.

The second I feel reasonably confident in my OP. I believe we can shift our security posture around pubkey handling with enough time. But I think this part of the conversation misses the point: even if we had ecosystem-wide cover-of-hash behavior, it doesn't change the fact that introducing weak cryptosystems into new output types is a bad design decision. It's fine-enough to rely on in an emergency, but making it a required-by-default security posture is papering over the underlying problem. 

That aside, if we were to operate in a security paradigm that depended on maintaining secrecy of our pubkey material until spend time, I believe it to be unreasonable to bundle in the behavior change with an emergency soft fork (lifeboat/recovery forks aside). 

cc @AdamISZ

> It’s not only about your assessment of probabilities, it’s also about your assessment of other people’s assessment (you can try to place that a bit lower but you shouldn’t ignore it, because we need consensus).

Yes, exactly. That's why we're having this conversation!

cc @Rob1Ham

> With the information we have today, even if Hashstone & Waystone had equal guarantees of migration of funds, I’d still support Hashstone.

> We could add standalone secp256k1 in a later soft fork. This introduces a problem though, because the position many on the Hashstone side make is that we have this functionality today, and it requires a higher standard prior to removal. Once it has been removed, this argument no longer holds.

First, I think we need a proper framework for thinking about my proposal (which was admittedly under-specified). Let's put aside for a moment the complexity of designing a social contract around temporarily withholding standalone 256k1 support from a new output type.

In the framework I am describing, a temporary hold on inclusion is **not** a removal.

Consider three distinct scenarios in which we might be discussing the inclusion of some functionality in a future soft fork:

* Functionality that has never existed in Bitcoin.
* Functionality that previously existed in Bitcoin and was deliberately removed.
* Functionality that exists in Bitcoin today, whose inclusion in a new output type we explicitly agreed to defer pending the resolution of some uncertainty.

Scenario one we're all fairly familiar with. The second scenario is what you describe–we remove something with effectively no expected return of the functionality. If it is to be re-introduced, it has to go through significant consensus building (possibly similar to that of a novel primitive).

Scenario three is unique. It's unique because it requires us to do some consensus discovery now (and not can-kicking the decision for a year).

The question we have to answer is not: does bare 256k1 have a place in a new output type? It is, do we have enough information to carrying it forward at this moment? And if not, can we agree ahead of time on how to handle the cases where we do and do not get more information?

> Further, what would reestablish confidence in it to allow it back?

Let's start with the answer to the "easier" question: what would cause us to sufficiently lose confidence in 256k1 as to decide it is no longer fit for new output types?

I say this is the easier question because we can rely on tangibles, for example:

* A DLP proof of a NUMS point on the secp192k1 curve
* A publication of the attack

What troubles me, is that even if we got unequivocal proof, I have observed a number of individuals who have stated they would still argue for the preservation of 256k1 in a new output type. I know this is not your position, but I believe the Hashstone community needs to contend with this internal fracture in its support-base, as news of a weakening could arrive at any moment.

I intend to write a longer treatment on this, but it's something worth note. And for what it's worth, these sort of internal divisions are common in many reactionary counter-fork proposals, and I daresay something you all should be quite careful navigating.

That aside, I can imagine a construction that could codify this social contract in-protocol.

Take tripwire. Tripwire is intentionally hard to trigger and is mostly meant to imply a social contract to disable a given cryptosystem in the future. An interesting (and novel) primitive.

Here we want something a bit different, Not something meant to trip, but meant to **ring**. Like a bell. In this case, the bell is a coordination mechanism. Ringing it changes no protocol behavior.

Call it Bellstone: a minimal bounty output anyone can fund, spent with a front-running-resistant DLP proof of a **secp192k1** NUMS point.

If this bell was rung, we'd agree not to include 256k1 in a new output type. This bell can be extended to have other properties which I describe below. 

I want to be clear, I am not suggesting we have dormant 256k1 code that is nuked by this bellstone. That sort of design has all sorts of footguns. This is a social contract, and nothing more. Also note something very different about this proposition than the classic tripwire: if we assume some cube root attack on 256 bit curves, attacking 192k1 is considerably cheaper to execute. We really want this to be rung if there is a meaningful reduction in security out there.

> But going back to your question, what would re-establish confidence?

One example is that we get details of the attack and it turns out to have galactic constants or be impractical for some reason. Obviously this would come with the cratering of the credibility of the institutions and companies that backed the statements. But, I don't discount that there is **some** possibility of this.

> Is it a year with no change in the state of play?

This seems exceedingly unlikely given the pace at which ACAs appear to be advancing.

But let's entertain the possibility, as I think that teases out an interesting meta. For sake of conversation let's also assume CRQCs have made no noteworthy advancements in the given time frame.

If a year has passed and we've received no affirmative clarity on the underlying security of 256 bit ECC curves, I would say that is in and of itself a meaningful signal. Specifically that the "fog of war" is really a new baseline of crypto-hardness-uncertainty that we need to contend with.

To be specific, the question shifts from "how do we wait out the fog?" to "how do we design Bitcoin to operate inside it indefinitely?"

So, let's say we agreed to the bellstone, activated it, and a year goes by with no new information. 

What's interesting about this sequence is the baseline we've established with bellstone. If we were willing to forgo the activation of secp256k1 in the event the bell was rung, should we also be okay putting bare secp256k1 behind a tripwire with the same parameters? I think so.

And, to boot, many have already shifted their behavior to the cover-of-hashes. 

So this is the sort of framework I would use to think about an in-protocol social contract for a one-year stay on bare secp256k1 inclusion. Effectively a bellstone that evolves into a tripwire in the event it is not rung.

> A fork with just this functionality on its own is weak, and many are opposed to omnibus fork proposals in the past, leaving this a tough one to put back in by my estimate.

I disagree, if we regained confidence and could justify large fee and block-space savings, that is a big win. And, if the energy around this inclusion of bare 256k1 is any indication, people care about this a lot.

RE HASH160 (cc @darioAnongba)

> The cost tradeoff between the different approaches was known exactly.

> The better security option was close to free.

> This is also why the segwit HASH160 vs SHA256 comparison doesn’t hold, moving to SHA256 had near-zero capital replacement cost as the entire ecosystem already ran SHA256.

Perhaps we are speaking from a different principle here. For me, I am operating under the assumption that Bitcoin does/should not carry forward known "critical-path" weakened cryptosystems in new output types.^[By critical-path I mean cryptographic primitives that authorize spends. If they fail or have reduced security, they enable unauthorized spends.] I think you probably agree with me on this.

In the best of circumstances, maintaining this principle is easy. Thankfully, in the context of HASH160, we were offered a very graceful, clear, and low-cost path forward.

If you agree with this principle, what you wrote takes the position: "we only choose to not-preserve known weakened critical-path cryptosystems when it is "sufficiently justified."" From the principle I described, the cryptosystem is either on a critical path or it's not. If it costs a lot to change, that sucks, but it is not something we have control over.

> apprehensions of using only novel cryptography in this transitionary picture

> be required to use P-521 if they want a smallest transaction overhead

Agreed, this is one of the more unfortunate tradeoffs in the decision space. Short of including bare secp256k1, do you have any other ideas?

> While I agree it is the nightmare scenario, it is the one in which I am personally assuming is in our not too distant future until shown otherwise.

Yes, we should absolutely prepare for the worst.

> the prescription in what to do to respond to a threat can be seen as this.

Yes, I agree (as stated in what you quoted) that it is the decision of whether or not to include a given cryptosystem in a new output type can have paternalistic traits.

I included this bit in my initial writeup because I felt the term was being used a rhetorical baton to dismiss Waystone without engaging with its underlying threat model.

> I don’t think there is complacency.

Agreed, that word doesn't capture the spirit of what I was trying to communicate.

> I just don’t think my personal risk assessments should sit within consensus with the current information landscape present today.

Can you explain what you mean by this? Both proposals make a risk assessment, so supporting one or the other (or neither), implies buy-in to the risk assessment.

> First, I would not put the ETH DAO bug and introspection in the same category of problem.

I think there is a minor misreading here. I said it is **not** like the ETH DAO bug. I brought it up mainly because it was such a massive incident at the time and was at the application layer as opposed to the protocol layer to clarify the distinction I was making.

> The credibility of Bitcoin today is strictly a function of how long a new output type is available prior to some possible break of secp256k1 in the (maybe not so distant) future.

I strongly disagree with this characterization. It lumps in speed with credibility. I don't think I need to clarify that of course we can make a bad but quick migration (ignoring any specific proposals in current discussion).

> Under my own risk assessment, I have no extra reason to discern why P-521 is going to be secure in the medium/long term short of vibes everyone else is drawing their own risk assessment.

Then you really should support a TLC!

> ...no amount of putting up guardrails is going to prevent harm to users in all circumstances.

I've made no such argument. I've carved out a very specific circumstance: a user who migrates, continues to use 256k1 in a way they previously considered "normal," and then loses funds to a break of 256k1.

Consider the optics of this occurring at scale, in an output type introduced in large part in response to concerns surrounding the very cryptosystem responsible for those losses, and whose inclusion was the subject of considerable deliberation.

I think Bitcoin would undoubtedly suffer a considerable loss of credibility as a system. In particular, I think it would call into question our collective ability to appropriately price systemic risk under conditions of uncertainty, and whether our otherwise healthy skepticism of institutional guidance can, at times, make us our own worst enemy.

> I’d argue in some ways this is actively disenfranchising bitcoin users explicitly because of design decisions made by the Waystone proposal.

To be clear, are you referring to users who are unwilling (or unable?) to migrate to Waystone, but who would otherwise migrate to Hashstone?

> To distribute the risk making decisions to the individual end users enables the ability to let each person make their own risk calculus, which is a solution which scales much easier, with maximal flexibility going into the uncertain future we all face.

I think this touches back on the distinction I drew earlier about using primitives incorrectly, and the primitives themselves being broken.

I would argue that what you're describing here is not simply a preservation of individual responsibility in Bitcoin, but an expansion of its scope and, by extension, a shift in the security model of the network.

I'll be spilling some more ink on this in my next post.

> I wanted to get this post out before the holidays, excuse me if it takes me a couple days to step away and be with family before picking it back up.

Thank you for replying, I really appreciate it! :smiling_face_with_three_hearts: 

cc @hugomofn

> One premise I want to challenge is the assumption that bad operational practices can’t be fixed. Address reuse is a good example.

To be clear, I didn't say this. Maybe you're referring to the general public? But for what it's worth, please see my clarifications at the beginning of this reply for further elaboration on this point.

-------------------------

janb84 | 2026-12-29 10:11:09 UTC | #66

What started as a honest, best intention effort to reconcile the differences between Hashstone and Waystone looks now more like the next attempt to show Hashstone supporters why they are wrong and why they should choose Waystone or a Waystone adjacent proposal. 

**I would like to see some more consensus building not digging more trenches.** 

Suggesting to maybe add something in the future if nothing comes to light is not the way to go. Although well intentioned, we both know that it's not going to be activated (look at the current discussion). Would you be convinced by this "offer" if you are on the other side?

If time, and the possible lack of, is of importance, why is including a currently non-broken\** curve such a hard stop for people ? "but it is broken" well show me proof, there are only rumors. And i'm not trying to start a debate, I would like to find a way forward. 
 
###### ** not worse than Pollards rho-algorithm.

-------------------------

cykros | 2026-12-29 14:47:12 UTC | #67

So proceed with caution and don't include it on your wallet.

Not sure why anyone thinks anyone else's wallet is their business.

-------------------------

zkchesterton | 2026-12-29 15:42:37 UTC | #68

Thank you and much respect for carefully responding to all our points. I wish the rest of the discussion on this matter could be as productive as this thread’s.

-------------------------

andrewtoth | 2026-12-29 17:00:22 UTC | #69

[quote="7d5x9, post:65, topic:3980"]
One example is that we get details of the attack and it turns out to have galactic constants or be impractical for some reason. Obviously this would come with the cratering of the credibility of the institutions and companies that backed the statements.

[/quote]

I'm not sure the latter necessarily follows. Having read through the various public statements referenced in [Tim Ruffing's post](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588), my impression is that while some of them could reasonably be read as suggesting a practical attack, all of them appear consistent with the discovery of a genuine mathematical weakness that is currently impractical to exploit.

The closest thing to an exception I'm aware of is the cost estimate attributed to Anthropic by the NYT, though that comes from anonymous sources who, by virtue of their anonymity, have little public reputational capital at stake.

-------------------------

AdamISZ | 2026-12-29 22:54:17 UTC | #70

Yes, and I'd add: that the sources are anonymous and therefore don't have reputation at stake is not the whole of it, there could easily be a Chinese whispers element combined with the journalist's desire for a scoop. Nobody has to have bad intentions.

Additional points: the NSA does what it does and is by design not exposing all of its motivations. It won't suffer some kind of 'reputational damage', it has a million reasons for advising what it does I'm sure. As for the AI companies suffering reputational damage, I mean they literally did exactly this only a few days before this even w.r.t. an attack on lattice schemes. They are highly motivated, whether they admit it or not, to have the public and politicians guessing and believing that the consequences of the abilities their models demonstrate, is practically enormous. The Riemann Hypothesis doesn't do that, breaking all of the internet does. This relates to regulatory capture, something that their business model and quite possibly their ideology sees as essential.

None of that means they didn't find a practical attack. It just means that hypothesizing they didn't isn't at all ridiculous.

-------------------------

ekzyis | 2026-12-30 03:01:07 UTC | #71

[quote="janb84, post:66, topic:3980"]
I would like to see some more consensus building not digging more trenches.
[/quote]

Yes, same!!

This is why I suggested a single activation client that activates both at different block heights [here](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/263):

[quote="ekzyis, post:263, topic:3835"]
Is there a way to activate Waystone with a forced activation of Hashstone in a few months? I can imagine that those who object to a standalone secp256k1 leaf would object less if it’s delayed, so that users wait for more information before making a decision. If that’s possible, could this work for everyone?
[/quote]

Because of my lack of experience, I don't know if such an activation client is feasible, but I think we'd first have to know whether a _guaranteed_ delayed activation of Hashstone would be something both sides could agree on.

-------------------------

ajtowns | 2026-12-30 07:30:25 UTC | #72

[quote="ajtowns, post:42, topic:3980"]
[quote="AntoineP, post:35, topic:3980"]
This is why i find baffling responses like “but i personally just want to keep using secp256k1”. Yes, that’s the point! We are all individually incentivized to do so, while having an interest in everyone else not doing so.
[/quote]

Huh? The incentive for personally not using secp256k1 is that your funds aren’t vulnerable to theft if it’s broken. Having the price of BTC stay high if all your BTC is stolen isn’t a winning situation.
[/quote]

[quote="AntoineP, post:47, topic:3980"]
As for the snarky comment about the price: nobody here is concerned about “fixing the price”. Indeed the short term price may reflect the long term loss of confidence in the currency, but it’s merely a symptom, whereas we should concern ourselves here with the cause.
[/quote]

I don't know why you think that comment was snarky; it wasn't. Perhaps you find it less snarky in [sipa's phrasing](https://gnusha.org/pi/bitcoindev/fpr54OwSyhxOLkSM0ThB2HQN97XFCTL0c3oHbb9A-jmN0TiO6m38a-MqHYpHK9g4tokROwjJGFfFLjYtGluNRBg70PA4YThX9cMAiyw1B1k=@wuille.net/)?

> For Bitcoin to relevant, it needs to have value. One important component of that is differentiation with competing monetary systems, which includes properties like a fixed inflation schedule and inviolable property rights. But not having market fear wipe out your coins' value, even if you keep them, is a component too.

The two followup questions raised by concerns about secp256k1's security and their potential answers are:
 * should I migrate away from secp256k1? Yes, because I'm worried about my coins being stolen.
 * should I push everyone else to migrate away from secp256k1? Yes, because I'm worried about their coins being stolen and dumped in ways that reduce the value of my coins even after I secure them better.

If you think there is substance to the concerns, then it doesn't make sense to care about everyone else migrating without also migrating your own coins.

-------------------------

moonsettler | 2026-12-30 11:53:23 UTC | #73

[quote="ekzyis, post:71, topic:3980"]
Because of my lack of experience, I don’t know if such an activation client is feasible
[/quote]

In theory feasible, if you assumed people played nice, but extremely prone to last minute backstabbing. A scenario where consensus solidifies around activation and then last minute the second part gets simply taken out from the activation client released, arguing that it should have it's own separate deployment for technical and ideological reasons is extremely likely. They will claim the first part had full consensus and no controversy and the second is more problematic.

And let's face it, it is technically weird to "activate" a change that nobody can test at the time since the rules are not active. It's like a Schrödinger's change, either there or not there you wouldn't know until much later.

It's also trivial to soft-fork disable secp256k1 sigcheck in P2MR (make it always fail) in the first activation client released to prevent a second or scheduled deployment from activating it neatly. This is what I meant when i warned people about the "last minute switcheroo".

-------------------------

l0rinc | 2026-12-30 15:13:34 UTC | #74

Thanks for taking the time to write this up and make the underlying assumptions explicit. Having read through all the responses as well, I think I better understand where we disagree.

I was under the impression that the goal was to *provide alternatives to secp256k1* in case any of our concerns about it turn out to be justified. *Migrating most economic activity away from secp256k1* seems like a different goal, one I'm not sure we've agreed on.

I'm uncomfortable with the precedent we'd be setting by rushing consensus changes based on rumors, especially given how casually we're discussing this as the first of potentially many soft forks, after years of hearing about ossification.

Having said that, I think we could take advantage of the current momentum. I've been advocating for dropping the **post-AI** and **post-quantum** framing altogether and addressing **3 protocol-level vulnerabilities in the same soft fork: timewarp, legacy poison blocks and our reliance on a single 256-bit curve.** We don't need proof of a break to establish that Bitcoin lacks an alternative to secp256k1 signatures. I think **all three are worth addressing even if every recent rumor turns out to be false**, and demonstrating that we can still adapt to address objectively **verifiable shortcomings would set a much better precedent**.

What I'm struggling with is that we acknowledge we don't have enough information to independently reproduce the alleged break, yet we're sufficiently confident in our understanding of it to allow standalone secp521r1 while excluding standalone secp256k1. I understand the rationale behind introducing a larger curve as a hedge, but **I don't think we can selectively invoke unknown advances in mathematics when assessing the security of one curve and discount them when assessing the other.** If we're preparing for the worst, shouldn't we also consider the possibility that both curves suffer a similar fate, or even that **secp256k1 outlasts secp521r1**?

Waystone already includes secp256k1 verification in its hybrids, so allow me to turn the question around: instead of asking what evidence would justify carrying secp256k1 forward, I'd ask *what evidence justifies restricting its standalone use and **what evidence justifies allowing standalone secp521r1***. I'd expect introducing new cryptographic assumptions and restrictions to require considerably more justification than preserving functionality we've relied on since day one.

To me, **the antidote to uncertainty is optionality.** What I like about providing the underlying primitives is that it allows for *late binding*, i.e. deferring decisions as long as we safely can and leaving them to the people who will hopefully know more about the actual threat by then and certainly know more about their own circumstances than I do. I'd make the same argument for an opt-in tripwire. I see P2MR as an escape hatch, and I'd like as many people as possible to fit through it, including those who assess the risks differently.

But to be fair, optionality isn't free. Cryptographic agility can itself be a centralizing force as it becomes increasingly difficult to implement and maintain independent wallets and clients. And I wouldn't go as far as saying that what other people do with their coins is none of my business. **I can opt out of using secp521r1, but I can't safely opt out of validating other people's signatures.** In my local benchmarks on a Raspberry Pi 5, naive P-521 prototypes took several minutes to validate certain blocks. Optimized ones will likely be faster, but I'm still concerned that the increased validation cost will push us towards relying even more on `assumevalid` during IBD. It's quite humbling how many surprises the clankers are still finding in decade-old code. I hope we can spend more time looking into the worst-case costs of both proposals and less time debating how to restrict standalone secp256k1.

Regarding [Bellstone](https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/65), I'd feel much more comfortable relying on our ability to change wallet recommendations than on our ability to activate another soft fork. And if we're counting on subsequent soft forks anyway, I'd argue that starting with the broader proposal would actually be more soft-fork friendly. I'd encourage Waystone proponents to propose the restriction separately, for P2MR outputs created after a cutoff, and see how much consensus there is for it on its own.

I think the strongest objection to standalone secp256k1 is that it might become the path of least resistance within P2MR. But for many users, the path of least resistance might simply be to **stay on Taproot**. I can imagine people willing to [pay a premium over Taproot](https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/42) for a hidden SHRINCS fallback provided they can keep using secp256k1 for everyday spends. **What makes us confident that excluding standalone secp256k1 will result in more people migrating away from it, rather than fewer people migrating to the new output type?** And if we expect most wallets to gravitate towards the cheapest available option, how comfortable are we with most of those who do migrate relying on secp521r1 alone?

I quite like Alan Kay's principle that *"simple things should be simple, complex things should be possible."* I'd much rather push back on wallet developers advertising standalone secp256k1 as the cheapest option than prohibit it in consensus. Nunchuk has already [updated its mockup](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/193) after feedback.

Given what we know today, I'd encourage wallet developers to hide standalone use of either curve behind advanced settings, alongside stateful SHRINCS. But I'd like us to be able to change wallet defaults as soon as new information becomes available, *without having to convince everyone else to soft fork every time we change our minds*.

I'd like to see more discussion around [AJ's suggestion](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/143) of establishing wallet best practices, [D++'s suggestion](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/157) of using BIP numbers to indicate which policies wallets support, and making standalone secp256k1 an explicit opt-in, as [Specter1 suggested](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/198).

As for the potential [loss of confidence in Bitcoin](https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/35), much of my own confidence in it comes from having alternatives that work even when some of our assumptions turn out to be wrong. Given how little we currently know about which of those assumptions will hold up, **I'd prefer to be conservative about introducing new primitives into consensus and permissive about how people can combine the ones we've decided to support.**

-------------------------

btchodler | 2026-12-30 15:17:28 UTC | #75

Antonio Sanso (asanso on X) from Ethereum Foundation now claims to have beaten rho for P-384 and P-521 but not yet for P-256. The crossover is dropping so fast that we shouldn't expect it stop before 256 bits.

But even if they do deliver a ZK-proof of beating 256 bit rho by a decent margin, it's not like this is going to change anything. Plenty of hashstoners made it clear that they would still want to use secp256k1 even at 85 bits of security. After all the holy hash saves them! We would still be stuck with hashstone vs waystone debates.

So the whole discussion about standalone k1 seems like a waste of time. Just give them their toy and let the rest move on to stronger curves/hybrids.

-------------------------

moonsettler | 2026-12-30 15:43:39 UTC | #76

[quote="btchodler, post:75, topic:3980"]
now claims to have beaten rho for P-384 and P-521
[/quote]

There is a lot of fame and glory waiting for anyone who could publish that. So why haven't they? It would still not impact "production systems" in crypto.

[quote="btchodler, post:75, topic:3980"]
So the whole discussion about standalone k1 seems like a waste of time.
[/quote]

For sure.

-------------------------

zkchesterton | 2026-12-30 15:52:37 UTC | #77

[quote="l0rinc, post:74, topic:3980"]
To me, **the antidote to uncertainty is optionality.**

[/quote]

hit the nail on the head.

-------------------------

btchodler | 2026-12-30 15:53:08 UTC | #78

If you expect the attack to improve substantially then publishing the actual algorithm puts many systems at risk. We've seen how AI golf can rapidly improve on attacks.


As to the proof, it looks like they no longer have access to frontier models and struggle to produce a zk-proof as a consequence. So all we're getting is hash of the pdf, I guess in case someone finds a similar result and publishes it.

As to the fame and glory part, even the Anthropic guy proving GRH is being treated like a nothingburger.

-------------------------

cryptoquick | 2026-12-30 16:40:58 UTC | #79

P2MR buys us algorithmic agility, spend time optionality, and elevates long exposure resistance of K-256 public keys without sacrificing the economic, privacy, and PQ security benefits of MAST.

We still need to coordinate around specific spending rules and specs, how hybrid constructions can be safely done, and how wallets can all have a single consistent user-centric standard.

It's best to not be too prescriptive or paternalistic right now. We must do what's best for Bitcoin, but not be overly coercive or confident in things that aren't thoroughly proven.

-------------------------

moonsettler | 2026-12-30 18:00:29 UTC | #80

[quote="zkchesterton, post:77, topic:3980"]
[quote="l0rinc, post:74, topic:3980"]
To me, **the antidote to uncertainty is optionality.**

[/quote]

hit the nail on the head.
[/quote]

Antidote is slightly too strong. The way I like to put it: "The human response to uncertainty is to seek optionality. In this case, spend time optionality." Uncertainty does not disappear just because you suddenly have options. Your anxiety will lessen, because you know how to mitigate.

-------------------------

