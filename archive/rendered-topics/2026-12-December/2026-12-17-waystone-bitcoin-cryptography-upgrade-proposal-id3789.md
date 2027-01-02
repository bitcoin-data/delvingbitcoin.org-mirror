# Waystone: Bitcoin cryptography upgrade proposal

sipa | 2026-12-17 23:56:00 UTC | #1

Thanks to everyone who commented on our earlier [proposal thread](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), and related discussions on [the need for upgrading](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3578), [leaf types](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288), and [expected disabling](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485). Based on the feedback, we have made a number of changes to the proposal, which we now call Waystone.

### Tripwire

The most important change is the **removal of Tripwire** and expected disabling. Our initial goal was to aggressively avoid a long-term dependency on secp521r1's (aka P-521's) security assumption by building in a disabling through a NUMS-spend tripwire. We received a lot of push-back on this approach, and a migration like this cannot go anywhere without consensus and adoption, so we are dropping that aspect.

That means backup SHRINCS branches will no longer be required, though they will still be possible. This is a change in focus: it prioritizes the ease of adoption of secp521r1 (optionally combined with secp256k1), at the expense of complicating a potential future migration to even stronger cryptography. Very recent developments that bring into question the security of smaller elliptic curves justify that prioritization.

An *opt-in* Tripwire feature may still be useful, but unlike the earlier approach that would have covered all secp521r1 use (except when paired with SHRINCS), this doesn't require being part of the same proposal and can be discussed separately, or could even be added later through a separate consensus change. For example, a new leaf type could be added with similar semantics to the leaf type discussed below, except opting in to the Tripwire, while the initial leaf type would remain unencumbered. It also opens the door to exploring alternative forms of opting in to disabling, for example through [Miner Lockdown](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ?pli=1), or the [SCRAM](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/100) idea that allows explicitly identifying a lockdown trigger UTXO. Thus, in the interest of making progress on the core proposal itself, we drop Tripwire entirely from it.

### Proposal

Concretely, the resulting proposal is the addition of a P2MR output type (as in [BIP-0360](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0360.mediawiki)), with one leaf type for its script leaves. Its semantics match those of [BIP-0342](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0342.mediawiki), with the exact same opcodes, including `OP_CHECKSIG`, `OP_CHECKSIGVERIFY` and `OP_CHECKSIGADD`. However, all public keys get a prefix byte (as in the [`CHECKSIGMUX`](https://github.com/pqc-workgroup/CHECKSIGMUX/blob/81bcdb2182341e15ad38089888eac635d4da228413d8a03e904558b90e5d54b6/leaf-version-0xc2.mediawiki) proposal) that selects the public key type (`secp256k1`, `secp521r1`, or `SHRINCS`), or hybrid combinations thereof. The [stack size limits](https://delvingbitcoin.org/t/handling-pq-signatures-on-the-stack/3128) are changed to deal with bigger SHRINCS signatures, but only for certain opcodes.

The supported public key type combinations are:
1. A `secp521r1` (aka P-521) Schnorr-based signature scheme with 66 byte pubkeys and 131 byte signatures.
2. `SHRINCS` ([BIP-0363](https://github.com/bitcoin/bips/pull/2407)) signatures with 48 byte pubkeys and stateless signatures of 5777 bytes, or stateful signatures ranging from 548 to 4615 bytes.
3. A hybrid, whose public keys and signatures are a concatenation of those of (1) and (2) above, where the `SHRINCS` signature also covers the `secp521r1` signature (to achieve nonmalleability as long a `SHRINCS` is nonmalleable).
4. Variants of (1), (2), and (3) above with a `secp256k1` [BIP-0340](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0340.mediawiki) public key and signature added to obtain additive security with what exists today.

This does not include an option for standalone `secp256k1`. We strongly feel that a proposal whose explicit purpose is introducing stronger cryptography to Bitcoin would fail at its goal if broad adoption of it would still not reduce reliance on 256-bit ECC. Further, it is useful to be able to observe on chain what funds have actually moved to the stronger cryptographic assumptions. Specifically, it means that any address starting with "bc1z" will mean "safe against a weakened secp256k1".

![1857|637x500](upload://dvTIpduxPHlfmAldqS3268Yew0J.png)


### Rationale

##### Why secp521r1 (aka P-521)?

Secp521r1 is the largest standardized prime-field elliptic curve. Using a standardized curve reduces migration friction, which is critical to its success. [Recent discoveries](https://www.anthropic.com/research/ecdsa-curve-origins) revealed the origins of the curve’s parameters, making it exceedingly unlikely they were chosen with intentional weaknesses.

##### Why not secp384r1 (aka P-384) instead?

Once relied upon, it is very hard to remove security assumptions from Bitcoin. We would rather err on the side of safety to reduce the likelihood of another migration in the short term. Given recent concerns about the security of elliptic curve cryptography, we believe the additional security margin offered by secp521r1 is warranted.

##### Why have explicit hybridized key types?

While it is possible to emulate hybridization inside the scripting language (e.g., though separate opcodes per signature scheme, or just having pubkey prefix bytes for individual schemes), this has a number of downsides. Explicit hybrids avoid signature-malleability concerns for the weaker signature types if they were to become broken. It also provides for fewer changes when porting existing logic to the new output types, making migration faster and more intuitive.

##### Why not ML-DSA or other standardized post-quantum cryptography?

The recent breakthrough in lattice-based cryptography, and other non-hash-based post-quantum cryptographic systems’ relative youth, drives some concern that particular parameters we pick today might not be considered secure in the future. While we believe it will likely make sense to add other post-quantum cryptographic systems to Bitcoin in the future, picking a system and parameters for it today that we expect to be secure long into the future feels impractical, especially on a compressed timeline.

##### Why SHRINCS?

SHRINCS ([BIP-0363](https://github.com/bitcoin/bips/pull/2407)) is hash-based: it is designed so that its security rests only on SHA256, which Bitcoin already depends on in fundamental ways. It produces up to 5,777-byte signatures, compared with 7,856 bytes for SLH-DSA-SHA2-128s. Signing and verification of this path matches FIPS 205 standardized algorithms. Signers that can reliably manage state, can use an optimized signing path that produces signatures as small as 548 bytes.

##### Why a P2MR construction instead of a Taproot construction?

The design of Segwit forbids non-segwit outputs from having witness data and witness programs are limited to 40 bytes. As we intend not to offer standalone secp256k1 signatures (and certainly not mandatory ones) in this output type, a Taproot construction is not feasible. Using longer witness programs would either require a hardfork or new segwit-like soft fork including a new wtxid format, new P2P messages, transaction serialization, and more.

##### What about ECDSA?

We considered including an option for ECDSA as well for increased compatibility with existing hardware and libraries. The benefits of this seem limited however, as implementations will almost certainly want support for [key derivation](https://delvingbitcoin.org/t/exploring-p-521-for-bitcoin-bip-32-schnorr-and-musig2/3723) too (like [BIP-0032](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0032.mediawiki)), which will inevitably be custom. Further, preliminary benchmarking shows that ECDSA validation is significantly slower than Schnorr. Thus the benefits do not weigh up against the complexity of another signature type in consensus.

Implementations can still benefit greatly from existing libraries (often ones they already use for secp256k1) supporting secp521r1 already, even if that requires adding Schnorr and key derivation on top.

##### Why the name "Waystone"?

A waystone is a stone by a road that marks the route and how far you have come. We are taking one step on Bitcoin's path to stronger cryptography, but it is likely not the last. Thanks to @stutxo for the name suggestion.

-------------------------

benthecarman | 2026-12-17 22:28:19 UTC | #2

Very excited to see you guys listened to feedback! I fully support this proposal!

-------------------------

Specter1 | 2026-12-17 22:38:38 UTC | #3

I’m still in favour of tripwire, but I can understand the decision to leave it out for now, especially if it helps move things forward. 

Given recent events, I expect demand for PQ protection from users, particularly large holders, to be strong enough to push most major wallets to implement a SHRINCS fallback and keep improving its security over time. Once the major wallets start offering it, competitive pressure should encourage the rest to follow.

Thanks to everyone involved for the work so far.

-------------------------

moonsettler | 2026-12-17 22:41:49 UTC | #4

I still think we should be pragmatically optimistic about and therefore optimize for:
1. secp256k1 not being broken
2. ECC not being categorically broken even when secp256k1 breaks

(Until there is evidence otherwise)

I believe this proposal meets the minimal requirements for most. I would still be mildly disappointed if this is how consensus goes. The 5,777-byte stateless signatures continue to be a questionable design choice to me.

-------------------------

Kev | 2026-12-17 22:42:15 UTC | #5

Thanks for the updated proposal!

The tripwire sparked a lot of debate, and I appreciate the team’s decision to drop it given the uncertainty it created for parts of the Bitcoin community. It takes courage to change course when people feel strongly on both sides. I appreciate how openly you listened to those concerns and kept the proposal moving forward.

Let’s go! Here’s to post-quantum Bitcoin in 2027.

-------------------------

zkchesterton | 2026-12-17 23:14:53 UTC | #6

I think we all appreciate you guys taking feedback re: the tripwire. 

The main problem you're going to hear people voicing to you about this is the one that I have and that is no option for a standalone 256k signature.

All of the feedback you heard from people bemoaning the lack of a 256k branch were not bemoaning the lack of the ability to optionally add a 256k sig on top of a mandatory sig from one of the non-256k branch, what we wanted was to have the option for business-as-normal transactions with 256k sigs for as long as all's still well, with the peace of mind security from the other branches in case of SHTF.

It's annoyingly close to perfect.

Thanks for your tireless and (mostly) thankless work.

-------------------------

Specter1 | 2026-12-17 23:26:39 UTC | #7

[quote="zkchesterton, post:6, topic:3789"]
The main problem you’re going to hear people voicing to you about this is the one that I have and that is no option for a standalone 256k signature.

[/quote]

I think we’ll all have to accept some compromises. We’re unlikely to ever reach unanimous agreement on every design choice, and overall, Waystone seems to strike a balance that should satisfy the vast majority of the community.

-------------------------

darioAnongba | 2026-12-17 23:54:52 UTC | #8

Really glad to see the mandatory tripwire and forced SHRINCS backup branch dropped. Pushing opt-in disabling to separate future work takes the biggest blocker off the table. I'm also fine with including P-521 Schnorr here (and skipping ECDSA completely).

That said, I still don't agree with banning standalone secp256k1. It feels like a softer version of the exact same steering that made tripwire so contentious.

We shouldn't be designing consensus rules just to make on-chain observation cleaner or so \`bc1z\` can act as a signal. Letting wallet devs use standalone secp256k1 in P2MR gives them pubkey-hiding and a hidden SHRINCS fallback immediately, while P-521 is already sitting in consensus ready to migrate into if k1 ever weakens. Banning it just keeps those coins sitting on Taproot with exposed pubkeys for longer.

If wallets want to default to P-521 or hybrids and warn users against standalone secp256k1, they should. That's wallet policy, not consensus. Please stop trying to enforce it at consensus.

On the explicit hybrids, I get the non-malleability point for having SHRINCS sign over p521, even if 6 multiplexed key types feels like a lot compared to simpler primitives (like Hashcover simply putting the opcodes in the bag). No way to make this simpler?

If Waystone allows standalone k1, it looks like Waystone and Hashcover basically merge into one proposal. So for me: cACK on dropping tripwire and adding P-521 (especially Schnorr, thanks @roasbeef), NACK on banning standalone k1.

-------------------------

CatotheElder | 2026-12-17 23:54:25 UTC | #9

A step in the right direction, but still a way to go:

1) Contrary to what is stated in the post, recent AI analysis has not cleared P-521 from having likely embedded defects and back doors. There is no good explanation for why curve candidates were skipped during its generation process, and the choice of parameters is suspect. **This is not a safe curve to bet Bitcoin’s future on**. Satoshi avoided NSA curves for good reason, this curve already existed when Satoshi created Bitcoin. 

2) **Therefore we need to have a stand-alone secp256k1 option for users who find the urgency of this fork unwarranted based on available information** (which does not prove that secp256k1 is even remotely close to being broken and if anything means that the overall panic may be from AI finding the NSA backdoors in other curves, not Bitcoin). If we imagine a plausible scenario where P-521 had a backdoor, and SHRINCs, (a new and unproven scheme), was later found to have flaws or unintended consequences, we would have created a nightmare scenario for Bitcoin where it’s very survival would be in jeopardy. There is no good enough reason to minimize the only battle tested ECC that has endured 17 years with a $1 trillion+ bounty - having intellectual humility would counsel us to keep it.

3) There is an apparent conflict in the post: In one section is states that “Variants of (1), (2), and (3) above with a secp256k1 BIP-0340 2) public key and signature added to obtain additive security with what exists today.” However, in a later section it seems to contradict itself when you say “As we intend not to offer secp 256k1 signatures in this output type, a Taproot construction is not feasible.” So are secp256k1 signatures included to combine with others or not? Is there still the intent to deprecate them later?

-------------------------

sipa | 2026-12-17 23:57:47 UTC | #10

[quote="CatotheElder, post:9, topic:3789"]
3. As we intend not to offer secp 256k1 signatures in this output type, a Taproot construction is not feasible.
[/quote]

Fixed the confused text. Secp256k1 keys can only be used when hybridized with one of the other 3 options. Taproot would imply (and require!) a standalone secp256k1 option.

-------------------------

Carl | 2026-12-18 00:10:33 UTC | #11

We need to move smoothly beyond a single 256 curve. Thanks a lot for your work.

-------------------------

reardencode | 2026-12-18 00:33:10 UTC | #12

This is a *dramatic* improvement, thank you all for your continued work on improving bitcoin.

As I posted on X in response to this proposal, my secret key for P521 when used in a hybrid with secp256k1 is 3.

Now can we drop the silliness with mandatory key hybrids and just have 3 key types (secp256k1 x-only, P521 xy, SHRINCS) and make everyone's lives easier when reasoning about the proposal and possible wallet configurations?

plzkthx.

-------------------------

ACken2 | 2026-12-18 00:59:16 UTC | #13

It is disappointing to see mandatory backup SHRINCS branch and Tripwire go.

Without those rules, non-technical user may have a more difficult time understanding what their risk profile are. 

For example, with the previous design that included mandatory backup SHRINCS branch and Tripwire, bc1z meant both post-AI and post-quantum. With the current design, bc1z meant post-AI (and perhaps post-quantum), and therefore non-technical user might not really know if their fund are quantum-resistance or not.

Overall, the proposal looks like a good compromise if it can get things moving.

-------------------------

friendsofbitcoin | 2026-12-18 01:00:56 UTC | #14

I personally prefer that only older address formats are secp256k1 only and you need to use a hybrid key if you want secp256k1 as well if using a bc1z... addresses because it is useful to see how many UTXOs are potentially under a riskier curve and as a user I want to be aware which exchanges, businesses and wallets I send my Bitcoin to are secured with safer curves. Those who prefer slightly smaller vB txs can keep using older address types and if needed switch to SHRINCS when the time is right. Its already extremely unlikely Quantum computers will become a threat out of nowhere and the real immediate concern is a secp256k1 possibly being degraded. This is a great proposal.

-------------------------

vukolic | 2026-12-18 01:12:53 UTC | #15

If this is important and a hill to die on - that could be fixed by a separate bc1k address type which would allow "naked" secp256k1 with P2MR, while bc1z stays reserved for non-naked k1.

-------------------------

ariadne10 | 2026-12-18 01:25:58 UTC | #16

Thank you Pieter and all bitcoin devs. Your work will impact many lives, and for that you have my deepest admiration.

-------------------------

dplusplus1024 | 2026-12-18 02:04:23 UTC | #17

[quote="CatotheElder, post:9, topic:3789, full:true"]
A step in the right direction, but still a way to go:

1. Contrary to what is stated in the post, recent AI analysis has not cleared P-521 from having likely embedded defects and back doors. There is no good explanation for why curve candidates were skipped during its generation process, and the choice of parameters is suspect. **This is not a safe curve to bet Bitcoin’s future on**. Satoshi avoided NSA curves for good reason, this curve already existed when Satoshi created Bitcoin.

2. **Therefore we need to have a stand-alone secp256k1 option for users who find the urgency of this fork unwarranted based on available information** (which does not prove that secp256k1 is even remotely close to being broken and if anything means that the overall panic may be from AI finding the NSA backdoors in other curves, not Bitcoin). If we imagine a plausible scenario where P-521 had a backdoor, and SHRINCs, (a new and unproven scheme), was later found to have flaws or unintended consequences, we would have created a nightmare scenario for Bitcoin where it’s very survival would be in jeopardy. There is no good enough reason to minimize the only battle tested ECC that has endured 17 years with a $1 trillion+ bounty - having intellectual humility would counsel us to keep it.

3. There is an apparent conflict in the post: In one section is states that “Variants of (1), (2), and (3) above with a secp256k1 BIP-0340 2) public key and signature added to obtain additive security with what exists today.” However, in a later section it seems to contradict itself when you say “As we intend not to offer secp 256k1 signatures in this output type, a Taproot construction is not feasible.” So are secp256k1 signatures included to combine with others or not? Is there still the intent to deprecate them later?

[/quote]

30 years of scrutiny have revealed no way to "backdoor" a (prime-order) elliptic curve. You cannot prove a negative. And no valid curves were "skipped" from the recently revealed timestamp seed in the creation of P-521. K curves, on the other hand, DO have a known EXTRA geometric symmetry that P curves do not (which enables the GLV endomorphism). So technically, K curves are "weaker" than P curves. That's why the NSA didn't use them for classified secrets and instead opted for their own R curves.

Regardless, none of this matters, given that the security update is additive anyway.

INFINITE THANKS TO THE AUTHORS!! **ACK!** LFG! 🚀

-------------------------

moonsettler | 2026-12-18 02:05:27 UTC | #18

[quote="friendsofbitcoin, post:14, topic:3789"]
Those who prefer slightly smaller vB txs can keep using older address
[/quote]

This often repeated and faulty argument completely misses the point about spend time optionality.

-------------------------

Specter1 | 2026-12-18 02:17:58 UTC | #19

My main concern at this point is that we might end up making incremental changes to accommodate every remaining objection, only to reopen debates on design choices that already had broad support. We could easily find ourselves going in circles indefinitely.

I think there’s a point where the cost of further compromises starts to outweigh their benefits.

-------------------------

friendsofbitcoin | 2026-12-18 02:18:22 UTC | #20

This is exactly why I mentioned that its extremely unlikely quantum computers will become a threat out of nowhere. Since this proposal is disabling tripwire as a default it has much less to do with concerns of QC and instead focuses on the immediate concern of secp256k1 being possibly degraded. The whole point of the address type is to signify protection against secp256k1 being weakened. If we standardized support for secp256k1 alone within bc1z addresses undermines that. If others want a separate proposal that adds secp256k1 alone with P2MR under a different address type that is fine as well but its outside the scope of what this proposal is trying to accomplish.

-------------------------

moonsettler | 2026-12-18 02:29:59 UTC | #21

Users being able to decide which algo (or combinations of) they sign with at the time they spend their UTXO, not when they create it is extremely important given how we have no idea what will break and when (if ever).

Suggesting that they remain in legacy outputs known to be vulnerable undermines the goals of this proposal even more, besides being a non-solution.

It is true, that with reusing addresses, secp256k1 only leaves would be equally vulnerable to older hashed address types. A behavior that is clearly not encouraged, and to the risks of which users can easily be made aware of if they are not already.

-------------------------

Specter1 | 2026-12-18 02:38:16 UTC | #22

[quote="moonsettler, post:21, topic:3789"]
It is true, that with reusing addresses, secp256k1 only leaves would be equally vulnerable to older hashed address types. A behavior that is clearly not encouraged, and to the risks of which users can easily be made aware of if they are not already.

[/quote]

I think most of the arguments for and against standalone secp256k1 have already been made at this point.

My concern is that we could end up debating this indefinitely. The authors have already made several compromises over the past ten days, and I worry that continuing to revisit every design choice could eventually undermine the agreement the authors themselves have managed to reach.

Given the circumstances, I think it’s important that we keep moving forward. That means being willing to make concessions on both sides and accepting that none of us is likely to get 100% of what we want.

-------------------------

friendsofbitcoin | 2026-12-18 02:39:44 UTC | #23

I am not opposed to secp256k1 alone with P2MR for QC concerns. Just don't use the same address as an address that is specifically designed to signify it is secure against a classical attack on  secp256k1 curve being degraded. Its fine to work on a separate proposal even concurrently that uses a different address format to address your needs. Personally, I won't be using that because I have little immediate fear of QC threats but that is fine for you to have that option. Its different proposal that focuses in QCs instead of secp256k1 being weakened.

-------------------------

moonsettler | 2026-12-18 02:52:25 UTC | #24

[quote="Specter1, post:22, topic:3789"]
My concern is that we could end up debating this indefinitely.
[/quote]

The points I made are somewhat orthogonal to the question of secp256k1 only leaves, it directly addressed a specific argument that is very often repeated and plain wrong: that people who want to use secp256k1 only, should just use legacy address types! It's an obvious non-solution.

The design of this proposal also rules out any statements along the line that "oh z addresses are quantum proof!" being generally true. Which I don't mind, just want to point it out.

-------------------------

edil.medeiros | 2026-12-18 03:28:41 UTC | #25

I think not introducing a mechanism for deprecating cryptographic algorithms is a mistake in the long term, but one we can probably live with.

That’s not to say we should burn coins on legacy outputs, we must not. I doubt we’ll ever have consensus to disable 256k1 on existing outputs, although the market may eventually stop accepting those coins as legitimate payments. Without cryptographic deprecation, we’re adding more open doors over time, never closing old ones. P-521 is buying us time, not fixing things for good. Yet, I understand the urgency and think dropping Tripwire is a reasonable compromise to move the proposal forward.

What I still don’t get is the insistence on standalone secp256k1 in the new output type.

If you consider 256k1 fine, just keep using Taproot (or Segwit if you’re concerned with exposing public keys). If you want a SHRINCS fallback while continuing to spend with 256k1 alone, I understand the convenience, but that fallback doesn’t protect your coins against an attacker who can satisfy the 256k1 leaf.

Of course, people have different perceptions of 256k1’s remaining security margin, and no one knows how much time we have. But you don’t have to migrate at the same time as everyone else! Just move your coins when *your own perception* of the risk justifies it. I think people are confusing the goal of improving Bitcoin’s underlying cryptographic assumption at the consensus layer with introducing a more convenient output type.

This is a fix, not an upgrade.

I think concerns about P-521 and SHRINCS are sufficiently mitigated by the hybrids for as long as 256k1 holds. And I don’t buy the argument about deliberately choosing a weak P-521 key to obtain 256k1-only behavior. We can already do silly things with our coins; that’s no reason to make an insecure construction an explicitly supported option.

I’d rather see more discussion about what wallet developers actually need to support this migration. We’re introducing new key derivation, signing and recovery requirements, particularly with SHRINCS, and there’s plenty of work to do beyond the consensus design.

-------------------------

shafemtol | 2026-12-18 03:37:55 UTC | #26

I fully agree with leaving out standalone `secp256k1` in this proposal. I could see it being added e.g. as an option under a multi-leaf P2MR with a `secp256k1` tripwire, such that "bc1z" still stands for a strictly more secure output type than existing ones. But as with a Tripwire feature itself:
[quote="sipa, post:1, topic:3789"]
this doesn’t require being part of the same proposal and can be discussed separately, or could even be added later through a separate consensus change.
[/quote]

-------------------------

cora | 2026-12-18 05:23:55 UTC | #28

I greatly welcome the updates, and fully support and endorse the proposal without any reservations.

I appreciate the open deliberation, and receptiveness to community feedback.

I believe this is one of the more solid and concrete proposals that have been put forward, and as such, I am **fully** **rallying behind** this proposal as the next step for Bitcoin. It's time to upgrade our cryptography.

-------------------------

jla | 2026-12-18 05:34:15 UTC | #29

I fully support Waystone as proposed.

IMO, it’s time to put the debate over a standalone secp256k1 spend path to rest. I understand the appeal of preserving that optionality, but the secp256k1 + P-521 hybrid already provides **additive** security over what we have today.

At this point, I think our collective efforts would be much better spent moving forward with implementation and ensuring the new code is as thoroughly reviewed and tested as possible.

-------------------------

sorpaas | 2026-12-18 07:52:17 UTC | #30

For those who still want a standalone secp256k1, you can already do that under this Waystone proposal:

* Use a well-known P-521 private key, anyone-can-spend, `d = 0x0000...0001` (65 zero, then 0x01).
* Plus your standalone secure secp256k1 key.

It makes the "standalone secp256k1" path of `bc1z`.

This is to demonstrate to both sides of the debate:

* **For Waystone proposers:** you probably can't provide an address scheme that signals "this address is safe from secp256k1 weakness" or even "safe PQ" (you can probably design similar SHRINCS anyone-can-spend key). If users want to "mess up security", they always find a way. It's not that parentalism is not good, but that parentalism can be defeated. All we can do is to provide the building blocks for safe schemes (of course, based on each individual's understanding of "safe").
* **For people in the "standalone secp256k1" camp:** you can already do standalone secp256k1 under this Waystone proposal, using the new address scheme.

So honestly, I think this proposal is already a good compromise and ACK.

-------------------------

deuteragenie | 2026-12-18 17:04:13 UTC | #31

Thank you Pieter and the team for listening and taking into account the concerns expressed on the previous proposal.

I fully support the revised proposal.  Let's go !

-------------------------

oren-z0 | 2026-12-18 09:14:44 UTC | #32

Given a seed phrase of a less-technical Bitcoiner who did not save his wallet descriptor, and now wants to recover funds - how many address derivation paths will they need need to search? Since SHRINCS trees can be either balanced or deep (depending on the implementation), and secp256k1 is optional, I see 4 options:

* With secp256k1, balanced SHRINCS.
* With secp256k1, unbalanced SHRINCS.
* Without secp256k1, balanced SHRINCS.
* Without secp256k1, unbalanced SHRINCS.

Is my calculation correct?

I really hope HW wallet manufacturers won't come up with bizarre implementations that are technically allowed, but won't be recoverable by other HW wallets.

-------------------------

shafemtol | 2026-12-18 09:50:16 UTC | #33

[quote="oren-z0, post:32, topic:3789"]
Since SHRINCS trees can be either balanced or deep
[/quote]

For SHRINCS at least, I don't think it makes sense to have a standard derivation for anything other than unbalanced FXMSS trees. There's no "one" balanced tree to standardize on, as it has an additional `depth` parameter which can be anything from 1 to 32 with significant tradeoffs in size, number of leaves and key generation speed (Unbalanced trees have this parameter as well, but there's no reason to choose anything other than the recommended and maximum possible value of 255).

-------------------------

panicfarm | 2026-12-18 10:38:52 UTC | #34

This weakens Waystone's unspent `bc1z`  256k1 security observability claim from a consensus property to an assumption about wallet defaults, in case 256k1 is broken. 

More importantly, because SHRINCS is optional and hidden behind the Merkle root under the same `bc1z` prefix (with no mandatory PQ fallback or tripwire anymore), unspent `bc1z` gives zero on-chain visibility into how many UTXOs would survive a general ECC break

-------------------------

AdamISZ | 2026-12-18 10:09:58 UTC | #35

I appreciate the very serious and persistent efforts of those behind this proposal.

I want to just repeat my own preference: I want the ability to combine secp256k1 with a hash-based signature algorithm (say SHRINCS) under a merkle root.

That doesn't mean I don't want *this* proposal.

If the two are not compatible (and I can see the arguments, even if I don't fully agree), then: porque no los dos?

Why can't we have both new output types? That's the thing I think a lot of opponents are missing: this output type's existence should not (well, *cannot*) rule out another output type. I would prefer, warts and all, that a secp256k1 leaf was included here, but I honestly think having 2 output types is better. By adding more options, there is less contention between people who have slightly different security models.

The 'buffet' approach might not feel very smart in some ways, but it's much, much more justified in an environment of brutally low amounts of information, which is exactly where we are. "Attacks" coming to light which use vastly more information processing than brute force, and while I personally think it unlikely that the number of bits of work in those attacks falls anywhere close to practical, others might disagree.

-------------------------

oren-z0 | 2026-12-18 10:14:56 UTC | #36

If you want to use a static address to receive donations or setup an automatic DCA from an exchange, you're better off using a balanced tree.

-------------------------

joostjager | 2026-12-18 10:53:28 UTC | #37

[quote="edil.medeiros, post:25, topic:3789"]
that fallback doesn’t protect your coins against an attacker who can satisfy the 256k1 leaf
[/quote]

Agreed, but if the secp256k1 public key is kept secret, a k1-only leaf alongside a SHRINCS leaf provides protection at rest against a full ECC break, while allowing a safe exit without revealing the ECC key. Legacy outputs don't offer that combination.

Keeping public keys secret requires higher security standards than are typical today, but the same precaution is relevant for P-521-only leaves.

[quote="edil.medeiros, post:25, topic:3789"]
But you don’t have to migrate at the same time as everyone else! Just move your coins when *your own perception* of the risk justifies it.
[/quote]

The decision of when to migrate isn't purely an individual risk assessment, though. Mass theft, emergency migrations and the potential need for a contentious recovery soft fork could affect even those who migrated early.

That's why maximizing adoption of outputs with a SHRINCS exit seems like a worthwhile objective in itself, even among users who aren't yet convinced they need stronger ECC.

-------------------------

FutureofMoney | 2026-12-18 11:38:48 UTC | #39

Compared to the many of you commenting on here, I'm an absolute cryptographic novice and greatly appreciate the work of those involved. I do however care deeply about Bitcoin and what it represents and see it as strongly important for the future of the world.

What I think is very important to voice though (although I fit into this category myself), is I am seeing many extremely new profiles on here (created in the last 4 weeks) pushing strongly for changes as presented to be pushed through as they are and commenting against (including downvoting) many who are voicing what I consider on the balance to be valid questions and concerns with proposed updates, including commenting against those wanting retention of greater secp256k1 -linked functionality. Some of the comments read strongly like AI posts too, being upvoted almost solely by other brand new accounts. To me that is concerning and I think those who have provably been involved here for a lot longer than those of us newer commentors would do well to consider this.

On the balance of risks, my view (as someone less technical than most on here, but with a lot of reason to care) is that the quality of any changes and proposals matters an exponential amount more than the speed of them. If we have major governmental entities not bringing forward shifts off of secp256r1 infrastructure before 2030-2035, then despite what Google/Cloudflare and other entities are hinting at/proclaiming, then I'm personally highly skeptical of the exact urgency of these proposals. As someone well versed in financial markets the coinciding of this with a broader tech/AI sell off and pressure is not to be ignored.

-------------------------

jla | 2026-12-18 11:51:58 UTC | #41

[quote="FutureofMoney, post:39, topic:3789"]
If we have major governmental entities not bringing forward shifts off of secp256r1 infrastructure before 2030-2035

[/quote]

Some examples that are not governmental entities but big corporations:

1. **Google Chrome (Chrome Root Program):** On December 3, 2026, Google announced that starting **March 15, 2027** (00:00 UTC), Chrome will stop trusting TLS certificate chains that include a Certificate Authority (CA) key using **ECDSA P-256 (secp256r1):** https://blog.google/security/keeping-https-connections-safe-in-chrome/ .

2. **Windows Blog (Microsoft Edge Team):** [Post-quantum certificate changes coming to Microsoft Edge](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/) (December 4, 2026). This post states that by **March 15, 2027**, Edge plans to stop trusting **ECDSA P-256 (secp256r1)** keys in Certificate Authority (CA) certificates.

I agree with the point on new accounts commenting here (and I am also one of those).

-------------------------

seed-cat | 2026-12-18 11:46:11 UTC | #42

Does this proposal support multisig?

For instance, a 2-of-3 with 3 SHRINCS/secp521r1 hardware wallet signers.

-------------------------

moonsettler | 2026-12-18 11:59:43 UTC | #43

[quote="sipa, post:1, topic:3789"]
Concretely, the resulting proposal is the addition of a P2MR output type (as in [BIP-0360](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0360.mediawiki)), with one leaf type for its script leaves.
[/quote]

This is an easy fix. Allow c0 leaves in P2MR and move these new rules to c2! Everyone will be happy.

-------------------------

bruce-104 | 2026-12-18 12:07:46 UTC | #44

I tested recovery of one Waystone P2MR output on regtest, with a P-521 primary leaf and a stateless SHRINCS fallback. A C++ test wallet and a private Gorilla adaptation produced byte-identical signed PSBTs and transactions without using the P-521 key.

After restart, the Gorilla adaptation loaded the policy from the saved account and found the original output. The node accepted the 1,562-vB transaction in a dry run.

[Regtest replay and exact fixture](https://github.com/bruce-104/waystone-regtest-replay/tree/168669eeccdba68bc322b188562a5ff9438253a3). Is there a preferred vector we could use to check the same leaf bytes, signing rules and witness across wallets?

Thanks,

Bruce

*AI disclosure: I used AI to run and check the tests.*

-------------------------

show1225 | 2026-12-18 12:48:22 UTC | #45

I disagree with the updated proposal and strongly prefer the previous one. But I also understand the
previous one cannot reach consensus fast enough. Could we deploy both and see which proposal people choose (I know it's complex, but better than just Waystone?)?

Given the rapid pace of AI progress, and now that the assumption of "no attack better than Pollard's rho" is gone, we cannot reliably calculate how much time we would have (after a break of `secp256k1`) until a break of `secp521r1`.

Even excluding P2PK coins, 23.5% of coins sit behind exposed public keys. I expect a substantial portion of coins in Waystone addresses will similarly end up with exposed pubkeys, leaving us to spend every single day hoping AI does not break `secp521r1`. Because of fungibility, holders do not just care about the security of their own coins, you must care about everyone else's as well.

Trust in ECC is already eroding, and we are simply not comfortable having our fate depend on its security. Frontier AI labs may not keep protecting us by limiting cryptography research and we should not be counting on them to do so in the first place. Ultimately, security is what Bitcoin sells, and relying on cryptography whose trust is eroding significantly lowers its value. Expectation that ECC will be invalidated without migration is important.

-------------------------

bruce-104 | 2026-12-18 12:50:09 UTC | #46

The numbers are still galactic and not practical

-------------------------

show1225 | 2026-12-18 13:25:17 UTC | #47

[quote="bruce-104, post:46, topic:3789, full:true"]
The numbers are still galactic and not practical

[/quote]

Yes, Kaiyi Zhang's & related studies are still galactic (and probably impossible to reach practical level). But what frontier AI labs found may not be. I even think what frontier AI labs have is a different approach from Kaiyi Zhang's one.

After reading NSA's statements and comments from the NCSC’s chief technology officer, I felt that attack cost of the affected cryptography is within the reach of nation state. I do not know it's 80-bit or 90-bit though. Anyway, trust in ECC is eroding much more rapidly than ever. It's not a matter of guessing how much security a curve has, but it is a matter of "Can we sleep comfortably relying on ECC?". And this "we" includes casual Bitcoin holders.

https://therecord.media/uk-cryptography-cyber-encryption

-------------------------

LearnBitcoin.com | 2026-12-18 13:53:31 UTC | #48

Since Waystone makes secp521r1 the everyday path, here is what this year's traffic would weigh under it. AI took one block in ten of 2026 (4,997 blocks) and re-weighed every transaction as if each input were spent from a P2MR leaf, keeping its real inputs, outputs and multisig keys.

Share of the 4M weight limit, average per block:

| **Leaf** | **Plain** | **Plain and sweeps** | **All traffic** |
|----|---:|---:|---:|
| As they were | 38% | 57% | 95% |
| secp521r1 | 50% | 72% | 120% |
| secp521r1 + secp256k1 | 57% | 85% | 139% |
| SHRINCS, 548 B | 78% | 123% | 196% |
| SHRINCS, 5,777 B | 448% | 787% | 1,205% |

A sweep has ten or more inputs and one or two outputs. "All traffic" adds Runes, inscriptions and other OP_RETURN transactions.

So today's payments and consolidations fit under either curve leaf with room left for a migration, and today's token traffic does not fit beside them. That is a fee question more than a capacity one: 53% of this year's transactions paid under 1 sat/vB.

I counted a 132-byte signature and a 67-byte key, which is your 131 and 66 with one byte each for the sighash type and the key prefix. If the leaf is laid out differently, let me know and I'll run it again. This is today's demand, not a forecast. Weight only, not validation cost.

The method and the per-block numbers are in the Hashcover thread: https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/43

-------------------------

oryhp | 2026-12-18 14:02:44 UTC | #49

I personally preferred the previous proposal, but I think this one is more likely to reach consensus because it has fewer obstacles.

The main disagreement I see is regarding the inclusion of k1 as a solo leaf option. I think it would help if proposals stated their goals explicitly. People may be suggesting tweaks to proposals because they're trying to solve slightly different problems.

Group 1: thinks outputs should have security strictly *above* k1 (>k1). That's how I interpret the goal of Waystone which is why I assume every leaf option's security is stronger than k1 alone. A solo k1 is the only option that does not increase the security (=k1). And I don't think that setting P-521's private key to 1 changes this meaningfully because if a user deliberately weakens one component, that's their choice. The construction still offers more than k1.

Group 2: is skeptical of k1 attacks, but still wants to hide k1 pubkeys until broadcast (≥k1). I'll first say that I think that hiding public keys behind a hash on its own is not a strong security notion. That said, the combination of hiding them behind a hash and offering a way to migrate directly while the coins are still behind the hash makes more sense.

In short, if the goal is to create an output where coins have >k1 security, then offering k1 doesn't make much sense. And if the goal is to offer ≥k1 security, then it *might* make sense. So are we targeting >k1 or ≥k1? I think that's where most of the disagreement comes from.

-------------------------

CatotheElder | 2026-12-18 14:26:41 UTC | #50

[quote="dplusplus1024, post:17, topic:3789"]
30 years of scrutiny have revealed no way to “backdoor” a (prime-order) elliptic curve. You cannot prove a negative. And no valid curves were “skipped” from the recently revealed timestamp seed in the creation of P-521. K curves, on the other hand, DO have a known EXTRA geometric symmetry that P curves do not (which enables the GLV endomorphism). So technically, K curves are “weaker” than P curves. That’s why the NSA didn’t use them for classified secrets and instead opted for their own R curves.

[/quote]

The burden of proof that P-521 is safe does not rest on conservative Bitcoiners, but instead on the ones advocating for introducing a new ECC into Bitcoin which could potentially compromise millions of coins as soon as they are moved.

And there are many clues that P-521 is likely backdoored:

* P-521 features oddly large base points and valid candidate curves were skipped during generation for no good reason, and the rationale is not documented.
* NSA has a track record of compromising cryptography standardized by NIST. The Snowden releases proved that NSA had installed a back door in Dual_EC_DRBG and then paid RSA Security to make it the default (which is a risk here in Bitcoin too if we implement this).
* P-521 existed when Satoshi created Bitcoin and he declined to use it purposefully, instead using the present non-NSA secp256k1. Why should we trust a curve he did not?
* Additionally, if quantum computers are ever built (a big if), and crack secp256k1 (another big if), it wouldn’t take them much longer to crack P-521 so it doesn’t really add security. “The polynomial scaling property of Shor's algorithm makes key size a delay, not a defence. Roetteler et al. (ASIACRYPT 2017) estimated that breaking a 256-bit elliptic curve key requires approximately 2,330 logical qubits and 485 billion Toffoli gates. The maximum elliptic curve size in common deployment is 521 bits (P-521), which increases the quantum cost by a factor of roughly twenty compared to P-256. That is a marginal change in the context of a fault-tolerant quantum computer already capable of breaking P-256. (Source: https://quantumsecuritydefence.com/quantum-news/shors-algorithm-rsa-ecc-quantum/ )

The urgency to add this NSA curve and the apparent lack of consideration for other options is indicative that we should pause and reflect.

-------------------------

plutoshine | 2026-12-18 14:51:56 UTC | #51

I've been a lurker here for far too long, but I reckon this post deserves a reply.

I wish to express my gratitude to @sipa and the other devs for their hard work under stressful circumstances and for their pragmatism. I have some sympathy for the tripwire, and I hope that proposal comes back in the future as an opt-in. However, you guys quickly realised that it would be controversial, and insisting on it would be fratricidal and would delay the adoption of the far more important aspect of your proposal, which is giving users security that doesn't rely on 256-bit EC.

My hat's off to you, sirs! Now let's get this proposal launched ASAP, and revisit the tripwire idea after we already have P-521 and SHRINCS up and running!

-------------------------

moonsettler | 2026-12-18 15:00:30 UTC | #52

[quote="oryhp, post:49, topic:3789"]
Group 1: thinks outputs should have security strictly *above* k1
[/quote]

Yes, but without any evidence that would suggest this is a necessary requirement.

[quote="oryhp, post:49, topic:3789"]
Group 2: is skeptical of k1 attacks, but still wants to hide k1 pubkeys until broadcast
[/quote]

Because this adds future optionality, Group 2 may be skeptical, but admits the probability is non-zero. Hiding public keys in itself is not a viable solution, agreed on that as well. Yet hiding unexecuted contract details is central to the design of taproot and P2MR.

We are all speculating here. Which is fine! People that say upgrades should not be "speculative" miss the entire point. Only in the future will we have more clarity on the situation or know who had better assumptions right now.

Wallets could react to shifting probabilities and changing circumstances within hours. Users even faster.

-------------------------

jla | 2026-12-18 15:06:34 UTC | #53

[quote="moonsettler, post:52, topic:3789"]
Yes, but without any evidence that would suggest this is a necessary requirement.

[/quote]

Disagree. I wonder what really counts as evidence at this point. Having top tech companies commit real resources to accelerate migration off ECC, IMO, should count as plenty of evidence on its own.

-------------------------

friendsofbitcoin | 2026-12-18 15:09:06 UTC | #54

[quote="moonsettler, post:52, topic:3789"]
but without any evidence that would suggest this is a necessary requirement.

[/quote]

Waystone BIP does not prevent Hashcover offering an alternative address. There is plenty of evidence secp256k1 might be degraded as well. I understand its far from proven or concrete but to suggest its only rumors is not accurate. The best evidence IMHO is watching what other companies, banks and governments are doing rather than saying.

-------------------------

capsize | 2026-12-18 15:51:49 UTC | #55

Simple and brilliant. Nicely done.

-------------------------

optout | 2026-12-18 15:57:34 UTC | #56

If the user defers the option to spend-time, and leaves open a secp256k1-only path (along with other combinations), the option is also available to quantum harvesters, in the case of a (very unlikely) secp256k1 Q day. (Note: the script paths are behind hashes, but can be guessed e.g. using wallet implementation details.)

If a user is worried about a secp256k1 Q day, he **should not** leave a **secp256k1-only** option open (decided at address creation-time).

If a user is not worried about a secp256k1 Q day, he can continue to use "legacy" segwit/taproot addresses.

For an existing output, the user can choose which spend path to use, but cannot choose which spend paths are open. It's possible to choose not to use a spend path, but it's not possible to "close" an existing spend path. So I don't see the value of a secp256k1-only option within P2MR, unless I misunderstand some part of the picture.

-------------------------

moonsettler | 2026-12-18 16:05:15 UTC | #57

[quote="jla, post:53, topic:3789"]
I wonder what really counts as evidence at this point.
[/quote]

Something we can verify and impacts practical security assumptions. I am not aware of any coming out so far.

[quote="friendsofbitcoin, post:54, topic:3789"]
There is plenty of evidence secp256k1 might be degraded as well.
[/quote]

Nothing new that I'm aware of.

[quote="friendsofbitcoin, post:54, topic:3789"]
The best evidence IMHO is watching what other companies, banks and governments are doing rather than saying.
[/quote]

I would say, that is only a good argument against continue to sit on our hands. However, Bitcoin has very specific resource constraints and other peculiarities that do not allow for blindly following web standards.

-------------------------

Specter1 | 2026-12-18 16:10:08 UTC | #58

[quote="moonsettler, post:57, topic:3789"]
Something we can verify and impacts practical security assumptions. I am not aware of any coming out so far.

[/quote]

I’ve made this point before, but I don’t think Bitcoin can afford to wait for more information. As [Tim pointed out](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588?utm_source=chatgpt.com), we need to prepare for plausible worst-case scenarios, even if they’re not necessarily the most likely ones.

By the time we get confirmation, depending on the severity of what’s been discovered, it may already be too late. Just look at how long we’ve been debating this particular issue, and we haven’t even got to some of the other contentious aspects of the soft fork yet, let alone activation and the actual migration of funds.

We’re also assuming that whoever discovers a practical attack will be kind enough to warn us. The first conclusive evidence we get could very well be the attack itself.

> Yes, but without any evidence that would suggest this is a necessary requirement.

One could argue that the same reasoning could be applied to anything, including SHA-256. But we don’t have two AI labs reporting cryptographic weaknesses, followed by some of the world’s largest technology and security companies simultaneously accelerating a transition away from SHA-256.

We do, however, have precisely that kind of response around 256-bit elliptic curves, with companies like [Google](https://bugzilla.mozilla.org/show_bug.cgi?id=2104141#c1), [Amazon](https://bugzilla.mozilla.org/show_bug.cgi?id=2104139#c1) and [Mozilla](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) moving towards P-384.

-------------------------

gmaxwell | 2026-12-18 16:29:03 UTC | #59

[quote="optout, post:56, topic:3789"]
If a user is worried about a secp256k1 Q day, he **should not** leave a **secp256k1-only** option open (decided at address creation-time).

If a user is not worried about a secp256k1 Q day, he can continue to use “legacy” segwit/taproot addresses.

For an existing output, the user can choose which spend path to use, but cannot choose which spend paths are open. It’s possible to choose not to use a spend path, but it’s not possible to “close” an existing spend path. So I don’t see the value of a secp256k1-only option within P2MR, unless I misunderstand some part of the picture.

[/quote]

I'm struggling to understand why some can't seem to understand how this position is mistaken.

For the umpteenth time:  If the vulnerable leaf (and the xpub to generate it) is not yet disclosed to a potential attacker, that path is not yet 'open'. The user can just move funds using a secure path.  They may have some race right as the attack is discovered as a result, but that may be an economically rational risk considering vs fee considerations for frequently used and lower value coins. Using an old output type doesn't help because it doesn't have an option of a secure move alternative.  Supporters of this proposal must inherently understand it, because the proposal adopts 521r which is helpful under the same sorts of conditions.

Unrevealed scripts cannot just be "guessed" -- not without off network private information such as an xpub. Which is again, why having 521r in this proposal does not moot having something stronger.

It is also not the case that someone (foolishly IMO) unconcerned about the security of k1 should be equally happy just using prior address types: major parties have been \*quite\* explicit about their desire to increase the value of their coins by creating forks which reduce the supply of coins by disabling the coins of anyone less proactive in upgrading.  Someone with no concern about k1's security should still very much want to be able to recapture the market value of their own coins lost to those forks by being able to sell on them which requires having a spending path they wouldn't disable.

So the loss of functional isn't an irrelevancy, it's a real loss.

-------------------------

moonsettler | 2026-12-18 16:26:08 UTC | #60

[quote="Specter1, post:58, topic:3789"]
I’ve made this point before, but I don’t think Bitcoin can afford to wait for more information.
[/quote]

That is orthogonal to the question? The question was "What constitutes as evidence?". You don't have to convince me about the importance of timely migration. I have been advocating for this work to begin for years. We are already too late in terms of market impact.

-------------------------

optout | 2026-12-18 16:41:18 UTC | #61

[quote="gmaxwell, post:59, topic:3789"]
For the umpteenth time: If the vulnerable leaf (and the xpub to generate it) is not yet disclosed to a potential attacker, that path is not yet ‘open’
[/quote]

Thanks for spelling this out, point taken!

So, if a user has an output with a secp256k1-only spend path and also other "fallback" spend path(s), and keeps the public key of this output secret (as well as its XPub), then he can use the secp256k1 path normally for as long as secp256k1 is considered safe. When this is no longer the case, he can use a fallback path, without worrying about the funds being stolen through the compromised secp256k1 path, or while in the mempool.

-------------------------

Jonny1000 | 2026-12-18 16:43:45 UTC | #62

[quote="gmaxwell, post:59, topic:3789"]
major parties have been \*quite\* explicit about their desire to increase the value of their coins by creating forks which reduce the supply of coins by disabling the coins of anyone less proactive in upgrading. Someone with no concern about k1’s security should still very much want to be able to recapture the market value of their own coins lost to those forks by being able to sell on them which requires having a spending path they wouldn’t disable.

[/quote]

The "major parties" who want to freeze coins and then potentially have a chainsplit, could want to freeze a K1 path in P2MR also.

-------------------------

gmaxwell | 2026-12-18 16:55:05 UTC | #63

[quote="Jonny1000, post:62, topic:3789"]
The “major parties” who want to freeze coins and then potentially have a chainsplit, could want to freeze a K1 path in P2MR also.

[/quote]

Absolutely, -- the whole concept is to use the reality (or pretext...) of a cryptosystem weaking to justify it.  But that's why everyone should want a z address: so they can have a branch that the freezers can't make an excuse to freeze. Even if they never plan to use that branch on Bitcoin they could use it on the freezyfork. (and, of course, use it on Bitcoin if it turned out their assumptions were wrong)

[quote="optout, post:61, topic:3789"]
then he can use the secp256k1 path normally for as long as secp256k1 is considered safe

[/quote]

Right, and 'safe' is also a time varying function of the market value of the coins. If the best-believed attack is an L\_(1/2,2) attack requiring 2^85 operations per key non-amortizable and has a energy floor of $8 million dollars, then a $100 output probably has nothing to fear from it-- but it could have a lot to fear from tx fees in a world where higher value outputs and more conservative users are using larger signatures..  But attacks improve and market prices change, so what might have seemed secure before may not be so great at the spend time.  This is why having optionality for more security is good.

-------------------------

Jonny1000 | 2026-12-18 16:54:19 UTC | #64

Ah ok got it. You have a z address, with say a SHRINKS leaf and a secp256k1 leaf and then you are safe from any freeze.

So someone who is:

1. Not at all worried about a break in the k1 curve
2. Worried about a potential freeze or chainspit related to the banning of k1 spends

Would probably want the option of a K1 only leaf in P2MR

-------------------------

Specter1 | 2026-12-18 16:56:06 UTC | #65

[quote="gmaxwell, post:59, topic:3789"]
If the vulnerable leaf (and the xpub to generate it) is not yet disclosed to a potential attacker, that path is not yet ‘open’.

[/quote]

I understand that, and I agree that excluding standalone secp256k1 represents a genuine loss of functionality. Although I would expect experienced users who wish to continue using secp256k1 to be capable of managing that risk on existing output types, including potentially submitting transactions directly to miners to avoid public mempool exposure should the need arise.

I recognise that this isn’t equivalent to having a SHRINCS fallback. My concern is more about how this plays out at scale.

I have little doubt that most people participating in this discussion are perfectly capable of maintaining good public key hygiene. What I’m less convinced of is how representative we are of the wider Bitcoin ecosystem.

Looking at [Faycal’s numbers](https://delvingbitcoin.org/t/what-survives-an-elliptic-curve-break-ownership-recovery-and-migration-of-existing-coins/3637?utm_source=chatgpt.com), 5.29 million BTC were exposed through reuse alone, and 86.9% of that value was received **after** the corresponding key or script was already public. And that’s without accounting for xpubs shared with third parties.

I don’t see why we should expect this behaviour to change significantly with a new output type.

> That may be an economically rational risk considering vs fee considerations for frequently used and lower value coins.

But how does an ordinary user realistically assess that risk? What constitutes a low-value UTXO today might look very different in a few years, depending on both the price of bitcoin and how quickly the cost of an attack falls. We don’t even know what that cost might be today. Any threshold we consider acceptable now would be largely arbitrary and subject to change over time.

We also shouldn’t assume that every potential attacker would be motivated by financial gain.

I think much of the disagreement comes down to how much weight we give to individual versus systemic risk. Something can be perfectly rational for an experienced Bitcoin user and still become a risk to everyone when adopted at scale.

Personally, I’m uncomfortable with the protocol offering an option to the general public whose safety in the event of a cryptographic break depends so heavily on users understanding the subtleties of public key exposure.

I’m also concerned about how this plays out over time. If a few years go by without anything happening, people may gradually regain confidence in secp256k1, accumulate more funds under that assumption and become less cautious about reusing addresses or sharing their xpubs. By the time something actually happens, we could find ourselves facing much of the same problem we’re trying to solve today.

-------------------------

sipa | 2026-12-18 17:10:27 UTC | #66

[quote="Specter1, post:65, topic:3789"]
I think much of the disagreement comes down to how much weight we give to individual versus systemic risk. Something can be perfectly rational for an experienced Bitcoin user and still become a risk to everyone when adopted at scale.
[/quote]

I think this is indeed the most fundamental point of contention here.

My concern, and the goal of this proposal as far as I am concerned, is preventing an erosion of the confidence in Bitcoin's security as a whole.

It is not about any individual user's coins. Of course the protocol should offer usable options for them to secure their coins, but it cannot prevent anyone from doing wholly inadvisable things (ranging from leaking their private key, or using an OP_TRUE script).

It is instead about not incentivizing the adoption *at scale* of things that over time may leave many users' coins exposed. My specific threat model is a situation in which a new-cryptography output gets activated, and a large portion of users and coins move to it, but in practice keep using standalone secp256k1 paths, even though they may have others. This will protect the few users who practice good key hygiene, but the majority will keep reusing addresses and whatnot. If a sudden catastrophic secp256k1 break happens, it will undermine confidence in Bitcoin as a whole, and the entire difficult migration we undertook will be for naught.

Bitcoin's defining value proposition is ability to rely on its guarantees. That takes many forms, and long-term confidence in the cryptography used to protect people's coins is one of them. A migration to a new output type where many keep using standalone secp256k1 does not address this.

-------------------------

gmaxwell | 2026-12-18 17:24:53 UTC | #67

[quote="Jonny1000, post:64, topic:3789"]
1. Not at all worried about a break in the k1 curve

[/quote]

Yes. Or they are worried about it, but also expect it to be uneconomical to apply to their own output any time soon--- e.g. worried that it might be broken such that with tremendous cost per key a private key could be recovered. Not worried that out of nowhere a speak and spell could crack it.  And they're using a wallet such as bitcoin core or electrum that doesn't send xpubs to third parties.  They don't need to be foolish or reckless to continue to want the option of a spend time choice to use k1, just economically self-interested.

[quote="Specter1, post:65, topic:3789"]
Although I would expect experienced users who wish to continue using secp256k1 to be capable of managing that risk on existing output types

[/quote]

How exactly do you expect them to manage the risk that large financial firms create a well funded fork that just excludes their coins outright under the pretext that they're insufficiently secure in a self-interested move to profit from the event?

[quote="Specter1, post:65, topic:3789"]
and 86.9% of that value was received **after** the corresponding key or script was already public

[/quote]

and look at how much that number has dropped recently-- reality is the vast majority of coins there were from exchanges themselves which were intentionally doing so and have begun cutting it out.  But in any case this is a great argument that it shouldn't be a typical behavior, not that it shouldn't be possible.  If we continue you argument against possibility, then it's an argument against having any support at all for anything but the strongest possible scheme.

What is the value of shrincs if you're going to assume security is limited by the weakest cryptosystem \*possible\* under the address type even when users may not choose to use it at all?

[quote="Specter1, post:65, topic:3789"]
I don’t see why we should expect this behaviour to change significantly with a new output type.

[/quote]

Bitcoin's security fundamentally depends on economics, as that's the only thing that prevents reorgs and all manner of other attacks. It's an additional risk to depend on economics-- sure, but not one that any bitcoin user can reject or disregard.


This is also connected to some of the comparisons with outside of bitcoin deployments don't make a lot of sense-- most of the PQ push has been key exchange, because privacy is vulnerable to store and decrypt attacks. Bitcoin's primary usecase is \*authentication\* and until this latest attack almost nothing was being done about PQ auth in industry, at it's treated as 'you can deploy it when it's needed'.  Optionality in a branch would be bitcoin's analog of 'deploy it when needed'.

To be clear I'm not arguing any wallet should be making k1 only branches for ordinary general use cases. It's a special considerations for use cases where the fee concerns dominate, including things like payment channels or petty cash. As far as helping users making good choices-- that's what wallet software is for, not the single protocol we're all forced to share.

[quote="Specter1, post:65, topic:3789"]
What constitutes a low-value UTXO today might look very different in a few years,

[/quote]

Which was a point I explicitly made: We don't know the coin value at spend time until spend time, the fee conditions, or the presumed security of any scheme-- which is why spend time is a pretty useful time to decide on the cryptosystem.

-------------------------

edil.medeiros | 2026-12-18 17:18:00 UTC | #68

[quote="gmaxwell, post:59, topic:3789"]
It is also not the case that someone (foolishly IMO) unconcerned about the security of k1 should be equally happy just using prior address types: major parties have been \*quite\* explicit about their desire to increase the value of their coins by creating forks which reduce the supply of coins by disabling the coins of anyone less proactive in upgrading. Someone with no concern about k1’s security should still very much want to be able to recapture the market value of their own coins lost to those forks by being able to sell on them which requires having a spending path they wouldn’t disable.

[/quote]

I see, that's a viewpoint I hadn't considered, that people would want to protect from future political decisions about consensus change.

Still trying to understand the trade-offs. If I keep coins on legacy outputs, I would expect any serious proposal to disable them to give active users time to move. Not out of benevolence, but because a contentious soft fork takes time to cook and deploy. Of course, it's hard to predict how much slack one would actually have to move, especially if everyone tries to migrate simultaneously.

Having standalone 256k1 in P2MR is indeed a way to hedge against that risk without having to adopt new cryptographic assumptions today.

But couldn't that also strengthen the case for disabling legacy outputs in the future? If the new output type is successful and widely adopted, proponents of such a fork could argue that everyone had plenty of time to move, even without changing cryptography.

More generally, I'm not sure there's any way to protect against future consensus changes through the design of an output type. A fork can always introduce new restrictions, including disabling standalone 256k1 in P2MR. The protection against such changes seems to be the social and economic difficulty of coordinating them, for good or for bad.

Of course, that doesn't mean we can't protect against particular scenarios, as you're suggesting. But I'm struggling to see how much weight we should give to those hypothetical future political decisions when designing the consensus rules today. They seem even harder to predict than the cryptographic threats we're trying to address, to know adding security margin against 256k1 degradation, which uncertainty is more about when than if that will happen.

-------------------------

gmaxwell | 2026-12-18 17:36:11 UTC | #69

[quote="edil.medeiros, post:68, topic:3789"]
More generally, I’m not sure there’s any way to protect against future consensus changes through the design of an output type. A fork can always introduce new restrictions, including disabling standalone 256k1 in P2MR.

[/quote]

I must have been unclear as Johnny seems to have had the same misread.  I'm not suggesting that people want to use k1 in Z addresses because they think it will keep their k1 from being disabled in a tokenomics freezer fork.  It would assuredly be disabled there.  But they want to use a Z address so they're able to have a shrincs spend path that wouldn't credibly be disabled there.
I fully agree that you can't protect against people creating forks-- anyone can create one at any time for any reason, it's an inherent and desirable property of the system although it's sometimes annoying and creates costs (just like any other freedom!).   But people can act to maximize their ability to spend their coins in forks that they can reasonably anticipate others creating.  At times in the past that meant sticking on legacy outputs (as there was a fad in creating segwitless forks), today that means having a PQ 'safe' spending path.

I'd counter that leaving out functionality here is exactly the kind of designing against future hypothetical that you're cautioning against.  Being flexible and letting god^wthe market sort it out is the alternative.

-------------------------

josh | 2026-12-18 17:38:55 UTC | #70

[Public key recovery](https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603) for secp521r1-only spends is an interesting idea that could meaningfully reduce transaction weight for many users (through a special leaf type that eliminates the explicit 66-byte public key).

I assume this was considered, but could you elaborate on why this wasn't included in the proposal? Was there an intentional attempt to preserve batch verification?

-------------------------

Specter1 | 2026-12-18 17:43:20 UTC | #71

[quote="gmaxwell, post:67, topic:3789"]
To be clear I’m not arguing any wallet should be making k1 only branches for ordinary general use cases. It’s a special considerations for use cases where the fee concerns dominate, including things like payment channels or petty cash. As far as helping users making good choices-- that’s what wallet software is for, not the single protocol we’re all forced to share.

[/quote]

I completely agree that standalone secp256k1 shouldn’t be the default for ordinary wallets. Where I think we disagree is on how confident we can be that it won’t become exactly that.

If I could be reasonably confident that standalone secp256k1 would remain an advanced option, tucked away in wallet settings and requiring users to explicitly opt in, I wouldn’t be opposed to it at all.

By including standalone secp256k1 in P2MR, aren’t we implicitly telling both wallet developers and users that we consider it secure enough to deploy? Do we realistically expect every Bitcoin user to understand what a public key is, how it can be exposed and what precautions they need to take to keep it private?

Given the additional complexity of supporting SHRINCS and the lower fees associated with secp256k1, as you pointed out yourself, what incentive would a wallet have to avoid simply making secp256k1 the default, even for ordinary users?

And why should we assume that wallet developers are necessarily better placed to make that decision? They have different incentives, different opinions on the risks involved, and in many cases commercial interests. Some may simply choose the cheapest and easiest implementation the protocol allows.

My concern is that by leaving this entirely up to wallet developers, we’re relying on them to exercise the very restraint we’re unwilling to exercise at the protocol level.

> What is the value of shrincs if you’re going to assume security is limited by the weakest cryptosystem \*possible\* *nder the address type even when users may not choose to use it at all?*

I’m not arguing that Bitcoin should only support the strongest possible cryptographic scheme. I’m arguing that there’s a difference between offering several schemes with different security margins and continuing to incentivise reliance on the very scheme that prompted this migration in the first place.

> and look at how much that number has dropped recently-- reality is the vast majority of coins there were from exchanges themselves which were intentionally doing so and have begun cutting it out. But in any case this is a great argument that it shouldn’t be a typical behavior, not that it shouldn’t be possible. If we continue you argument against possibility, then it’s an argument against having any support at all for anything but the strongest possible scheme.

Yes, and I think the fact that this has happened so recently is worth considering. People tend to take extra precautions when they perceive an immediate threat. The question is whether that behaviour persists once the sense of urgency fades.

It’s a bit like narrowly avoiding a car accident. You’re probably going to be particularly careful for the rest of that journey, but how much will it affect the way you drive six months later?

If several years go by without a practical attack materialising, I wouldn’t be surprised to see confidence in secp256k1 gradually return and some of those same bad habits creep back in.

-------------------------

gmaxwell | 2026-12-18 17:53:09 UTC | #72

I have no insight from the proposal authors, but recovery based signatures are the subject of a (potentially invalid) formerly-certicom patent which is being actively litigated against a number of Bitcoin companies due to its use in signmessage.

This is an example of the potential peril of patent non-disclosure in these discussions that I raised previously on delving.

But you are right that a {h(p),e,s} signature would be 130 bytes compared to 198 bytes for {P,R,s}.

At least if its defined to use 256-bit e someone would potentially have the option of creating a compressed storage/wire format that used the {h(p),e,S} after the patent issues were resolved, at least if some care is taken in how the hashes of the pubkey is setup.

-------------------------

AdamISZ | 2026-12-18 18:38:58 UTC | #73

[quote="oryhp, post:49, topic:3789"]
In short, if the goal is to create an output where coins have >k1 security, then offering k1 doesn’t make much sense. And if the goal is to offer ≥k1 security, then it *might* make sense. So are we targeting >k1 or ≥k1? I think that’s where most of the disagreement comes from.
[/quote]

If a secp256k1 leaf is added, both your Group 1 and Group 2 can be satisfied. Group 1 can simply never use the secp256k1 leaf. The argument is not about how to satisfy those two groups; the arguments (from the proposers) center around preventing *other* people (here, Group 2) from doing what *they* (the proposers) see as dangerous. That's why there's even any arguing going on here.

-------------------------

AdamISZ | 2026-12-18 19:00:39 UTC | #74

This isn't a good reason to ACK it, imo. A person wanting secp256k1 only pays substantially more in space/fees, here; while it is also an argument *against* the idea that "if bc1z is hybrid-only we don't have the danger that people will use secp256k1 only". So it's more like 2 different reasons to prefer a variant with a secp256k1 only leaf.

-------------------------

neha | 2026-12-22 20:19:13 UTC | #75

[quote="edil.medeiros, post:25, topic:3789"]
If you consider 256k1 fine, just keep using Taproot (or Segwit if you’re concerned with exposing public keys). If you want a SHRINCS fallback while continuing to spend with 256k1 alone, I understand the convenience, but that fallback doesn’t protect your coins against an attacker who can satisfy the 256k1 leaf.

[/quote]

But these are *exactly* the reasons why people want the opportunity to have a bare secp256k1 leaf.

1. They want to use tapscript (which they can't in other output types), and they do not want a bare secp256k1 public key on chain (which P2TR requires)
2. They would like the option to include a SHRINCS or P-521 leaf that they can decide to use (or not) at spend time, evaluating the risk
3. They intend to keep the secp256k1 public key private, and if they don't, they understand the risk they are taking.

I am not saying I agree with this positioning, but I don't think it's wise to dismiss it. It's real and there are hard tradeoffs here.

-------------------------

neha | 2026-12-18 19:18:57 UTC | #76

This is not entirely true. While it gives you the same *security* as a bare secp256k1 key, you still have to pay the on-chain fee costs of providing the (well-known) P-521 signature.

-------------------------

edil.medeiros | 2026-12-18 19:22:51 UTC | #77

[quote="gmaxwell, post:69, topic:3789"]
But they want to use a Z address so they’re able to have a shrincs spend path that wouldn’t credibly be disabled there.

[/quote]

Oh, I see.

One can still argue that they can still achieve it by using an insecure private key in a P-521 + 256k1 hybrid. I concede that it has additional costs, but we can't say it's technically more convoluted than some second layer designs (e.g. covenant-less Ark) that have to work around considerable consensus limitations.

Of course, there's an important difference: those constraints were already in place, while here we're designing a change that could accommodate bare 256k1 more conveniently. But I wonder why the concern with systemic risks over individual convenience, which has been an important restraining factor in covenant discussions, wouldn't apply here too.

My concern is that wallets may adopt P2MR while continuing to rely exclusively on 256k1, so we end up with a lot of coins supposedly migrated to stronger cryptography that aren't really protected against a break of 256k1.

As I argued in https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/99 , I think there's some fundamental dilemma at play: exclusivity and control of coins. We need both for Bitcoin to function as property, which in turn is essential for its monetary properties. Your point helps protect the latter: users can keep using the cryptography they trust including for an adversarial scenario where a future fork will disable ECC spending altogether. That's a legitimate use case I hadn't considered.

But the scenario driving the current consensus change is one in which 256k1 may no longer be trustworthy enough to guarantee exclusive control over coins (which seems more plausible to me). If an attacker can break 256k1 and the public key is known, the SHRINCS fallback doesn't protect the coin; i.e. the system gets more fragile on the aspect of exclusive control of coins in general. We're still relying on public-key secrecy, which is shaky ground to build upon. By adding the bare 256k1 we lose the ability to reason about the security margins of the system as a whole to have to reason about individual coins, an impossible task since we don't know the scripts in advance.

I don't know which effect would dominate, and I think that's the actual trade-off we should be discussing, how we design for two (apparently) conflicting goals. I guess my disagreement is about the role of consensus design. I think the new output type should establish a reasonable baseline to ensure we all feel we own our coins, even if people can deliberately work around it.

I can probably live with leaving the market find some good (if not optimal) operating point from incomplete local information, that's what they do best. I just think we are moving from a known regime that worked so far for us (to know, have an understandable security margin as a whole and leave individual constructions manage individual risk and innovation) to a world in which we are also delegating the security margin decision to the individuals in the market. That's a whole new (and scary) world.

[quote="neha, post:75, topic:3789"]
I am not saying I agree with this positioning, but I don’t think it’s wise to dismiss it. It’s real and there are hard tradeoffs here.

[/quote]

Not trying to dismiss anyone for the sake of proving them wrong, but to challenge and find the flaws in my own reasoning in the opening, which @gmaxwell helped me see a legit justification that was not clear to me. Sorry if I sounded like that.

-------------------------

neha | 2026-12-18 19:33:36 UTC | #78

[quote="Specter1, post:65, topic:3789"]
I don’t see why we should expect this behaviour to change significantly with a new output type.

[/quote]

Because the fundamental security of this new output type *depends* on you not engaging in this behavior, which wasn't true before (you couldn't lose money by revealing your public key in the wrong circumstances).

I'm not saying it will be easy to make people understand that (or if it's even possible at scale) but there is definitely a reason why we should expect the behavior to change!

-------------------------

neha | 2026-12-18 19:42:40 UTC | #79

[quote="edil.medeiros, post:77, topic:3789"]
Not trying to dismiss anyone for the sake of proving them wrong, but to challenge and find the flaws in my own reasoning in the opening, which @gmaxwell helped me see a legit justification that was not clear to me. Sorry if I sounded like that.

[/quote]

Fair! I shouldn't have attributed that intention to you, and edited my post to remove it. Thanks for pointing that out.

-------------------------

oren-z0 | 2026-12-18 19:54:21 UTC | #80

[quote="sipa, post:66, topic:3789"]
It is instead about not incentivizing the adoption *at scale* of things that over time may leave many users’ coins exposed.

[/quote]

For many people, Waystone is also a proposal that incentivizes users to switch to a novel implementation of secp521r1, potentially playing into the hands of a FUD-driven social attack (given that there is still no conclusive evidence of a vulnerability in secp256k1). Personally, I plan to move my coins to a `(secp256k1 + secp521r1) || SHRINCS` wallet, knowing that a `secp521r1 || SHRINCS` wallet would be \~33% cheaper to spend from via the EC branch.

Even if, like me, you're reluctant to place your trust entirely in a single elliptic curve, you might still find it unnecessarily restrictive to disallow secp256k1-only signers in a multisig setup, where one or more signers already use secp521r1.

I'd like to propose two possible compromises between Waystone and HashCover:

# **a. Mandatory secp521r1 + secp256k1**

Both secp521r1-only, secp256k1-only will be disallowed for now (and either both secp521r1+SHRINCS, secp256k1+SHRINCS will be allowed or not). This would be the simplest solution to implement without giving either curve a cost advantage. Once more information becomes available about the latest AI findings and whether or not they apply to all 256-bit elliptic curves, we could revisit more cost-effective alternatives. Those who are worried that the other EC might reveal some information that they want to keep private, are welcome to use a fixed guessable private key for that other signature (e.g. "4").

# **b. Padded secp256k1**

Under P2MR, require secp256k1 public keys and signatures to be zero-padded to match the sizes of their secp521r1 counterparts.

This would likewise eliminate any cost advantage for either curve and prevent irresponsible wallet manufacturers from marketing a secp256k1-only wallet as the "cheaper" P2MR-compatible option.

Although I personally wouldn't use this approach in a singlesig wallet, I think it could be useful for more cost-effective multisig setups.

-------------------------

oryhp | 2026-12-18 20:24:23 UTC | #81

[quote="AdamISZ, post:73, topic:3789"]
If a secp256k1 leaf is added, both your Group 1 and Group 2 can be satisfied. Group 1 can simply never use the secp256k1 leaf.

[/quote]

Apologies, I should have been clearer. In terms of actions a user can make, >k1 is a subset of ≥k1, so we can indeed satisfy both groups. However, in terms of outputs (properties), it doesn't necessarily preserve them. For instance, the `outputs should have security strictly above k1 (>k1)` property gets broken.

[quote="AdamISZ, post:73, topic:3789"]
the arguments (from the proposers) center around preventing *other* people (here, Group 2) from doing what *they* (the proposers) see as dangerous.

[/quote]

I think that's a part of it, but my view is slightly different. To simplify, I've thought of Bitcoin as:

order = secured by physics (PoW)


state transitions = secured by (unbreakable) math, assuming no crqc

The order of blocks is probabilistic (by design) so one could easily imagine attacks on it. The signatures securing state transitions, though, was the safest thing in the entire system for me, precisely because it's security rests on math alone. Transitions are secure at all points in time. For days I've seen numerous discussions how users can decide if their outputs are worth stealing. In my mind, the idea of users calculating if their outputs are economically safe switches security from math-only to math\*economics. I'm also uneasy about potentially spreading the use of one-way functions (k1) for which we are getting some (untrusted, but persistent and from different sources) signals that they may soon become two-way functions. I understand wanting to protect non-technical users from shooting themselves in the foot, but I'd also want to maximize, within reason, the chance that the system relies on sound one-way functions. We can't guarantee that, and not getting any information about what the hell the attacks even are only makes it harder for everyone. But an upgrade to a bigger curve seems reasonable to me (not a cryptographer! :slight_smile:) and it's likely that a bigger curve will give us a stronger and longer lasting function against classical attacks. In short, I don't think of it as just about saving the users, I also want the system to use strong functions to protect the coins and not using solo k1 leaves means more people rely on a stronger function which I think may be a good thing. That said, I also understand the "give us all the legos to play with and leave us alone in the playground" point of view which is a bit less constrained.

-------------------------

Danblitz | 2026-12-18 20:41:48 UTC | #82

With quantum any extra qbit matters since they don't scale linear, as per Satoshi, I don't know, he could have choose it because it was smaller.

-------------------------

ckuemmerle | 2026-12-18 20:45:07 UTC | #83

I appreciate the clarification regarding systemic risk. I agree that the relevant question extends beyond the security of any individual user's coins.

However, I think there is an important counterfactual to consider when assessing the systemic implications of allowing standalone secp256k1 spending paths.

Excluding standalone secp256k1 from P2MR does not imply that the corresponding users will migrate to secp521r1 or SHRINCS. Some fraction may simply remain on existing output types, including P2TR, where their public keys remain exposed and no alternative cryptographic spending path is available.

As @joostjager pointed out in [#37](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/37), maximizing adoption of outputs with a SHRINCS exit might be a worthwhile objective in itself.

I would like to quantify one aspect of the incentives involved.

### Transaction costs and throughput

Consider two P2MR constructions, using braces to denote Merkle branches:

* **A:** `{secp256k1, {secp521r1, SHRINCS}}`
* **B:** `{secp521r1, SHRINCS}`

Construction A provides access to all three cryptographic schemes, with secp256k1 at depth one. Construction B is supported by Waystone as proposed.

Suppose we spend through the secp256k1 leaf in A and the secp521r1 leaf in B, in an otherwise identical singlesig transaction with one P2MR input and two P2MR outputs.

Using the proposed signature and public key sizes, a one-byte scheme prefix and an implicit default sighash, I obtain the following estimates.

|  | Construction A | Construction B |
|----|----|----|
| Public key | 32 B | 66 B |
| Signature | 64 B | 131 B |
| Leaf script | 35 B | 69 B |
| Control block | 33 B | 33 B |
| Raw transaction size | 275 B | 376 B |
| Transaction weight | 686 WU | 787 WU |
| Virtual transaction size | 172 vB | 197 vB |
| Fee at 4 sat/vB | 688 sat | 788 sat |

For comparison, an equivalent P2TR key-path transaction consumes 154 vB. Construction A would therefore reduce the additional cost of migrating from Taproot from 43 vB to 18 vB per transaction.

As a thought experiment, suppose blocks consisted exclusively of these transactions. Under the existing 4 MWU block weight limit, allowing approximately 1,000 WU for block overhead, we would obtain:

|  | Construction A | Construction B |
|----|----|----|
| Transactions per block | 5,829 | 5,081 |
| Transactions per second | 9.72 | 8.47 |
| Serialized block size | 1.60 MB | 1.91 MB |
| Annual blockchain growth | 84.3 GB | 100.4 GB |

Construction A would thus accommodate approximately **14.7% more transactions per block**, while also reducing storage and bandwidth requirements for this transaction profile.

The empirical analysis of 4,997 blocks by @LearnBitcoin.com, referenced in [#48](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/48) and detailed in the [Hashcover thread](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/43), suggests that the difference in required block weight could be even more pronounced for existing transaction patterns.

I think these differences are significant, particularly given the considerable effort the Bitcoin community has historically invested in improving transaction efficiency.

### Spend-time optionality

I largely share the arguments made by @gmaxwell and others regarding spend-time optionality.

For applications where public keys can reasonably be kept confidential until spending, the relevant cryptographic timescale is the time required to compromise a particular, previously undisclosed public key relative to the transaction confirmation window.

As long as there is no credible evidence that such short-exposure attacks are practically feasible, I see little justification for requiring users in this situation to burden themselves and the network with the additional cost of publishing a secp521r1 public key and signature with every ordinary spend.

Construction A would allow these users to prepare for a deterioration of either secp256k1 or ECC more generally, while retaining the ability to make their cryptographic choice based on the information available at spending time.

I appreciate that public-key confidentiality cannot be assumed universally and that a practical breakthrough may precede any publicly available evidence of it. These are legitimate reasons for wallets to adopt more conservative defaults.

One additional consideration is that public-key exposure and address reuse are themselves endogenous to the security incentives provided by the protocol.

Much of today's wallet infrastructure was developed under the assumption that sharing public keys or xpubs with third parties primarily entails a privacy trade-off. If such disclosures acquire more direct financial security implications, I would expect both users and wallet developers to respond accordingly.

This could have positive externalities for Bitcoin beyond the immediate cryptographic considerations, including stronger incentives to operate independently validating nodes, adopt privacy-preserving wallet synchronization protocols, and reduce reliance on centralized wallet infrastructure.

While I certainly would not assume that these behavioral changes will occur universally, I am equally reluctant to extrapolate current public-key exposure practices into an environment in which the economic incentives for maintaining public-key confidentiality are substantially different.

### Fungibility and adoption

There is also a broader monetary consideration on which I have a somewhat different perspective.

> Specifically, it means that any address starting with “bc1z” will mean “safe against a weakened secp256k1”.

I wonder to what extent the observability of migration to stronger cryptographic assumptions should be a design objective in itself.

Even under Waystone as proposed, observing a `bc1z` address provides rather limited information about the actual security of the corresponding UTXO. For instance, nothing prevents a user from including an `OP_TRUE` leaf in the script tree, relying on compromised key generation, or introducing unintended dependencies between cryptographic keys.

Excluding standalone secp256k1 eliminates a specific class of cryptographic dependencies that might otherwise be widely adopted. However, I think the systemic implications of this restriction depend critically on how it affects adoption behavior.

In particular, I see two competing effects.

* **Allowing standalone secp256k1** may encourage some users who would otherwise have adopted P-521 or SHRINCS to retain a spending path that depends on the security of secp256k1.
* **Excluding standalone secp256k1** may encourage some users who would otherwise have adopted P2MR with a hidden secp256k1 public key and a precommitted SHRINCS spending path to remain on existing output types, including P2TR, where the secp256k1 output key is necessarily exposed.

The latter group seems particularly relevant to me. These users could obtain meaningful additional protection against a deterioration of secp256k1 without having to change their ordinary signing behavior or incur the full transaction cost associated with P-521.

Ultimately, I would be interested in maximizing the fraction of Bitcoin's supply that remains securely spendable by its legitimate owners in the event of a serious cryptographic breakthrough. It is unclear to me that maximizing the fraction of UTXOs whose address format signals independence from standalone secp256k1 verification necessarily achieves that objective.

-------------------------

sjors | 2026-12-18 21:05:26 UTC | #84

Today we're unsure if k1 is safe. We might therefore deploy this soft-fork in a rush. Nobody should be spending from k1-only leaves while this uncertainty is looming.

But what if it's later revealed that it was a complete nothing-burger? Or that practical attacks are not expected for many years. Then suddenly k1 is fine to use *at spend time*, at least for a while. If that option is then not available, people will migrate back to taproot, until the next surprise announcement is made.

Being able to enjoy the good things before the bad thing happens, was the original motivation behind trip-wire. That's still a useful design-goal (with serious safety trade-offs).

[quote="gmaxwell, post:59, topic:3789"]
If the vulnerable leaf (and the xpub to generate it) is not yet disclosed to a potential attacker, that path is not yet ‘open’. The user can just move funds using a secure path. They may have some race right as the attack is discovered as a result, but that may be an economically rational risk considering vs fee considerations for frequently used and lower value coins.
[/quote]

I think we need to move in the direction of treating EC public keys like private keys. This is a big conceptual shift, and not everyone is ready for that.

For those who aren't ready, the recommendation should be: "use a single *k1 + p521* leaf". This should be a matter of pulling in a libsecp256k1 equivalent, tweak the address derivation code a bit, and make two signatures. A few years later that recommendation could change to: "just use p521".

(I expect SHRINCS to remain a specialty-wallet thing until q-day is perceived to be closer)

We can't prevent wallet implementers from ignoring this recommendation:

[quote="reardencode, post:12, topic:3789"]
As I posted on X in response to this proposal, my secret key for P521 when used in a hybrid with secp256k1 is 3.
[/quote]

But I don't think they'll even do this. More likely they'll stick to P2PKH and P2WPKH addresses and market those as "quantum-secure". Until they can't get away with that anymore. Then they'll offer a private mempool service to migrate to p521.

In a world where we allow k1-only leafs, they could do the same. But at least then it's a lighter lift to cajole them into switching to k1 + p521. In any case, I'm very skeptical about nudging this at the protocol level.

-------------------------

oren-z0 | 2026-12-18 21:21:02 UTC | #85

[quote="sjors, post:84, topic:3789"]
Today we’re unsure if k1 is safe. We might therefore deploy this soft-fork in a rush. Nobody should be spending from k1-only leaves while this uncertainty is looming.

[/quote]

The same argument could be made about secp521r1 - a novel implementation of a curve with politically controversial origins.

In terms of fees, the current Waystone proposal creates too strong an incentive to choose a secp521r1-only wallet over a secp521r1+secp256k1 wallet.

A reasonable compromise would be either to require both secp521r1 and secp256k1 for every non-SHRINCS spend or, for those willing to take the risk, to allow a cheaper single-curve signature without giving either curve a fee advantage.

Please see [my earlier proposals](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/80).

-------------------------

Specter1 | 2026-12-18 21:42:47 UTC | #86

The Waystone team has already made significant concessions since the initial proposal, first by including secp256k1 in hybrids and then by dropping Tripwire.

Yet it seems that each concession is quickly taken for granted, and the discussion immediately moves on to the next one. At some point, we risk drifting too far from the original purpose of the proposal.

Reaching rough consensus requires a willingness to compromise on all sides. Every concession made to accommodate one side risks alienating the other. As Matt pointed out, perhaps the best compromise is one where everyone is equally unhappy.

Allowing standalone secp256k1 could also cost Waystone the support of people who favour it precisely because it guarantees a move away from relying solely on secp256k1.

I think the discussion has largely become a philosophical one at this point. One view is that the risks individuals choose to take with their own coins concern them alone. That also raises the question of how well those risks are actually understood by ordinary users, many of whom simply trust the protocol when buying Bitcoin.

The other view is that a risk considered acceptable at an individual level can become a systemic risk when taken by millions of users particularly when the option in question is likely to be attractive to both wallet developers and users given its familiarity, ease of implementation and lower fees.

I think the team should carefully consider every objection while remaining firm on the core design goals of the proposal. The uncertainty surrounding secp256k1 is precisely what gives this migration its current urgency.

Personally, I think the best compromise would be to leave standalone secp256k1 out of Waystone for now. Those who still want to use it could keep the bulk of their funds secured by SHRINCS while continuing to use existing address types for smaller amounts and everyday transactions.

If a year from now no practical attack has emerged and further research gives us good reason to regain confidence in secp256k1, why not revisit its inclusion in P2MR then?

But if we allow it today and find out a year from now that our concerns were justified, it may already be too late to reverse course.

We should be careful not to compromise Bitcoin’s long-term security in an attempt to accommodate everyone in the short term.

-------------------------

oren-z0 | 2026-12-18 21:45:51 UTC | #87

The inclusion of a standalone secp521r1 option, as a cheaper alternative to secp521r1+secp256k1, also seems to many as too novel and uncertain. It should be postponed until OpenAI and Anthropic, which AFAIK haven't argued anything specific about secp256k1, will reveal more information. If it's a nothingburger, we can open the secp256k1-only option and the secp521r1-only option at the same time.

-------------------------

sipa | 2026-12-18 22:15:28 UTC | #88

[quote="josh, post:70, topic:3789"]
I assume this was considered, but could you elaborate on why this wasn’t included in the proposal? Was there an intentional attempt to preserve batch verification?
[/quote]

We've considered alternatives that are more compact. Public key recovery is one, but using the (e,s) Schnorr form is simpler, slightly faster, almost the same size, and avoids the issues @gmaxwell mentions:
* **As proposed**: pubkey is $P$, signature is $(R,s)$. Verification is $sG \stackrel{?}{=} R+eP$ with $e=H(R,P,m)$. Pubkey and signature together are 66+131=197 bytes.
* **(e,s) form**: pubkey is $P$, signature is $(e,s)$. Verification is $e \stackrel{?}{=}H(R,P,m)$ where $R=sG-eP$. Pubkey and signature together are 66+98=164 bytes.
* **Pubkey recovery**: pubkey(hash) is $h$, signature is $(R,s)$. Verification is $h \stackrel{?}{=}H(P)$ with $P = e^{-1} (R-sG)$ and $e=H(R,h,m)$. Pubkey(hash) and signature together are 32+131=163 bytes.

Lowercase variables $(e, s, h, m)$ are 32-byte scalars, while uppercase variables $(R, P)$ are curve points (which can be encoded in 66 bytes).

The reason for picking neither of the shorter forms is that the primary concern is about verification time. Neither is compatible with batch validation (which could cut down that verification cost), while simultaneously also increasing per-byte costs (by being smaller). All while the impact on transaction weight is at most ~10% for single-signature inputs (due to witness discount) and up to 20% in the extreme.

-------------------------

gmaxwell | 2026-12-18 22:41:24 UTC | #89

derp, --blonde moment left me thinking that a H(P),e,s signature was possible.  Is the trick to avoid the inverse to get R' out of projective coordinates available in 521r?

-------------------------

gmaxwell | 2026-12-18 22:48:13 UTC | #90

[quote="oren-z0, post:85, topic:3789"]
In terms of fees, the current Waystone proposal creates too strong an incentive to choose a secp521r1-only wallet over a secp521r1+secp256k1 wallet.

[/quote]

Meh. When you work out the math it's a fairly minor boost on top of the other data in a transaction esp since it's all witness. And in the (likely!) case that k1 is eventually rendered much less secure by further advances having to include it would just be a waste of capacity.  K1 only helps you against conjectural 521r weaknesses if k1 is more secure than those weaknesses.

I think your comment indirectly speaks to the peril of people trying to impose their idea of "secure" on others-- for you that means \*requiring\* k1, for others it means not allowing k1 by itself.  It shouldn't be the network's business-- that's the job for public advocacy.

-------------------------

darioAnongba | 2026-12-18 22:51:39 UTC | #91

[quote="gmaxwell, post:90, topic:3789"]
I think your comment indirectly speaks to the peril of people trying to impose their idea of “secure” on others-- for you that means \*requiring\* k1, for others it means not allowing k1 by itself. It shouldn’t be the network’s business-- that’s the job for public advocacy.

[/quote]

What would we do without you? Thank you again for participating in this and making sense. Agree 100%

-------------------------

shafemtol | 2026-12-18 23:26:50 UTC | #93

Even the curve already exists!

-------------------------

sipa | 2026-12-18 23:59:12 UTC | #94

[quote="gmaxwell, post:89, topic:3789"]
Is the trick to avoid the inverse to get R’ out of projective coordinates available in 521r?
[/quote]

In theory, yes, but that only helps if only the R.x coordinate is compared (as in ECDSA). In BIP-340, and the successor we're considering here, the R.y coordinate is constrained too (which is necessary for batch verifiability). With that, it is more efficient to bite the bullet and convert the recomputed R ($sG+eP$)'s Jacobian coordinates to affine ones (it's not too bad; the modular inverse is ~1.75 µs here for 521 bit).

-------------------------

dplusplus1024 | 2026-12-19 02:21:53 UTC | #95

But it really doesn't have to change. We can make decisions now to prevent that from being the case. I vote to keep pubkeys public!

-------------------------

suhailsaqan | 2026-12-19 09:04:19 UTC | #96

Regarding signature serialization, does the 131-byte P-521 signature refer to the signature itself excluding the sighash byte? Since Waystone references BIP342 but uses the public key prefix approach from CHECKSIGMUX, I wasnt sure whether the usual BIP-342 behavior applies (131 bytes by default, 132 with an explicit sighash), or whether a sighash byte is always required as in CHECKSIGMUX. This is important for hybrid signatures

-------------------------

Nuh | 2026-12-19 08:08:53 UTC | #97

[quote="sorpaas, post:30, topic:3789"]
For those who still want a standalone secp256k1, you can already do that under this Waystone proposal:
[/quote]

Then what is the point of paternalism? We are already in this mess because someone decided that the users don't deserve script tree without a key path spend ... can we stop talking about soft forks that are more restrictive than necessary?

-------------------------

suhailsaqan | 2026-12-19 09:02:07 UTC | #98

[quote="dplusplus1024, post:17, topic:3789"]
And no valid curves were “skipped” from the recently revealed timestamp seed in the creation of P-521.

[/quote]

I might be missing something, but anthropics writeup doesnt even explain how the P-521 base point G was actually chosen. It gets into the seed generation but doesnt talk about that part. Is there another source that covers it? And wheres the P-521 analysis thats shows that no valid candidates were skipped? I couldn't find either in the report

-------------------------

conicalflask | 2026-12-19 08:56:16 UTC | #99

I would prefer a proposal which allowed secp256k1-only spend paths. If you really didn't want people to end up using it unknowingly, one could define required defaults in the BIP, so that any wallet implementing a secp256k1-only spend path by default is not compliant, and can be derided as such (I would require a SHRINCs (hybrid) path by *convention*, not consensus, too).

I'm unconvinced by arguments about being able to use the address format as an on-chain heuristic. With the option of secp256k1-only spend paths, on-chain public key exposure of such paths is detectable. While off-chain exposure via message signing or xpubs is possible, **we should be strongly advocating against doing either**, regardless, for myriad reasons. Advisory BIPs and more hostility to ecosystem actors encouraging bad practices are well warranted at this point.

There are a few scenarios, like multi-party multisig and silent payments, where long-term public key exposure may be necessary, but these are already beyond relevance to the 'clueless user' argument.

All that said, I'm not against this proposal, but if accepted, it should not be used as an argument against an alternative, more permissive format with sufficient demand. I appreciate the flexibility thus far, though.

-------------------------

hodlinator | 2026-12-19 09:22:26 UTC | #100

As we cannot fully prevent people sending to us via an old address we've already spent from, including a k1-only path seems less preferable to me. I'd rather have revealed the pubkeys for a k1+521 combo when someone *sends to me* using an old address.

A counterpoint could be that for larger amounts one should probably always ask the receiver for a fresh address (liveness requirement) or use silent payments if available.

-------------------------

conicalflask | 2026-12-19 09:47:05 UTC | #101

If somebody sends to an address you've already spent from, you can move the coins to an address you haven't spent from. If there's a real, ongoing attack, and the coins are stolen before arriving in a safe address, the sender has lost their money, not you.

Bitcoin addresses are single use. If I send to an address you gave me in the past for a different send, I have *no way* of knowing that you still have the keys (and are the only person in possession of the keys) to spend from that address.

I also have no way of knowing either in the former case, mind, but if you give me an address, and I send to it, the responsibility is on you. If I send to an address I *think* you have sole control over, the responsibility is on me.

Even in the case of silent payments, you should be confirming that the payment code hasn't been taken down from whatever mechanism you found it via originally, before sending. What if the person you're sending to was previously relying solely on ColdCard-derived entropy?

-------------------------

Danblitz | 2026-12-19 11:20:46 UTC | #102

[quote="sjors, post:84, topic:3789"]
But what if it’s later revealed that it was a complete nothing-burger?

[/quote]

We are moving to a block increase for full POQ anyway, so what a few more bytes, blocks are hardly full these days with demand so weak. Everyone is moving away from 256.

-------------------------

Nuh | 2026-12-19 13:22:04 UTC | #103

Oh so we are going to have block size increase but script expressivity and freedom is too controversial, good to know.

-------------------------

ThomasV | 2026-12-19 15:03:00 UTC | #104

[quote="sipa, post:1, topic:3789"]
An *opt-in* Tripwire feature may still be useful, but unlike the earlier approach that would have covered all secp521r1 use (except when paired with SHRINCS), this doesn’t require being part of the same proposal and can be discussed separately, or could even be added later through a separate consensus change. For example, a new leaf type could be added with similar semantics to the leaf type discussed below, except opting in to the Tripwire, while the initial leaf type would remain unencumbered. It also opens the door to exploring alternative forms of opting in to disabling, for example through [Miner Lockdown](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ?pli=1), or the [SCRAM](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/100) idea that allows explicitly identifying a lockdown trigger UTXO. Thus, in the interest of making progress on the core proposal itself, we drop Tripwire entirely from it.

[/quote]

As much as I am happy to see that the mandatory Tripwire has been removed, I think an *opt-in* version would be desirable *in this soft fork*. It could take the form of a new opcode: someone suggested `OP_TRIPWIRE_<curve>`in the other thread. An opcode makes sense for an opt-in feature, because the decision to use it is at the leaf level. Its existence would not impact users who do not want it, so it would likely not raise as much opposition as the mandatory tripwire.

-------------------------


mtnk2005 | 2026-12-19 16:56:16 UTC | #105

I'd like to add one point that hasn't been mentioned yet: if we allow standalone `secp256k1`, then Phase A of [BIP-361](https://github.com/bitcoin/bips/blob/0920e60638546bbb982dd5f2b7ad21a9f4617ea6/bip-0361.mediawiki) ("Permitted sends are from legacy scripts to PQ scripts") becomes difficult to implement. This is because, from a `bc1z` address alone, there is no way to tell whether it contains standalone `secp256k1` or not, making it difficult to determine whether sending to that address should be permitted. This is one of the reasons why I lean toward not allowing standalone `secp256k1`.

-------------------------

moonsettler | 2026-12-19 16:55:14 UTC | #106

[quote="mtnk2005, post:105, topic:3789, full:true"]
because, from a `bc1z` address alone, there is no way to tell whether it contains standalone `secp256k1` or not, making it difficult to determine whether sending to that address should be permitted.
[/quote]

This is not an issues, given proper implementation. Address type is not the only thing that can be used to differentiate, we also have script leaf versions in P2MR. Allowing c0 as is and implementing waystone rules in c2 still gives you the same discretionary power in the future.

-------------------------

sipa | 2026-12-19 16:58:36 UTC | #107

[quote="suhailsaqan, post:96, topic:3789, full:true"]
Regarding signature serialization, does the 131-byte P-521 signature refer to the signature itself excluding the sighash byte? Since Waystone references BIP342 but uses the public key prefix approach from CHECKSIGMUX, I wasnt sure whether the usual BIP-342 behavior applies (131 bytes by default, 132 with an explicit sighash), or whether a sighash byte is always required as in CHECKSIGMUX. This is important for hybrid signatures
[/quote]

The listed signature sizes are for the components of the hybrids. As stated, a secp521k1+SHRINCS spend would include at least:
* The public key:
  * 2 WU for the `OP_PUSHDATA1`
    * 1 WU for the opcode itself
    * 1 WU for the length argument
  * 115 WU for the hybrid pubkey data
    * 1 WU for the prefix byte
    * 66 WU for the secp521r1 pubkey component
    * 48 WU for the SHRINCS pubkey components
* Signature
  * 3 WU for the CompactSize length encoding of the witness stack element.
  * 131 WU for the secp521r1 signature component
  * 5777 WU for the SHRINCS signature component
  * (optionally) 1 WU for the sighash type byte
* 1 WU for the `OP_CHECKSIG`

So 6029 or 6030 WU altogether.

[quote="suhailsaqan, post:98, topic:3789"]
I might be missing something, but anthropics writeup doesnt even explain how the P-521 base point G was actually chosen.
[/quote]

The choice of the generator is not relevant for security. Any point is equally good, it's just a convention. We don't know the origin of the secp256k1 generator either (though the fact that $(2^{-1} \bmod n)\cdot G$ has an unrealistically small X coordinate gives a hint to how it was created).

-------------------------

mtnk2005 | 2026-12-19 17:08:00 UTC | #108

[quote="moonsettler, post:106, topic:3789"]
This is not an issues, given proper implementation. Address type is not the only thing that can be used to differentiate, we also have script leaf versions in P2MR. Allowing c0 as is and implementing waystone rules in c2 still gives you the same discretionary power in the future.

[/quote]

If I understand correctly, when sending a transaction to a `bc1z` address, you don't know the leaf versions because they are contained in the witness. At the time of sending, you only know the segwit version and the Merkle root. The leaf versions can only been determined when the coins at that `bc1z` address are spent, by which point it may already be too late.

-------------------------

moonsettler | 2026-12-19 17:24:40 UTC | #109


[quote="mtnk2005, post:108, topic:3789"]
The leaf versions can only been determined when the coins at that `bc1z` address are spent, by which point it may already be too late.
[/quote]

Why would it be too late? You could even disable c0 spends altogether or require a pre-committment scheme. The c2 leaves would spend normally. (So the address could still be considered "PQ" is my point - well actually it can't for other reasons).

Conclusions from my argument also conflict with previous arguments. Bummer.

-------------------------

mtnk2005 | 2026-12-19 17:22:50 UTC | #110

Sorry, perhaps I didn't explain it clearly. BIP-361 Phase A is not intended to prohibit any spending; all coins can still be spent. Rather, it prohibits sending coins to legacy addresses, such as those starting with `1` or `bc1q` etc.

However, if a `bc1z` address corresponds to a script that contains **only** standalone `secp256k1`, there is no way to determine whether that address should be allowed to receive coins.

(I'm assuming that "PQ scripts" in BIP-361 includes both `SHRINCS` and `secp521r1`, although I understand that `secp521r1` is actually not post-quantum.)

-------------------------

moonsettler | 2026-12-19 17:26:17 UTC | #111

[quote="mtnk2005, post:110, topic:3789"]
although I understand that `secp521r1` is actually not post-quantum
[/quote]

Yes it might need a new address type anyhow if that is the mission statement. But I'm not liking where my reasoning leads to anyhow. (Back to tripwire and stuff, even baked into the proposal and explicitly opt-in it's a can of worms).

-------------------------

conicalflask | 2026-12-19 18:15:41 UTC | #112

secp256k1-only optionality makes absolutely no difference here. bc1z, under Waystone, can have only secp521r1. BIP-361 would be disabling sending to bc1z, secp256k1-only optionality or no (unless it made the assumption that all bc1z has a SHRINCs path, which, again, the option of a secp256k1-only path has no bearing on). There's very little reason for anyone using bc1z to *not* include a SHRINCs path, though.

-------------------------

sipa | 2026-12-19 18:16:54 UTC | #113

[quote="mtnk2005, post:105, topic:3789, full:true"]
I’d like to add one point that hasn’t been mentioned yet: if we allow standalone `secp256k1`, then Phase A of [BIP-361](https://github.com/bitcoin/bips/blob/0920e60638546bbb982dd5f2b7ad21a9f4617ea6/bip-0361.mediawiki) (“Permitted sends are from legacy scripts to PQ scripts”) becomes difficult to implement. This is because, from a `bc1z` address alone, there is no way to tell whether it contains standalone `secp256k1` or not, making it difficult to determine whether sending to that address should be permitted. This is one of the reasons why I lean toward not allowing standalone `secp256k1`.
[/quote]

Sorry, I think this is a terrible reason for wanting that. Waystone doesn't include a standalone secp256k1 option simply because it is a proposal to migrate to secp521r1.

Outlawing sending to old addresses (or old cryptography) is not something I see the ecosystem finding consensus about. It's something I can see fork coins attempt in case of a catastrophic break, but that is not a design goal. The very purpose of migrating away from secp256k1 is to avoid a situation in which such drastic measures would even be considered.

Also note that Waystone isn't a PQC migration to begin with, so it wouldn't make a difference whether it had secp256k1 or not.

-------------------------

ekzyis | 2026-12-20 04:43:38 UTC | #114

Regarding the argument that bc1z addresses should signal which coins are safe: Taproot deliberately made outputs look the same regardless of which scripts they commit to, and I think that was a good decision. Every new output type reveals something, but designing one so that it labels which coins are exposed or migrated makes observability a design goal, and that's the part that breaks with Taproot's design philosophy.

I think the ideal is that observers can't tell whether an output is vulnerable, rather than knowing it is (P2TR) or that it is safe against a weakened secp256k1 (Waystone), since a clean list of exposed coins invites debates about freezing them. I'm not sure yet which side I land on (whether Waystone should allow standalone secp256k1 or not).

@darioAnongba, @ckuemmerle and @gmaxwell made related points I agree with [here](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/8), [here](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/83) and [here](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/59).

-------------------------

sipa | 2026-12-19 19:50:17 UTC | #115


[quote="ekzyis, post:114, topic:3789"]
Regarding the argument that bc1z addresses should signal which coins are safe: Taproot deliberately made outputs look the same regardless of which scripts they commit to, and I think that was a good decision. Every new output type reveals something, but designing one so that it labels which coins are exposed or migrated makes observability a design goal, and that’s the part that breaks with Taproot’s design philosophy.
[/quote]

FWIW, the goal of Taproot wasn't just much making outputs indistinguishable, but making *spends* indistinguishable (by incentivizing the same key path spend for everyone). That of course implies indistinguishable outputs too, but we should generally assume that every output gets spent. From a privacy perspective, that means the effect of output indistinguishability is a temporary effect only. The real goal was to never reveal spending policy at all (except in uncooperative cases where the script needs to be revealed).

I was arguing for that just [over a month ago](https://delvingbitcoin.org/t/should-wallets-default-to-taproot-or-segwit-receive-addresses-while-some-services-still-reject-bc1p/3056/3) still. But the latest developments and erosion of confidence in 256-bit elliptic curve cryptograhpy make this untenable.

So, much as I hate accepting that reality, Waystone is giving up on that vision. There is literally no way to maintain that goal while moving to new and separate cryptosystems (secp521r1 and SHRINCS), because spends will always reveal what cryptosystem they're using.

-------------------------

Faycal | 2026-12-20 01:08:57 UTC | #116

I agree that the objective is systemic exposure. The question @ckuemmerle and @sjors raised above still seems open to me. A wallet that cannot use a standalone secp256k1 leaf has two choices: it can adopt the stronger construction, or it can keep issuing today's outputs, including Taproot with visible keys. The former reduces exposure and the latter preserves it. The proposal already made this trade once, when it dropped Tripwire, and with it the mandatory SHRINCS backup, for the sake of adoption.

Which of the two happens depends on whose exposure we are counting. The majority of users, the majority of outputs, the majority of value, and a small number of custodians holding much of that value are four different populations, and each could justify a different strategy. In the [census at block 978,959](https://delvingbitcoin.org/t/what-survives-an-elliptic-curve-break-ownership-recovery-and-migration-of-existing-coins/3637/3), 5,285,389 BTC was held on 8,976,102 hashed scripts whose key or script had already been published on Bitcoin. Half of that value sat on 125 of them and 90% on 7,081. Some of it has moved since, as @gmaxwell notes: the largest of these scripts, with 248,598 BTC, was emptied into addresses never spent from within eighty blocks. By value, then, this exposure is first a matter of a small number of scripts rather than the majority of users.

What adoption rates for those two choices does the exclusion assume, and for which of these populations?

-------------------------

shafemtol | 2026-12-20 02:10:43 UTC | #117

To those interested in standalone secp256k1 on Waystone, I just posted this for your consideration and further discussion:
[Stonehedge: secp256k1 on Waystone with spend-time-optional Tripwire](https://delvingbitcoin.org/t/stonehedge-secp256k1-on-waystone-with-spend-time-optional-tripwire/3838)

-------------------------

Nuh | 2026-12-20 07:53:13 UTC | #118

If we had GSR;
1. Wallets would be capable of expressing any and all locking constructions imaginable. 
2. They would be able to provide ZK proofs to users, that they can go verify anywhere, that their address was constructed based on any arbitrary rules this proposal or any out-of-consensus proposal might imagine.

But the downside is that this changes maintaining bitcoin core from a political position to a janitorial position.

-------------------------

ThomasV | 2026-12-20 15:15:14 UTC | #119

Refining my suggestion from yesterday: instead of a new opcode, Waystone could reserve one bit of the key-type prefix byte to express opt-in future disabling of a key. The meaning of the bit would be "this key may be disabled by a future soft fork, and I made sure that another spending path exists in the tree".

Compared to an opcode or a new leaf type added later:

* it costs zero bytes
* it is bound to the key, agnostic about the script structure
* consent is recorded from the date of activation of the first soft fork, so a later tripwire soft fork covers every flagged coins, not only outputs created after it.

This requires defining the bit now. The bit expresses consent, it does not prove that a backup path exists. Wallets and signers should set it only when the tree has a SHRINCS leaf.

-------------------------

esneider | 2026-12-20 18:05:15 UTC | #120

[quote="ThomasV, post:104, topic:3789"]
As much as I am happy to see that the mandatory Tripwire has been removed, I think an *opt-in* version would be desirable *in this soft fork*. It could take the form of a new opcode: someone suggested `OP_TRIPWIRE_<curve>`in the other thread. An opcode makes sense for an opt-in feature, because the decision to use it is at the leaf level. Its existence would not impact users who do not want it, so it would likely not raise as much opposition as the mandatory tripwire.

[/quote]

I'd like to second and expand on this use case.

As wallet providers, we are currently seeing many users worried and asking how to make their coins quantum-safe. It would be great to be able to give them peace of mind that their coins are safe, regardless of their level of expertise, without having to pay significantly higher fees today (i.e. SHRINCS spends).

To avoid paying high fees before q-day, we could offer a script that commits to both EC and SHRINCS leaves, use EC today, and start using SHRINCS only after q-day. This would be safe if we could guarantee there won't be any address reuse: if the user has UTXOs for which the EC branch is known, come q-day, they are up for the taking by a quantum attacker.

Alas, we can't guarantee that. There are many situations where, in practice, users end up with reused addresses:

* An exchange asks to whitelist a static withdrawal address.
* A merchant prints a QR code with an on-chain address.
* A service provider processes a refund to an on-chain payment by selecting an address from the payment's input.
* A recurring payer decides to reuse the same address instead of requesting a new one.

We've seen all of these and others, many times.

An opt-in tripwire gives them a clear way out: even under address reuse, after q-day, their coins are safe. Many users are looking for this kind of assurance today. It'd be nice to avoid making them migrate to a SHRINCS-only script (hybridized, though that's beside the point).

-------------------------

sipa | 2026-12-20 17:58:19 UTC | #121

[quote="ThomasV, post:119, topic:3789"]
This requires defining the bit now. The bit expresses consent, it does not prove that a backup path exists.
[/quote]

I don't think that's realistic. Without an ability to rely on what the future ecosystem will decide, people can set it or use it for whatever purpose. And if that happens, a future change that actually disables would be confiscatory.

But I don't think it's necessary. The pubkey prefix byte semantics could just be that any unknown prefix makes the pubkey anyonecanspend. That makes it unappealing for anyone to use, and leaves its semantics free to be defined later. The downside is of course that it can only be used once softforked in, but I'm doubtful anyone would really use it before that point anyway.

My preference would still be a separate leaf type instead, because it avoids the need to reveal PQ keys you'd want to use only after disabling earlier (for cost and privacy). Even with flag bits on public keys as you suggest, users probably want them in separate leaves for those reasons.

-------------------------

ekzyis | 2026-12-20 16:53:47 UTC | #122

[quote="sipa, post:115, topic:3789"]
we should generally assume that every output gets spent.
[/quote]

I agree that's the cautious assumption for privacy when spending, but does it match reality? We can't agree on how many coins are lost, Satoshi's included. For debates about freezing coins, I think the cautious assumption is the opposite: that many outputs stay unspent for a long time, and nobody can tell lost coins from dormant ones.

[quote="sipa, post:115, topic:3789"]
From a privacy perspective, that means the effect of output indistinguishability is a temporary effect only.
[/quote]

I think this is where we disagree: "temporary" can mean years for dormant coins, or forever for lost ones which aren't vulnerable to something. For debates about freezing coins, which only ever target unspent outputs, the window before a spend is what matters. I care less about whether my spend will be private if I can't be sure I'll be able to spend at all.

Maybe we also see differently how serious a freeze debate might become in the near or long-term future. This is how I think about it:

| | **Dormant** | **Lost** |
|---|---|---|
| **Vulnerable** | Leave alone. Owner is responsible for migrating in time. | **Contested:** freeze, or let blackhats/whitehats take them? |
| **Not vulnerable** | Leave alone | Leave alone forever |

So in 3 of the 4 cases we should leave them alone, and we can't distinguish them from the fourth. We can know which coins are vulnerable, but we cannot know which are lost. Freezing them is IMO worse than self-proclaimed whitehats taking them (see the Coldcard incident), and even that has received justified criticism.

I support the [Hashstone](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835) proposal because I think not including a standalone secp256k1 leaf is too prescriptive for consensus, an (optional) standalone secp256k1 leaf would ease migration, and using the bc1z prefix to distinguish vulnerable coins seems antithetical to bitcoin to me. I think we could come up with better ways to know if an address we didn't generate ourselves is safe before we send to it, instead of relying on a prefix, if we can't agree that it's the recipient's responsibility to begin with.

-------------------------

sipa | 2026-12-20 17:35:35 UTC | #123

[quote="ekzyis, post:122, topic:3789"]
For debates about freezing coins, which only ever target unspent outputs, the window before a spend is what matters. I care less about whether my spend will be private if I can’t be sure I’ll be able to spend at all.
[/quote]

That's fair. I was only commenting on what Taproot was aiming to achieve in terms of privacy, not on the freezing debate in this context.

[quote="ekzyis, post:122, topic:3789"]
Freezing them is IMO worse than self-proclaimed whitehats taking them (see the Coldcard incident), and even that has received justified criticism.
[/quote]

Absolutely.

[quote="ekzyis, post:122, topic:3789"]
I think we could come up with better ways to know if an address we didn’t generate ourselves is safe before we send to it, instead of relying on a prefix, if we can’t agree that it’s the recipient’s responsibility to begin with.
[/quote]

I think I haven't been clear about why I think this information is valuable. Protecting their coins is absolutely the recipient's responsibility. I think there may be some social value in being able to observe what software and services, not individual users, aren't upgrading to better cryptography, but this is a minor point.

The main signal we get from seeing coins migrate, if that is a reliable signal, then if migration happens at scale it makes it clear how little value a freezing fork attempt would have. Nothing can be done about lost coins, but in a fortuitous scenario where a large part of active coins do migrate, it seems extremely valuable that this fact is uncontestable. Doubt about how much is exposed to secp256k1 will only encourage freezing, or make freezing forks more appealing.

I believe the Bitcoin ecosystem needs to move off secp256k1, as a whole, to the extent possible. Options which include using plain secp256k1 while hiding that fact have a high probability of not achieving that.

-------------------------

conicalflask | 2026-12-20 17:58:56 UTC | #124

> I think there may be some social value in being able to observe what software and services, not individual users, aren’t upgrading to better cryptography, but this is a minor point.

I agree, but I don't see how this has anything to do with whether or not bc1z supports an optional secp256k1-only path. Even in the case of black box services like exchanges, their cryptographic choices are revealed at spend time; any time you withdraw from an exchange, you can observe their spend path. Deposits also give you a UTXO to watch. Unless the assumption is that some services might choose to include a secp256k1-only spend-path, and then not use it?

In a more general sense, I'm not sure it's even *possible* for software and services to hide their cryptographic choices (beyond, I suppose, things like not revealing that you're using multisig key agg).

For the same reason, the option of a secp256k1-only spendpath doesn't really remove our ability to see what cryptography is being adopted more generally. It only means we can't point at a *specific* UTXO and make a claim about how it's being secured (unless it's in an address which has already been spent from).

-------------------------

shinobi | 2026-12-20 19:20:41 UTC | #125

[quote="mtnk2005, post:105, topic:3789, full:true"]
I’d like to add one point that hasn’t been mentioned yet: if we allow standalone `secp256k1`, then Phase A of [BIP-361](https://github.com/bitcoin/bips/blob/0920e60638546bbb982dd5f2b7ad21a9f4617ea6/bip-0361.mediawiki) (“Permitted sends are from legacy scripts to PQ scripts”) becomes difficult to implement. This is because, from a `bc1z` address alone, there is no way to tell whether it contains standalone `secp256k1` or not, making it difficult to determine whether sending to that address should be permitted. This is one of the reasons why I lean toward not allowing standalone `secp256k1`.

[/quote]

So you don't want to enable that because then you can't implement a slow walk towards freezing other people's money? Good. That even more of a reason to implement it as far as I'm concerned.

-------------------------

ThomasV | 2026-12-20 20:35:40 UTC | #126

[quote="sipa, post:121, topic:3789"]
My preference would still be a separate leaf type instead, because it avoids the need to reveal PQ keys you’d want to use only after disabling earlier (for cost and privacy). Even with flag bits on public keys as you suggest, users probably want them in separate leaves for those reasons.

[/quote]

I was not suggesting putting the ECC key and its PQ backup in the same leaf. Indeed, for cost and privacy, users would choose to use separate leaves most of the time. However, I do
not think that separation should be enforced, that's why I suggested to drop the leaf type. My point is that the tripwire should be a property of a key's curve, and Waystone already moved such properties from leaf versions into the key prefix. A tripwired leaf type would reintroduce the leaf-type split Waystone removed, and would tie tripwire status to how keys are grouped into leaves.

-------------------------

vnprc | 2026-12-20 20:37:41 UTC | #127

I had the same idea so I had Astra build it for me. You don't need GSR or any other soft fork. https://delvingbitcoin.org/t/private-proofs-of-p2mr-spending-rules-before-the-first-deposit/3861

-------------------------

ThomasV | 2026-12-20 20:45:17 UTC | #128

[quote="sipa, post:121, topic:3789"]
I don’t think that’s realistic. Without an ability to rely on what the future ecosystem will decide, people can set it or use it for whatever purpose. And if that happens, a future change that actually disables would be confiscatory.

[/quote]

That's a fair point. I do not know if you are right on that, but if you are, then the tripwire bit would need to be introduced together with the tripwire itself. Perhaps this would have been less controversial if it had been proposed as opt-in? The initial proposal made the tripwire mandatory, and now Waystone drops it completely. How about a middle ground?

-------------------------

shafemtol | 2026-12-20 21:12:12 UTC | #129

[quote="ekzyis, post:122, topic:3789"]
I think not including a standalone secp256k1 leaf is too prescriptive for consensus, an (optional) standalone secp256k1 leaf would ease migration
[/quote]
[quote="sipa, post:123, topic:3789"]
Doubt about how much is exposed to secp256k1 will only encourage freezing, or make freezing forks more appealing.
[/quote]
[Stonehedge](https://delvingbitcoin.org/t/stonehedge-secp256k1-on-waystone-with-spend-time-optional-tripwire/3838), which extends Waystone with a standalone secp256k1 key type, addresses both these issues. It has a "mandatory" secp256k1 tripwire with a spend-time option to bypass the tripwire with a key hidden inside the outer key.

-------------------------

bruce-104 | 2026-12-20 23:02:56 UTC | #130

Following up on [my earlier test](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/44), I’ve published a [synthetic Waystone regtest fixture and offline replay](https://github.com/bruce-104/waystone-recovery-replay/tree/eb933b368491e8637266284a376951e1dae09a55).

The first payment was signed through a modified Gorilla wallet. The second used the same restored 10,001-sat output with a different destination, and was signed by a separate C++ reference implementation. Both were mined on separate copies of the regtest chain and checked after restart. The replay verifies the saved PSBTs and block proofs without signing or mining. I haven’t reproduced the second payment through Gorilla.

Would anyone working on another wallet like to try the restore and spend? The useful check is whether it finds the same outpoint, reconstructs the same recovery leaf and proof, and signs through its usual interface. The signature doesn’t need to be byte-identical.

Thanks,
Bruce

*AI disclosure: I used AI to help prepare the fixture and run the checks.*

-------------------------

Nuh | 2026-12-21 03:37:22 UTC | #131

This proves the spending rules, but without GSR you can't express any and all spending rules. So few years from now someone decides that the sky is falling again and we need new cryptography again, then we have to do this consensus drama again.

-------------------------

sjors | 2026-12-21 07:10:37 UTC | #132

[quote="sipa, post:115, topic:3789"]
So, much as I hate accepting that reality, Waystone is giving up on that vision. There is literally no way to maintain that goal while moving to new and separate cryptosystems (secp521r1 and SHRINCS), because spends will always reveal what cryptosystem they’re using.
[/quote]

This seems too pessimistic. The choice of cryptosystem is revealed at spending time, so as long as people roughly agree one when they should switch to harder leaves, it'll still be reasonabily uniform. People moving very large amounts might stand out because they err on the side of safety, but those amounts already stand out.

-------------------------

moonsettler | 2026-12-21 14:34:34 UTC | #133

[quote="sjors, post:132, topic:3789"]
This seems too pessimistic.
[/quote]

We could always move on to some ZKP proof system that perfectly hides contract details allows for arbitrary witness aggregation if we cared about privacy in a post-quantum setting. As things are now however, I'm reluctant to take any arguments regarding "anon sets" on bitcoin seriously.

-------------------------

erickcestari | 2026-12-21 15:32:54 UTC | #134

[quote="sipa, post:121, topic:3789"]
a future change that actually disables would be confiscatory.

[/quote]

Isn't this already how Bitcoin works? OP_NOP2 became CLTV and OP_NOP3 became CSV, and OP_SUCCESSx and unknown leaf versions are there for the same reason.

The flag would be the same thing, just explicit and opt-in. Whoever sets it knows that spend may become invalid one day. Maybe I'm missing something, but I'm not sure why it would be confiscatory here and not for the upgrade hooks we already have.

If I understand the definition right, it might also apply to the alternatives. Giving a meaning later to unknown anyonecanspend prefixes, or deciding the disabling rules of a separate leaf type later, also seems like a later change restricting keys people already used.

-------------------------

sipa | 2026-12-21 18:49:21 UTC | #135

[quote="erickcestari, post:134, topic:3789"]
Isn’t this already how Bitcoin works? OP_NOP2 became CLTV and OP_NOP3 became CSV, and OP_SUCCESSx and unknown leaf versions are there for the same reason.
[/quote]

There is a spectrum, but I think there are at least two differences:

1. Reserving particular things for future extension ("OP_NOP4 has no semantics and may end up meaning anything in the future") is very different from giving them an intended meaning ("may be disabled later if insecure") without implementing that meaning.
2. Later extension mechanisms (leaf types, OP_SUCCESSx, unknown public key types) are all completely insecure (dropping *all* script or pubkey enforcement), so there can be no incentive to use it whatsoever, regardless of what one might believe about future semantics.

Perhaps aspect (1) is enough, and we can all agree that nobody should use things intended for future extensibility. Applying that to this situation would mean semantics of "ignore the value of bit X, it is reserved for future expansion" would suffice, but also probably nobody should be using it anyway until it's clear what its semantics would be.

If we want to have the stronger aspect (2), the semantics need to be "using this bit makes the pubkey (or the entire script) anyonecanspend". So I'd argue for this as it has maximum extensibility, and given that people shouldn't be using the bit anyway, it seems very little is lost.

-------------------------

erickcestari | 2026-12-21 19:36:57 UTC | #136

[quote="sipa, post:135, topic:3789"]
Applying that to this situation would mean semantics of “ignore the value of bit X, it is reserved for future expansion” would suffice, but also probably nobody should be using it anyway until it’s clear what its semantics would be.

[/quote]

Thanks for the explanation. I think a opt-in tripwire is a third option, close to (1): the bit is reserved, but for one specific future meaning instead of any meaning. A tripwire only works if people opt in before it activates. With pure reservation (1) nobody should set the bit, and with anyonecanspend (2) nobody can, so in both cases the tripwire protects nothing.

So the meaning has to be fixed in advance, but narrowly. Today, bit X is ignored by consensus. A future soft fork may only make spends that use a key with bit X set invalid, and may not give the bit any other meaning. Wallets should set it only on keys whose spend path the user is willing to see disabled, with another path available to spend the funds.

Committing to that meaning now also makes activation much easier if the tripwire is ever needed, since the rule was agreed in advance and only affects keys that opted in.

-------------------------

show1225 | 2026-12-21 22:10:00 UTC | #137

Dear Developers and community,

Could we make mandatory PQC leaves + ECC leaves design back to Waystone (**without expected disablement of ECC leaves**)?
If we make a SHRINCS leaf mandatory, we could at least expect addresses which does not expose ECC leaves are quantum safe (as long as wallet devs are doing right and users do not use ECC leaves anymore).

-------------------------

moonsettler | 2026-12-21 22:51:07 UTC | #138

[quote="show1225, post:137, topic:3789"]
If we make a SHRINCS leaf mandatory
[/quote]

Impossible to enforce, but even if it was possible I would vehemently oppose it.

-------------------------

sipa | 2026-12-21 23:22:07 UTC | #139

[quote="show1225, post:137, topic:3789"]
Could we make mandatory PQC leaves + ECC leaves design back to Waystone (**without expected disablement of ECC leaves**)?
[/quote]

The entire point of expected disabling was incentivizing people to have PQC leaves, so that the actual disabling - if need be - isn't confiscatory. We can't make PQC leaves mandatory.

-------------------------

uNetworkingAB | 2026-12-22 00:46:24 UTC | #140

secp256k1 is suspected of having \~85 bit security after the new AI breakthrough. That means (if the suspicion is correct) it will cost a classical computer at least 10 billion dollars to "crack" one single address. Most addresses hold less than 10 billion dollars and most wallet software don't reuse addresses. This means you need to crack 85 bit in 10 minutes. No classical computer can pull that off.

Meanwhile both secp256k1 and P-521 are quantum insecure; they will fall equally to Shor's algorithm at roughly the same time if fault tolerant quantum computers ever arrive. The difference between breaking secp256k1 and P-521 is not huge for a quantum computer (2x qubits, 8x circuit depth). If secp256k1 becomes broken by quantum, P-521 will only have a few years left. Then it too becomes broken and the same "structural problem". And if P-521 is broken, address reuse becomes just as suicidal as it is for secp256k1.

Is it really worth a civil war / die on a hill over this? Can't we just put all the OP-codes in a P2MR bag and let the industry do its thing? The industry moved 1.6 million BTC to safer hashed addresses in just 2 weeks, showing it is capable of making its own decisions.

If people die with a reused address exposing secp256k1 or P-521 makes the same problem when quantum comes around. The solution is to not reuse addresses and for that it doesn't matter which ECC size is used (oversimplifying but mostly correct for small hodlers; big ETF custodians should always use SHRINCS).

Also, I would think that incentives would be bigger if people can adopt the new P2MR output type with the "exit pods" (P-521, SHRINCS) ready, without needing higher fees. If the adoption of the new "exit pods" comes with mandatory higher fees, you actually have an incentive to stay on the old output type until shit hits the fan - causing a postponed problem.

-------------------------

AlanSchaefer | 2026-12-22 02:46:02 UTC | #141

I support Waystone.

> «Meanwhile both secp256k1 and P-521 are quantum insecure»

Nobody is suggesting that P-521 is quantum-resistant. P-521 was included as a pragmatic compromise to facilitate adoption, retain the useful properties of elliptic curve cryptography, and provide a greater security margin while transitioning towards stronger cryptography. From classical attacks (not quantum) , 521 is exponentially more safer than 256.

The original proposal explicitly described P-521 as an option to ease adoption, with SHRINCS as the long-term foundation.

> «Is it really worth a civil war / die on a hill over this?»

Perhaps you should ask the Hashstone proponents why they insist on incorporating standalone secp256k1 into a cryptographic upgrade in order to pursue an explicitly stated philosophical and governance agenda.

From the Hashstone proposal itself:

> «Bringing k1 along also ensures that future consensus participants can’t incidentally retire Bitcoin’s original crypto system by, for example, freezing “old, unsafe” output types.»

This is not simply about providing users with greater freedom. It is also about deliberately making future cryptographic agility more difficult.

Presenting that architectural choice purely as a matter of user optionality obscures the main explicitly declared objectives. It is also gaslighting people because Waystone is not removing k1, you can still use it. 

Ironically, perpetuating systemic exposure to a potentially vulnerable cryptographic primitive could increase the likelihood of precisely the contentious consensus changes you claim to want to avoid.

The purpose of a cryptographic upgrade should be a real upgrade, not to manufacture resistance to it... or carrying the potential vulnerable cryptography within your proposal.

-------------------------

optout | 2026-12-22 05:51:03 UTC | #142

[quote="uNetworkingAB, post:140, topic:3789"]
That means (if the suspicion is correct) it will cost a classical computer at least 10 billion dollars to “crack” one single address.
[/quote]

Nothing is known, it's all speculation, but there is this hypothetical argument:

It MAY be possible that the attack is such, that there is a large upfront cost (e.g. constructing huge lookup tables), but once that's done, the marginal cost to break ANY address is practically 0. A few past cryptographic attacks had this property. Under this assumption, the argument "my key hold too little to justify an attack" has no logic to it.
(Disclaimer: I'm not aware of any details, I'm just paraphrasing the argument from others.)

-------------------------

ajtowns | 2026-12-22 07:10:07 UTC | #143

[quote="sipa, post:1, topic:3789"]
This does not include an option for standalone `secp256k1`. We strongly feel that a proposal whose explicit purpose is introducing stronger cryptography to Bitcoin would fail at its goal if broad adoption of it would still not reduce reliance on 256-bit ECC. Further, it is useful to be able to observe on chain what funds have actually moved to the stronger cryptographic assumptions.
[/quote]

I wonder if consensus is the right lever for that goal, as compared to wallet policy/best practices.

We've seen very significant losses of funds due to wallet implementations falling a long way below best practices:

 * use of a weak PRNG for private key generation
   * 2020-12 [lubian.com theft](https://milksad.info/posts/research-update-14/) for ~130,000 BTC
   * 2023-06 [libbitcoin/milksad](https://milksad.info/) for ~30 BTC
   * 2026-05 [ill bloom](https://illbloom.org/) for ~33 BTC
   * 2026-07 [coldcard](https://news.bitcoin.com/featured/the-coldcard-exploit-explained-who-lost-bitcoin-and-whos-at-risk/) for ~1,700 BTC
 * weak nonce generation
   * 2026-12 [ledger](https://www.ledger.com/blog-os-randomness-signatures-technical-report) for perhaps 1-10 BTC
 * nonce reuse
   * 2025-04: [bots sweep vulnerable funds within minutes](https://www.coindesk.com/tech/2026/11/20/bitcoin-bots-pounced-within-seconds-when-researchers-exposed-their-keys)

Particularly with the introduction of stateful SHRINCS signing, wallets following best practices will continue to be extremely important for the security of funds.

I guess what I'm suggesting is that rather than focusing on trying to use consensus logic to limit people from doing dumb things, it might be better to have a wallet best practices/interop BIPs that does that instead, so define descriptors for `p521+p256` hybrid signature checks and don't define a descriptor for a `p256` sig check alone. If you have the "post-AI wallet bip" say "don't use other descriptors" then even wallets that want to offer secp256k1-only paths can default to a "BIP-POSTAI safe mode" to disable any secp256k1-only descriptors, eg.

Having "secp256k1 must be hybrid" be a wallet best practice rather than trying to enforce it consensus (in a similar way to  "don't reuse addresses" and "don't reuse nonces") seems like it makes consensus logic more flexible (eg implementing hybrid singatures by specifying multiple checksig ops rather than one with a hybrid public-key would immediately allow ["k-of-n secp256k1 + 1-of-1 shrincs"](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/13)) while still getting most of the benefit of "funds that move to the new address type are mostly secure against an ECC break" (which is provisional on the wallet following best practices anyway).

I think if we want the transition to post-256k1 signatures to not be a total disaster there will need to be a bit more auditing of new wallet software than we've had in the past, with a bit more in-depth tracking of wallet/exchange updates than [whentaproot](https://whentaproot.org/#support) -- not just "are they safe against sep256k1 breaking" but "do they handle stateful SHRINCS sensibly", "do they generate privkeys / nonces correctly", "do they handle backup/recovery safely", "can you export/import the descriptors to/from a different wallet", etc.

Personally, in addition to the k-of-n ECC example, I find the following arguments more compelling vs the ability to have an on-chain metric for stronger than p256k1 security:

 * `or(secp256k1, shrincs)` is a reasonable option for people who wish to continue using p256k1 but also want the option to dump coins if a premature "disable-secp" forkcoin appears ([ref](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/118))
 * bitcoin should dance with the one that brung it and be friendly to tinkerers ([ref](https://x.com/darosior/status/2134480690242863176))
 * consensus validation logic should be as simple as possible
 * if there are reasonable disagreements as to how things should work, where possible, they should be decided by competition in the marketplace, not by a dominant group elevating their preferred policy to "consensus"

-------------------------

AntoineP | 2026-12-22 11:15:16 UTC | #144

Most of these are fair points which deserve a response, but this one is just a strawman:

[quote="ajtowns, post:143, topic:3789"]
they should be decided by competition in the marketplace, not by a dominant group elevating their preferred policy to “consensus”
[/quote]

This paints authors as trying to impose specific preferences to Bitcoin users top-down, playing into the earlier accusations of "developer paternalism". This framing really muddies the important debate here.

What we are proposing is a set of consensus rules that Bitcoin users could adopt to enable migration away from secp256k1. It is perfectly reasonable for Bitcoin users to prefer that the new output type not include a spending path relying on the very cryptography they seek to migrate away from. For instance, if they consider a secp256k1 break a systemic threat, they may believe a sham migration that merely perpetuates reliance on secp256k1 in a more convoluted form could jeopardize their only shot at preserving the very network their consensus rules define.

Now you may argue this is better achieved through wallet standards, and introducing a secp256k1 spending path at the consensus level doesn't materially harm the chances at successfully migrating. That's a legitimate debate worth having. But i don't think characterizing Bitcoin users collectively adopting stricter consensus rules to preserve a shared property of the system as "imposing their preferences" is particularly helpful: that is how Bitcoin has always worked. (And who i this "dominant group" you refer to here? Developer proposing these rules? Bitcoin users deciding they are in their best interest?)

-------------------------

Specter1 | 2026-12-22 11:35:06 UTC | #145

[quote="ajtowns, post:143, topic:3789"]
I guess what I’m suggesting is that rather than focusing on trying to use consensus logic to limit people from doing dumb things, it might be better to have a wallet best practices/interop BIPs that does that instead,

[/quote]

I actually think this is a clever proposal, although in some ways it feels like a softer version of what we’ve been trying to achieve from the beginning. We’re still trying to steer users away from standalone secp256k1, just through wallet standards rather than consensus rules.

Would these be recommendations or actual requirements? If they’re just recommendations, to what extent would wallets actually follow them, especially once the current sense of urgency fades? And if they’re requirements, who enforces them? That opens up a whole new debate.

> If there are reasonable disagreements as to how things should work, where possible, they should be decided by competition in the marketplace, not by a dominant group elevating their preferred policy to “consensus”.

I wish we’d move away from this idea that the Waystone authors are trying to impose something on Bitcoin users. They’re proposing what they believe is the best solution based on their experience and judgement, just as the Hashstone authors are.

By the same reasoning, couldn’t we argue that Hashstone supporters are trying to impose the inclusion of standalone secp256k1 on users who specifically want an upgrade that moves Bitcoin away from relying on it?

The Waystone authors have already made significant concessions by allowing secp256k1 in hybrids and dropping tripwire. That hardly strikes me as evidence of a group unwilling to compromise.

Everyone has their own expectations of this upgrade, but at some point, how much can you change a proposal before it defeats its original purpose? Reducing Bitcoin’s reliance on 256-bit elliptic curves was one of the main reasons Waystone was proposed in the first place.

There are also people out there who don’t want their own security to depend on an unknown number of users properly managing a spending option whose long-term security is increasingly being questioned. If enough of them get it wrong, the consequences could become systemic and affect even those who did everything right.

-------------------------

ajtowns | 2026-12-22 13:12:25 UTC | #146

[quote="AntoineP, post:144, topic:3789"]
What we are proposing is a set of consensus rules that Bitcoin users could adopt to enable migration away from secp256k1. It is perfectly reasonable for Bitcoin users to prefer that the new output type not include a spending path relying on the very cryptography they seek to migrate away from.
[/quote]

Yes, it is perfectly reasonable that people might think that is a good idea. It's likewise perfectly reasonable that people might think that's a bad idea.

[quote="AntoineP, post:144, topic:3789"]
Now you may argue this is better achieved through wallet standards,
[/quote]

I think that when there are different groups with reasonable differences of opinion, they should be able to follow those opinions while continuing to use Bitcoin.

I don't think setting wallet standards will convince people not to do something they want to do -- people who want to continue to use secp256k1 instead of P-521 (if such a group even actually exists) will just write/use wallets that follow different standards, or enable an "advanced, disable best practices" toggle or similar.

What it does is:
 * allow both groups to immediately migrate their own coins to their preferred model
 * provide a way to measure adoption without trying to force it (by tracking wallet support, rather than address type adoption)
 * provide a way to codify and promote related best practices in areas that the industry is already falling short

[quote="AntoineP, post:144, topic:3789"]
But i don’t think characterizing Bitcoin users collectively adopting stricter consensus rules to preserve a shared property of the system as “imposing their preferences” is particularly helpful:
[/quote]

That depends on what you mean by "Bitcoin users collectively adopting".
1. If there's little (informed) disagreement, and substantial (informed) support, then sure, I agree. I don't think that describes the situation today.
2. Conversely, if there is a large amount of disagreement, then overriding that disagreement is precisely "imposing their preferences".
3. As an in-between option, maybe there's initially disagreement, and that disagreement is resolved over time by discussion -- if so, that's just (1) with extra steps.

Whether you find that helpful or not doesn't change what's happening, though.

The remaining "paternalism" in Waystone is fairly small compared to the initial proposal -- previously the tripwire for P-521-only paths was mandatory, and "k-of-n P-521 + 1-of-1 SHRINCS" was impossible to construct, as the presence of any SHRINCS signature meant all signatures needed to be SHRINCS hybrids. I believe Waystone only rules out things like "k-of-n secp256k1 + 1-of-1 SHRINCS".

[quote="Specter1, post:145, topic:3789"]
By the same reasoning, couldn’t we argue that Hashstone supporters are trying to impose the inclusion of standalone secp256k1 on users who specifically want an upgrade that moves Bitcoin away from relying on it?
[/quote]

The Waystone proposal doesn't move "Bitcoin" away from relying on secp256k1 -- p2pk, p2pkh, p2wpkh, p2wsh and p2tr all provide ways of securing funds that are only as secure as secp256k1 are, and those paths must continue to be validated if Waystone is activated. What it does is provide a path for Bitcoin users to move away from relying on secp256k1 in a way that is globally measurable. Hashstone provides roughly the same path for Bitcoin users to move away, but forgoes the globally measurable feature in favour of more flexibility. So that's where I make the distinction at a technical level: one path gives users a superset of the options for how they secure their own funds. (The same approach/argument applies to APO/CTV versus TEMPLATEHASH/CSFS, for example)

Choosing a path that lacks those options for the users that want them is the dominant group imposing their will over the objections of the other group -- even if the path is just the ossification approach of not doing any fork at all. If the other group is essentially trivial (perhaps it's just a handful of people that don't actually use bitcoin at all, or a hypothetical group that exist only in thought experiments), then at some point that's fine, of course -- at some point you do have to put the "rough" in "rough consensus". I think the default course of action at the protocol level should be to let people do whatever they want with their own funds, though, particularly when the code to achieve that seems simpler and more flexible.

[quote="AntoineP, post:144, topic:3789"]
(And who i this “dominant group” you refer to here? Developer proposing these rules? Bitcoin users deciding they are in their best interest?)
[/quote]

The developers, sponsors, advocates, custodians, hodlers, etc who support ignoring/overriding the concerns of the people who disagree. For the group to be dominant, it usually needs to be both large and powerful.

-------------------------

Specter1 | 2026-12-22 13:15:02 UTC | #147

[quote="ajtowns, post:146, topic:3789"]
I think the default course of action at the protocol level should be to let people do whatever they want with their own funds, though, particularly when the code to achieve that seems simpler and more flexible.

[/quote]

I have no issue with the relatively small number of experienced users here who want standalone k1 being free to make their own choices. But how representative are they of the wider Bitcoin user base?

What about the millions of ordinary users who aren’t following these discussions and may have no idea what risks come with choosing standalone secp256k1?

Will their wallets clearly explain those risks, or will they simply be presented with a cheaper option and assume it’s safe to use?

I’m all for letting people make their own choices. I’m just not convinced they’ll necessarily be informed ones.

> The Waystone proposal doesn’t move “Bitcoin” away from relying on secp256k1 – p2pk, p2pkh, p2wpkh, p2wsh and p2tr all provide ways of securing funds that are only as secure as secp256k1 are, and those paths must continue to be validated if Waystone is activated.

I agree that Waystone doesn’t eliminate Bitcoin reliance on k1 overnight. That was never my point.

But there’s a difference between maintaining backwards compatibility with existing output types and actively carrying standalone secp256k1 into the next generation of Bitcoin addresses.

I also think you’re overlooking something when you describe the tradeoff as measurability versus flexibility. What about the incentives each proposal creates for wallet developers and users?

If standalone k1 remains the cheapest and most familiar option in the new output type, how confident are we that, five or ten years from now, we’ll have meaningfully reduced our reliance on it?

Preserving existing spending options is one thing. Making them available in every future output type is another.

-------------------------

moonsettler | 2026-12-22 13:51:16 UTC | #148

[quote="Specter1, post:147, topic:3789"]
I have no issue with the relatively small number of experienced users here who want standalone k1 being free to make their own choices. But how representative are they of the wider Bitcoin user base?
[/quote]

Let's not kid ourselves! It would most likely be the majority of users (given the verifiable information available today), but also likely the minority of the coins. Treasury amounts (custodians and whales) are not at all fee sensitive and very likely will go for the highest security assurances available (and triple wrap).

What should be considered however is many custodians are using "homecooked" multi-chain ECDSA MPC afaik, and that will not be compatible with bitcoin specific security measures outright. So if you make it too hard for them to use the new output type with their existing audited hardened setup and processes, they might not migrate at all.

-------------------------

Franky | 2026-12-22 14:12:06 UTC | #149


[quote="Specter1, post:147, topic:3789"]
If standalone k1 remains the cheapest and most familiar option in the new output type, how confident are we that, five or ten years from now, we’ll have meaningfully reduced our reliance on it?

[/quote]


If five or ten years from now, secp256k1 still is not practically broken by enough margin to have meaningfully reduced its use in bitcoin, then none of these incredibly urgent proposals to migrate people off of secp256k1 based on news of potentially imminent breaks by frontier AI ultimately mattered anyway.

I understand some "no secp256k1 leaf" proponents may be concerned not about a certain break but about tail risk, and I agree that's a reasonable concern. (In fact, I share the concern! Bitcoin should absolutely include stronger cryptography than it does today, and it's a shame it wasn't already implemented before a 'crisis' made it 'urgent'.)

Nevertheless, I suspect if that regime change scenario doesn't come to pass then people who felt coerced to migrate fully off of secp256k1 to gain the tail risk protection provided by bc1z will not look kindly on those who they feel coerced them off of the cheaper option that turned out to still be perfectly fine a decade later ... especially if it's a higher fee rate environment.

-------------------------

shinobi | 2026-12-22 16:42:20 UTC | #150

[quote="AntoineP, post:144, topic:3789"]
This paints authors as trying to impose specific preferences to Bitcoin users top-down,

[/quote]

You literally are. That is exactly what this proposal is. 

Now let me be clear, no one rationally engaging in this discussion is claiming you guys are just "imposing this on Bitcoin" as if you can flip a switch and impose it on the network without network actors' consent and decision to run rules that enforce it, but the proposal itself is objectively a prescriptive set of security mechanisms designed intentionally to specifically enable your preferences (security risks, responses to those risks, etc.) over other preferences at the consensus level.

-------------------------

AntoineP | 2026-12-22 17:05:17 UTC | #151

[quote="shinobi, post:150, topic:3789"]
[quote="AntoineP, post:144, topic:3789"]
This paints authors as trying to impose specific preferences to Bitcoin users top-down,
[/quote]

You literally are. That is exactly what this proposal is.
[/quote]

No. This proposal is for Bitcoin users to impose restrictions on themselves, like they do with any other consensus rule. Nothing top down in that.

Pretending it is is insulting and doing a disservice to the discourse on an important issue.

-------------------------

ChiliChilton | 2026-12-22 18:57:52 UTC | #152

Draft 1. BIP 360 / P2MR output questions

Some output-layer questions on BIP 360 / P2MR, since Waystone, Hashstone and the Dec 7 design all build on it:

1. BIP 360 says existing tapscript "can be used in P2MR outputs without modification", but PR #2431 shows the smaller P2MR witness shrinks the BIP 342 sigops budget, so some multi-check scripts valid in P2TR fail in P2MR. Should the BIP say this explicitly before wallets port scripts?
2. BIP 360 v0.13 restored execution of single-leaf (depth-zero) trees, but at least one P2MR+SHRINCS prototype still treats them as anyone-can-spend "as in BIP 360 0.12" and treats leaf version 0xc0 as undefined. Can the proposals state which BIP 360 version and leaf-version set their code follows?
3. P2MR and P2ST both claim SegWit v2, and P2ST now caps stack elements at 520 bytes, which seems to rule out SHRINCS signatures as single elements unless chunked. Is there a plan to settle v2 between them, and how would SHRINCS fit in P2ST?
4. Since P2MR only hides secp256k1 keys until a leaf is spent or reused, how should wallets describe the protection of standalone-secp256k1 leaves if secp256k1 turns out to be classically weakened?

Draft 2. P-521 and opt-in Tripwire questions

A few questions on P-521 and any future opt-in Tripwire:

1. P-521's margin over secp256k1 is large against generic classical attacks, but quantum resource needs grow roughly with curve size. Is P-521 meant only as a hedge against a classical secp256k1 break, with SHRINCS as the only quantum hedge? If so, should wallets be told that plainly?

2. Hybrid keys (SHRINCS+P-521, and the version that also adds secp256k1) need every component to sign. What happens if the P-521 key is lost, or a custodian's HSM cannot do P-521 Schnorr? Is a separate SHRINCS leaf the recommended escape?

3. For opt-in Tripwire proposals: what makes an attacker who can break the curve spend the trigger, and what protects ECC spends that land in the trigger block itself?

4. The Dec 7 prototype lets a wallet build an ECC-only tree. Review findings on shrincs.review also report that single-leaf trees can be spent by anyone and skip the Tripwire check. Will any opt-in design require a PQC fallback leaf, and will it follow BIP 360 0.13.0, which runs single-leaf scripts?

Draft 3. Wallet standards and smaller stateless signatures

Thanks for spinning out Waystone and dropping mandatory Tripwire — that removes a major consensus blocker. Two pieces from the earlier review are still open regardless of where the standalone `k1` debate lands:

1. Even with `bc1z` forbidding standalone `k1`, a UTXO isn't meaningfully "safe against a weakened `k1`" if a wallet picks a stateful SHRINCS path without hardened counter storage (where one RBF/backup reuse collapses forgery work) or uses a cooperative 2-of-2 leaf without a witness-size cap (letting a counterparty force a 5,777 B stateless spend). So `@ajtowns`' point about needing serious wallet-interop/audit standards applies either way.
2. Separately, Yukon's `shrincspl-us` Lean-verified stateless submissions are now down to **2,754 B** signatures (vs. BIP 363's 5,777 B stateless path, albeit proved under classical ROM + up to \~63B signing cycles / 3.74M compressions). Before locking SHRINCS's stateless parameters for consensus, it seems worth checking whether a smaller stateless construction reduces the pressure to rely on stateful signing in the first place — and documenting the exact QROM/hardware-signer trade-offs.

Draft 4. BIP 361 migration questions

A few questions on BIP 361 as it stands on master (last edited 2026-04-17):

1. Phase B depends on rescue protocols, but none is specified, and the BIP itself says it "remains to be seen" how much supply they can cover. Could the authors say whether Phase B is meant to be unable to activate until a rescue BIP with measured coverage is deployed?
2. The timeline puts Phase A about 3 years after activation and Phase B 2 years after that, while the motivation cites CRQC estimates of 2027–2030. If activation slips, Phase B may land after that window. Has a trigger based on evidence, rather than a date, been considered?
3. "PQ scripts" isn't defined. Under Waystone, a bc1z output can contain only P-521. Would Phase A allow sends to it?
4. Would Phase B invalidate ECDSA checks inside hash-based Script constructions such as QSB, PQB and PQSB, and pre-signed heir or recovery transactions?

My preference is still to ship the new output type and SHRINCS first, and to decide legacy-coin policy separately, with the rescue rules written down before any cutoff is scheduled.

-------------------------

Danblitz | 2026-12-22 19:38:10 UTC | #153

[quote="uNetworkingAB, post:140, topic:3789"]
That means (if the suspicion is correct) it will cost a classical computer at least 10 billion dollars to “crack” one single address.

[/quote]

Probably 10billion if you buy the servers from scratch, but if you already have the datacenters, you could point them to ECC and if the attack works precomputation tables then is over.

[quote="uNetworkingAB, post:140, topic:3789"]
If secp256k1 becomes broken by quantum, P-521 will only have a few years left

[/quote]

A few years is a lot, and it could be more because is qbit is harder and harder to add.

-------------------------

mda | 2026-12-22 20:25:57 UTC | #154

So far these are my conclusions, someone else may have completely different opinions. I would store larger amounts in secp256k1 addresses with SHRINCS rescue, smaller ones could be tried with P-521 addresses with SHRINCS rescue. If secp256k1 becomes broken and there are no backdoors in P-521 then rescue everything to P-521. If both secp256k1 and P-521 are broken that's too bad, I don't like address reuse and stateless SHRINCS are huge.

-------------------------

plutoshine | 2026-12-22 21:28:51 UTC | #155

I have a very strong credence in there being something of substance behind the rumours that the security behind EC is only something like n^(1/3) instead of the n^(1/2) we assumed until now. Therefore, I will not be using sec256k1 once stronger crypto becomes an option in Bitcoin, be that under Waystone, Hashstone, or whatever.

With the above in mind, I would pick Waystone over Hashstone if the decision was only mine. However, I also don't think this is a hill worth dying upon. Hashstone allows me to migrate away from sec256k1, which is what matters most to me. And if my suspicions are right that we're just a few months away from vulnerabilities in 256-bit EC being announced, I reckon that the Hashstone support for sec256k1 will end up going the way of P2PK: technically still available if you want to get your hands dirty, but not an option that most wallets will offer.

Anyway, people are framing the inclusion/exclusion of sec256k1 as something existential for Bitcoin, but I think we will be fine either way. In summary, though I prefer Waystone and will not be using sec256k1 myself, I'll be supportive of Hashstone if most of the community ends up leaning towards it. Again, this is a very small hill to die upon!

-------------------------

Franky | 2026-12-22 21:34:49 UTC | #156

[quote="AntoineP, post:151, topic:3789"]
No. This proposal is for Bitcoin users to impose restrictions on themselves, like they do with any other consensus rule. Nothing top down in that.

Pretending it is is insulting and doing a disservice to the discourse on an important issue.

[/quote]

I was not convinced by your earlier argument [here](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/105) that not building a set of migration options is like choosing a block size or ledger type (account vs utxo). Block weight and ledger type are scalar parameters. For these types of things, having a second value is logically incoherent. A block cannot be both 4MB and 32MB. 

However, valid signatures are a set of valid values in bitcoin. Multiple signature types already coexist in bitcoin. Adding another valid value (like a option with secp256k1 leafs) does not remove anything from the set. 

Block size is an unavoidable trade-off inherent to the bitcoin system. Forbidding P2MR outputs with a secp256k1-only leaf is not. Forbidding is a choice, not a system constraint. 

I do not believe it is fair to say that posters who make this distinction are being insulting or doing a disservice to the discourse.

-------------------------

dplusplus1024 | 2026-12-22 22:22:53 UTC | #157

I think this could be a good middle ground. I've already made my support for disallowing bare secp256k1 leaves in P2MR known, but if they do make their way into the new output type, we could use BIP numbers to denote what policies a wallet supports.

For example:

* BIP 500 wallets could do any combination of any signatures.

* BIP 501 wallets could do any combination minus bare secp256k1.

* BIP 502 wallets would treat public keys as private secrets.

* BIP 503 wallets wouldn't treat public keys as secrets (and would thus require you to migrate your coins if a break in ECC were to occur).

* BIP 504 wallets would be PQ-only, with no bare ECC leaves.

* BIP 505 wallets would have no PQ leaves at all.

Then if I design my wallet my way, say, 501 + 503, I can put that prominently on my website. It's hard to look at a descriptor and see what it's actually doing, whereas it's easy to say "I use BIP 501" and immediately know what to do if there's an issue with the signature type(s) you're relying on.

I should mention this isn't my first choice; I'm just trying to find common ground, since gmaxwell and others seem to think that wallet devs should be in charge of making their own rules (or offering optionality). I'd personally rather see the original Waystone proposal with tripwire (at the leaf version level). In my view that would clean up this whole mess of creating different BIPs. RIP tripwire.

-------------------------

jonasschnelli | 2026-12-22 23:55:37 UTC | #158

In case anyone overlooked it: Anthropic released "Notes on a design for a Bitcoin cryptography upgrade," with their internal Claude model analyzing Waystone (presumably).

https://github.com/anthropics/crypto-notes/tree/main/notes/000011-bitcoin-upgrade

-------------------------

erickcestari | 2026-12-23 00:09:54 UTC | #160

AFAIK, it's analysing the original proposal, not the Waystone proposal.

-------------------------

LearnBitcoin.com | 2026-12-23 00:24:58 UTC | #161

@jonasschnelli we posted a short reader's map of it this evening, with our measured block-space numbers next to the note's: https://delvingbitcoin.org/t/3972

As @erickcestari says, it reviews the December 7 design. It never names Waystone or Hashstone, and its Tripwire chapter is partly overtaken by the revision. Most of the rest (contracts, backup keys, validation cost, block space) applies to any P2MR output with a curve leaf and a SHRINCS backup.

-------------------------

moonsettler | 2026-12-23 02:44:29 UTC | #162

It's perfectly reasonable to create BIPs and even standard libs for specific "best practice" wallet constructs. The examples are pretty bad verbatim, but we get the point. waystone could be a BIP overlay on hashstone (almost).

-------------------------

AntoineP | 2026-12-23 09:27:25 UTC | #163

[quote="ajtowns, post:146, topic:3789"]
Yes, it is perfectly reasonable that people might think that is a good idea. It’s likewise perfectly reasonable that people might think that’s a bad idea.
[/quote]

Nobody disputes that. The implications of a disagreement here aren't great, so i hope one of us can convince the other.

[quote="ajtowns, post:146, topic:3789"]
I think that when there are different groups with reasonable differences of opinion, they should be able to follow those opinions while continuing to use Bitcoin.
[/quote]

That.. Sounds good in abstract but obviously depends on the source of disagreement? For instance if some people want looser constraints on the size of blocks, and other prefer the more restrictive ones, that may not be possible.

[quote="ajtowns, post:146, topic:3789"]
I don’t think setting wallet standards will convince people not to do something they want to do
[/quote]

Agree.

[quote="ajtowns, post:146, topic:3789"]
2. Conversely, if there is a large amount of disagreement, then overriding that disagreement is precisely “imposing their preferences”.
[/quote]

Depends on each side's "elasticity". This may very well lead to a split.

[quote="ajtowns, post:146, topic:3789"]
Whether you find that helpful or not doesn’t change what’s happening, though.
[/quote]

I was just calling out your tribal rhetoric, because i hope we both agree that (3) is preferable to (2) (either the overriding or split version), and some have been [d](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/18)e[s](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/49)p[e](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/155)r[a](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/142)t[e](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/43) to turn this into an "us versus them" issue which pushes everyone more toward (2) rather than (3).

[quote="ajtowns, post:146, topic:3789"]
The remaining “paternalism” in Waystone is fairly small compared to the initial proposal –
[/quote]

Flexibility isn't a goal in isolation. A proposal needs to be evaluated against the tradeoffs involved in providing that flexibility. I think we really need to argue about goals here, proposals are downstream of that.

[quote="ajtowns, post:146, topic:3789"]
I think the default course of action at the protocol level should be to let people do whatever they want with their own funds, though, particularly when the code to achieve that seems simpler and more flexible.
[/quote]

I don't think anybody on either side of this debate disagree with that.

-------------------------

zkchesterton | 2026-12-23 15:35:55 UTC | #164

I’m currently in the Hashstone camp and I would be perfectly happy if this is what we get, I can only imagine the vast majority of folks over here would as well.

I suspect the folks on the Waystone side would be the ones to convince on this but I’m curious to see the response to this.

-------------------------

chris | 2026-12-23 15:52:59 UTC | #165

I think this novel D++ proposal could be a good middleground that makes everybody happy.

-------------------------

conicalflask | 2026-12-23 16:52:03 UTC | #166

As another person who prefers Hashstone, as I stated in my original comment here and on the Hashstone proposal, I'll happily restate (with others coming to the same conclusion) that I'm all for advisory BIPs to encourage wallet implementations to default to the spend paths Waystone wants to encourage (and provide users who aren't clear with a 'BIP-whatever' compliance label for wallets which target mitigating specific threats).

-------------------------

benthecarman | 2026-12-24 00:08:01 UTC | #167

This doesn't logically make sense though, they can restrict themselves with hashstone. They decide what scripts to use for their bitcoin. This is purely for restricting it on other bitcoin users.

I know you and everyone else understands this but the framing on restricting oneself is a non argument because you can always put arbitrary rules on yourself without consensus changes.

-------------------------

ajtowns | 2026-12-24 03:22:40 UTC | #168

[quote="AntoineP, post:163, topic:3789"]
[quote="ajtowns, post:146, topic:3789"]
I think that when there are different groups with reasonable differences of opinion, they should be able to follow those opinions while continuing to use Bitcoin.
[/quote]

That.. Sounds good in abstract but obviously depends on the source of disagreement? For instance if some people want looser constraints on the size of blocks, and other prefer the more restrictive ones, that may not be possible.
[/quote]

I think it's much more reasonable to have opinions on how you manage your own funds than how other people manage their funds (particularly because how you manage your own funds generally doesn't introduce those sorts of conflicts where someone has to lose).

[quote="AntoineP, post:163, topic:3789"]
[quote="ajtowns, post:146, topic:3789"]
2. Conversely, if there is a large amount of disagreement, then overriding that disagreement is precisely “imposing their preferences”.
[/quote]

Depends on each side’s “elasticity”. This may very well lead to a split.
[/quote]

Splitting to a new chain, simple abandonment of bitcoin (to fiat or some other chain), or ongoing hostility are all pretty reasonable choices for a group who feels their opinions have been unreasonably overridden. Doing an effective split is the hardest of those, so probably the least likely, though still quite possible.

[quote="AntoineP, post:163, topic:3789"]
[quote="ajtowns, post:146, topic:3789"]
Whether you find that helpful or not doesn’t change what’s happening, though.
[/quote]

I was just calling out your tribal rhetoric, because i hope we both agree that (3) is preferable to (2) 
[/quote]

Convincing a large group of people that they're mistaken is pretty hard, and if there's a very short deadline for when that has to be done, may be impossible. So while in general I prefer debating things (and probably err too far on that side of things) to find the best win-win scenario possible, I'm not convinced that's a good idea here. 

That wasn't intended as rhetoric, tribal or otherwise, fwiw; just a statement of what it means to attempt to activate any "consensus" change while it remains controversial. (I put "consensus" in quotes there because controversial changes to block validation rules create a conflict between "social consensus" over the rules, which is missing, vs "node consensus" over which is the current tip, which is likely to remain apparent via economic pressures).

I'd put the flowchart as something like:

```mermaid
flowchart TD
    subgraph proposal
    P[Propose something] -->
     E{Community evaluates}
    E -->|Significant disagreement| R{Revaluate}
    R -->|Refine proposal| P
    end
    R -->|Abandon| F1[Abandon proposal]
    E -->|Everyone* agrees| A[Activate] --> F[[Profit!]]
    R -->|Override disagreement| CA[Attempt to activate anyway]
    CA --> CA1[Proposal fails to activate]
    CA --> CA2[Split]
    CA --> CA3[People abandon Bitcoin]
    CA --> CA4[People hold a grudge]
    CA --> F
```

(Making stronger arguments to convince people that they shouldn't actually have disagreed is under "refine proposal" here)

At the moment, I think there a significant reasonable disagreements presented with the Waystone proposal as it stands, so I think it should continue to be refined -- though at least personally I'm also open to being convinced that (some of) the remaining disagreements aren't actually that reasonable.

[quote="AntoineP, post:163, topic:3789"]
Flexibility isn’t a goal in isolation. A proposal needs to be evaluated against the tradeoffs involved in providing that flexibility. I think we really need to argue about goals here, proposals are downstream of that.

[quote="ajtowns, post:146, topic:3789"]
I think the default course of action at the protocol level should be to let people do whatever they want with their own funds, though, particularly when the code to achieve that seems simpler and more flexible.
[/quote]

I don’t think anybody on either side of this debate disagree with that.
[/quote]

The goals I endorsed earlier were:

* consensus validation logic should be as simple as possible
* friendliness to tinkerers, wallet devs
* if there are reasonable disagreements as to how things should work, where possible, they should be decided by competition in the marketplace, not by a dominant group elevating their preferred policy to “consensus”
* `or(secp256k1, shrincs)` for the option to continue using secp256k1 in the short term while adding the ability to dump coins on a premature “disable-secp” forkcoin if it shows up
* k-of-n secp256k1 + 1-of-1 SHRINCS hybrid multisig schemes and similar
* on-chain metric for amount of coins that have migrated to stronger-than-secp256k1-security

The "reasonable disagreements"/"marketplace" point is just another way of saying that we shouldn't take the "attempt to activate anyway" path when it's avoidable.

Since writing that post, I would now add something along the lines of checking how convenient it is to design sensible/efficient hybrid schemes in wallets as part of the "friendliness to tinkerers" point ([ref](https://x.com/stevenroose3/status/2135402889313182089), [ref](https://x.com/stevenroose3/status/2135414126536982899)), so I've added "wallet devs" there.

I've reordered that list by what I think is most important/reasonable to least. My impression is that the "on-chain metric" goal is being treated as non-negotiable by some of the Waystone group, when to me it seems the goal that should be most easily discarded if it comes into conflict with how people want to protect their own funds -- to me that reads as some people disagreeing with "the default course of action should be to let people do whatever they want with their own funds". Perhaps there is a strong argument why a definitive migration metric is necessary and should override that default concern, as well as the various specific approaches it blocks, but I haven't seen one.

-------------------------

gmaxwell | 2026-12-24 06:04:53 UTC | #169

How do the authors and significant proponents of this proposal distinguish users wanting to free their coins from the potential economic encumbrance of other user's having "weak" scripts from the BIP-110 advocates wanting to have an encoded-jpeg free or at least minimized chain because they believe these third party activities which otherwise don't concern them could imperil the value of their coins?

-------------------------

sipa | 2026-12-24 15:45:14 UTC | #170

This is low, even for you.

There is no equivalence between proposing a new output type that people can use, and proposing to censor previously valid transactions.

-------------------------

MattCorallo | 2026-12-24 15:54:53 UTC | #171

[quote="gmaxwell, post:169, topic:3789"]
How do the authors and significant proponents of this proposal distinguish users wanting to free their coins from the potential economic encumbrance of other user’s having “weak” scripts from the BIP-110

[/quote]

[quote="sipa, post:170, topic:3789, full:true"]
This is low, even for you.

There is no equivalence between proposing a new output type that people can use, and proposing to censor previously valid transactions.

[/quote]

I’d go further and say this is a really lazy attempt at manipulation through natural human tribalism. Obviously it’s not even remotely comparable, and I’m really disappointed to see this kind of thing on delving let alone from someone who I would have expected to want to maintain a reputation for good discourse.

-------------------------

shinobi | 2026-12-24 16:49:39 UTC | #172

[quote="sipa, post:170, topic:3789, full:true"]
This is low, even for you.

There is no equivalence between proposing a new output type that people can use, and proposing to censor previously valid transactions.

[/quote]

[quote="MattCorallo, post:171, topic:3789"]
I’d go further and say this is a really lazy attempt at manipulation through natural human tribalism. Obviously it’s not even remotely comparable, and I’m really disappointed to see this kind of thing on delving let alone from someone who I would have expected to want to maintain a reputation for good discourse.

[/quote]

No, it's a very snarky rhetorical demonstration of the line being crossed by arguing that a motivation of this proposal is "what other people do with their own coins can affect the value of my coins."

The technical mechanisms at contention, and the prescribed actions required by the proponents are very different, but the abstract motivation and problems are the exact same.

People want to (or in the case of the Ordinals nonsense actually did) do something that they want to do with *their own money*. A number of other people took issue with what those people were doing *with their own money*. The reason they took issue with what those people were doing with their money was *the perception that what those people did with their own money could have systemic consequences that would impact the value of their own money*. Their concerns might have been more absurd, they might have had no where near the same grounding in reason that your concerns do, but they were nonetheless concerns rooted in *people's own sovereign actions with their own property creating an externality that the concerned users were fearful would negatively impact the value of THEIR money*.

To ignore and deny that abstract similarity in these two situations is absurd. I want to clarify that even as someone who disagrees vehemently with both of you, I do not think in any way this comparison implies that your position or reasons for holding it are driven by the type of irrationality that BIP-110 people were.

I see and understand the rationale, I understand the logic, it is not baseless. But I think it is absolutely unacceptable to use as motivation for informing the shape or nature of a consensus change. There is a **very** large difference from issues that cause a problem for individual users, and one that genuinely impacts the global integrity of the system as a whole. A user poorly securing their coins, even a lot of them, is not a systemic risk to Bitcoin as a whole. SHA256 breaking, and destroying the integrity of POW, of the entire blockchain history, of even being able to verify the integrity of past transaction records, *that* is a systemic risk to system integrity.

I understand why you both reacted the way you did to @gmaxwell, but setting aside your inferred insinuation of character judgement (which I again explicitly reject as his intent, and I reject as a message I will not co-sign), these two situations are almost exactly equivalent in terms of motivating logic and the abstract shape of the situation.

That is fundamentally an unacceptable development philosophy to me.

-------------------------

Specter1 | 2026-12-24 16:52:02 UTC | #173

[quote="gmaxwell, post:169, topic:3789, full:true"]
How do the authors and significant proponents of this proposal distinguish users wanting to free their coins from the potential economic encumbrance of other user’s having “weak” scripts from the BIP-110 advocates wanting to have an encoded-jpeg free or at least minimized chain because they believe these third party activities which otherwise don’t concern them could imperil the value of their coins?

[/quote]

I think there’s a pretty significant difference between millions of people inscribing JPEGs on the blockchain (which, in reality, only a tiny minority of Bitcoin users do) and millions of people relying on a potentially compromised cryptographic elliptic curve, many of whom don’t even know what a public key is.

Even if we agree that both can have negative externalities at scale, are we seriously suggesting that the potential consequences for Bitcoin are remotely comparable?

-------------------------

Specter1 | 2026-12-24 16:58:05 UTC | #174

[quote="shinobi, post:172, topic:3789"]
No, it’s a very snarky rhetorical demonstration of the line being crossed by arguing that a motivation of this proposal is “what other people do with their own coins can affect the value of my coins.”

[/quote]

I understand the abstract similarity you're pointing out. Where I fundamentally disagree is with your definition of systemic risk.

If millions of BTC were stolen over a relatively short period of time, the blockchain could continue producing perfectly valid blocks, every node could remain in consensus and every transaction could comply with the protocol rules.

Would you consider Bitcoin to be perfectly healthy in that scenario?

Bitcoin can survive technically while failing economically. Why should a systemic risk to Bitcoin as a monetary system be any less relevant than a systemic risk to Bitcoin as a protocol?

-------------------------

zkchesterton | 2026-12-24 16:58:47 UTC | #175

I'm just copy/pasting this across both Hashstone & Waystone threads because I am getting tired of wasting mental effort in typing the same thing over and over only for it to be completely ignored by the Waystone camp who choose to instead engage with arguments that are much easier to argue against and/or to escape into pedantry and fallaciousness. 

It's not just that the Waystone proposal is ill-conceived, paternalistic, and intellectually prideful about the degree to which we can accurately predict the future in a time in which that is literally an attack vector, as @gmaxwell  and many others have been demonstrating. 

It's that there is a **glaringly obvious logical contradiction** in what it is prescribing that is not only **massively irresponsible** from a user risk perspective relative to Hashstone, the obviousness of this basic logical error is starting to **seriously signal that bitcoin should not be taken seriously** as a protocol. 

Over the past few days I have had several relatively untechnical people who have held a significant amount bitcoin for a very long time reach out to me for advice because **the cognitive dissonance they see from the core devs regarding this issue is making them seriously question the long term viability of the project as a whole.** 


This contradiction is of course: 

**A recommendation that 521r address reuse / xpubs can be assumed to be safe**.

AND  

**An advocacy for a SHRINCS branch that explicitly assumes the possibility that anyone who acted on the previous recommendation is now at severe risk until they migrate.** 

I don't know if the incredible avoidance of this obvious error is motivated by a reluctance to bite the bullet on the task of moving into a world where address reuse for all EC pubs becomes the same level of security non-starter as it is **already assumed to be for stateful SHRINCS**, or whether it is simply that their egos aren't letting them admit something that completely collapses the argument for removing 256k standalone, and at this point I don't care. 


It can be and IS the case that:

**"Recommending 521r (and 256k) address reuse / xpubs unsafe until proven otherwise is the maximally responsible position."**

AND 

**"Including 521r (and 256k) standalone branches makes sense with the information we have today."**

ARE BOTH TRUE.


The cost of not abandoning this cognitive dissonance by removing the possibility of standalone 256k (or 521r) some unknown amount of time in advance of when it is known to be necessary will be placing some multiple greater amount of pressure on blockspace in the world where blocks are completely full of txs to and from the new address type (which is a world we are both in fact rooting for). 

The result of this unfortunate state of affairs, of course, would be significantly increasing the minimum amount of time for "full" migration which of course means that there are entirely plausible worlds in which this is **the difference between some large number of users making it onto the ark before the rain starts or not.** 

Whether we end up with Hashstone or Waystone, I and nearly all the other people I have talked to in the Hashstone camp are committed to biting the bullet and doing everything we can to educate, advocate, and implement for the ecosystem to move into the world where EC pub reuse is in the same risk category as it is for stateful SHRINCS until concrete evidence dictates otherwise, and I find it confusing and depressing that this is something that there seems to currently be a fundamental disagreement with the Waystone camp on.

-------------------------

darioAnongba | 2026-12-24 17:00:10 UTC | #176

Even though I agree with you here in the general sense. I agree with  @sipa and @MattCorallo that the BIP110 comparison is not fair. Ordinals people were issuing valid transactions within the bounds of the current consensus rules, whereas here the discussion is about defining new rules that will bound user actions for the foreseeable future.

-------------------------

josh | 2026-12-24 17:00:26 UTC | #177

[quote="gmaxwell, post:169, topic:3789, full:true"]
How do the authors and significant proponents of this proposal distinguish users wanting to free their coins from the potential economic encumbrance of other user’s having “weak” scripts from the BIP-110 advocates wanting to have an encoded-jpeg free or at least minimized chain because they believe these third party activities which otherwise don’t concern them could imperil the value of their coins?
[/quote]

I didn't immediately read this as a snide remark. It is a rhetorical question worth answering.

The analogy questions the existence of "spooky-action-at-a-distance." Specifically, under what circumstances are my coins secured by the actions of others?

It's a mistake to dismiss the parallel between Waystone and BIP-110 out of hand. Both argue that we must defend against some form of "spooky-action-at-distance," but the Waystone threat model is substantially more concrete.

If all but 1 BTC is stolen tomorrow through a cryptographic break, it is a near certainty that the remaining 1 BTC will be worthless. To the extent the Bitcoin experiment continues, it can continue with a fresh new chain just as easily as with one that continues the old one. Therefore, from the perspective of the holder who properly secured the 1 BTC, "spooky-action-at-a-distance" exists.

On the other hand, if an overwhelming majority of coins are secured prior to the cryptographic break, then the long-term value of the secured coins will remain (pending some short-term volatility). Thus, there exists some critical share that determines the success of a migration.

The Waystone argument is that the odds of reaching this critical share of unconditionally secured coins is lower if there exists a standalone secp256k1 spending path with a SHRINCs fallback. The Hashstone argument is that the odds are higher.

Who is right? That is a legitimate question, which is worthy of debate. Unlike BIP110, "spooky-action-at-a-distance" is a legitimate consideration.

-------------------------

Specter1 | 2026-12-24 17:02:37 UTC | #178

[quote="zkchesterton, post:175, topic:3789"]
I’m just copy/pasting this across both Hashstone & Waystone threads because I am getting tired of wasting mental effort in typing the same thing over and over only for it to be completely ignored by the Waystone camp who choose to instead engage with arguments that are much easier to argue against and/or to escape into pedantry and fallaciousness.

[/quote]

I don't think anyone is ignoring your arguments. We simply have a different view of where to draw the line. At this point, I think the disagreement is largely philosophical.

Hashstone proponents seem willing to accept a greater degree of systemic risk in exchange for unrestricted individual freedom of choice, whereas Waystone proponents want to preserve as much individual freedom as possible without compromising the security of the ecosystem as a whole.

Understanding your arguments doesn't mean we have to agree with them.

-------------------------

shinobi | 2026-12-24 17:06:30 UTC | #179

[quote="Specter1, post:174, topic:3789"]
If millions of BTC were stolen over a relatively short period of time, the blockchain could continue producing perfectly valid blocks, every node could remain in consensus and every transaction could comply with the protocol rules.

Would you consider Bitcoin to be perfectly healthy in that scenario?

[/quote]

Yes, Bitcoin specifically, and this cryptocurrency ecosystem in general, have suffered billion dollar hack sand compromises one after the other for the entire I have been in this space. 120,000 bitcoin were stolen over a decade ago in the Bitfinex hack. Bitcoin survived.

Large scale and massive hacks of bitcoin *are literally a normal operating occurrence and have been throughout its entire existence.* That does not concern me at all. We have had massive hacks, entropy and supply chain issues, all of it happen before. And it will happen again too.

-------------------------

MattCorallo | 2026-12-24 17:05:11 UTC | #180

[quote="shinobi, post:172, topic:3789"]
No, it’s a very snarky rhetorical demonstration of the line being crossed by arguing that a motivation of this proposal is “what other people do with their own coins can affect the value of my coins.”

[/quote]

No, its obviously not. There are obviously some cases where "what other people do their their own coins can affect the value of my coins", for example Bitcoin does not have recursive covenants today because the things people do with such features on Ethereum have objectively destroyed any semblance of decentralization in their block template construction. That is a massive social cost where a key security assumption of a system like Bitcoin would be damaged. I don't mean to imply that this is quite the same scenario, I understand you feel this case is not comparable to that, but there do *exist* technical decisions we could make in new features which could have an impact on the system as a whole.

My point was that the lazy rhetorical trick of "your argument that inclusion of 256k1 *in a new output type* might negatively impact the system is the same as this other argument that *banning existing transactions and freezing coins* is justified by a risk proponents are claiming negatively impacts the system" is a blatant false-equivalence. By highlighting the absurdity of BIP 110 and trying to tie it to our proposal because both point to the existence of potential risks to the Bitcoin system Greg was *obviously* trying to claim our overall proposal was somehow comparable to a design *which directly freezes coins*. That is absurd and you know it as well as everyone reading does.

-------------------------

shinobi | 2026-12-24 17:05:27 UTC | #181

[quote="darioAnongba, post:176, topic:3789, full:true"]
Even though I agree with you here in the general sense. I agree with @sipa and @MattCorallo that the BIP110 comparison is not fair. Ordinals people were issuing valid transactions within the bounds of the current consensus rules, whereas here the discussion is about defining new rules that will bound user actions for the foreseeable future.

[/quote]

Well I'm sorry, but making self-contradictory arguments and then demanding we ignore the self-contradictory nature of them is not fair either.

-------------------------

Specter1 | 2026-12-24 17:07:35 UTC | #182

[quote="shinobi, post:179, topic:3789"]
Yes, Bitcoin specifically, and this cryptocurrency ecosystem in general, have suffered billion dollar hack and compromise after the other for the entire I have been in this space. 120,000 bitcoin were stolen over a decade ago in the Bitfinex hack. Bitcoin survived.

[/quote]

When Bitfinex lost 120k BTC, people questioned the security of Bitfinex. If millions of BTC were stolen following a break of secp256k1, people would question the security of Bitcoin itself.

None of the examples you've mentioned come anywhere close to the systemic risk of millions of users losing their funds in rapid succession, especially given the size and maturity of the Bitcoin market today.

How many Bitcoin users felt the need to move their coins to a different address type following the Bitfinex hack?

How many do you think would feel the need to do so following a confirmed break of secp256k1?

At what point does a series of individual security failures become a systemic one in your view?

-------------------------

shinobi | 2026-12-24 17:08:26 UTC | #183

[quote="MattCorallo, post:180, topic:3789"]
for example Bitcoin does not have recursive covenants today because the things people do with such features on Ethereum have objectively destroyed any semblance of decentralization in their block template construction.

[/quote]

Yes, because that impacts ***a global security assumption*** of the system, i.e. the entire game theory assumptions underlying the core system property of censorship resistance. 

Some idiots getting their coins stolen and the price dumping because morons react to it, is not even the same universe, let alone the same category of risk.

-------------------------

shinobi | 2026-12-24 17:10:19 UTC | #184

[quote="Specter1, post:182, topic:3789"]
When Bitfinex lost 120k BTC, people questioned the security of Bitfinex. If millions of BTC were stolen following a break of secp256k1, people would question the security of Bitcoin itself.

[/quote]

And guess what, people questioned the viability of Bitcoin self custody entirely in the wake of the Coldcard entropy bug and the Ledger supply chain issues. 

Bitcoin is still here.

-------------------------

zkchesterton | 2026-12-24 17:10:33 UTC | #185

[quote="Specter1, post:178, topic:3789"]
Hashstone proponents seem willing to accept a greater degree of systemic risk in exchange for unrestricted individual freedom of choice

[/quote]

No I am saying the precise opposite. I’m not making any kinds of philosophical arguments about how paternalism is a risk, I’m making very concrete arguments about how what Waystone is prescribing is far more likely for people to lose coins.

-------------------------

adam3us | 2026-12-24 17:14:10 UTC | #186

[quote="shinobi, post:172, topic:3789"]
*perception that what those people did with their own money could have systemic consequences that would impact the value of their own money*

[/quote]

I think the point is it's spam, and stupid; so it irritates people, easy to weaponize arguments over. What the 110 people fail to accept is that you can't really do anything to prevent spam - other than what bitcoin already does! - plus the 110 proposal itself was defective in multiple objectionable ways, in addition to not achieving anything towards its anti-spam objective. 

On how deprecating algorithms can work in bitcoin, deprecating reduced security cryptography algorithms in ciphersuite-like protocols is an established principle dating back decades: with a useful standardized graduation from NIST SP800-131A: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar2.pdf  acceptable, deprecated, legacy, disallowed. Now that may not translate 100% into bitcoin, but it's interesting to use this part 

![Screenshot 2026-12-24 at 18.11.50|690x144](upload://wFSNV2QmKnO9e3qxMfpWn89lOYq.png)

Their definitions are quite usable, and they have specific guidelines and ratings for algorithms, curves, key-sizes.  Useful for people to read, I find it informative of the informal best-practices, and practically useful information which is well balanced and constructed.

-------------------------

MattCorallo | 2026-12-24 17:14:37 UTC | #187

[quote="shinobi, post:183, topic:3789"]
Yes, because that impacts ***a global security assumption*** of the system, i.e. the entire game theory assumptions underlying the core system property of censorship resistance.

Some idiots getting their coins stolen and the price dumping because morons react to it, is not even the same universe, let alone the same category of risk.

[/quote]

Yea, I understand you disagree with me on the level of risk, I am not arguing that here. I’m happy you appear to agree with me that it’s absurd to compare our proposal to a fork that freezes coins :).

-------------------------

Specter1 | 2026-12-24 17:17:02 UTC | #188

[quote="shinobi, post:183, topic:3789"]
Yes, because that impacts ***a global security assumption*** of the system, i.e. the entire game theory assumptions underlying the core system property of censorship resistance.

[/quote]

Why would a threat to censorship resistance constitute a systemic risk to Bitcoin, while a threat to the security of millions of users funds wouldn't?

I think you're drawing the line based on what *you* consider fundamental to Bitcoin. I don't think that view is nearly as universal as you seem to suggest.

If secp256k1 were to break, millions of users could lose their funds despite having followed every recommended security practice at the time.

Dismissing those users as idiots and reducing the consequences to a price dump is precisely where I think we fundamentally disagree.

What happens if that loss of confidence drives away businesses, merchants, institutions and developers who have spent years building infrastructure around Bitcoin?

We could end up with a perfectly functioning blockchain and a fraction of the adoption and infrastructure we've spent nearly two decades building. At that point, what differentiates Bitcoin from the thousands of other cryptocurrencies that produce valid blocks but are barely used anywhere?

A widespread and potentially irreversible loss of confidence in Bitcoin ability to secure people savings is a systemic risk in my view, regardless of whether the network continues to produce valid blocks.

That's precisely the risk Waystone is trying to minimise.

-------------------------

shinobi | 2026-12-24 17:15:53 UTC | #189

Like I said, the abstract logic is the similarity, not the degree of derangement in the proposed solution or the perceived problem.

-------------------------

shinobi | 2026-12-24 17:18:54 UTC | #190

[quote="adam3us, post:186, topic:3789"]
On how deprecating algorithms can work in bitcoin, deprecating reduced security cryptography algorithms in ciphersuite-like protocols is an established principle dating back decades: with a useful standardized graduation from NIST SP800-131A:

[/quote]

I fundamentally disagree that primitives like signature algorithms should ever be deprecated at the protocol level. I think that should be something scoped to the application/wallet level, and with a proper P2MR and wallet infrastructure to go with it, deprecation can be a purely individual action done at the wallet level when receiving change or new payments, and function in a decentralized and easier to move way with default at rest security. It removes a massive amount of complexity in social coordination that introduces many vehicles for politicizing development, and being incredibly disruptive to the network during required migrations between different output types.

-------------------------

Specter1 | 2026-12-24 17:25:17 UTC | #191

[quote="shinobi, post:190, topic:3789"]
I fundamentally disagree that primitives like signature algorithms should ever be deprecated at the protocol level. I think that should be something scoped to the application/wallet level, and with a proper P2MR and wallet infrastructure to go with it, deprecation can be a purely individual action done at the wallet level when receiving change or new payments, and function in a decentralized and easier to move way with default at rest security. It removes a massive amount of complexity in social coordination that introduces many vehicles for politicizing development, and being incredibly disruptive to the network during required migrations between different output types.

[/quote]

How confident are you that wallet developers will actually implement this properly? And what makes you think they're better suited to handling this than the protocol itself?

I understand that wallets can act independently and at their own pace. But what happens when the circumstances require most of the ecosystem to act within a very short timeframe?

Have you spoken to the developers of the major Bitcoin wallets? Do they share your view that this responsibility should fall entirely on them?

I think we're making a lot of assumptions about what wallet developers are willing and able to do, particularly in an emergency.

-------------------------

zkchesterton | 2026-12-24 17:31:38 UTC | #192

[quote="zkchesterton, post:175, topic:3789"]
It’s that there is a **glaringly obvious logical contradiction** in what it is prescribing that is not only **massively irresponsible** from a user risk perspective relative to Hashstone, the obviousness of this basic logical error is starting to **seriously signal that bitcoin should not be taken seriously** as a protocol.

[/quote]

This endless philosophical debate about “paternalism” has I think by this time proven to be unfruitful.

It is far more important to understand that what Waystone is prescribing is concretely far riskier both in terms of people actually losing coins due to user error and in terms of people not making it onto the ark in time if SHTF

-------------------------

shinobi | 2026-12-24 17:35:06 UTC | #193

[quote="Specter1, post:191, topic:3789"]
How confident are you that wallet developers will actually implement this properly? And what makes you think they’re better suited to handling this than the protocol itself?

[/quote]

Very. Because myself and \~all the other Hashstone proponents will tear the heads off of any team that doesn't. It will be my personal mission to drive out of business any hardware or software team that attempts to ship something that will push users into defaults like secp256k1 alone without ensuring the users know what they are opting into, and that the wallet is capable of ensuring (at least with basic on-chain wallets) that public keys are handled safely.

The entire rational of this model, is with a SHRINCS back up, there is no need to migrate like we have now. Everything at rest is safe, it can be spent with SHRINCS, and users can migrate to new wallet policies removing or introducing new spending conditions without each instance of a break or new addition *requiring* massive migrations of the entire ecosystem that will disrupt the network at a scale that makes it essentially useless for normal operations.

-------------------------

Specter1 | 2026-12-24 17:34:33 UTC | #194

[quote="zkchesterton, post:192, topic:3789"]
It is far more important to understand that what Waystone is prescribing is concretely far riskier both in terms of people actually losing coins due to user error and in terms of people not making it onto the ark in time if SHTF

[/quote]

You've repeatedly stated that Waystone would result in significantly more people losing their coins than Hashstone.

Have you actually quantified the difference in migration time between the two proposals, taking into account that the initial migration transactions still spend from existing output types?

And how are you weighing that potential time savings against the risk of millions of users continuing to rely on standalone secp256k1 for years after migrating?

I'd genuinely be interested in seeing the numbers behind such a strong claim.

-------------------------

zkchesterton | 2026-12-24 17:35:01 UTC | #195

[quote="Specter1, post:191, topic:3789"]
How confident are you that wallet developers will actually implement this properly? And what makes you think they’re better suited to handling this than the protocol itself?

[/quote]

I really don’t understand these kinds of questions when it is already understood to be a complete nonstarter to have wallet implementations for this address without these considerations bc of stateful SHRINCS

-------------------------

Specter1 | 2026-12-24 17:38:32 UTC | #196

[quote="shinobi, post:193, topic:3789"]
Very. Because myself and \~all the other Hashstone proponents will tear the heads off of any team that doesn’t. It will be my personal mission to drive out of business any hardware or software team that attempts to ship something that will push users into defaults like secp256k1 alone without ensuring the users know what they are opting into, and that the wallet is capable of ensuring (at least with basic on-chain wallets) that public keys are handled safely.

[/quote]

That assumes the millions of users who might opt for standalone secp256k1 understand the importance of avoiding address reuse, keeping their xpubs private and taking all the other necessary precautions, or that their wallets reliably handle all of this for them.

We might have as little as a year to get this right. And with all the goodwill in the world, you can't police every wallet developer and hardware manufacturer indefinitely.

What I struggle to understand is why we would go out of our way to include standalone secp256k1 in a new output type, only to then spend years policing how wallets offer it to their users?

If we're confident enough in wallet developers to leave these decisions to them, why would you need to make it your personal mission to drive some of them out of business?

And if we're not, doesn't that lend some credibility to the very concerns Waystone is trying to address?

-------------------------

Specter1 | 2026-12-24 17:42:22 UTC | #197

[quote="zkchesterton, post:195, topic:3789"]
I really don’t understand these kinds of questions when it is already understood to be a complete nonstarter to have wallet implementations for this address without these considerations bc of stateful SHRINCS

[/quote]

Stateful SHRINCS is optional. A wallet can choose to rely entirely on stateless SHRINCS and avoid the risks associated with state management.

Or it could simply choose not to implement SHRINCS at all if a significant portion of its users are happy to continue using standalone secp256k1.

Given that SHRINCS is largely intended as a last resort and isn't particularly practical for everyday use, what incentive would wallet developers have to prioritise its implementation, testing and ongoing maintenance if the protocol doesn't require it?

How confident are we that a feature most users may never actually use will receive the level of scrutiny it deserves before we need it?

-------------------------

adam3us | 2026-12-24 17:43:22 UTC | #198

i think @shinobi just thinks it would be an independent good if wallets would get smarter at avoiding address reuse, and architectures improved to not rely on index servers that know or can generate with chaincode, xpub the public keys via public key derivation. to start with, public key derivation doesn't work with shrincs.

most people should be using 521r1.

-------------------------

shinobi | 2026-12-24 17:44:37 UTC | #199

[quote="Specter1, post:196, topic:3789"]
That assumes the millions of users who might opt for standalone secp256k1 understand the importance of avoiding address reuse, keeping their xpubs private and taking all the other necessary precautions, or that their wallets reliably handle all of this for them.

[/quote]

And wallets will deal with that. 

This kind of criticism is as absurd as "Well a user might just post their mnemonic seed online if they don't know they shouldn't do that!"

If these are the types of issues you are trying to solve at the consensus layer, then the entire development thought process is fundamentally broken to me. Users will learn how to use a new thing, or they shouldn't be using it. 

[quote="Specter1, post:196, topic:3789"]
What I struggle to understand is why we would go out of our way to include standalone secp256k1 in a new output type, only to then spend years policing how wallets offer it to their users?

[/quote]

Because we literally do not know anything. 

[quote="Specter1, post:196, topic:3789"]
If we’re confident enough in wallet developers to leave these decisions to them, why would you need to make it your personal mission to drive some of them out of business?

[/quote]

You are confident that wallet developers don't reuse nonces. That they generate entropy properly. That they properly physically secure your seed. That they generate addresses correctly. *You implicitly trust your wallet/device/etc. with almost every sensitive operation that could blow your money up if the slightest thing is done wrong.* 

If you are not auditing literally every line of code yourself, every piece of hardware, you are trusting wallet developers not to fuck it up. What are you even saying at this point? That wallet developers aren't trustworthy or competent enough to secure user funds? That people shouldn't self-custody bitcoin at all, because the wallet developers could fuck things up and lose their money? 

Okay, then Bitcoin is dead. What are we even arguing about then?

-------------------------

Specter1 | 2026-12-24 17:45:11 UTC | #200

[quote="adam3us, post:198, topic:3789"]
i think @shinobi just thinks it would be an independent good if wallets would get smarter at avoiding address reuse, and architectures improved to not rely on index servers that know or can generate with chaincode, xpub the public keys via public key derivation. to start with, public key derivation doesn’t work with shrincs.

[/quote]

I completely agree that these improvements would be beneficial regardless of which proposal is adopted.

But do we realistically have enough time to get wallets across the entire ecosystem to adopt these practices within what could be a very short window?

And perhaps more importantly, who actually has enough influence to put that kind of pressure on wallet developers worldwide?

I’m not convinced that calling out poorly designed wallets on X is a sufficient safeguard given what’s potentially at stake.

-------------------------

zkchesterton | 2026-12-24 17:47:55 UTC | #201

[quote="Specter1, post:194, topic:3789"]
You’ve repeatedly stated that Waystone would result in significantly more people losing their coins than Hashstone.

[/quote]

AFAIK I have never said “significantly more people” , that is far too strong a claim.

[quote="Specter1, post:194, topic:3789"]
Have you actually quantified the difference in migration time between the two proposals, taking into account that the initial migration transactions still spend from existing output types?

[/quote]

I have in fact, it depends heavily on assumptions for estimating behavior but it comes to between 60% - 120% longer based on the numbers I came up. After Christmas I am planning a standalone post on the exact thing with a calculator for people to pick their own assumptions and see the results.

[quote="Specter1, post:194, topic:3789"]
And how are you weighing that potential time savings against the risk of millions of users continuing to rely on standalone secp256k1 for years after migrating?

[/quote]

If we are assuming you mean 256k with the new address type then this goes back to what I’ve been saying this whole time which is that short of an attack that comes out of now where and goes straight into mempool sniping, this risk is prevented by applying  the same standards for address reuse we use for SHRINCS to 256k and 521r

-------------------------

Specter1 | 2026-12-24 17:48:51 UTC | #202

[quote="shinobi, post:199, topic:3789"]
You are confident that wallet developers don’t reuse nonces. That they generate entropy properly. That they properly physically secure your seed. That they generate addresses correctly. *You implicitly trust your wallet/device/etc. with almost every sensitive operation that could blow your money up if the slightest thing is done wrong.*

[/quote]

The difference is that if a wallet reuses nonces or generates weak entropy, there's no ambiguity about who's responsible. The wallet developer made a mistake and will likely lose all credibility.

Now imagine a wallet developer offering standalone secp256k1 in P2MR and, a year later, users start losing their funds.

Wouldn't their first line of defence be that the Bitcoin protocol and community explicitly chose to include it in a brand-new output type despite being fully aware of the concerns surrounding its security?

I understand that consensus rules don't constitute a security endorsement. But how many ordinary Bitcoin users do you think will make that distinction?

-------------------------

shinobi | 2026-12-24 17:49:21 UTC | #203

[quote="Specter1, post:202, topic:3789"]
The difference is that if a wallet reuses nonces or generates weak entropy, there’s no ambiguity about who’s responsible. The wallet developer made a mistake and will likely lose all credibility.

[/quote]

That boils down to a feelz based argument.

-------------------------

adam3us | 2026-12-24 17:50:24 UTC | #204

Deprecated does not imply disabled, or unavailable.

from SP800-131A linked above, page before the screenshot above post:

"Deprecated means that the algorithm and key length may be used, but the user
must accept some security risk. The term is used when discussing the key lengths
or algorithms that may be used to apply cryptographic protection."

tripwire or soft-fork disabling in contexts or scripts which opt-into that is a programming mechanism discussion, and separable concern. You could get the same functionality have an opcode to test deprecated status.

Hypothetically would a discrete log of secp192k1 NUMS point convince people that it's time to move secp256k1 to legacy (stronger than deprecated under SP800-131A taxonomy).

-------------------------

Specter1 | 2026-12-24 17:54:46 UTC | #205

[quote="shinobi, post:203, topic:3789"]
That boils down to a feelz based argument.

[/quote]

Feelz based? 

Are you seriously suggesting that Coldcard's reputation hasn't suffered following the RNG incident? How many people blamed the Bitcoin protocol for what happened?

-------------------------


tidwell | 2026-12-24 17:51:32 UTC | #206

Merry Christmas, y'all!

I know it's short notice, but my Christmas wish list for 2027 includes a soft fork that lets me triple-bag my cold storage. While a perfect implementation with maximum flexibility would be ideal, getting nothing is objectively worse than getting something that meets the needs of 90%+ of users and use cases.

Guys, please be kind to my boy Greg up there. He's pretty busy right now finishing up the last few toys, packing his sleigh, and double-checking his list. Judging the last time I saw his beard, I think he's taken on a second job.

Love you all.

-------------------------

oryhp | 2026-12-24 17:58:40 UTC | #207

It's obviously true that both Waystone and BIP-110 groups worry about system level consequences from a specific mass usage pattern. But the way you distinguish the groups is not by *what* they worry about, but by *how* they want to address it. Worrying about how others usage affects you can't be what makes a proposal unacceptable by itself, the worry could even be justified. What (I think) matters is what kind of rule the group wants to push forward. Technically every soft fork narrows what's valid, but some do it in a way that gives users new options and others take existing options away. Waystone adds several options in a new output type and leaves k1-only option out *of that new type*, whereas BIP-110 wants to ban an existing usage pattern. The former doesn't take away any of today's usage patterns. I also believe there's a big difference between the signature type and the event type. The BIP-110 wanted to ban certain *events* from the system, Waystone is not about what you can do with your money, it's how you can authorize what you want to do with it. Yes, authorization can also be a user choice, but I do think these two types are quite different in nature.

-------------------------

Danblitz | 2026-12-24 18:11:10 UTC | #208

[quote="shinobi, post:179, topic:3789"]
Yes, Bitcoin specifically, and this cryptocurrency ecosystem in general, have suffered billion dollar hack sand compromises one after the other for the entire I have been in this space. 120,000 bitcoin were stolen over a decade ago in the Bitfinex hack. Bitcoin survived.

Large scale and massive hacks of bitcoin *are literally a normal operating occurrence and have been throughout its entire existence.* That does not concern me at all. We have had massive hacks, entropy and supply chain issues, all of it happen before. And it will happen again too.

[/quote]

[quote="shinobi, post:184, topic:3789"]
And guess what, people questioned the viability of Bitcoin self custody entirely in the wake of the Coldcard entropy bug and the Ledger supply chain issues.

Bitcoin is still here.

[/quote]



You are ridiculous, don't conflate hacks of exchanges with hacks on btc itself, one of the "selling points" on btc is that the protocol was never hacked, is always a third party. 

Bitcoin is here barely, btc adoption stalled, confidence in it is down, in many circles is a joke and seen an insecure. How stupid and complacent can you be to now see this? Btc is not doing well at all, held back by stupid naysayers.

-------------------------

shinobi | 2026-12-24 18:07:58 UTC | #209

[quote="Specter1, post:205, topic:3789"]
Feelz based?

Are you seriously suggesting that Coldcard’s reputation hasn’t suffered following the RNG incident? How many people blamed the Bitcoin protocol for what happened?

[/quote]

No, your argument that "users would blame wallet devs for this, but blame Bitcoin itself for that" is completely feelz based.

-------------------------

xstoicunicornx | 2026-12-24 19:33:42 UTC | #210

[quote="Specter1, post:196, topic:3789"]
That assumes the millions of users who might opt for standalone secp256k1 understand the importance of avoiding address reuse, keeping their xpubs private and taking all the other necessary precautions, or that their wallets reliably handle all of this for them.

[/quote]

Any user that opts for standalone secp256k1 under hashstone would have never migrated under waystone. Its not logical to say that hashstone will cause more standalone secp256k1 usage than waystone.

[quote="Specter1, post:196, topic:3789"]
We might have as little as a year to get this right. And with all the goodwill in the world, you can’t police every wallet developer and hardware manufacturer indefinitely.

[/quote]

I understand this is a dire scenario but attempting to police at the consensus level is still strictly a worse option. It extremely trivial to audit whether a wallet actually implemented alternate spending paths using AI today and its disingenuous to act like this is the huge slog that it used to be even 1 year ago. Literally any normal person can trivially audit the wallet software they are using, you don't even need any special skills or knowledge.

[quote="Specter1, post:196, topic:3789"]
What I struggle to understand is why we would go out of our way to include standalone secp256k1 in a new output type, only to then spend years policing how wallets offer it to their users?

[/quote]

1. In case secp256k1 doesn't break for some number of years still (or never breaks)
2. In case costs large sum of money to break each individual secp256k1 key, making it viable to secure small value funds
3. Hasten migration, so that those who have migrated aren't required to use larger sigs (if they feel comfortable with that) opening up blockspace
4. In case secp256k1 is secretly the strong curve

[quote="Specter1, post:196, topic:3789"]
If we’re confident enough in wallet developers to leave these decisions to them, why would you need to make it your personal mission to drive some of them out of business?

[/quote]

Because 99% of wallet devs will act in good faith, and the 1% should be destroyed. Do you think 99% does not constitute confidence?

[quote="Specter1, post:196, topic:3789"]
And if we’re not, doesn’t that lend some credibility to the very concerns Waystone is trying to address?

[/quote]

I think waystone's concerns are very credible. I haven't seen anyone in this thread argue otherwise. That doesn't mean that consensus is the proper place to "police" that concern.

-------------------------

xstoicunicornx | 2026-12-24 19:48:51 UTC | #211

[quote="sipa, post:170, topic:3789"]
There is no equivalence between proposing a new output type that people can use, and proposing to censor previously valid transactions.

[/quote]

I actually generally agree that this is a bad comparison, but there is clearly a motivational equivalence of being the arbiter of what constitutes an undesirable output.

[quote="MattCorallo, post:171, topic:3789"]
I’d go further and say this is a really lazy attempt at manipulation through natural human tribalism. Obviously it’s not even remotely comparable, and I’m really disappointed to see this kind of thing on delving let alone from someone who I would have expected to want to maintain a reputation for good discourse.

[/quote]

Yeah I do agree it feels like bait (which we all are falling for), but to say it's not remotely comparable highlights a bit of lack of self awareness. Both BIP-110 and waystone are trying to proscribe at the consensus level how to prevent users from making undesirable outputs.

-------------------------

Danblitz | 2026-12-24 20:12:25 UTC | #212

[quote="xstoicunicornx, post:210, topic:3789"]
1. In case secp256k1 doesn’t break for some number of years still (or never breaks)
2. In case costs large sum of money to break each individual secp256k1 key, making it viable to secure small value funds
3. Hasten migration, so that those who have migrated aren’t required to use larger sigs (if they feel comfortable with that) opening up blockspace
4. In case secp256k1 is secretly the strong curve

[/quote]

1. That's a weak case, is already broken, the question is how much it can hold, by some account 6 months to one year, and when it break it will be a systemic blow that it might just kill btc.

2. Could be that it costs nothing with a precomputation table.

3. This is the sole benefit, all this stalling and talk to accommodate a small, complacent minority?

4. You can use it in waystone in a hybrid then.

   Don't you see how little is to gain and you have to stretch the assumptions, that it may hold for years, that it will be costly, just to make a poor argument of a small benefit of faster migration? Which you don't even know for sure, those users might migrate anyway.

   Hashstone makes so little sense, that I think there's so nefarious thing going on behind the scenes.

-------------------------

xstoicunicornx | 2026-12-24 20:18:14 UTC | #213

[quote="Danblitz, post:212, topic:3789"]
1. That’s a weak case, is already broken, and when it break it will be a system blow that it might just kill btc.

[/quote]

Outright misrepresentation, no one knows with certainty it is already broken

[quote="Danblitz, post:212, topic:3789"]
2. Speculation, could be that it costs nothing with a precomputation table.

[/quote]

Agree, but this is equally speculative.

[quote="Danblitz, post:212, topic:3789"]
3. This is the sole benefit, all this stalling and talk to accommodate a small, complacent minority?

[/quote]

Huh? Being bottlenecked by limited blockspace that is rate limiting migration is complacent?

[quote="Danblitz, post:212, topic:3789"]
4. You can use it in waystone in a hybrid then.

[/quote]

Or I could use it standalone, which seems like the better option.

[quote="Danblitz, post:212, topic:3789"]
4. Don’t you see how little is to gain and you have to stretch the assumptions, that it may hold for years, that it will be costly, just to make a poor argument of a small benefit of faster migration?

[/quote]

Sure, having secp256k1 is not a dealbreaker for me. I am just providing the reasons for why I would like to have it as an option. There are a lot of assumptions being made on waystone side as well, most of the rationales for both proposals rest on assumptions. What I have not seen yet is a credible argument that including secp256k1 makes for a significantly more insecure pq future.

[quote="Danblitz, post:212, topic:3789"]
4. Which you don’t even know for sure, those users might migrate anyway.

[/quote]

Well even less likely to migrate under waystone, no?

[quote="Danblitz, post:212, topic:3789"]
4. Hashstone makes so little sense, that I think there’s so nefarious thing going on behind the scenes.

[/quote]

Unless you want me to accuse you of "whoever smelt it dealt it" I would advise you to refrain from accusing others of being bad actors. I have no doubt that everyone in this thread is acting in good faith, we all just want what is best for bitcoin. If we want to have a good discussion it is vital that we keep this in mind.

-------------------------

Danblitz | 2026-12-24 20:43:00 UTC | #214

[quote="xstoicunicornx, post:213, topic:3789"]
Outright misrepresentation, no one knows with certainty it is already broken

[/quote]

NSA knows, antropic knows, big tech knows, and they are racing to replace, to finish their migration roadmap in 2027. There's is smoke without fire, right?

[quote="xstoicunicornx, post:213, topic:3789"]
Agree, but this is equally speculative.

[/quote]

Yeah, we are in speculation land, and the rule of thumb, with so much at stake, assume the worst, not the best how hashstone people do.

[quote="xstoicunicornx, post:213, topic:3789"]
Huh? Being bottlenecked by limited blockspace that is rate limiting migration is complacent?

[/quote]

Blocks are empty these days, would be nice to have full blocks for a time, will be some breathing room for the miners who are loosing money, fees are so low that don't even matter. Again a non-argument, put forward.

[quote="xstoicunicornx, post:213, topic:3789"]
Or I could use it standalone, which seems like the better option.

[/quote]

Why is a better option? Is the risky / unsafe option, is the worst option, what we have been talking about, why are we having this threads, isn't because AI found a weakness in it that promted the NSA and AI labs to give that dire warning?

[quote="xstoicunicornx, post:213, topic:3789"]
Well even less likely to migrate under waystone, no?

[/quote]

Doubt it, if 512, will pass the time scrutiny, and wallets migrate, why wouldn't they, especially if 256 starts getting cracked. That's their issue, don't trust 512. They don't trust it because of feeltz and vibes.

-------------------------

oryhp | 2026-12-24 20:43:06 UTC | #215

[quote="xstoicunicornx, post:211, topic:3789"]
being the arbiter of what constitutes an undesirable output.

[/quote]

[quote="xstoicunicornx, post:211, topic:3789"]
Both BIP-110 and waystone are trying to proscribe at the consensus level how to prevent users from making undesirable outputs.

[/quote]

I think the two become similar when you abstract things away to the point that they lose information about the layer the proposal is trying to touch. BIP-110 wants to control what people use Bitcoin *for* (what events/actions are allowed on the network), Waystone does not try to do that afaict, what it attempts to change is add a new "sign in" scheme package at the authentication/authorization layer (how events/actions are authenticated and authorized on the network). I don't see this as being the same as telling people what they can do inside the system with their coins or what data they can/can't store. When we add a 2FA login to a website to make user authentication (and later authorization) actions more secure, it doesn't change what people can do once they're inside the system, similarly, I don't see Waystone making a big difference in what a user can or cannot do in terms of practical actions on the network. The practical difference is mostly in a slightly higher fee and even that change would often be overshadowed by the fact that there is an unusually low or high activity on the network at the time we want to transact. Maybe I'm wrong, but I think oversimplification is no less wrong.

Anyway, Merry Christmas everyone:)

-------------------------

gmaxwell | 2026-12-25 11:35:52 UTC | #216

[quote="shinobi, post:172, topic:3789"]
it’s a very snarky rhetorical demonstration
[/quote]

But it's not snarky or particularly rhetorical. I answered the BIP110 proponents exactly as I answered waystone (and freezers): Other people's usage is generally not any of your business, and conjecture about hypothetical systematic effects doesn't change that.

I made those arguments then, in public-- and I don't recall any waystone author arguing even in private that I was out on a limb.

[quote="MattCorallo, post:171, topic:3789"]
natural human tribalism
[/quote]

If someone opposed bip110 because of who it came from instead of what it did and how it interacted with and reflected on the principles of Bitcoin then they were making a mistake.  I don't believe people generally rejected it for "tribal" reasons, however.

In this case, I find myself supporting the proposals of people I hardly know and don't particularly care for over the proposal of people I love and respect simply because I believe that it's not the right move, for both principled and practical reasons-- ones that happen to be closely related to why I opposed BIP110.

I withheld my public criticism until I saw that many others shared it ... and even initially offered it as criticism against hashcover when its authors weren't going in a direction I thought was right either, I had expected the waystone authors actually would be proposing something much closer to what I was suggesting...

[quote="sipa, post:170, topic:3789"]
This is low, even for you.
[/quote]

that is surprisingly personal and not conducive to sensible discussion and decision making.  I get that tempers get hot and I would agree that this argument is a challenge and that you've got a lot going on, but I offer it in total sincerity and I consider it a grave weakness of your position but the underlying principle is why I disagree in the first place.

[quote="sipa, post:170, topic:3789"]
and proposing to censor previously valid transactions
[/quote]

So would you have found BIP-110 acceptable if it introduced a new output type that users had to use to be safe against total ECC breaks and break-hype leveraging freezers, but to use it they had to accept a big blocksize reduction (either by packing a reduction along with it, or jacking up the weight of the new transactions so they effectively reduce the block size when used) and other constraints on "embedded data" (e.g. no op-return, no script, etc.) to get it?

I think packing what is effectively a must-use fix (to avoid losing funds in forks  if nothing else!) with it significantly undermines the position that it's optional or only something new.  If your proposal had a choice of user visible output types to avoid tying the restriction to the protection, then I wouldn't have this complaint.

[quote="Specter1, post:173, topic:3789"]
millions of people relying on a potentially compromised cryptographic elliptic curve, many of whom don’t even know what a public key is. Even if we agree that both can have negative externalities at scale, are we seriously suggesting that the potential consequences for Bitcoin are remotely comparable?
[/quote]

If these millions of people are so disconnected that they can't get security advice how are they going to use the new output type at all and why would they? I think you're threading a very fine needle in that they are aware enough about security to use the output type and not use a 'wallet' that steals their funds but you must induce them to use a configuration that you consider "secure enough" by excluding options from the consensus rules that some people want.  

We've had hacks for a million-scale bitcoin before, when people had advice and options that would have prevented it the public reliably doesn't blame Bitcoin for this (except for stopped clocked cynics and critics that blame bitcoin no matter what! :) ) -- if they did Bitcoin wouldn't matter today!

The argument line you've advanced favors the 110 advocates, I think-- their argument was that even if very few people selfishly use data embedding it wreaks the system for everyone by driving up fees, archive node disk storage/bandwidth, and could result it it becoming *illegal* for many to run a node.  The position here requires millions of people to do something against their own interest in ignorance, and for an arguably more speculative systemic effect: fees being driven sky high is a concrete cost at least, and tripping up strict liability data possession issues is also a pretty concrete cost if a somewhat fanciful concern, compared to harming bitcoins 'reputation' because people chose to store their funds in a way that was identified as less secure.

Is the dollar in ill-repute because I left $500 in my wallet and it was apparently abducted by aliens at Devil's Tower National Monument? (...at least I couldn't find it!) People lose dollars all the time in a myriad ways. They had the option to store their funds in a less secure way, and chose to do so because they prefer whatever advantage the choice provided and sometimes they suffer the consequence.

-------------------------

Danblitz | 2026-12-24 21:48:44 UTC | #217

[quote="gmaxwell, post:216, topic:3789"]
If these millions of people are so disconnected that they can’t get security advice how are they going to use the new output type at all and why would they?

[/quote]

I didn't knew either what a public key is, but I knew about segwit, and taproot, I can easily change the address type in my wallet, I have no idea what both of them do, I just know segwit is better than taproot, no idea why though, and don't care to find out.

They will know the Merkle one is the secure/quantum one, because the devs are not fucking insane to put forward an insecure option, except that their are, some of them at least. In some countries for stuff like this, you go to jail for gross negligence.

[quote="gmaxwell, post:216, topic:3789"]
We’ve had hacks for a million-scale bitcoin before, when people had advice and options that would have prevented it the public reliably doesn’t blame Bitcoin for this

[/quote]

In this case it will be BTC protocol's fault, which never happened before. A slippery slope, today is an insecure primite as in lib256, tomorrow is a backdoor, that's how people will see it.

-------------------------

Specter1 | 2026-12-24 21:58:25 UTC | #218

[quote="gmaxwell, post:216, topic:3789"]
If these millions of people are so disconnected that they can’t get security advice how are they going to use the new output type at all and why would they?

[/quote]

How many Bitcoin users do you think understand the technical differences between P2PKH, P2WPKH and P2TR?

Wallets will update, the Bitcoin community will be talking about the migration and, over the course of months or years, word will eventually reach people who don't follow any of the discussions we're having here.

Being aware that Bitcoin is undergoing a security upgrade and understanding what a public key is, how it can be exposed and what precautions you need to take to keep it private and consistently maintaining those precautions over the years are two very different things.

I think we sometimes forget how unrepresentative those of us participating in these discussions are of the average Bitcoin user.

> The position here requires millions of people to do something against their own interest in ignorance, and for an arguably more speculative systemic effect

That's precisely what I'm concerned about.

Imagine downloading a reputable wallet, selecting the new address type you've been told to migrate to and being offered a lower-fee option. We've already seen Nunchuk highlight the fee savings associated with standalone secp256k1 in their mockup.

If SHRINCS usage puts additional pressure on blockspace, fees could rise disproportionately during periods of congestion, making that option even more attractive.

How many users will reasonably assume that if both the Bitcoin protocol and their wallet explicitly support that option as part of a security upgrade, it's sufficiently safe for them to use?

You may well be right that very few people would end up making that choice and that the risk would never become systemic. But given what’s at stake, why introduce an additional risk whose scale we have no reliable way of predicting, particularly when we could revisit the inclusion of standalone secp256k1 once we have more information?

> Is the dollar in ill-repute because I left $500 in my wallet and it was apparently abducted by aliens at Devil’s Tower National Monument?

The dollar doesn't depend on the security of your physical wallet for its monetary properties. Bitcoin, however, fundamentally relies on cryptography to establish and enforce ownership.

If millions of BTC were stolen because one of the most widely used cryptographic primitives in Bitcoin had failed, do you really think the public would draw the same distinction between Bitcoin and the means used to secure it?

I think you're underestimating how much of Bitcoin's value ultimately rests on people's confidence in its ability to secure their property.

-------------------------

Danblitz | 2026-12-24 22:06:09 UTC | #219

Good comment, why is so hard to put some sense in the head of hashstone crowd, is like their are deaf to reason, makes me think there is some kind of conspiracy going on. The logic is to sound for them to not see it, and all their arguments tries to do a pathetic ballet of ignoring basics like security.

Fine you don't trust 512, use it in a hybrid with 256 where both have to be broken, makes no damn sense, fees are low, blocks are empty, there's is really no  argument. That's what I will use.

-------------------------

Franky | 2026-12-25 00:47:57 UTC | #220

[quote="Specter1, post:218, topic:3789"]
If millions of BTC were stolen because one of the most widely used cryptographic primitives in Bitcoin had failed, do you really think the public would draw the same distinction between Bitcoin and the means used to secure it?

I think you’re underestimating how much of Bitcoin’s value ultimately rests on people’s confidence in its ability to secure their property.

[/quote]

It's been known since Satoshi days that the cryptographic primitive signatures in Bitcoin are based on could one day break: https://bitcointalk.org/index.php?topic=202.msg2133#msg2133 , and the proposed defense was for users to opt-in to an upgrade.

There will be users who don't opt-in for whatever reason (e.g. the coins are lost). It is inevitable that some bitcoin will remain in old transaction types and be stolen. Some segments of the public (not including myself) may blame bitcoin for this, but it's also not what we are discussing here.

Instead, what we're arguing about is that bitcoin's reputation will be hurt because some users or parts of the ecosystem may upgrade *incorrectly*. For example, the possibility for a standalone secp256k1 leaf could exist, but it could be marked deprecated in the Waystone spec (see @adam3us post on acceptable vs deprecated vs legacy vs diallowed here: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/186 for more information on what I mean by deprecated). The deprecation in this case is social and documentary, not consensus-enforced.

I do not believe it would be reasonable blame *bitcoin* because some users or parts of the ecosystem chose to continue to use a deprecated path for their own reasons. (It is common accross cryptosystems generally that paths that are deprecated in the spec continue to be used.)

-------------------------

xstoicunicornx | 2026-12-24 22:34:43 UTC | #221

[quote="Danblitz, post:214, topic:3789"]
NSA knows, antropic knows, big tech knows, and they are racing to replace, to finish their migration roadmap in 2027. There’s is smoke without fire, right?

[/quote]

They could be racing to replace simply because there is a sizable but not complete break, and we don't know when it could break completely. That is the conservative action for them to take is retire as soon as possible.

[quote="Danblitz, post:214, topic:3789"]
assume the worst, not the best how hashstone people do

[/quote]

"in case" is not assuming, which is the exact phrase I used. Hashstone is not any less equipped to handle the worst than waystone, it just leaves avenue open for the best as well.

[quote="Danblitz, post:214, topic:3789"]
Blocks are empty these days, would be nice to have full blocks for a time, will be some breathing room for the miners who are loosing money, fees are so low that don’t even matter. Again a non-argument, put forward.

[/quote]

Are you really envisioning empty blocks once a pq softfork is out? Do you really believe that today's currernt mempool environment will accurately reflect a pq migration?

[quote="Danblitz, post:214, topic:3789"]
Why is a better option? Is the risky / unsafe option, is the worst option, what we have been talking about, why are we having this threads, isn’t because AI found a weakness in it that promted the NSA and AI labs to give that dire warning?

[/quote]

Because it takes less block space. Anthropic literally cried wolf the few weeks before NSA advisory about a separate crypto break to pump their stock price. NSA doesn't have a clean track record either. I agree they should be taken seriously and at their word, and hashstone accomplishes that just as well as waystone.

[quote="Danblitz, post:214, topic:3789"]
Doubt it, if 512, will pass the time scrutiny, and wallets migrate, why wouldn’t they, especially if 256 starts getting cracked. That’s their issue, don’t trust 512. They don’t trust it because of feeltz and vibes.

[/quote]

You misunderstood my point, which was that blockspace will be more scarce under waystone which will throttle migration. I'm not saying this is important enough to argue for hashstone, just objectively that blockspace will be more scarce with waystone.

-------------------------

xstoicunicornx | 2026-12-24 22:42:23 UTC | #222

Again, I agree that at the technical level it is a poor comparison. The entire situation is different.

But at the technical level "life is like a box of chocolates" is also a poor comparison and yet it still conveys the spirit of life having variety and surprises.

Merry Christmas to you as well :)

-------------------------

Danblitz | 2026-12-24 22:50:02 UTC | #223

[quote="xstoicunicornx, post:221, topic:3789"]
Are you really envisioning empty blocks once a pq softfork is out? Do you really believe that today’s currernt mempool environment will accurately reflect a pq migration?

[/quote]

That will be a nice problem to have, empty blocks are a simptom of low interest and demand, even if there will be higher blocks will be for a short time. Will blocks rewards going down, we need hight fees for the network security, not huge fees, just maybe a little higher. For full PQ we will need a block raise, so the point is moot. 

No point answering the point, you didn't put forward any argument, just claims, and speculation, I can make those as well, but mine come from a sense of extra caution, while yours from extra optimism. I think I'm just right, because if I'm proven right, the risk are catrostrofal, many people might lose their savings, while if you are proven right, it can be fixed with a soft fork to add standalone lib256.

-------------------------

xstoicunicornx | 2026-12-24 22:51:58 UTC | #224

[quote="Danblitz, post:223, topic:3789"]
That will be a nice problem to have, empty blocks are a simptom of low interest and demand, even if there will be higher blocks will be for a short time.

[/quote]

Agree that would be a nice problem. I don't think it will be for short time either as we are permanently lowering the throughput of the blockchain (at least until potential block size increase).

[quote="Danblitz, post:223, topic:3789"]
I think I’m just right, because if I’m proven right, the risk are catrostrofal, many people might lose their savings

[/quote]

What specifically is the catastrophic risk that hashstone poses over waystone?

-------------------------

Danblitz | 2026-12-24 22:52:56 UTC | #225

[quote="xstoicunicornx, post:224, topic:3789"]
What specifically is the catastrophic risk that hashstone poses over waystone?

[/quote]

That many will use, 256 thinking is secure with the new "quantum", address type, someone breaks lib 256, and there is some precomputation table that makes the attack cheap, and many many coins are stolen, faith in bitcoin is lost.

-------------------------

xstoicunicornx | 2026-12-24 23:02:46 UTC | #226

[quote="Danblitz, post:225, topic:3789"]
That many will use, 256 thinking is secure with the new “quantum”, address type, someone breaks lib 256, and there is some precomputation table that makes the attack cheap, and many many coins are stolen, faith in bitcoin is lost.

[/quote]

The only people who would use hashstone with exclusively secp256k1 spend paths would never have migrated under waystone anyway, because they clearly aren't concerned about secp256k1 break. If anything, hashstone gives these reckless users at least one more way to hide behind a hash which increases the security of the bitcoin system.

A precomputation table that makes the attack cheap does not change the number of outputs locked exclusively by secp256k1.

-------------------------

Franky | 2026-12-24 23:55:20 UTC | #227

[quote="darioAnongba, post:176, topic:3789, full:true"]
Even though I agree with you here in the general sense. I agree with @sipa and @MattCorallo that the BIP110 comparison is not fair. Ordinals people were issuing valid transactions within the bounds of the current consensus rules, whereas here the discussion is about defining new rules that will bound user actions for the foreseeable future.

[/quote]

Unlike the Cat proposal ( https://github.com/ostromcode/The-Cat ) which intended to freeze previously valid UTXOs, I believe the BIP110 proponents would argue that BIP 110 was also about "defining new rules that will bound user actions for the foreseeable future."

BIP110 stated:

> **UTXO Grandfathering**
>
> **Inputs spending UTXOs that were created before the activation height are exempt from all of the new rules. ⁠**This grandfathering ensures that no existing coins can be frozen or rendered unspendable by this softfork: any UTXO confirmed before activation can always be spent exactly as it could before, throughout the entire deployment. The new rules apply only to UTXOs created at or after the activation height. Once the softfork expires, UTXOs of all heights are once again unrestricted.

The BIP110 proponents wanted to temporarily bound user actions, not affect previously valid transactions that were made within the then-current consensus rules.

If we get really in the technical weeds, BIP110 could have affected some fairly obscure edge cases like pre-signed but unbroadcast and/or unconfirmed transactions that spend via a tapleaf with certain complex features (although previously valid Ordinals transactions were NOT affected).

Even so, implementation flaws in BIP-110 aside, both groups put forth proposals aimed at "defining new rules that will bound user actions for the foreseeable future."

[quote="MattCorallo, post:180, topic:3789"]
Greg was *obviously* trying to claim our overall proposal was somehow comparable to a design *which directly freezes coins*. That is absurd and you know it as well as everyone reading does.

[/quote]

This is not at all obvious.

Most knowledgeable people reading would not think Greg was comparing Waystone to a proposal that directly freezes coins. He did not compare Waystone to The Cat. Aside from relatively obscure edge cases described above that were apparently collateral damage, not the direct target (which was Ordinals/data abuse), BIP110 was not obviously a design that directly feezed coins.

Therefore, this only sounds absurd when the BIP110's design is mischaracterized as "*banning existing transactions and freezing coins"*, like The Cat's design did.

As a note, I never supported BIP-110.

-------------------------

Danblitz | 2026-12-25 00:00:58 UTC | #228

[quote="xstoicunicornx, post:226, topic:3789"]
The only people who would use hashstone with exclusively secp256k1 spend paths would never have migrated under waystone anyway,

[/quote]

That's bullshit, most people won't even knew what standalone secp256k1 is, they will pick the cheapest option, assume the devs are not insane an put an insure broken option

-------------------------

gmaxwell | 2026-12-25 00:45:37 UTC | #229

[quote="Danblitz, post:228, topic:3789"]
they will pick the cheapest option, assume the devs are not insane an put an insure broken option
[/quote]

And then also store their life savings in a lightning powered wallet and then use lose it all when they don't meet the liveliness requirements or when there is a another 0-day in the lightning software and it couldn't be protected by being airgapped or offline because of the liveliness requirements?

I am *not* crapping on lightning, -- but it exchanges the more strongly 'cryptographic' security of an ordinary wallet for something which depends on economic and vigilance based security and is more exposed to reorgs, information leaks, software complexity, mandatory hot-wallet risk, and more fringe concerns like getting 'dirty coins' or criminally charged for being a MTB or launderer, etc.  In exchange it lowers fees considerably.  I think it's a good trade-off, but one people sometimes take foolishly.

Would you proposed that waystone also block cltv/csv/timelocks because their use 'exposes' third parties to other people losing their funds including in spectacular system attacks on it? I hope not!

There are many arguably risky things people do in Bitcoin for various reasons...  hot wallets generally, lightning, mobile wallets, brain wallets, physical tokens with no backup (except perhaps a thieving mfgr!), picking products based on which developer is most contrarian and throws the most insults,  ... etc.   It's just inherent.

In terms of the 'spooky action' being more credible for this than something like bip110's threats,  both also were thwarted by the mootness of their proposals. Blocking one way of embedding data won't prevent another, similarly, not having k1 here doesn't prevent people from massive losses for k1 elsewhere (and may even increase it in total terms), doesn't prevent losses through an uncountable number of different wallet pitfalls.  But what *does* reduce  those things and their impact is clear public communication, review, advice, etc.

And if I was forced to make a sizable bet if we'd first see a major state trying to shut down nodes on some illicit data arguments or a k1 attack so cheap and profound that out of nowhere all the coins with k1 leafs go poof too ... I'd bet on the former!  But in both cases those are just battles that have to be fought as they happen *regardless* of what the new consensus rules are, because the new consensus rules could not credibly be enough of a marginal benefit over the alternative--  particularly in the case of the concern here because this concern is not "a few people will do something bad" it's "so many people will do something that hurts them that it turns into a problem for everyone else". Advocacy and education only need to prevent that outcome, not use entirely (good because some use is obviously reasonable!)

I think that's a very cynical take that people can't handle it and under that view I dunno why someone would think bitcoin was a good idea at all!  Bitcoin provides a multitude of freedoms but those come with a cost of screwing things up.

If a k1 leaf is available I'm absolutely going to use it on my low value txouts.  I use core and don't share my scriptpubkeys with anyone. ... but even if I didn't conceal them and if the lower value outputs were lost in some surprise attack, it would be a reasonable risk to take vs tx fees.  This is much the same as people might choose to use a lightning wallet for lower values. Joe blow can understand cash in his pocket is less secure than cash locked in a safe. This can be effectively communicated and we already have to due to lightning, webwallets, etc.

-------------------------

arik | 2026-12-25 00:50:27 UTC | #230

Is this scenario significantly different from people declaring bitcoin broken over a lot of people using secp sigs from existing p2sh or p2tr outputs?

-------------------------

Franky | 2026-12-25 07:42:32 UTC | #231

[quote="Danblitz, post:228, topic:3789"]
That’s bullshit, most people won’t even knew what standalone secp256k1 is, they will pick the cheapest option, assume the devs are not insane an put an insure broken option

[/quote]

Bitcoin users have often been willing to pay extra for security(, even when the spending extra turned out to be misguided.) 

For example, many Bitcoin users were willing to pay for hardware wallets instead of utilizing free options. The users paid for the promise of security. Of course, in the case of Coldcard and tampered-with Ledger devices, this was a false promise.

Even for crypto users not trying to hodl their life savings in cold storage, Kraken found "79% of crypto exchange users would rather pay slightly higher fees on a platform they trust than save money on one they don't, challenging the assumption that users always chase the lowest fees." (source: https://www.kraken.com/learn/how-to-choose-a-crypto-exchange-survey ).

In a simple scheme where the cheaper cryptographic options are less secure and the more expensive cryptographic options are more secure, I believe almost all users could understand this concept:

**"Your transaction fee is a security fee. Bigger curve, bigger signature, bigger fee. You're paying for the math in every transaction."**

Bitcoin users are people chose to be their own bank. These users are people who WANT to take responsibility for their own security. I think we can give that level of faith to understand a concept this basic. 

What *would be* insane is if developers added more expensive options, assured the users those were the most secure, and it turned out the 'secure' options had Coldcard-level vulnerabilities baked in. Fortunately, that's not what we're discussing.

Of course, keep in mind, a wallet can always just continue to offer P2TR as the "cheapest" option even if it also offers P2MR addresses, and disallowing users to use a standalone secp256k1 branch in combination with other branches in P2MR will not prevent the scneario. Therefore, even if we disallow standalone secp256k1 in P2MR address, a wallet dev could still put an insecure option and label it "Lowest Fees (Recommended)."

-------------------------

adam3us | 2026-12-25 08:53:23 UTC | #232

[quote="Specter1, post:200, topic:3789"]
do we realistically have enough time to get wallets across the entire ecosystem to adopt these practices within what could be a very short window

[/quote]

even with the best intent, it's not really possible to cover generic use cases and robustly avoid address reuse.

consider: 

1. you send Alice one-use address B
2. Alice sends you 1btc to address B, you spend it.
3. Alice sends another 1btc to address B. now you're exposed.

Or variant:

1. you send Alice address B
2. Alice sends you 1btc to address B, you spend it.
3. you spend it, but misjudge fees and it stalls.
4. you spend it again with higher fees. now you're exposed.

-------------------------

Franky | 2026-12-25 09:49:29 UTC | #233

[quote="adam3us, post:232, topic:3789"]
Or variant:

1. you send Alice address B
2. Alice sends you 1btc to address B, you spend it.
3. you spend it, but misjudge fees and it stalls.
4. you spend it again with higher fees. now you’re exposed.

[/quote]

I think this doesn't reflect the relevant point of exposure.

You aren't any more exposed in step 4 when you spend again than when you revealed public key in step 2. Starting with step 2, there's a race condition between you and an attacker until your tx is in a block and deep enough it won't be reorged out.

Step 3 (misjudging the fees) prolongs the race.

Step 4 spending it again with higher fees would help your race condition by getting you into a block faster, and it doesn't make you any more exposed than you already were in step 2. In fact, it improves the situation.

Public key reveal is technically a point of exposure in your first scenario as well. Receiving again to the address is a separate, second exposure due to "address reuse" (receiving again to the address after a successful spend) which does not occur in the variant.

-------------------------

conicalflask | 2026-12-25 11:12:53 UTC | #234

[quote="adam3us, post:232, topic:3789"]
1. you send Alice one-use address B
2. Alice sends you 1btc to address B, you spend it.
3. Alice sends another 1btc to address B. now you’re exposed.

[/quote]

For all Alice knows, she's just burned that second 1 BTC. This case is not the recipient's problem, it's the sender's. They have no way of proving the recipient still has (sole) control over that address, and as such are giving away free Bitcoin in the hopes the recipient will be honest (and that they honestly haven't discarded the keys, and the keys haven't been stolen since the last spend).

-------------------------

hugomofn | 2026-12-25 14:50:05 UTC | #235

[quote="Specter1, post:218, topic:3789"]
Imagine downloading a reputable wallet, selecting the new address type you’ve been told to migrate to and being offered a lower-fee option. We’ve already seen Nunchuk highlight the fee savings associated with standalone secp256k1 in their mockup.

[/quote]

[quote="gmaxwell, post:229, topic:3789"]
And then also store their life savings in a lightning powered wallet and then use lose it all when they don’t meet the liveliness requirements or when there is a another 0-day in the lightning software and it couldn’t be protected by being airgapped or offline because of the liveliness requirements?

I am *not* crapping on lightning, – but it exchanges the more strongly ‘cryptographic’ security of an ordinary wallet for something which depends on economic and vigilance based security and is more exposed to reorgs, information leaks, software complexity, mandatory hot-wallet risk, and more fringe concerns like getting ‘dirty coins’ or criminally charged for being a MTB or launderer, etc. In exchange it lowers fees considerably. I think it’s a good trade-off, but one people sometimes take foolishly.

Would you proposed that waystone also block cltv/csv/timelocks because their use ‘exposes’ third parties to other people losing their funds including in spectacular system attacks on it? I hope not!

[/quote]

Thank you @gmaxwell for brilliantly debunking the idea that highlighting lower fees is misleading when talking about less secure, yet widely useful, Bitcoin usage patterns, or that people don't understand the trade-off between fees and security. People make that choice every day when choosing between fiat rails (most efficient, highest chance of censorship), Lightning or Ark wallets, and on-chain Bitcoin.

In fact, **paying higher fees for stronger security guarantees (whether L1 over L2, multisig over single-sig, or larger hybrid scripts) should be the baseline understanding of anyone who willingly participates in Bitcoin, especially as we transition into the fee era**. It's built into the very foundation of the system.

Second, as I mentioned elsewhere, the initial Nunchuk mockup was just that: an early mockup. We already posted a second iteration that names the potential P2MR wallet choices (assuming Hashstone is adopted) **Single, Double, and Triple Protection**, and made the (secp256k1 + P-521) hybrid the RECOMMENDED choice. That has the double advantage of being both simple for the average user to understand AND technically accurate (a concrete example of the public review and iteration @gmaxwell just pointed to). This is not to say that framing "standalone secp256k1 with a SHRINCS fallback" around lower fees is the wrong framing either, as no one bats an eye when Lightning or Ark wallets advertise themselves as low-fee, instant payment wallets.

(For the record, this is also the second time @Specter1 has cited our early mockup out of context to make his point, omitting the original full post and the updated version we already shared.)

-------------------------

mda | 2026-12-25 11:57:26 UTC | #236

If there is consensus then sending TO secp256k1 could be blocked in protocol. However sending FROM secp256k1 should not be restricted whatever the risks.

-------------------------

hugomofn | 2026-12-25 12:01:38 UTC | #237

I have a few questions for the Waystone authors:

1. Have you done any research into **the viability of curves outside NIST-recommended ones**, and what the game theory and incentive alignment behind a non-mainstream curve (like secp256k1) look like?
2. More broadly, **is staying isolated from mainstream cryptographic systems a key property of Bitcoin worth preserving?**
3. If it is, **are there any plans to add additional non-NIST curves as alternatives to secp521r1 (P-521) in the future?**

The reason I ask comes down to the same idea behind Bitcoin's Proof-of-Work: making attack hardware *non-repurposable* strengthens the security of the network. With SHA-256, a 51% attacker has to commit capital and custom hardware solely to Bitcoin, rather than renting or borrowing capacity from existing systems (this was one of the core insights behind Eric Budish's 2018 paper *"The Economic Limits of Bitcoin and the Blockchain"*, which I [discussed at length here](https://hugonguyen.medium.com/a-review-of-budishs-51-attack-theories-what-is-the-fair-price-of-an-old-asic-59a7dcf9ff94)). That property is clearly weaker for digital signatures, since general ECC math and general-purpose compute can transfer across prime-field curves.

Where isolation from mainstream systems still matters is curve-specific precomputation and fixed-function hardware, such as custom ASICs built at scale. Because secp256k1 sits outside mainstream NIST stacks, specialized hardware built to target it cannot be amortized across broader internet or enterprise systems. By contrast, **secp521r1 is a standardized NIST curve, so specialized attack infrastructure built for it could be reused against other systems outside Bitcoin, making the investment more lucrative for a potential attacker on a cost-benefit basis.**

This also has direct implications for the near-term threat timeline. Unless a break is cheap enough to run on existing general-purpose hardware, the need to design, fund, and deploy non-repurposable custom silicon at scale makes practical attacks on secp256k1 within a short 1 to 2 year window (as several Waystone proponents have alluded to) extremely unlikely.

Even if Bitcoin adopts secp521r1, this seems like a strong reason to evaluate non-NIST alternatives and to keep secp256k1 in the mix, rather than moving exclusively onto a standardized NIST curve.

-------------------------

Specter1 | 2026-12-25 14:36:48 UTC | #240

[quote="hugomofn, post:235, topic:3789"]
(For the record, this is also the second time @Specter1 has cited our early mockup out of context to make his point, omitting the original full post and the updated version we already shared.)

[/quote]

![Capture d'écran 2026-12-25 152624|254x500](upload://aXhj1G4Atu7sB536p1bp9ihR3Qp.png)

To be clear, I never said standalone secp256k1 was your recommended option, or that mentioning lower fees was misleading. But unless I'm mistaken, your updated mockup still says "About 25% lower fee" under Single Protection, and that's what I was referring to. Lower fees make an option more attractive, especially when the network is congested.

Knowing that higher fees can get you better security is one thing. Knowing exactly when a SHRINCS fallback can protect your funds is a lot harder. Do you really think the average user picking Single Protection understands why sharing their xpub with a third-party service or reusing an address could undermine that protection?

The "for everyday spends" label is good, and it may keep amounts small if people pay attention to it. But if 2 million people each put $100 in there, the systemic risk comes from the number of users affected and the loss of confidence that follows, much more than from the amount itself. They'll remember that the protocol and the wallets didn't take the risk seriously enough or see it coming. Why would anyone trust them after that?

You could add warnings when someone exports their xpub or reuses an address, but that's kind of my problem with it. Why accept a design that only holds up if wallets have to police their users and constantly warn them about everything they might do wrong? People end up ignoring warnings, and it only takes one mistake to lose the protection.

For me, a secp256k1 branch would only be acceptable if it's buried in the advanced settings and doesn't show up at all when creating a wallet. Someone who goes looking for it probably knows what they're doing. Someone creating their first wallet shouldn't even see it as an option, let alone one with a lower fee next to it.

It's encouraging to see Nunchuk take part in these discussions and respond to feedback. My concern has always been whether the rest of the ecosystem will do the same.

-------------------------

xstoicunicornx | 2026-12-25 15:55:57 UTC | #241

[quote="Danblitz, post:228, topic:3789"]
That’s bullshit, most people won’t even knew what standalone secp256k1 is, they will pick the cheapest option, assume the devs are not insane an put an insure broken option

[/quote]

Sending to a standalone secp256k1 address will cost exactly the same as sending to one that has pq spending paths, no? A user that doesn't know what secp256k1 is will definitely not know how much it will cost to spend from an address they haven't even sent funds to yet.

I acknowledge that it is possible for a wallet to implement an output that is not pq secure and then outright lie and say it is, and this is a short coming of hashstone proposal when compared to waystone. Is there precedent of reputable wallet devs outright lying about the functionality of their wallets?

[quote="Specter1, post:240, topic:3789"]
But unless I’m mistaken, your updated mockup still says “About 25% lower fee” under Single Protection, and that’s what I was referring to. Lower fees make an option more attractive, especially when the network is congested.

[/quote]

Agree we should remove any encouragement for a user who doesn't know what secp256k1 is to use output with single protection secp256k1 option.

[quote="Specter1, post:240, topic:3789"]
For me, a secp256k1 branch would only be acceptable if it’s buried in the advanced settings and doesn’t show up at all when creating a wallet. Someone who goes looking for it probably knows what they’re doing. Someone creating their first wallet shouldn’t even see it as an option, let alone one with a lower fee next to it.

[/quote]

Agree again. It should be a hidden/collapsed third option or something.

Overall mock up looks great Nunchuck!

-------------------------

Danblitz | 2026-12-25 16:04:31 UTC | #242


[quote="xstoicunicornx, post:241, topic:3789"]
Overall mock up looks great Nunchuck!

[/quote]

That doesn't look great at all, you blowing smoke. This is so frustrating, from that I would not even understand, "protection" is protection, I'm protected or not? I wouldn't know, why stop at triple why not 4th, 5th, 10th. Even at 10th I might not be protected because apparently you need layers of protection.

-------------------------

hugomofn | 2026-12-26 23:14:26 UTC | #243

[quote="Specter1, post:240, topic:3789"]
Lower fees make an option more attractive, especially when the network is congested.

Knowing that higher fees can get you better security is one thing. Knowing exactly when a SHRINCS fallback can protect your funds is a lot harder. Do you really think the average user picking Single Protection understands why sharing their xpub with a third-party service or reusing an address could undermine that protection?

[/quote]

The problem with this line of thinking is that it starts by imagining user behavior that rarely exists in practice. This is a common blind spot when reasoning about users in the abstract rather than dealing with them every day.

First, **the vast, vast majority of users go with wallet defaults.** Why do you think very few Bitcoiners use P2PK or P2TR addresses today? Because most modern Bitcoin wallets do not pick P2PK or P2TR as the default address type.

Second, think about how someone with meaningful savings in Bitcoin (say, $100k to $1M and above) actually behaves. Do they say, "Oh, this non-recommended wallet option looks attractive because I'll pay $0.30 instead of $0.40 per transaction, let's go with that"? Or do they start with the recommended defaults as a baseline and look for an extra margin of safety: cold storage, multisig, and inheritance planning to make sure their hard-earned savings reach their children? **If your answer is that large holders like to pinch pennies, you don't understand real-world user psychology.**

Third, **users who prioritize minimizing fees above all else tend to be small holders (or L2 users) whose UTXOs are a few hundred to a few thousand dollars.** If cracking a pubkey carries a non-trivial compute cost, an attacker with state-sponsored hardware is not going to bother going after small-value UTXOs.

Fourth, why assume a fee label is all the user sees when selecting a non-recommended option? Wallets regularly surface contextual warnings explaining trade-offs. For example, in Nunchuk, if a user switches their wallet type from the default Native SegWit to Taproot, we show two warnings upfront: that some exchanges and services may not support Taproot withdrawals, and that not all hardware signing devices support Taproot, so they should verify compatibility first. **There is no reason to assume Nunchuk, or other wallets, wouldn't give users clear context before letting them choose a non-recommended wallet choice.**

And yes, we ARE giving users strong warnings when they reuse addresses. As I've said elsewhere, the ecosystem as a whole contributed to poor address-reuse habits because for 17 years the standard explanation was always "it's bad for privacy." Plenty of users, exchanges included, simply don't care enough about privacy to change behavior. That was the wrong mental model. And it CAN be fixed, as evident by the 1.6 million BTC that moved in December alone once people realized address reuse is a security flaw, not just a privacy one.

[quote="Specter1, post:240, topic:3789"]
But if 2 million people each put $100 in there, the systemic risk comes from the number of users affected and the loss of confidence that follows, much more than from the amount itself.

[/quote]

Completely ungrounded in reality.

[quote="Specter1, post:240, topic:3789"]
Why accept a design that only holds up if wallets have to police their users and constantly warn them about everything they might do wrong? People end up ignoring warnings, and it only takes one mistake to lose the protection.

[/quote]

You should be asking the opposite question: **why should consensus pre-make choices for users without knowing their holding size, circumstances, or risk profile?**

**Why is it a protocol-level crisis if some users make poor choices and lose money when safer options already exist?** Why not let the market discipline bad choices, by users and wallets alike, instead of pre-emptively banning options at the consensus layer?

And **why are we thinking so short-term that the *possibility* of a temporary price drop from poor user choices drives protocol design?** Even if the price drops, **what actually matters is whether bitcoin in circulation can gradually migrate to stronger addresses over the long term once those options exist, regardless of how volatile short-term price is?** The answer is unequivocally yes. Protocol devs should not concern themselves with short-term market price or coins changing hands. Protocol devs should give users options in the face of uncertainty, as things stand today. No more, no less.

[quote="Specter1, post:240, topic:3789"]
For me, a secp256k1 branch would only be acceptable if it’s buried in the advanced settings and doesn’t show up at all when creating a wallet.

[/quote]

That might be a reasonable UX pattern, or it might not. Either way, that is a wallet design decision, not a consensus problem. We need to let go of the helicopter mindset and high time-preference thinking.

[quote="Specter1, post:240, topic:3789"]
It’s encouraging to see Nunchuk take part in these discussions and respond to feedback. My concern has always been whether the rest of the ecosystem will do the same.

[/quote]

Thanks. And I hope protocol devs take wallet and user input as direct market feedback, rather than reasoning in the abstract.

-------------------------

harding | 2026-12-25 22:32:03 UTC | #244

[quote="gmaxwell, post:229, topic:3789"]
I think that’s a very cynical take that people can’t handle it and under that view I dunno why someone would think bitcoin was a good idea at all! Bitcoin provides a multitude of freedoms but those come with a cost of screwing things up.

[/quote]

I thought Pieter's argument that we should should limit user choice to
improve public confidence (when those things conflict) is very similar to your old argument\[1\] that we
should prefer public confidence over increased user privacy (when those things
conflict).

\[1\] "For use in Bitcoin, it probably makes sense to have a system that
has computational privacy where (if the crypto is broken) you lose your
privacy, but unconditional soundness where you know for absolute
certainty that the coins cannot be inflated by the system. \[...\] For a system you want people to adopt, you have to answer FUD. Even if you could possibly have unending inflation in the system, hidden away, that would be a pretty good FUD point and I think it would be important for bitcoin to fix it."

https://btctranscripts.com/greg-maxwell/2017-04-28-gmaxwell-confidential-transactions

-------------------------

gmaxwell | 2026-12-25 23:22:18 UTC | #245

I understand what you're seeing but I don't think I agree:

The CT example gives you unbounded undetectable inflation in the face of speculative attacks.

The waystone position is against detectable theft from users who *chose* to have less security in the face of speculative attacks in exchange for lower fees.  I don't see how to draw more then the most limited connections because inflation is a theft from everyone (because total existing coins is an invisible denominator in the amount of everyone's holdings), while coin theft is theft from the person who got robbed. 

Inflation bug in CT:  Your bitcoin is diluted even if you don't care about CT.  I think this is clear in what I wrote "Even if you could possibly have unending inflation in the system" -- it's not a risk compartmentalized to the people who choose that tradeoff.

Weak cryptosystem generally:  Users of the weak thing potentially robbed, other users are fine.

It's compounded when you consider the marginal effect.  CT: Right now you can absolutely add up the total supply 'getutxosetinfo', CT breaks that-- so there is a whole category of concern opened by it.  Waystone: Large amounts of bitcoin are exposed to a total K1 break no matter what is done here, so the loss in functionality comes without the benefit of eliminating a concern only at most somewhat modulating the degree (and the amount of modulation is debatable, e.g. how much you believe keeping the branch hidden is possible, considering the fact that the vast majority of bitcoin doesn't have its scriptpubkey exposed even today).

And while the older outputs didn't have a choice to use weaker crypto and didn't get a differential benefit to do so and couldn't confine their exposure, any users of the new feature would have that option.  The exposure is a limitation in bitcoin in the past but it isn't where it's optional.

And on my personal consistency, I *implemented* CT, I didn't just design it.  I did so not out of some academic exercise but because I wanted and expected it to be used!   And it has been used-- e.g. in blockstream's Liquid by users who chose to adopt that security model!   And it even went wrong (due to errors post my involvement!) and had inflation (a risk that was predictable and predicted!), which caused problems for the subset of people using it ... and did not result in a loss of confidence in Bitcoin.

In that case it's part of a distributed-custodial system, sure, but I don't think that anyone quick to criticize cares about the distinction. The same functionality conceptually could have been implemented in script if it were sufficiently powerful. If the harm when it doesn't go well is limited to the people who chose that tradeoff, then it generally doesn't have a profound or lasting effect on confidence--- and we see it time and time again with endless hacks on wallets, software, systems, etc. If distinctions aren't being made then Bitcoin also gets blemished for faults in other cryptocurrencies anyway, another example that the potential improvement in confidence is small to non-existent.

I also just don't see how this argument doesn't immediately extend to entirely locking down script and only allowing simple payments, eliminating lightning (up-thread someone says no one uses it anyways!), etc. or any other potentially widely used thing that creates a differential exposure to loss.  In recent years I've seen advocacy for that, predicated on 'ethereum is for smart contracts, bitcoin is not ethereum and doesn't have smart contracts' which is just historically confused (bitcoin had script on day 1) as well as really at odds with the ethos I signed up for.

-------------------------

gmaxwell | 2026-12-25 23:53:12 UTC | #246

[quote="hugomofn, post:237, topic:3789"]
1. Have you done any research into **the viability of curves outside NIST-recommended ones**, and what the game theory and incentive alignment behind a non-mainstream curve (like secp256k1) look like?
[/quote]

Obviously not a waystone author, but the obvious addition would be Microsoft's 2014 w-521-mers, because I believe it could be added to a good P521 implementation with a few lines of code and an additional G precomp table and it was chosen with a now-popular rigid approach. w-521-mers appears to have been recently reinvented by a poster here (though I dunno how independent, esp given that AI is a plagiarism machine...)


[quote="hugomofn, post:237, topic:3789"]
By contrast, **secp521r1 is a standardized NIST curve, so specialized attack infrastructure built for it could be reused against other systems outside Bitcoin, making the investment more lucrative for a potential attacker on a cost-benefit basis.**
[/quote]

There is historical precedent for this argument,  integer DH can be attacked by precomputation per group and unlike ecc all the integer DH implementations were group-generic, and most systems even included the group definition in the public key. So when the attacks first happened you could immediately be secure again by choosing your own group for the cost of searching for a 'safe' prime.  In theory any kind of precomputation accelerated attack on ECC would also almost certainly be group specific.

Sadly I think Bitcoin's use will be by far the most valuable target, so instead what you could do is protect *other* attacks from benefiting from an attack financed by attacking Bitcoin by not using the NIST curve. But OTOH the lack of a NIST option has sometimes frustrated adoption e.g. with orgs that had policy mandating they use only approved cryptosystems.  And any alternative (including w-521-mers) would be less well reviewed than P521.  (and I think there is a risk that as-of-yet-non-public attacks may be differentially weaker or stronger with some curves vs others-- and we have the fact that parties that know about the attacks have recommended P521...)

To get the benefit you want in bitcoin I think you'd need to have MANY curves in use (as in thousands or more).  But I think that's less realistic. A public key could encode the 'b' value easily enough, but an implementation must know its order which cannot be computed quickly, and a fast implementation needs a generator precomputation table for each curve, and it would also result in dilution of security review across more curves, etc.  If particular implementations stuck to one curve and not another then it would also be distinguishers that hurt privacy, worse if there are many options. 

If not for the validator cost concerns I'd say it would be a conservative choice to be B-value agile, and privacy could be addressed by choosing randomly per key.   But ... it's hard to not respond with "if you're that worried about ecc best to not depend on it!"  Development resources there might be better spent making stateful shrincs safe to use for more people and hybriding it with just one big curve.

-------------------------

Specter1 | 2026-12-26 00:40:23 UTC | #247

[quote="hugomofn, post:243, topic:3789"]
The problem with this line of thinking is that it starts by imagining user behavior that rarely exists in practice. This is a common blind spot when reasoning about users in the abstract rather than dealing with them every day.

[/quote]

Fair enough, you're certainly in a better position than I am to observe how your users actually behave.

> First, the vast, vast majority of users go with wallet defaults. Why do you think very few Bitcoiners use P2PK or P2TR addresses today? Because most modern Bitcoin wallets do not pick P2PK or P2TR as the default address type.

I agree, and I've actually made that very same argument regarding Taproot adoption elsewhere in this discussion.

But there's a difference between a wallet defaulting to Native SegWit without asking the user to choose an address type and presenting three different security configurations during wallet creation, one of which is recommended and another explicitly advertised as being 25% cheaper.

> If your answer is that large holders like to pinch pennies, you don’t understand real-world user psychology.

I don't think someone holding $1M in cold storage is going to compromise their security to save $0.10 either. I'd expect many of them to opt for SHRINCS or a hybrid involving SHRINCS. We agree on that.

> Third, users who prioritize minimizing fees above all else tend to be small holders (or L2 users) whose UTXOs are a few hundred to a few thousand dollars at most.

Which brings me back to my previous point. Suppose two million users each have $50 in such a wallet. If they were to lose their funds within a relatively short period of time, my concern would be far more about the number of people affected and the resulting loss of confidence than the dollar amount involved.

> If cracking a pubkey carries a non-trivial compute cost, an attacker with state-sponsored hardware is not going to bother going after small-value UTXOs.

That's a reasonable assumption if the marginal cost remains sufficiently high and the attacker is primarily motivated by financial gain. But given the uncertainty surrounding precomputation, as Greg himself discussed elsewhere in this thread, how confident can we be that small-value UTXOs would remain economically unattractive targets?

> Fourth, why assume a fee label is all the user sees when selecting a non-recommended option?

I don't. My point is that if widespread use of SHRINCS puts additional pressure on blockspace, fees could increase disproportionately. For someone holding a relatively small amount of Bitcoin, those savings could become considerably more meaningful than the $0.10 in your example.

> Why not let the market discipline bad choices, by users and wallets alike, instead of pre-emptively banning options at the consensus layer?

The very reason we're discussing this upgrade with such urgency is the uncertainty surrounding secp256k1. Yet we're considering carrying it over into the new output type as the cheapest standalone signing option.

And if millions of users make the same mistake, whether through insufficient information or poor wallet design, what makes you think the market will only discipline those users?

A widespread loss of confidence in Bitcoin would affect everyone, including those who took every possible precaution.

> That might be a reasonable UX pattern, or it might not. Either way, that is a wallet design decision, not a consensus problem. We need to let go of the helicopter mindset and high time-preference thinking.

I appreciate the fact that Nunchuk is taking these concerns seriously and has already updated its mockup following community feedback.

But how confident are you that other wallet developers share your assessment of the risks and intend to implement similar safeguards? Have you had these discussions with them?

If, as you say, the vast majority of users simply follow wallet defaults, we're effectively placing an enormous amount of responsibility in the hands of a relatively small number of wallet developers.

Why are we more comfortable leaving that decision to each wallet individually than establishing a minimum security standard for the new output type collectively?

My concern has nothing to do with a temporary drop in Bitcoin's price. Even if the individual amounts lost were relatively small, the sheer number of people affected could have lasting consequences for public confidence in Bitcoin.

That's where I see the potential systemic risk.

And I'm not sure how worrying about the consequences of these decisions ten or twenty years down the road qualifies as high time-preference thinking.

-------------------------

hugomofn | 2026-12-26 02:29:40 UTC | #248

[quote="gmaxwell, post:246, topic:3789"]
Sadly I think Bitcoin’s use will be by far the most valuable target, so instead what you could do is protect *other* attacks from benefiting from an attack financed by attacking Bitcoin by not using the NIST curve.

[/quote]

Thanks @gmaxwell. I agree that over a long enough time horizon, the value secured by Bitcoin will likely outweigh the value of most other ECC usages. In the short to medium term ("medium" here could mean decades) however, I'm not sure if that is true, especially once you account for non-financial strategic value. NIST curves are used across military, government, and large multinational systems, which gives adversarial states ample motives on their own. Consider an actor like North Korea, who frequently targets US military and commercial infrastructure AND relies heavily on Bitcoin theft as a source of external revenue. For such an adversary, specialized secp521r1 attack infrastructure could be built primarily for military or commercial targets, with Bitcoin theft acting as a lucrative bonus that helps subsidize the effort.

> But OTOH the lack of a NIST option has sometimes frustrated adoption e.g. with orgs that had policy mandating they use only approved cryptosystems.

Yes, I definitely see that upside, especially for broader HSM and hardware wallet support. Still, there's no free lunch. Moving to a NIST curve means giving up the isolation secp256k1 currently provides from mainstream systems, and I'm not sure enough people have weighed that trade-off.

> And any alternative (including w-521-mers) would be less well reviewed than P521. (and I think there is a risk that as-of-yet-non-public attacks may be differentially weaker or stronger with some curves vs others-- and we have the fact that parties that know about the attacks have recommended P521…)

Agreed.

> To get the benefit you want in bitcoin I think you’d need to have MANY curves in use (as in thousands or more). But I think that’s less realistic. A public key could encode the ‘b’ value easily enough, but an implementation must know its order which cannot be computed quickly, and a fast implementation needs a generator precomputation table for each curve, and it would also result in dilution of security review across more curves, etc. If particular implementations stuck to one curve and not another then it would also be distinguishers that hurt privacy, worse if there are many options.

I think having just a couple of curve choices (say, one good NIST option and one good non-NIST option) is a sensible middle ground. It avoids putting all eggs in the NIST basket without incurring the overhead costs of supporting many curves.

> If not for the validator cost concerns I’d say it would be a conservative choice to be B-value agile, and privacy could be addressed by choosing randomly per key. But … it’s hard to not respond with “if you’re that worried about ecc best to not depend on it!” Development resources there might be better spent making stateful shrincs safe to use for more people and hybriding it with just one big curve.

Having prototyped what a SHRINCS wallet looks like, I'm somewhat bearish on its use as a daily-driver wallet due to tx size, UX friction, and the loss of many features users rely on with stateless HD derivation. That said, if ECC does break in the long run, that's a trade-off we'll have to contend with.

-------------------------

hugomofn | 2026-12-27 05:06:35 UTC | #249

[quote="Specter1, post:247, topic:3789"]
But there’s a difference between a wallet defaulting to Native SegWit without asking the user to choose an address type and presenting three different security configurations during wallet creation, one of which is recommended and another explicitly advertised as being 25% cheaper.

[/quote]

There's very little difference. **Taproot wallets have been around for 5 years now and are frequently marketed as better than SegWit for various reasons (including *lower fees* and better privacy), yet very few people use them.**

Less than 1% of BTC sits in Taproot today, and much of that is tied up in bridges, staking, and Ordinals rather than regular self-custody.

Again, I think you keep vastly overestimating how many people go for non-default wallet options, and the ones who do for lower fees usually aren't economically worthwhile targets anyway.

[quote="Specter1, post:247, topic:3789"]
I don’t think someone holding $1M in cold storage is going to compromise their security to save $0.10 either. I’d expect many of them to opt for SHRINCS or a hybrid involving SHRINCS. We agree on that.

[/quote]

Great, so we agree Nunchuk's potential P2MR mockup isn't a problem for large Bitcoin holders. They are heavily incentivized to pay for the more secure options, or at the very least won't go against wallet defaults. **This is progress, because now we can focus the debate on small holders instead of talking about users in the abstract and painting them as one uniform group.**

[quote="Specter1, post:247, topic:3789"]
Which brings me back to my previous point. Suppose two million users each have $50 in such a wallet. If they were to lose their funds within a relatively short period of time, my concern would be far more about the number of people affected and the resulting loss of confidence than the dollar amount involved.

[/quote]

Unfortunately, your scenario is unrealistic to start with. 2 million users with $50 worth of bitcoin aren't going to crowd on-chain, especially in the high-fee environment you're worried about. You only have to observe on-chain data and how people historically behave to see how unrealistic this is.

Here is what actually happens in the real world:

1. **Most "$50 bitcoin owners" don't live on-chain.** They buy on Coinbase or Cash App and leave it there, or they use a custodial Lightning wallet. Their coins sit in big UTXOs run by exchanges and LN operators. Those services will move to safer addresses when needed. Most tiny UTXOs on-chain today are just leftover change or dust, not millions of people self-custodying $50.

2. **The people who actually pick Single Protection are a smaller group.** Most self-custody value sits in cold storage, where people will use Double or Triple Protection. Single Protection is for active spenders who keep a little money in a hot wallet while their real savings sit in cold storage, or for self-custodial Lightning and Ark users moving funds in and out of L2. These wallets use fresh addresses by default, keep balances small, and move coins often.

3. **Banning the k1 branch in P2MR actually backfires on this group.** If you remove standalone secp256k1, fee-sensitive users and services won't suddenly pay more for P-521. They will just stay on Native SegWit or Taproot (with zero SHRINCS fallback), or stay with a custodian. Keeping k1 in P2MR at least brings them onto an output type that has a fallback.

[quote="Specter1, post:247, topic:3789"]
That’s a reasonable assumption if the marginal cost remains sufficiently high and the attacker is primarily motivated by financial gain. But given the uncertainty surrounding precomputation, as Greg himself discussed elsewhere in this thread, how confident can we be that small-value UTXOs would remain economically unattractive targets?

[/quote]

I'm extremely confident that **even if a QC exists (still a very big if, if ever), the attacker will not go after small-value UTXOs.** If cracking a pubkey carries any non-trivial marginal cost, even a non-financially motivated attacker goes after high-value targets. It costs the same per pubkey whether it secures $50 or $1M, and cracking a few notable high-value UTXOs causes way more market panic anyway.

And if some curve-wide precomputation ever drives the marginal cost per pubkey near zero, then every exposed legacy secp256k1 output already on-chain (P2PK, P2TR, reused addresses) gets swept at the same time regardless. Blocking a k1 leaf in P2MR wouldn't stop that.

[quote="Specter1, post:247, topic:3789"]
My point is that if widespread use of SHRINCS puts additional pressure on blockspace, fees could increase disproportionately.

[/quote]

Again, completely unrealistic.

IIUC, even many Waystone proponents don't expect SHRINCS to be used on a daily basis (why else include P-521?). It's only there for the absolute worst case. We are nowhere NEAR the absolute worst case right now.

Realistically, once something like Waystone/Hashstone activates, we'll probably see a small uptick in blockspace demand, maybe 20% to 30% at the most, as people adopt hybrid (secp256k1 + P-521) signatures. Only a tiny fraction will use Triple Protection (mandating all 3 signature types for every spend), and those who do will tend to be extremely long-term holders who rarely move coins, making SHRINCS's on-chain impact negligible.

**I don't see SHRINCS having much of an on-chain footprint unless P-521 and general ECC get completely broken.** Until then, SHRINCS will primarily be an optional fallback that's rarely used.

[quote="Specter1, post:247, topic:3789"]
The very reason we’re discussing this upgrade with such urgency is the uncertainty surrounding secp256k1. Yet we’re considering carrying it over into the new output type as the cheapest standalone signing option.

[/quote]

There is no urgency. There is only a manufactured sense of urgency.

I'm not going to take what AI labs say at face value when they have every incentive to drum up hype. **One of the primary factors that will make practical attacks on secp256k1 difficult, as I've mentioned in my other comments, is the potential need to build and deploy large-scale custom ASICs to crack secp256k1 pubkeys**, EVEN IF k1's security is reduced to two-thirds of what it is (which is still only an unverifiable rumor).

[quote="Specter1, post:247, topic:3789"]
And if millions of users make the same mistake, whether through insufficient information or poor wallet design, what makes you think the market will only discipline those users?

A widespread loss of confidence in Bitcoin would affect everyone, including those who took every possible precaution.

[/quote]

A complete nothingburger.

I honestly don't understand this line of thinking.

Let's say I grant you the possibility of some users losing bitcoin because a magic computer cracks a bunch of secp256k1 pubkeys at once (highly unrealistic). So what if SOME people lose confidence in Bitcoin?

If people panic and sell bitcoin, let them sell.

As long as safer, more secure wallet options already exist in the market, once there's news of a real attack, the bitcoin in circulation WILL migrate to safer addresses, one way or another (we saw this in December: large waves of  migration to fresh addresses BEFORE any concrete attack was even demonstrated). **Short-term price volatility does NOT matter. Confidence lost CAN be regained. What's with the doomsday pessimism? I honestly don't get it.**

If I'm allowed one analogy: the way Waystone proponents frame their arguments, it's as if they treat Bitcoin like a fragile child. One potential mistake and it'll go bust.

What doesn't kill you makes you stronger. As hard as I try, I can't imagine a future where NO ONE believes in Bitcoin anymore, even if secp256k1 completely failed tomorrow. **As long as there remains a core group of Bitcoiners who believe in the value of freedom money separated from the state, they will buy and use Bitcoin at all costs. Confidence WILL be regained, even if Bitcoin stumbles along the way.**

Bitcoin is not so weak that it needs to be coddled.

[quote="Specter1, post:247, topic:3789"]
If, as you say, the vast majority of users simply follow wallet defaults, we’re effectively placing an enormous amount of responsibility in the hands of a relatively small number of wallet developers.

Why are we more comfortable leaving that decision to each wallet individually than establishing a minimum security standard for the new output type collectively?

[/quote]

Because wallet devs compete in an open market and users can leave bad defaults, whereas consensus has no opt-out. **Protocol devs neither possess the right to determine what the right level of risk is for each individual Bitcoiner, nor the evidence to show that a blanket ban is warranted.** In practice, **Waystone's "minimum security standard" explicitly excludes a safer option for those who still want to rely on secp256k1 while ALSO having a QC fallback.**

[quote="Specter1, post:247, topic:3789"]
My concern has nothing to do with a temporary drop in Bitcoin’s price. Even if the individual amounts lost were relatively small, the sheer number of people affected could have lasting consequences for public confidence in Bitcoin.

That’s where I see the potential systemic risk.

And I’m not sure how worrying about the consequences of these decisions ten or twenty years down the road qualifies as high time-preference thinking.

[/quote]

But it IS high time-preference thinking. Rushing a permanent consensus ban out of fear of a temporary loss of confidence is optimizing for the next cycle or two, not for a 50- to 100-year protocol.

-------------------------

mda | 2026-12-26 05:56:04 UTC | #250

Though what would stop someone to send from a stateful SHRINCS to a fresh stateful SHRINCS and from there to another fresh stateful SHRINCS. Transaction size of stateful SHRINCS seems to be relatively tame.

-------------------------

Phlebas | 2026-12-26 09:58:25 UTC | #251

[quote="gmaxwell, post:63, topic:3789"]
...then a $100 output probably has nothing to fear from it-- but it could have a lot to fear from tx fees...
[/quote]


[quote="hugomofn, post:243, topic:3789"]
Third, **users who prioritize minimizing fees above all else tend to be small holders (or L2 users) whose UTXOs are a few hundred to a few thousand dollars at most.**
[/quote]

I see a lot of arguments here based on small UTXOs. Aren’t we fooling users if we give them the impression that keeping $100 on chain is a good idea, whatever curve we choose?
Shouldn’t we express the minimum sensible UTXO size as a percentage of Bitcoin’s supply anyway?

I remember $100 fees for simple one input, one output transfers. If a P2MR spend costs $100 using secp256k1, the same spend at the same fee rate costs about $119 using P521.

If Bitcoin L1 succeeds as a global settlement layer, why are we counting on quiet fee periods like we have now? Those users will never be able to get their money out whatever curve.

The whole world buying coffee on Bitcoin L1? That’s a block-space problem with either curve.

-------------------------

Danblitz | 2026-12-26 11:25:27 UTC | #252

You have so many self assured assumption, do you even realize what you say is mostly made up bullshit that you imagine is true?

[quote="hugomofn, post:249, topic:3789"]
A complete nothingburger.

[/quote]

How do you know? Just because it comes from your brain? Goldcard hack shook confidence in btc, price dropped, headlines, and yet you brainfart statements like that with such confidence.

[quote="hugomofn, post:249, topic:3789"]
If people panic and sell bitcoin, let them sell.

[/quote]

Again, asspulled statements, I don't want people to sell on panic, btc is volatile enough, btc can disappear, interest is waning already and one of the reason is hacks and volatility. Past 5 years have been a shit medium of exchange and investment, there is so much arrogance in your post that is disgusting.

We should make two forks, waystone and hashstone, let the market decide, and you shall see, how little is the lould, self assured, complacent minority, that don't care about price and security.

**I'm surprised what kind of mental gymnastics Hashstone people do, to not realize that their position of, "some coins might get hacked and so what" is as confiscatory as freezing coins.**

-------------------------

sohibit | 2026-12-26 11:17:16 UTC | #253

The only way I see forward is two address types. One for Hashstone, the other for Waystone. I buy into the ideas of Waystone myself, as I find the optics of keeping 256k1 deeply unserious through the lens of everyone but bitcoins little group. I'm convinced it will damage bitcoins reputation a lot. But that's just my opinion, and I know I'm not convincing any Hashstone supporters.

Anyways: With two address types we could even go back to the Tripwire idea, since Waystone is a product of trying to compromise with a group that isn't buying into Waystone either way. And won't no matter how many comments are written here.

-------------------------

Danblitz | 2026-12-26 11:29:03 UTC | #254

[quote="gmaxwell, post:245, topic:3789"]
The waystone position is against detectable theft from users who *chose* to have less security in the face of speculative attacks in exchange for lower fees.

[/quote]

What makes you think will be **detectable**, could be detectable way to late, after everything is reaped. Everything you say follows this made up assumption.

-------------------------

hugomofn | 2026-12-26 11:39:04 UTC | #255

[quote="Phlebas, post:251, topic:3789"]
I see a lot of arguments here based on small UTXOs. Aren’t we fooling users if we give them the impression that keeping $100 on chain is a good idea, whatever curve we choose? Shouldn’t we express the minimum sensible UTXO size as a percentage of Bitcoin’s supply anyway?

I remember $100 fees for simple one input, one output transfers. If a P2MR spend costs $100 using secp256k1, the same spend at the same fee rate costs about $119 using P521.

If Bitcoin L1 succeeds as a global settlement layer, why are we counting on quiet fee periods like we have now? Those users will never be able to get their money out whatever curve.

The whole world buying coffee on Bitcoin L1? That’s a block-space problem with either curve.

[/quote]

We actually agree on $100 UTXOs. That's too small today, and uncommon for real self-custodial wallets. That's why I pushed back on @Specter1's scenario of "2 million on-chain users owning $50 each" earlier, which is completely unrealistic. Anyone observing on-chain data can see it. It's 2026. No one sane is talking about making Roger Ver-style coffee payments on-chain anymore.

For the Waystone vs. Hashstone debate, "small" is completely relative. Maybe not $50-100 UTXOs, but UTXOs worth a few thousand to tens of thousands of dollars are quite sensible and are still "small" today.

Frequent small-value on-chain payments aren't realistic, but less frequent, higher-value on-chain movements from hot wallets still make total sense. And if fees rise higher, people will naturally shift more of that activity onto L2s like Lightning and Ark.

So the point remains the same regardless of whether fees are $1 or $100. **Relatively "small" UTXOs will still exist to back hot, low-to-medium velocity on-chain transactions, as well as medium-to-high velocity L2 transactions (like Lightning channels or Ark pools).**

Whatever the average fee rate evolves to be once we're deep into the fee era, these fee-sensitive use cases won't disappear. **The only thing that changes is the dollar definition of "small" and "large"** (especially once you account for fiat devaluation over the coming decades).

-------------------------

Franky | 2026-12-26 11:40:30 UTC | #256

[quote="Phlebas, post:251, topic:3789"]
I remember $100 fees for simple one input, one output transfers.

[/quote]

I remember a handful of days with "$100 average transaction fees", but this fee level simply never happened over a sustained time period historically. Simple Mining has data that supports this: https://www.simplemining.io/bitcoin-transaction-fees

The site shows the average bitcoin fee over the last five years was $2.56, which is almost certainly an overestimate. I say this is clearly an overestimate because it also states the average fee over the last month was $0.44, yet I have been paying $0.01 or $0.02 per transaction (because I'm typically okay with getting into not the next block but typically have about a 1 hour to 6 hour tolerance window and fees are much lower if you are willing to wait a few hours!). 

I recall even at the peaks, I achieved significantly lower fees by employing a similar strategy to simply wait out the fees (which was always a matter of at most days but usually hours). The "average $100 fee" paid by people rushing Ordinals into blocks was not reflective of fees paid by knowledgeable users who needed to move a small amount of BTC during that time period. 

[quote="Phlebas, post:251, topic:3789"]
Aren’t we fooling users if we give them the impression that keeping $100 on chain is a good idea, whatever curve we choose?

[/quote]

I can and do presently make use of numerous small on-chain tx's per month, and this has been possible throughout all of Bitcoin's history. 

I assume you support pressuring services such as them to integrate Lightning. Nevertheless, at present, many privacy services, for example Proton Mail, accept on-chain BTC but not BTC Lightning. 

If I'm making about 20-30 on-chain payments at around $5 to $15 per payment, I can reasonably estimate the fee environment for a small $100 UTXO (that will be depleted within a month at this spend rate). This has been possible throughout *all* of bitcoin's history. ***I*** absolutely think using my bitcoin this way is a good idea for both myself and likely many other knowledgeable users.*.. especially for services which ONLY accept on-chain BTC*. I think this despite that ***you*** don't think I should optimize the use of my money because you speculate my usage may cause some sort of social harm through fooling other users. 

Fortunately(!!), the ethos of bitcoin so far has typically been to let people (like myself) do what they want with their money, so other people's opinions about speculative social harms like yours don't constrain me from doing what's reasonable for myself based on economic market forces.

-------------------------

rgrant | 2026-12-26 12:20:09 UTC | #257

[quote="Specter1, post:218, topic:3789"]
Imagine downloading a reputable wallet, selecting the new address type you’ve been told to migrate to and being offered a lower-fee option.

[/quote]

This argument doesn't work as written because accepting money at either proposal's addresses does not lock in which signature (which branch) is used to spend the bitcoin.

What would happen is that during the ongoing fog of war, it would be rational for wallets to offer the cheaper spends, especially for small value payments, and indeed some users would flip the switch.  Then, when some news breaks, reputable wallets update so that their casual users get the news, and the cheaper spends are no longer offered by the wallet.

-------------------------

Danblitz | 2026-12-26 13:49:03 UTC | #258

[quote="rgrant, post:257, topic:3789"]
What would happen is that during the ongoing fog of war, it would be rational for wallets to offer the cheaper spends, especially for small value payments, and indeed some users would flip the switch. Then, when some news breaks, reputable wallets update so that their casual users get the news, and the cheaper spends are no longer offered by the wallet.

[/quote]

What makes you think the "news will break"? What will happen is that attackers will wait, and when a big wallet does an "everyday" spend and exposes their public key the attacker will sweep the remaining coins, if they can do it in the 10 minutes between blocks then is even worse, all the "everyday" spends in will have their wallets cleaned.

-------------------------

rgrant | 2026-12-26 13:54:54 UTC | #259

[quote="Danblitz, post:225, topic:3789"]
That many will use, 256 thinking is secure with the new “quantum”, address type, someone breaks lib 256, and there is some precomputation table that makes the attack cheap, and many many coins are stolen, faith in bitcoin is lost.

[/quote]

This scenatio assumes reuse of new Hashcover addresses, revealing their secp256k1 pubkey.  If they are not reused then they are safe on the chain and can be moved at a leisurly pace using a non-secp256k1 branch.

-------------------------

rgrant | 2026-12-26 14:14:39 UTC | #260

> when a big wallet does an “everyday” spend \[...\] all the “everyday” spends

First, you're claiming that one big wallet taking a risk on spending a Hashstone address using its secp256k1 branch, and having it sniped by someone who broke secp256k1 in under 10 minutes, is a systemic risk.  I consider that a personal choice.

Second, you're saying that the moment this happens (a) the Bitcoin ecosystem will not hear loud complaints, and (b) all the other Hashstone addresses with a secp256k1 branch "will have their wallets cleaned".  What would happen is that the other addresses would mostly not be reused, and would not have revealed their pubkeys at all.  They would be perfectly safe on-chain.

It's free to add a post-mathpocalypse branch to Hashstone addresses, even for people who believe that the new signatures are suspect, and we would expect wallets using such addresses to add those branches.  So - rejecting here premise (a) - the moment the news does get out, people decide that the larger signatures are worthwhile and just use the post-mathpocalypse branch of their existing addresses.

-------------------------

Danblitz | 2026-12-26 15:40:37 UTC | #261

[quote="rgrant, post:260, topic:3789"]
I consider that a personal choice.

[/quote]

Not if the wallet makes the choice / defaults to it.

-------------------------

Phlebas | 2026-12-26 16:54:04 UTC | #262

[quote="hugomofn, post:255, topic:3789"]
Maybe not $50-100 UTXOs, but UTXOs worth a few thousand to tens of thousands of dollars are quite sensible and are still “small” today.
[/quote]

Is the goal for Bitcoin L1 to play in the same economic range as gold? Or is it for people all over the world to buy coffee on L1?

If it’s the former, we’re arguing over a fee difference between secp256k1 and P521 that’s very small relative to a $10000 settlement.

[quote="Franky, post:256, topic:3789"]
[…] the ethos of bitcoin so far has typically been to let people (like myself) do what they want with their money […]
[/quote]

Sure. You can choose how to hold your coins. When you want to move them, you still have to pay for block space. If Bitcoin approaches gold’s scale and L1 fees rise enough, some small UTXOs will become effectively frozen with either curve. And we’ve seen how suddenly fees can jump when demand for block space surges, whatever Bitcoin’s price is doing.

So again, should we design it for the coffee use case if we know it is an illusion?

-------------------------

hugomofn | 2026-12-26 23:54:15 UTC | #263

[quote="Phlebas, post:262, topic:3789"]
Is the goal for Bitcoin L1 to play in the same economic range as gold? Or is it for people all over the world to buy coffee on L1?

[/quote]

No one here is talking about making coffee payments on-chain. Framing this as "gold vs. coffee" is a false binary and a strawman.

In practice, one of the key disagreements between the Waystone and Hashstone proposals is how they treat "small" holders and fee-sensitive use cases. Most "large" holders are much less fee-sensitive and will likely adopt the wallet default at minimum, which in both cases will likely be a (secp256k1 + P-521) hybrid, combined with a SHRINCS fallback.

"Small" here is relative. It means UTXOs used for more frequent on-chain spending, or backing medium-to-high velocity L2 setups like Lightning channels and Ark pools. That could be hundreds or thousands of dollars, or more. Even in a "Bitcoin as gold" world, those use cases are far more fee-sensitive than cold storage vaults that move once a decade.

With Waystone, if these users want P2MR and a PQ fallback, they have to pay for standalone P-521 (\~15-20% higher fees per single-sig spend, and even more for multisig/multi-input) or hybrid secp256k1 + P-521 (\~30-40% higher). Otherwise they just stay on legacy SegWit or Taproot with no fallback at all.

With Hashstone, these users can move to standalone secp256k1 in P2MR with an optional PQ fallback, avoiding that extra signature overhead in the normal case.

I also want to caution here, before we get too deep into the fee-sensitivity rabbit hole, that the disagreement isn't strictly about fees. I'm guilty of over-focusing on fees in my earlier comments too.

Users might not want P-521, at least on day one, for practical or philosophical reasons. Plenty of cautious users will reasonably want to hold off on new crypto primitives until freshly adapted P-521 implementations across Bitcoin software and hardware signers are battle-tested for bugs and robustness (which could take months or years). That's much less of a day-one risk for a SHRINCS fallback leaf alongside secp256k1: you aren't exercising new signing code on every routine spend, and if a wallet bug shows up in SHRINCS, you can still sweep out via the battle-tested k1 path (whereas a P-521 bug on your main path can break normal spending right away). Under Waystone, those users are left stuck on legacy addresses without a SHRINCS fallback as a last resort, slowing down migration to P2MR overall.

-------------------------

Danblitz | 2026-12-26 23:46:24 UTC | #264

[quote="hugomofn, post:263, topic:3789"]
Users might not want P-521, at least on day one, for practical or philosophical reasons.

[/quote]

I can understand this point, but there are ways to mitigate, we should't get stuck on this. use a cold address approach, where you stay behind a hash, and a hot address only for small amounts. Use a 256/512 hibrid address if you don't trust 512, What kind of bugs you see, test with a small amount first.

-------------------------

dbcpcbla | 2026-12-26 23:59:25 UTC | #265

[quote="hugomofn, post:263, topic:3789"]
It means UTXOs used for more frequent on-chain spending, or backing medium-to-high velocity L2 setups like Lightning channels and Ark pools.

[/quote]

Frequent on-chan spends already have to absorb the variance in the fee market which is regularly a 2-3x intraday.

Also, active UTXOs like this can be the last to migrate. They're in a position to monitor the risk and sweep to P2MR as attacks become economically viable for their UTXO size.

[quote="hugomofn, post:263, topic:3789"]
With Hashstone, these users can move to standalone secp256k1 in P2MR with an optional PQ fallback, avoiding that extra signature overhead in the normal case.

[/quote]

Hashstone itself adds a fee overhead for the P2MR vs P2TR. If you're a fee-sensitive UTXO, why pay that?

-------------------------

Franky | 2026-12-27 00:06:39 UTC | #266

[quote="Phlebas, post:262, topic:3789"]
So again, should we design it for the coffee use case if we know it is an illusion?

[/quote]

I did not mention coffee. "Coffee" was your reductio, not my use case. The coffee use case you keep mentioning is not equivalent to the use case for people and organizations with a need for self-sovereign transactions that I bring up.

In fact, waiting hours for a low-fee transaction to confirm (as the self-sovereign individual might) is incompatible with the coffee use case. (A coffee buyer could just pay a slightly higher fee to return their money to themselves rather than the coffee sender, so no coffee vendor would reasonably accept L1 payments even today.)

In the case of Proton Mail, they state:

> The Lightning Network is a layer 2 scaling solution that is secured by Bitcoin. The idea is to open payment channels between nodes that are likely to transact frequently. Only the opening and closing states of the channel need to be saved to the blockchain; other transactions between the nodes are saved offchain by each node and cryptographically signed to prevent cheating. Nodes can also forward payments for other nodes that are not directly connected and collect a routing fee.
>
> Lightning transactions have several advantages over onchain transactions. First, it allows for instant settlement instead of waiting for 10-minute blocks to confirm. Second, it is more private because transactions are not saved to the blockchain forever. Finally, it tends to have lower transaction fees by avoiding onchain network fees for most transactions. All these advantages make Lightning better for Bitcoin payments.
>
> The challenge with Lightning is that self-custodial wallets, where each user runs a node that has their BTC in payment channels, is quite complex to operate. It also requires each user to pay at least one onchain fee to open a channel and potentially more onchain fees later to add or remove funds from the channel. As onchain fees increase, self-custodial Lightning will also be unaffordable for more and more individuals.
>
> This is why most Lightning users are on custodial wallets and rely on centralized services to manage the complexity and fees with economies of scale. At this point, Lightning looks more suitable for custodial services to transact with each other and not for the masses to use in a self-sovereign way.

There has been some progress on self-custodial lightning in the last few years, albeit largely limited to relatively niche products. Accordingly, in June 2026, Proton tweeted:

> Thank you for your support. Lightning support faces major regulatory, cost, and UX hurdles that we plan on overcoming in the future.

https://x.com/ProtonSupport/status/2066751673897292223

In other words, there are still unresolved trade-offs between L1 usages and Lightning usage, and some market participants are still deciding L1 has a better risk portfolio for them.

In my cited example, Proton Mail is a free speech email service, doesn't want to face regulatory scrutiny and potentially get shut down over their use of Lightning. That's relevant today but not in a world where every cup of coffee is bought on Lightning. Such widespread adoption will only happen in a regulatory environment where merchants don't feel they may be penalized, prosecuted, or shut down for money transmission.

In the meantime, we shouldn't design Bitcoin with safety rails and mandate use of seat belts and holding the handrails because:

[quote="Phlebas, post:251, topic:3789"]
Aren’t we fooling users if we give them the impression that keeping $100 on chain is a good idea,

[/quote]

i.e. my economically reasonable choices are something you think is socially harmful because it "fools" other users

[quote="Phlebas, post:262, topic:3789"]
if we know it is an illusion?

[/quote]

"Illusion" is simply the wrong word. Never at any time in Bitcoin's history have I paid at the fee level you describe above. My experience is real.

Imposing rules at the consensus level that dictate which economic trade-offs users and organizations should make with their own coins is poor design. Users and organizations understand their own use cases better than anyone else. 

The decision to include a standalone secp256k1 leaf alongside other upgraded leafs is a user-specific trade-off. We should not impose a rule at consensus that is today actually economically rational for some users such as myself for many reason. 

But your rationale in particular (that allowing users to economically optimize will fool users into believing illusions like that it will be economic for the whole world to buy coffee on L1) should be rejected as illogical.

-------------------------

hugomofn | 2026-12-27 00:35:55 UTC | #267

[quote="dbcpcbla, post:265, topic:3789"]
Frequent on-chan spends already have to absorb the variance in the fee market which is regularly a 2-3x intraday.

[/quote]

Fee variance actually *amplifies* the fee-sensitivity problem, it doesn't make it go away. Transaction weight multiplies with the fee rate, so carrying 15-40% extra signature weight hurts more during a 2-3x intraday spike, not less.

[quote="dbcpcbla, post:265, topic:3789"]
Also, active UTXOs like this can be the last to migrate. They’re in a position to monitor the risk and sweep to P2MR as attacks become economically viable for their UTXO size.

[/quote]

Waiting until attacks become economically viable is a bad plan. It pushes everyone into an emergency migration all at once during peak congestion. And L2 setups like Lightning channels or Ark pools aren't simple single-owner UTXOs you can just sweep overnight. Migrating them requires counterparty coordination and protocol upgrades.

[quote="dbcpcbla, post:265, topic:3789"]
Hashstone itself adds a fee overhead for the P2MR vs P2TR. If you’re a fee-sensitive UTXO, why pay that?

[/quote]

Because fee-sensitivity isn't all-or-nothing. They want a fallback option in the face of uncertainty if secp256k1/ECC gets broken classically or via quantum. Paying a modest overhead to get P2MR + a SHRINCS fallback is a very different trade-off than being forced onto standalone P-521 or a secp256k1 + P-521 hybrid.

-------------------------

dbcpcbla | 2026-12-27 01:28:11 UTC | #268

[quote="hugomofn, post:267, topic:3789"]
Fee variance actually *amplifies* the fee-sensitivity problem, it doesn’t make it go away.

[/quote]

I don't mean it makes it go away. I mean UTXOs (or use cases) which are that sensitive to fees have not been well catered for by Bitcoin.

[quote="hugomofn, post:267, topic:3789"]
Waiting until attacks become economically viable is a bad plan. It pushes everyone into an emergency migration all at once during peak congestion.

[/quote]

I'm talking narrowly about lower-value high velocity UTXOs which I believe the P2MR + bare secp256k1 fee argument is focused on. Not everyone :slight_smile:

[quote="hugomofn, post:267, topic:3789"]
And L2 setups like Lightning channels or Ark pools aren’t simple single-owner UTXOs you can just sweep overnight. Migrating them requires counterparty coordination and protocol upgrades.

[/quote]

Both of these protocols have exposed pubkeys AFAIK? P2MR + bare secp256k1 doesn't achieve any additional security unless you have high trust in your counterparties.

-------------------------

hugomofn | 2026-12-27 02:45:02 UTC | #269

[quote="dbcpcbla, post:268, topic:3789"]
I don’t mean it makes it go away. I mean UTXOs (or use cases) which are that sensitive to fees have not been well catered for by Bitcoin.

[/quote]

Fee-sensitive use cases have real demand today *despite* fee volatility. Using volatility as an excuse to make them permanently costlier makes no sense.

> I'm talking narrowly about lower-value high velocity UTXOs which I believe the P2MR + bare secp256k1 fee argument is focused on. Not everyone :slight_smile:

That's still backwards. Lower-value UTXOs are the ones that get priced out first during a panic fee spike, so telling them to wait until the last minute is a bad plan. (Telling anyone to wait until the last minute is just bad advice in general.)

> Both of these protocols have exposed pubkeys AFAIK? P2MR + bare secp256k1 doesn't achieve any additional security unless you have high trust in your counterparties.

I've seen Waystone proponents make this mistake everywhere, and it's a category error.

Sharing pubkeys with known counterparties is a completely different risk model from exposing them permanently on-chain to the whole world (like Taproot or P2PK). On top of that, P2MR still gives those UTXOs a SHRINCS fallback leaf, so it *does* add security.

-------------------------

uNetworkingAB | 2026-12-27 03:57:40 UTC | #270

What about you add a note in the Waystone spec. that secp256k1 could be added back as a standalone signature if information regarding its suspected weakening is released and deemed a non-issue, as a nod to Hashtone and a shot at reaching understanding?

-------------------------

hugomofn | 2026-12-27 07:55:21 UTC | #271

[quote="hugomofn, post:249, topic:3789"]
**Short-term price volatility does NOT matter. Confidence lost CAN be regained. What’s with the doomsday pessimism? I honestly don’t get it.**

[/quote]

I want to elaborate on this point a bit. There seems to be a deep, underlying fear among the Waystone proponents: **the mistaken idea that once confidence in a hard monetary asset is lost, it can never be regained.** That explains the fervent desire to "protect" Bitcoin at all costs, even if it harms some segments of Bitcoin users.

Let's walk through the "worst case" scenario. Suppose a fraction of Bitcoin suddenly becomes vulnerable to theft. Millions of coins get stolen overnight and dumped on the open market.

It doesn't even have to be standalone-secp256k1 users in P2MR who get targeted. In fact, that's very unlikely. As we debated above, most high-value UTXOs won't use standalone secp256k1 in P2MR even if something like Hashstone activates. The narrative that Bitcoin is inherently insecure because it allowed standalone secp256k1 doesn't hold up. The coins actually at risk would be a tiny fraction of total supply: just the standalone-secp256k1 users who leaked pubkeys or reused addresses (a minority within a minority). Meanwhile, much more secure options would already exist and be widely used.

In reality, the coins most likely to cause this "disaster" are Satoshi's coins.

In that scenario, people panic, exit Bitcoin, and the Bitcoin experiment is over.

How realistic is this scenario?

To answer this, we can look at gold, the other hard monetary asset. **Has gold ever suffered a major loss of confidence, where everyday people, markets, or states walked away from it, and what happened afterward?**

* **1260s-1360s (Yuan Dynasty China):** Rulers mandated paper money and banned gold and silver coins. Once money printing caused hyperinflation, people rejected the paper and went back to hard metals.
* **1716-1720 (France):** During John Law's boom, ordinary citizens lined up on their own to trade gold and silver for paper banknotes and shares, seeing metal as slow and outdated. When the bubble popped, the public rushed straight back to gold and silver.
* **1850s (Western Europe):** The California and Australian gold rushes caused a huge supply surge. Economists warned gold was ruined as money, and Belgium and the Netherlands demonetized it. Within two decades, Europe reversed course onto the Classical Gold Standard.
* **1920s-1974 (United States):** In the roaring 1920s, everyday Americans largely ignored gold in favor of booming stocks and bank credit, while Keynes mocked it as a "barbarous relic." After the 1929 crash, the public scrambled back into gold so hard that the government banned private ownership for 41 years. Once legalized again during 1970s inflation, demand came roaring back.
* **1921-1991 (Soviet Union):** Lenin mocked gold as fit for "public toilets," and the state confiscated private holdings. Post-Soviet Russia later flipped into one of the world's largest central bank gold buyers.
* **1950-2002 (China):** Private gold ownership was banned for half a century. After opening the Shanghai Gold Exchange in 2002, China quickly became the world's largest physical gold market.
* **1963-1990 (India):** The government tightly restricted private gold ownership for nearly 30 years. After repealing the rules in 1990, legal demand surged back.
* **1971-1976 (Global / US & IMF):** After Nixon cut the dollar's link to gold, the US Treasury and IMF auctioned off reserves to demonetize it, and gold dropped nearly 50%. Four years later it hit $850/oz.
* **1980-2001 (Global):** Through a 20-year bear market (\~70% drop) and the 1990s tech boom, everyday investors ditched gold as a dead relic. Western central banks joined in: Canada sold almost everything, and the UK sold half at \~$275/oz. After 2008, both retail buyers and central banks poured back in.
* **2013-2015 (Global):** After a \~45% crash from its 2011 peak, everyday and institutional investors dumped gold ETFs en masse while chasing stocks, declaring gold dead again. Within a decade, gold hit new all-time highs.

Notice that the 1850s gold rushes, 1970s Treasury/IMF auctions, and 1990s central bank sell-offs are direct parallels to Satoshi's coins getting dumped on the open market. In each case, a huge, unexpected source of supply suddenly became available for sale, and gold still absorbed the shock and recovered. Once quantum-safe outputs exist and secure most of the value, a legacy ECC break is just a one-time supply shock, not a failure of the upgraded protocol.

If anything, the events above show that **a "loss of confidence" is to be expected, not once but multiple times.** People will disregard a hard monetary asset on its way up, again and again and again. Trying to prevent it is futile.

Monetary confidence is not a fragile spell that breaks once and dies forever. People return to hard money whenever its sound properties beat the alternatives.

Protocol design requires a super long-term view of the network. Price shocks and "loss of confidence" episodes will happen either way. Better to zoom out, give users good options, and trust the market to figure it out.

-------------------------

panicfarm | 2026-12-27 07:45:58 UTC | #272

[quote="hugomofn, post:271, topic:3789"]
* trade gold and silver for paper banknotes and shares, seeing metal as slow and outdated.
[/quote]

The equivalent of a cryptography compromise of Bitcoin would be if gold suddenly started to rust or chemically decay. This cannot happen.

-------------------------

hugomofn | 2026-12-27 08:12:09 UTC | #273

[quote="panicfarm, post:272, topic:3789"]
The equivalent of a cryptography compromise of Bitcoin would be if gold suddenly started to rust or chemically decay. This cannot happen.

[/quote]

False equivalence. Gold cannot upgrade. Because Bitcoin can upgrade to stronger cryptography, a legacy signature scheme breaking is equivalent to a one-time supply shock (the coins left behind get stolen and sold), not the asset itself decaying.

The true equivalent to “gold rusting” would be something like proving P = NP: showing there is no such thing as a one-way function, so neither digital signatures nor [Proof-of-Work](https://medium.com/bitcoin-tech-talk/the-anatomy-of-proof-of-work-98c85b6f6667) can exist (Proof-of-Work collapsing to No Work). Thankfully, that doesn't seem to be true.

-------------------------

Phlebas | 2026-12-27 08:35:34 UTC | #274

[quote="hugomofn, post:263, topic:3789"]
Most “large” holders are much less fee-sensitive
[/quote]

Well, that’s exactly my point. We’ve known since the early days of Bitcoin that L1 can’t scale to handle everyone’s small payments.

> […] as a reserve currency for banks that issue their own digital cash. Most Bitcoin transactions will occur between banks, to settle net transfers.

[Hal Finney, December 30, 2010](https://bitcointalk.org/index.php?topic=2500.msg34211#msg34211)

[quote="Franky, post:266, topic:3789"]
The decision to include a standalone secp256k1 leaf alongside other upgraded leafs is a user-specific trade-off.
[/quote]

I’d say it’s a use case specific trade off. Cheap self sovereign L1 spends can make sense when block space is cheap but the curve is not your enemy. It is just that Bitcoin cannot scale for this use case. So now we’re going to actively lower the security floor of the new output type to accommodate that?

-------------------------

hugomofn | 2026-12-27 09:08:55 UTC | #275

[quote="Phlebas, post:274, topic:3789"]
We’ve known since the early days of Bitcoin that L1 can’t scale to handle everyone’s small payments.

[/quote]

You keep arguing against a strawman. Nobody here is saying the base layer is used for buying coffee or can scale for everyone's small payments.

"Small" is relative, and this isn't just about cheap on-chain payments. Even if Bitcoin is mostly a settlement layer, higher fees still hurt L2s.

Reposting my point from above:

> "Small" here is relative. It means UTXOs used for more frequent on-chain spending, or backing medium-to-high velocity L2 setups like Lightning channels and Ark pools. That could be hundreds or thousands of dollars, or more. Even in a "Bitcoin as gold" world, those use cases are far more fee-sensitive than cold storage vaults that move once a decade.

—-

[quote="Phlebas, post:274, topic:3789"]
So now we’re going to actively lower the security floor of the new output type to accommodate that?

[/quote]

It's actually the opposite. You are forcing a bad choice: stay on legacy addresses with no PQ fallback, including Taproot with its naked pubkeys, or migrate to costlier, more complex hybrids in P2MR. Instead of letting users match their setup to their UTXO size and risk profile, you end up pushing more people into worse security setups.

Also, "security floor" is a misnomer. Waystone isn’t actually enforcing security at the protocol layer. If people plug in dummy or hot keys for their hybrids (for example, on hardware that doesn't support the new curve), you can't stop them. All you do is add unnecessary complexity and cost to the network.

-------------------------

AdamISZ | 2026-12-27 10:48:12 UTC | #276

I'm curious about the Waystone authors and proponents answer to this question:

Are you concerned that there exists an attack vector, if the Waystone perspective wins out:

Once the precedent has been established that a combination of large corporations (specifically but not only the AI frontier labs) with government three letter agencies' advice (not backed by any public information; just warnings/advice) is sufficient to *move away*[1] from a specific algorithm ... then it is entirely possible that that "pipeline" could be used to surreptitiously attack Bitcoin. Also it can be attacked in two different ways: by convincing it to use a backdoored algorithm, but also by crippling its functionality such that it will never be practically useful at large scales (uh, maybe; anyway insert your own variant).

Obviously for this question to be meaningful I have to argue that Hashstone doesn't represent the same precedent, a claim that exists, but is weak. My reason for supporting the latter is I want this to be a hedge, not a fix, even if 'fix' seems more likely correct, partly because of the above and partly to make sure as many people as possible are onboard.

[1] obviously a big chunk of what we've been arguing about is what this "move away" bit really means; so treat this more political question as mostly orthogonal to that argument.

-------------------------

panicfarm | 2026-12-27 13:29:46 UTC | #277

I will make it more precise:

Gold stored before the date X may rust and decay when left alone.

You can optionally move it to a different storage, where it may or may not rust.

Hashstone and removal of tripwire don't help this narrative.

-------------------------

Danblitz | 2026-12-27 15:58:06 UTC | #278

In your historical situations it took 20 - 40 years for people to go back to gold.
People can't wait 40 years for btc confidence to come back, they will follow the fork that is cryptographically secure. There is also the fairness issue, why reward a corporation billions when didn't participated with anything to the btc network, I don't want to be exit liquidity for the likes of Antropic and IBM, no matter how much history and principles you bullshit me with. 

I would say if Satoshi wants to keep his coins he better be moving them, otherwise it means he doesn't care about btc, he moved on as he said he would.

-------------------------

KaixuanZ | 2026-12-27 17:13:11 UTC | #279

I agree with your concerns. I think the reason is that there is limited information, and we made different assumptions and therefore had different conclusions.

What about adding tripwire for the k1 only spending path? I would support hashstone with tripwire because it addresses your concerns and also provides incentives for PQC migration. If needed we can also add tripwire for p521. 

To be honest I think tripwire is a great idea and we may reconsider adopting it. Now we are arguing “yes” or “no” on k1 only spending path, and tripwire can be a middle ground where both sides reach consensus

-------------------------

AntoineP | 2026-12-27 19:12:58 UTC | #280

[quote="AdamISZ, post:276, topic:3789"]
I’m curious about the Waystone authors and proponents answer to this question:
[/quote]

Speaking for myself, yes i do believe consensus malleability is a substantial concern.[^1] However as i [wrote in response to you](https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/37) in the "fog of war" thread i also believe trust in the security of secp256k1 currently underpins long term trust in Bitcoin, and the erosion of that trust leaves us with only bad options on the table:

[quote="AntoineP, post:37, topic:3980"]
That being said, we need to keep in mind that there are no good options here. We have good reasons to believe the security of secp256k1 may already be severely weakened, or may be very soon. Rushing the economy to migrate to secp521r1 without definitive proof is far from ideal, but we cannot count on an attacker to kindly provide us with that proof while leaving us enough time to deploy a soft fork and have the vast majority of users migrate before confidence in the system collapses.

One may argue we should stay on secp256k1, but i think @real-or-random made a compelling case against this in [his post](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588). Others may argue we should instead migrate to secp256k1+secp521r1, as discussed above. But ultimately, we need to pick *something*. Any option is a gamble, which is forced on us by external factors.

I believe the worst outcome would be for Bitcoin to become systemically vulnerable to a break of *either* curve, whether through a persistently incomplete migration of economic activity or through a migration output type that encourages the creation of pseudo-migrated outputs vulnerable to either break. We would fail to address the existing systemic risk, and introduce a new one on top.
[/quote]

And this concern is not specific to Waystone. *Any* soft fork under these circumstances comes at some cost to confidence in the long-term stability of Bitcoin's consensus rules. Uncertainty truly is the enemy of consensus.

[quote="AdamISZ, post:276, topic:3789"]
Obviously for this question to be meaningful I have to argue that Hashstone doesn’t represent the same precedent, a claim that exists, but is weak. My reason for supporting the latter is I want this to be a hedge, not a fix, even if ‘fix’ seems more likely correct, partly because of the above and partly to make sure as many people as possible are onboard.
[/quote]

Far from being a hedge, i believe this approach increases the likelihood of the worst outcome i described above: Bitcoin becoming systemically vulnerable to a break of *either* curve.

I believe our main point of contention really is whether the security of secp256k1 underpins long term trust in Bitcoin, i.e. whether erosion of the trust in that security is a systemic risk for Bitcoin.

[^1]: I previously wrote in [this post](https://antoinep.com/posts/softforks/) "politically as much as technically, consensus is the most important feature of Bitcoin and we must be very careful in risking it". I still believe it, now more than ever.

-------------------------

dplusplus1024 | 2026-12-27 22:23:54 UTC | #281

Yes I like the two tripwire idea, one for K1 and one for R1. Casey Rodamor [suggested this on X](https://x.com/rodarmor/status/2134521558463033724).

-------------------------

hugomofn | 2026-12-27 23:24:28 UTC | #282

[quote="hugomofn, post:271, topic:3789"]
Monetary confidence is not a fragile spell that breaks once and dies forever. People return to hard money whenever its sound properties beat the alternatives.

[/quote]

One more point: trying to prevent a "loss of confidence" assumes you can actually isolate *market causality*.

Is the current price drop caused by fear of Bitcoin's cryptography breaking, or by excessive leverage and thin liquidity?

Protocol devs playing macroeconomists is a terrible, terrible idea.

-------------------------

hugomofn | 2026-12-28 02:07:19 UTC | #283

[quote="Danblitz, post:278, topic:3789"]
In your historical situations it took 20 - 40 years for people to go back to gold. People can’t wait 40 years for btc confidence to come back

[/quote]

Thank you for publicly admitting your high-time-preference thinking. (Also, those 20 - 40 year stretches were government bans. Actual market shocks recovered much faster. E.g. after the 1970s Treasury/IMF auctions, gold recovered in 4 years.)

[quote="Danblitz, post:278, topic:3789"]
they will follow the fork that is cryptographically secure.

[/quote]

Waystone is not more "cryptographically secure" than Hashstone. Hashstone gives users the exact same upgraded security options, without the bans and mandates. Meanwhile, Waystone can neither force migration or hybrid usage at the protocol layer, nor stop Satoshi's coins from moving.

What activating something like Waystone WILL signal is that (a) Bitcoin consensus can impose bans based on rumors, fear, and unverified timelines, and (b) protocol devs will bend consensus rules to manage market sentiment and short-term "loss of confidence" instead of focusing on the long term.

Both are terrible precedents that show Bitcoin is weak and can be manipulated.

[quote="panicfarm, post:277, topic:3789"]
I will make it more precise:

Gold stored before the date X may rust and decay when left alone.

[/quote]

That's still a flawed analogy. As I noted above, a legacy signature scheme breaking isn't equivalent to “gold rusting”, but more like a one-time supply shock, not permanent decay of the asset.

Even if I grant your bad analogy for the sake of argument, "gold stored before date X may rust" already includes Satoshi's coins. Compared to that, the coins of standalone-secp256k1 P2MR users that could actually "rust" (leaked pubkeys or reused addresses) will be a minority within a minority.

[quote="panicfarm, post:277, topic:3789"]
You can optionally move it to a different storage, where it may or may not rust.

[/quote]

That doesn't hold up either. You can't enforce "cannot rust" at the protocol layer even with Waystone:

(a) Migration is still optional. You can't force users off legacy addresses, nor can you force everyone onto a hybrid or PQ leaf even under Waystone.
(b) Legacy coins that never move (including Satoshi's) remain exposed regardless.

[quote="panicfarm, post:277, topic:3789"]
Hashstone and removal of tripwire don’t help this narrative.

[/quote]

Managing a "narrative" is not the protocol's job, for the reasons stated above.

-------------------------

panicfarm | 2026-12-28 07:25:55 UTC | #284

[quote="hugomofn, post:283, topic:3789"]
but more like a one-time supply shock, not permanent decay of the asset.
[/quote]

You are conflating market supply with property rights and owners' expectations. Leaving old gold securely hidden does guarantee that it will not decay, very different from P2PK outputs with their private keys securely hidden: after an ECC break, they get stolen, even though the private key was secure. Without disabling ECC, the theft isn't a one-time closed historical event, any newly created standalone secp256k1 output stays vulnerable indefinitely.

[quote="hugomofn, post:283, topic:3789"] Compared to that, the coins of standalone-secp256k1 P2MR users that could actually “rust” (leaked pubkeys or reused addresses) will be a minority within a minority. [/quote]

It isn't limited to leaked pubkeys or reused addresses. If or when a mempool-speed ECC breaks exist (curve precomputation), *every* standalone-secp256k1 P2MR output is vulnerable the moment the owner tries to spend. *You* may think the ECC break does not exist, or it is not short-range (requires hours), I am of a different opinion about the security guarantees Bitcoin requires, before it can be called "digital gold".

[quote="hugomofn, post:283, topic:3789"] You can’t enforce “cannot rust” at the protocol layer even with Waystone: (a) Migration is still optional. You can’t force users off legacy addresses, nor can you force everyone onto a hybrid or PQ leaf even under Waystone. (b) Legacy coins that never move (including Satoshi’s) remain exposed regardless. [/quote]

I already wrote *"You can **optionally** move it to a different storage"* - nobody is talking about forcing Satoshi to migrate. The question is what guarantees the `bc1z` destination provides.

P2MR can't check at output creation whether a Merkle tree contains a working SHRINCS leaf (new Waystone without Tripwire allows bare P-521 and even dummy-key secp256k1). The Tripwire still enforced two things Waystone and Hashstone throw away: 
1. once ECC broke and triggered it, `bc1z` coins couldn't be **stolen** via ECC leaves
2.  the threat of ECC leaf being disabled in the future forced wallets to actually ship a working SHRINCS backup path rather than shipping ECC-only `bc1z` indefinitely. 

Without it (especially with Hashstone adding bare `secp256k1`) `bc1z` stops being post ECC safe indicator and turns into "maybe it rusts, maybe it doesn't."

-------------------------

Phlebas | 2026-12-28 08:10:26 UTC | #285

[quote="hugomofn, post:275, topic:3789"]
“Small” is relative, and this isn’t just about cheap on-chain payments. Even if Bitcoin is mostly a settlement layer, higher fees still hurt L2s.
[/quote]

Really, that 20% difference will hurt? What will hurt is **in-bounds theft** if `secp256k1` fails.
And by the way I have not seen any L2s that are not centralized and will scale for these small payments. This stuff just doesn't scale, this has been known since the beginning. Anybody claiming otherwise is selling snake oil.

[quote="hugomofn, post:275, topic:3789"]
Also, “security floor” is a misnomer. Waystone isn’t actually enforcing security at the protocol layer. If people plug in dummy or hot keys for their hybrids (for example, on hardware that doesn’t support the new curve), you can’t stop them. All you do is add unnecessary complexity and cost to the network.
[/quote]

Really? If that is the "security floor" for you, I will leave it at that.

-------------------------

hugomofn | 2026-12-28 10:30:15 UTC | #286

[quote="panicfarm, post:284, topic:3789"]
You are conflating market supply with property rights and owners’ expectations.

[/quote]

A Tripwire supporter talking about defending property rights. You cannot make this stuff up.

A Tripwire that invalidates previously valid spend paths WILL freeze some coins. So much for property rights.

[quote="panicfarm, post:284, topic:3789"]
Without disabling ECC, the theft isn’t a one-time closed historical event, any newly created standalone secp256k1 output stays vulnerable indefinitely.

[/quote]

[quote="panicfarm, post:284, topic:3789"]
It isn’t limited to leaked pubkeys or reused addresses. If or when a mempool-speed ECC breaks exist (curve precomputation), *every* standalone-secp256k1 P2MR output is vulnerable the moment the owner tries to spend. *You* may think the ECC break does not exist, or it is not short-range (requires hours), I am of a different opinion about the security guarantees Bitcoin requires, before it can be called “digital gold”.

[/quote]

False.

(a) As long as users don't reuse addresses or leak pubkeys, their secp256k1 pubkeys stay hidden behind a hash. No quantum computer can steal those coins unless the owner chooses to spend via the secp256k1 leaf.

(b) **A mempool-speed quantum computer won't appear out of thin air**. There will be plenty of signs along the way (including *actually factoring 21*). Once signs of practicality show up, wallets and users will move away from standalone secp256k1 immediately and migrate via the SHRINCS fallback.

(c) Before worrying about standalone secp256k1 users in P2MR (whose UTXOs are likely small value anyway), worry about Satoshi's coins. They are several orders of magnitude larger.

[quote="panicfarm, post:284, topic:3789"]
The Tripwire still enforced two things Waystone and Hashstone throw away

[/quote]

There's no use debating Tripwire here. It isn't part of Waystone, and this is the Waystone thread.

-------------------------

AdamISZ | 2026-12-28 10:34:16 UTC | #287

[quote="AntoineP, post:280, topic:3789"]
Far from being a hedge, i believe this approach increases the likelihood of the worst outcome i described above: Bitcoin becoming systemically vulnerable to a break of *either* curve.
[/quote]

But how does including a curve as an option in an output type make *Bitcoin* systemically vulnerable? It seems like we need to define terms. Let me take a stab at defining 'systemic risk':

(1) 'systemic risk': a non-negligible probability event that causes very substantial damage to the system's ability to function

(2) 'systemic risk': a non-negligible probability event that harms a plurality of its users

I guess I could make other variants that emphasized a bit more quantitatively, somehow, because a change that adds 1 byte to everyone's signatures might 'damage' everyone but not be meaningful.

Now it is already the case that people choose to use bitcoin today in many different ways. Some corner or subset of that usage might suddenly, unexpectedly be unsafe, which would be terrible. You *could* call that systemic risk but that probably isn't the right term if the damage is isolated to that fraction of users. I think this illustrates that "does it matter if the fraction of users is large or small?" depends on the dynamics of what introduces the risk:

Suppose in 2020 some paper gets published that effectively proves that .. I don't know, p2sh addresses are uniquely weak for some bizarre reason. If as engineers we/you knew about that risk in advance, it would be correct to warn everyone to move off p2sh urgently. If everyone had been warned (bit problematic for coins at rest, suppose the risk is only active spending) and some *chose* not to heed the warning, that would not, in my view, have been a systemic risk. The option to be safe existed and was made abundantly clear. Those that chose to not follow it lost money, let's say. Price turbulence is possible but because the option for safety exists, systemic risk?: No.

The same applies here. Suppose hashstone activates; suppose after 12 months the percentage of usages is 10% bare 256k1 and 90% everything else (though we won't be able to measure cleanly ofc).

The fact that 10% (or if it helps the argument say 70%; it doesn't actually matter) get "hit", despite extensive and even aggressive warnings from the community that that output type is not safe is not, to me, a systemic risk [1].

A good example to me of a properly systemic risk is: 1/ SHA2 break 2/ break of all ECC. [2]

What is *your* definition of systemic risk? I just made up mine, because I wanted to actually investigate this idea.

[1] Going off what @sipa has said in this thread and earlier mailing list threads etc. I can see that *he* thinks systemic risk can come from the instability of the pressure to freeze or somehow change consensus w.r.t. large amounts of stealing, so that this design is focused on preventing that. The main reason I doubt this logic is because by far the biggest chunk and most controversial "freeze debate" is the old bare p2pk coins. There seems to me zero chance of someone pushing a freeze type fork in an environment of people's coins getting stolen that were clearly advised not to use the less secure option (say a bare 256k1 in the new output type). Same honestly for taproot; anyone who cared could have moved off taproot already. All the existing p2pk coins mean that there is no avoiding a mass stealing event if the curve breaks; it's *going* to happen; the new P2MR coins will be a footnote. As I believe @ajtowns said somewhere in this morass of threads, this isn't really the job of consensus rules/ soft forks to figure out.

[2] The second one is interesting because I think if bitcoin still works theoretically but is too costly to use at scale, then, admittedly it's a grey area, but it's nearly a full breaking of what bitcoin is according to my definition; and this categorization is wobbly because new crypto techniques might make other primitives more efficient. So, not clear cut.

-------------------------

panicfarm | 2026-12-28 10:48:22 UTC | #288

Your argument stacks four best-case assumptions: 

that `secp256k1` can only fall to slow, publicly visible quantum progress rather than a fast classical covert AI break (with a curve-wide precomputation, enabling mempool-speed recovery in the worst case); 

that AI progress on asymmetric cryptography would stop at whatever has already been discovered; 

that standalone-`secp256k1` P2MR outputs will all ship with a working SHRINCS fallback, 

or that those UTXOs will somehow be "small value anyway."

That isn't a risk model fit for digital gold.

Separately, an opt-in spend rule on new outputs isn't confiscation at all - though agreed Tripwire is out of scope in this thread. I'll leave it there.

-------------------------

conicalflask | 2026-12-28 11:22:36 UTC | #289

[quote="panicfarm, post:288, topic:3789"]
that standalone-`secp256k1` P2MR outputs will all ship with a working SHRINCS fallback,

[/quote]

If you're concerned about people using p2mr with secp256k1-only spend paths without a SHRINCS fallback, preventing their use of secp256k1 on p2mr isn't going to get them to use p2mr with a SHRINCS fallback.

**A SHRINCS fallback is only a real security feature if you're making the assumption that people will avoid leaking their main-path public keys.** If you need to exercise the fallback, your main spend path has been compromised. Whether that's P521 or 256k1 is irrelevant, and if your public keys are exposed in this scenario, you're in a race against the clock. If your public keys *aren't* exposed, it makes literally no difference how your main path was secured.

[quote="panicfarm, post:288, topic:3789"]
or that those UTXOs will somehow be “small value anyway.”

That isn’t a risk model fit for digital gold.

[/quote]

It might not be a risk *you* are willing to take, but if it's a risk the people who actually own the Bitcoin in question are willing to take, it's *none of your business*. Bitcoin is not 'digital gold'. Bitcoin is more scarce than gold, but it's also programmable, highly liquid, permissionless *currency*. It's also easier to secure than any signficant amount of physical gold (yes, even if you occasionally might need to move it).

Those who simply want to stack sats, and not spend, are barely relevant to this discussion. They'll be able to choose SHRINCS under Waystone or Hashstone (or any similar proposal we evenutally settle on). They might choose to incude a P521 (or even 256k1) spend path, but if they are overwhelmingly just receiving coins, and not transacting regularly SHRINCS on their main path (including stateful) becomes more attractive.

Those who use Bitcoin as currency already make security tradeoffs for an improved experience using Bitcoin as currency. See: lightning. It's none of your business what security tradeoffs other people choose to take for their own coins and thankfully, we don't need your permission. That's the whole point.

All for opt-in tripwires (or something which achieves roughly the same goals).

-------------------------

moonsettler | 2026-12-28 14:03:03 UTC | #290

[quote="conicalflask, post:289, topic:3789"]
**A SHRINCS fallback is only a real security feature if you’re making the assumption that people will avoid leaking their main-path public keys.**
[/quote]

Categorically untrue.

-------------------------

conicalflask | 2026-12-28 14:12:13 UTC | #291

Can you explain why?

If you have an EC path as your main spending path, and a SHRINCS fallback to use in the event of an EC break, if I know your EC public key, I can attack your address using it. It doesn't matter that you can broadcast a SHRINCS-signed transaction to try to outbid me. You're only afforded protection if I *don't* know your EC public key.

-------------------------

moonsettler | 2026-12-28 14:19:29 UTC | #292

[quote="conicalflask, post:291, topic:3789"]
if I know your EC public key, I can attack your address using it
[/quote]

Even assuming you know the complete wallet construction and all public keys, and you got a powerful enough quantum computer, you still won't be able to. At least my wallet and at rest (important caveat). Obviously can't defend against theoretical short range attacks with EC only.

-------------------------

conicalflask | 2026-12-28 14:32:09 UTC | #293

Again, I'll ask for elaboration. I can only assume a manual hashlock, if you're not going to explain? I can't see how this would be a material improvement over using your public key(s) for the hashlock. You're still not going to be able to rely on it for multi-party multisig.

And the core point remains; that it makes no difference if you're using k1 vs r1 with a SHRINCS fallback. You need to secure your coins some other way (one option being keeping your public keys private) on the EC path for the fallback to provide real security.

-------------------------

moonsettler | 2026-12-28 14:32:06 UTC | #294

[quote="conicalflask, post:293, topic:3789"]
I can only assume a manual hashlock
[/quote]

That's one trivial way to do it yes. Been posting about it for a while.

[quote="conicalflask, post:293, topic:3789"]
You’re still not going to be able to rely on it for multi-party multisig.
[/quote]

You can still gate that spend path especially in case of an assisted self-custody solution. But it's not good for everything. Still your earlier statement is categorically untrue.

-------------------------

conicalflask | 2026-12-28 14:50:40 UTC | #295

[quote="moonsettler, post:294, topic:3789"]
You can still gate that spend path especially in case of an assisted self-custody solution. But it’s not good for everything.

[/quote]

And you could construct an assisted self-custody (or other multi-party multisig) solution committing to public key hashes. However you construct things, a fallback SHRINCS path requires additional protection on the main EC path. Using a hashlock on something other than the public key provides protection against a long-range attack, but applying that exact same hashlock on top of the public key (with a SHRINCS fallback) provides short-range protection too. It honestly seems like you're choosing a worse construction just so you can 'keep public keys public'.

-------------------------

moonsettler | 2026-12-28 14:56:48 UTC | #296

[quote="conicalflask, post:295, topic:3789"]
And you could construct an assisted self-custody (or other multi-party multisig) solution committing to public key hashes
[/quote]

What does that protect from?

[quote="conicalflask, post:295, topic:3789"]
Using a hashlock on something other than the public key provides protection against a long-range attack, but applying that exact same hashlock on top of the public key (with a SHRINCS fallback) provides short-range protection too.
[/quote]

Uhm... I don't think so. If your premise is that the pubkeys are known, their hashes are also known. Are we talking about a different signature type based on pubkey recovery here? Because then *unused* keys might remain unexposed for sure.

-------------------------

conicalflask | 2026-12-28 15:43:33 UTC | #297

Yeah, maybe I'm not communicating clearly.

My point is that a hash-based address scheme where you don't reveal the public keys until spend time *is* a hashlock (and a better one, at that).

Not worrying about public key exposure prior to spend time, and introducing a hashlock in script just gives the attacker advance opportunity to attack the public keys. If you attempt to exercise the hashlocked EC path in an environment where long-range attacks are possible, you're just hoping the hashlock dissuaded attackers. If you'd treated your public key as the hashlock preimage it is, they wouldn't have had advance opportunity.

A SHRINCS fallback does allow you to safely spend from either, on the assumption the preimage isn't revealed. But using a preimage other than the public key has all the same downsides as treating the public key as a hashlock preimage. Address reuse is still an issue, xpubs are still an issue, and now you have additional information to worry about at spend time.

It's not at all clear to me why you'd prefer this setup, other than the fact we call a public key 'public' (which we do *only* because it must be public to verify the signature; until there's a signature to verify, it needn't be public).

-------------------------

moonsettler | 2026-12-28 15:48:55 UTC | #298

[quote="conicalflask, post:297, topic:3789"]
My point is that a hash-based address scheme where you don’t reveal the public keys until spend time *is* a hashlock (and a better one, at that).
[/quote]

Okay, I strongly disagree. Anything that is normally exposed to a "watch-only" wallet, is not information people should rely on staying secret for their security assumptions.

This is why I very reluctantly arrived at the conclusion that explicit hash-locks are the only way to keep these assumptions with a somewhat comparable UX. Because they still gate, even if every detail the phone wallet has is leaked (which is always just one overnight exploit away).

-------------------------

rgrant | 2026-12-28 16:05:22 UTC | #299

I'd like to speak about scope creep and this threat:

[quote="AntoineP, post:37, topic:3980"]
pseudo-migrated outputs

[/quote]

In case that reply-to link isn't obvious, this is Antoine quoting, in message https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/280 above, his writing in another thread: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/37.

For readers just arriving, let us carefully define Pseudo-Migrated Outputs:

* Hashstone addresses starting with `bc1z` that were created by wallet software fraudulently incapable of completing either a `secp521r1` or a `SHRINCS` spending path.

The technical point above justifies for Antoine the following concern:

[quote="AntoineP, post:280, topic:3789"]
Far from being a hedge, i believe this approach increases the likelihood of the worst outcome i described above: Bitcoin becoming systemically vulnerable to a break of *either* curve.

I believe our main point of contention really is whether the security of secp256k1 underpins long term trust in Bitcoin, i.e. whether erosion of the trust in that security is a systemic risk for Bitcoin.

[/quote]

And here is Pieter's take on that:

[quote="sipa, post:1, topic:3789"]
it is useful to be able to observe on chain what funds have actually moved to the stronger cryptographic assumptions. Specifically, it means that any address starting with “bc1z” will mean “safe against a weakened secp256k1”.

[/quote]

An here is Jonas Schnelli over in https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/34

> Agreed that Hashstone doesn’t lower the ceiling (users can still construct the exact same P-521/SHRINCS outputs). What it lowers is the floor of what bc1z itself guarantees.
>
> Similar to TLS 1.3 intentionally dropping legacy ciphers even though TLS 1.2 was a superset,… the point isn’t denying capability, it’s establishing a clear minimum baseline for the new output type rather than relying on wallet defaults.

Which I called a survillance argument in a reply: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/37

First, let's just brush aside the problem of knowing whether open source wallets are implementing this correctly or not.  They are going to get oversight.  Like, if you think @shinobi is coming in hot now, consider him in full attack mode:

[quote="shinobi, post:193, topic:3789"]
\[I'm confident the protocol layer is not the right layer to solve wallet implementation problems\] Because myself and \~all the other Hashstone proponents will tear the heads off of any team that doesn’t \[implement Hashstone with proper PQ exits\]. It will be my personal mission to drive out of business any hardware or software team that attempts to ship something that will push users into defaults like secp256k1 alone without ensuring the users know what they are opting into, and that the wallet is capable of ensuring (at least with basic on-chain wallets) that public keys are handled safely.

[/quote]

I also think it's "fighting the last war" to consider lazy/overworked wallet and custodian devs the adversaries this time around, because if you give a dev a clear protocol definition, their clankers :robot: will clank it out in a day.  And if they don't, our clankers will find them.

We know that certain exchanges have been recalcitrant about optional upgrades in the past, and this makes an impetus for surveillance understandable.  Today there are larger entities holding more bitcoin than ever before, which also makes it understandable to consider this a higher risk.  However, I believe it's *scope creep* for bitcoin-devs to optimize consensus for even this benign surveillance.  You don't have to be the people to solve *that part* of this problem.  Large actors with fiduciary responsibility are responsive to their beneficial owners, even if that requires some harassment from the rest of the "economic majority".

To be more clear about the downside of what I'm calling "scope creep", Bitcoin script has the opportunity to enable new capabilities in future upgrades, and I reject the idea that any Bitcoin script that could have a footgun should be ruled out.  (Thank goodness [`OP_TRUE`](https://blockstream.info/address/bc1qft5p2uhsdcdc3l2ua4ap5qqfg4pjaqlp250x7us7a8qqhrxrxfsq2gp3gp) sets the precedent here!)  It is legitimate for bitcoin-devs to consider the balance of incentives with new capabilities, but on that matter users are already well incentivized to care about their money and empowered to act; they have plenty of choices for open source software and reputable providers, exchanges, and custodians. For those that must rely on advice to steer clear of scams, the advice *will be plentiful* and it's harmful to set a precedent that advice comes only from the authority of devs whose BIPs are accepted.

Consider also that no matter how perfect a migration new address types can offer, there are going to be about 2.3 million bitcoin with exposed `secp256k1` pubkeys that are going to linger on-chain.  That makes all the over-optimizing totally hollow.  Were a current catastrophic precomputation attack *or any later post-quantum attack* able to move UTXOs quickly, that amount of persistent float on the marketplace would not kill the operation of Bitcoin, but everyone alive in this generation should consider it about the same risk as losing the last ten years of market trust.  It's simply absurd to worry about some hypotherical criminally negligent custodian attacking 0.5% of helplessly under-informed users in the meantime.

So I call on all the Waystone coauthors (and especially the brave souls participating here as quoted above) to publicly declare their agreement or disagrement with the following:

* (a) Bitcoin script engineering MUST NOT optimize for surveillance of adoption;
* (b) a consensus address format MUST NOT consider as "in-scope" the task of outsmarting recalcitrant exchanges and fradulent wallets; and
* (c) it is sufficient that in a Hashstone `secp256k1`-optional setting, the rest of us (the "economic majority") MUST harass all wallet devs and custodians (exchanges, ETFs, public companies with bitcoin reserves, and banks) to prove to us that they implemented the spec correctly, by making `secp521r1` and `SHRINCS` outputs a *user's choice* to engage at any time, when not already the default.

-------------------------

AntoineP | 2026-12-31 20:23:17 UTC | #302

Sorry for the late reply Adam, i was heads down working on getting our BIP drafts and https://delvingbitcoin.org/t/waystone-updates/4108 out. I think this topic is still worth exploring.

[quote="AdamISZ, post:287, topic:3789"]
What is *your* definition of systemic risk?
[/quote]

Pretty much the one you gave. A risk whose materialization threatens the viability of the system as a whole, rather than merely harming the individual participants directly exposed to it.

[quote="AdamISZ, post:287, topic:3789"]
The option to be safe existed and was made abundantly clear. Those that chose to not follow it lost money, let’s say. Price turbulence is possible but because the option for safety exists, systemic risk?: No.
[/quote]

I think your exploration focuses too much on the actual theft event. Unless the break is sudden and unexpected, i would expect an irreversible loss of confidence to materialize well before widespread theft occurs. If it actually comes to widespread theft, it is more likely than not we *already* are in a world in which the loss of confidence has not materialized.

The issue i perceive with the erosion of trust in the cryptography securing the vast majority of coins in a currency, and i believe Pieter has made this point before on the ML, is anticipation. Long before any theft has occurred, individuals may anticipate that others will become increasingly reluctant to hold the currency. And nobody wants to be the last to hold a currency, since its monetary value derives from others' willingness to accept it in exchange for goods and services.

As individuals become less willing to hold the currency, it becomes less useful as a currency to everyone else, further reducing their willingness to hold it. This is the self-reinforcing loss of confidence i'm worried about.

Now, clearly the lack of an alternative security mechanism reinforces that concern. And it may be that simply offering a secure alternative (as in, it being widely available to users, not merely present in consensus) is enough to reduce that systemic risk to the level of some others we can't influence. But i don't think it is, you also need the vast majority of users of the currency to stop relying on the weakening security mechanism.

If a part of the Bitcoin userbase were to lose their savings due to a weakness in a fundamental security primitive of the system, it would cast significant doubts on Bitcoin's reliability as a currency. If the share of users affected is large enough (in number of individual users, not in units of the currency) i believe this loss of trust in the system will essentially relegate Bitcoin to the level of an altcoin. Something that may well have useful properties for a temporary use, but not something reliable enough to be a global monetary system.[^1] And there is no reason to assume that confidence would ever be recovered.

This is what people would anticipate. As the prospect of widespread theft becomes more credible, actors would increasingly diversify away from Bitcoin. At some unknown and unpredictable threshold, this could turn into a spiraling loss of confidence in the system. Gradually, then suddenly, as they say. Unfortunately, that cuts both ways.

I'm aware that's a more general point about trust in the Bitcoin system. That's not an exact science, and trust is affected by many factors outside our control: FUD, hacks, etc. Of course, nearly two decades of smear campaigns against Bitcoin have affected the general public's perception of its reliability, but i hope we can agree that people actually losing their savings would have a much greater impact. Similarly, with hacks, it's one thing for a group of users with a common characteristic (users of the same exchange, wallet or hardware signer) to lose money. It's qualitatively different when the theft is widespread and the only thing these users have in common is Bitcoin itself.

It's also not a black and white thing. As a thought experiment let's consider an extreme scenario in which 1) a secure alternative exists and is widely available, 2) for some reason there is exactly one victim of the weakening cryptography per month. If these bounds on the attack were fully known in advance, i would be hard pressed to argue this may lead to trust in Bitcoin collapsing in anticipation.

I don't think anybody can say for sure which realistic scenarios would result in an irreversible loss of confidence in Bitcoin. But given what is at stake, we shouldn't bet on it not happening, and make choices that minimize that systemic risk on every occasion we have.

[quote="AdamISZ, post:287, topic:3789"]
\[1\] Going off what @sipa has said in this thread and earlier mailing list threads etc. I can see that *he* thinks systemic risk can come from the instability of the pressure to freeze or somehow change consensus w.r.t. large amounts of stealing, so that this design is focused on preventing that. The main reason I doubt this logic is because by far the biggest chunk and most controversial “freeze debate” is the old bare p2pk coins.
[/quote]

I'm not sure that quite captures Pieter's position, but i'll let him speak for himself.

[^1]: Interestingly, i believe much the same would happen should a freezerfork win in the market. https://antoinep.com/posts/quantum_risk_mitigation/

-------------------------

AdamISZ | 2027-01-01 14:40:53 UTC | #303

[quote="AntoineP, post:302, topic:3789"]
I think your exploration focuses too much on the actual theft event. Unless the break is sudden and unexpected, i would expect an irreversible loss of confidence to materialize well before widespread theft occurs. If it actually comes to widespread theft, it is more likely than not we *already* are in a world in which the loss of confidence has not materialized.

The issue i perceive with the erosion of trust in the cryptography securing the vast majority of coins in a currency, and i believe Pieter has made this point before on the ML, is anticipation. Long before any theft has occurred, individuals may anticipate that others will become increasingly reluctant to hold the currency. And nobody wants to be the last to hold a currency, since its monetary value derives from others’ willingness to accept it in exchange for goods and services.

As individuals become less willing to hold the currency, it becomes less useful as a currency to everyone else, further reducing their willingness to hold it. This is the self-reinforcing loss of confidence i’m worried about.
[/quote]

OK interesting. I always saw it in two ways: 1/ if there's nowhere reasonable to hide for normal users, then the system is fully broken and what you describe above is one important aspect of the way it's broken: a loss of trust that spreads further than the direct victims 2/ if there's somewhere reasonable to hide and an appreciable fraction of coins and/or users don't, *either* because they're dormant/dead etc, *or* because they assessed risk totally wrong and lost money because of it. This 2/ is where I think I disagree with both of you and some other people. This is an extremely turbulent scenario; *some* will lose confidence, sure, but people lose confidence for all sorts of reasons, but if there *is* somewhere to move to where the cryptographic primitives are not broken and your money can't get stolen, it's really quite different. There's no point worrying about that fraction of users who judged badly and lost coins due to not migrating too much as a systemic risk. This is **if** an upgrade was provided and they chose not to use it, and had some reasonable time to migrate[1].

Maybe a concrete example illustrates our point of difference. Alice wants to pay Bob; Alice has 521 protected coins, but Bob's sPK is 256. Alice pays Bob; the transaction is safe, but Bob's coins get stolen. The argument is: 'well if I can't trust everyone else is using sound crypto then I can't use it as a currency properly' (and then the trust reverberations). It's true but the problem with that argument is that you're stretching too far in terms of what you can expect of the system. If I pay a p2sh i can't know if the script is safe. If a bunch of active users are choosing 256 and I don't think it's safe, I might not like that, at all, because i see a 'boom' event on the horizon, but ... it's something I can't control, how other people protect themselves, or not.

In actual fact the beautiful thing about what we do is that these decisions get made in public: wallet developers set sPK choices and at best only offer users a couple of possibilities, because users can't understand this stuff in detail. And those wallet decisions are scrutinized, heavily. This is the right way to get the blend of user empowerment and user safety.

[1] Just to expand a little: The case where there isn't enough time to migrate is kind of between 1/ and 2/ : there's no point pretending that that's anything other than a disaster that indeed, shatters confidence *generally* because if a disaster happens once, it can happen again. But the basic principle of 2/ is that the system still *exists* if there is a safe way to authorize transactions, even if a huge chunk of people for all kinds of reasons, didn't choose to start using it. You can call that scenario (2) still 'systemic' if you like, but I think it stretches it.

-------------------------

Jkk | 2027-01-01 15:02:55 UTC | #304

[quote="AdamISZ, post:303, topic:3789"]
In actual fact the beautiful thing about what we do is that these decisions get made in public: wallet developers set sPK choices and at best only offer users a couple of possibilities, because users can’t understand this stuff in detail. And those wallet decisions are scrutinized, heavily. This is the right way to get the blend of user empowerment and user safety.

[/quote]

Isn't this a just the old shoving the responsibility to someone else? Why the wallet devs should censor what the user can do with the protocol?

[quote="AdamISZ, post:303, topic:3789"]
but people lose confidence for all sorts of reasons,

[/quote]

This is whataboutism.

-------------------------

