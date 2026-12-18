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

panicfarm | 2026-12-18 10:24:14 UTC | #27

(post deleted by author)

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

deuteragenie | 2026-12-18 08:21:16 UTC | #31

Thank you Peter and the team for listening and taking into account the concerns expressed on the previous proposal.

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

Specter1 | 2026-12-18 11:24:55 UTC | #38

(post deleted by author)

-------------------------

FutureofMoney | 2026-12-18 11:38:48 UTC | #39

Compared to the many of you commenting on here, I'm an absolute cryptographic novice and greatly appreciate the work of those involved. I do however care deeply about Bitcoin and what it represents and see it as strongly important for the future of the world.

What I think is very important to voice though (although I fit into this category myself), is I am seeing many extremely new profiles on here (created in the last 4 weeks) pushing strongly for changes as presented to be pushed through as they are and commenting against (including downvoting) many who are voicing what I consider on the balance to be valid questions and concerns with proposed updates, including commenting against those wanting retention of greater secp256k1 -linked functionality. Some of the comments read strongly like AI posts too, being upvoted almost solely by other brand new accounts. To me that is concerning and I think those who have provably been involved here for a lot longer than those of us newer commentors would do well to consider this.

On the balance of risks, my view (as someone less technical than most on here, but with a lot of reason to care) is that the quality of any changes and proposals matters an exponential amount more than the speed of them. If we have major governmental entities not bringing forward shifts off of secp256r1 infrastructure before 2030-2035, then despite what Google/Cloudflare and other entities are hinting at/proclaiming, then I'm personally highly skeptical of the exact urgency of these proposals. As someone well versed in financial markets the coinciding of this with a broader tech/AI sell off and pressure is not to be ignored.

-------------------------

mzumsande | 2026-12-18 11:47:45 UTC | #40

(post deleted by author)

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

