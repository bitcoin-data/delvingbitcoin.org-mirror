# Waystone in the Fog of War

7d5x9 | 2026-12-23 05:10:45 UTC | #1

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

I am however a proponent of Bitcoin introducing non-ECC cryptographic assumptions in preparation for ACAs. I am co-author of PRAWNS, NAEST, and have spent some time thinking about how to design output types that serve Bitcoin in the context of CRQCs. 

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

zkchesterton | 2026-12-23 09:22:39 UTC | #3

First, as someone currently in the Hashstone camp, I can't tell you how much I appreciate this, this is precisely the view into this situation that I think a lot of people have been frustrated hasn't been focused on enough in this debate. 

At this point I actually disagree with the premise that Waystone is the more conservative proposal, the most obvious indication of this that it takes more assumptions re: whether, and under what timelines these various breaks may occur, and the upshot of which is that for as long as we remain in the fog of war where 256k is not demonstrably unsafe, Waystone places increased pressure on blockspace in a world in which we are all rooting for blocks to fill up with migration txs.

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

