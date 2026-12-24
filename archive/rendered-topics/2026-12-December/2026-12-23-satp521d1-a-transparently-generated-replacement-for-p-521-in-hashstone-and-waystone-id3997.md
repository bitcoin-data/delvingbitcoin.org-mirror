# Satp521d1: a transparently generated replacement for P-521 in Hashstone and Waystone

bkeroack | 2026-12-23 22:24:04 UTC | #1

Hashstone and Waystone both add a 521-bit curve as the large-ECC fallback, and both pick NIST P-521. I'd like to propose a different curve for that slot: **satp521d1**, *y*² = *x*³ − 3*x* + 167884 over the same field, *p* = 2⁵²¹ − 1.

**What stays the same**

* Same field and same *a* = −3, so every field and point operation costs the same and existing P-521 arithmetic carries over.
* 66-byte keys, cofactor 1, a 521-bit prime order (rho ≈ 2²⁶⁰).
* Plain Schnorr over a short Weierstrass curve: BIP340-style signing, MuSig2 and BIP32-style tweaks work unchanged.

**What changes**

* **Where *b* comes from.** P-521's *b* is derived with SHA-1 from an unexplained seed. satp521d1's *b* is the smallest positive integer for which both the curve and its quadratic twist have prime order. Anyone can rerun the search. It is the same rule as the Bos–Costello–Longa–Naehrig NUMS curves (ePrint 2014/130), and talks from that work list *b* = 167884 for this field. I found that after deriving it, so the two searches check each other. The generator is the point with the smallest *x* (*x* = 4) and even *y*.
* **Twist security.** P-521's twist order has the small factors 5 and 7, which leaves a twist rho of roughly 2²³⁰. satp521d1's twist order is prime, so its twist rho is also about 2²⁶⁰.
* **No points with *x* = 0.** P-521 has two.

The draft includes ECPP certificates for the primality of *n* and of the twist order. Like P-521, the curve has *j* ≠ 0, so it sits outside secp256k1's *j* = 0 class. Its CM discriminant is about 2⁵²³ and fully factored.

**Cost**

Neither curve has an endomorphism, so verification is several times the cost of secp256k1 on both. In [libsatp521d1](https://github.com/epochbtc/libsatp521d1) (portable C, verifying with the 2D half-GCD method of Antipa et al.), key parsing plus verification measures 4.65–5.54× a BIP340 check across four CPUs on GitHub's runners. In the same jobs, libsecp521r1's own benchmark measures 4.87–6.04×, so libsatp521d1 takes 5–13% less time. That difference comes from the implementation, not the curve: a point operation costs the same on either.

I'd charge each check a validation weight of 277, which is 50 × the worst measured ratio, so a block full of these checks can't take longer to validate than today's worst case. Each check adds only 201 bytes of witness, so the BIP342 budget falls short: a single-key P2MR spend needs 22 bytes of padding, and each further check in a multisig needs 76. This question is separate from the choice of curve and applies to P-521 just as much. (I gave a weight of 364 in the Hashstone thread. The 2D verification has landed since.)

**The trade-off**

What P-521 has that satp521d1 doesn't is fixed-parameter hardware support. As Jonas Schnelli pointed out in the Hashstone thread, though, the support in @arbedout's HSM survey is for P-521 ECDSA (11 of 13 devices), and none of the 13 does P-521 Schnorr. Either curve needs new firmware. A device that takes explicit curve parameters, or has a generic prime-field engine, can run satp521d1 as well.

Signatures are also one byte longer: 132 bytes, against the 131 in Hashstone's description.

**Code and spec**

* BIP draft: https://github.com/epochbtc/bips/blob/575dd41d141ff2c92be7b8903bf6e15c4a988d57/bip-satp521d1-tapscript.md (33 test vectors)
* C library with Schnorr, MuSig2, ECDH and tweaks: https://github.com/epochbtc/libsatp521d1
* Rust crate, C-backed with an optional pure-Rust backend: https://github.com/epochbtc/satp521d1-rs

Swapping it in changes the curve constants and the signature encoding. The opcodes, script rules and output type stay as they are. Is anything about P-521 specifically, beyond the ECDSA hardware support, a reason to prefer it?

Separately, I'd add Decaf448 (RFC 9496) as a middle step between secp256k1 and satp521d1: about 2²²³ security with 56-byte keys and 112-byte signatures, at 4.23–4.96× a BIP340 check (weight 248). Draft: https://github.com/epochbtc/bips/blob/575dd41d141ff2c92be7b8903bf6e15c4a988d57/bip-decaf448-tapscript.md

-------------------------

HypnoKitty | 2026-12-24 01:58:11 UTC | #2

You mention that P-521’s coefficient *b* was derived from an unexplained seed, but Claude solved that mystery back in October:

[Anthropic — Claude reveals ECDSA curve origins](https://www.anthropic.com/research/ecdsa-curve-origins?utm_source=chatgpt.com)

It determined that the P-521 seed was generated using the standard C library’s `lrand48` pseudorandom number generator, initialized with a Unix timestamp, specifically:

* **Timestamp:** August 8, 1997, 01:12:04 UTC
* **Unix timestamp:** 871002724
* **Candidate:** 1,136
* **Resulting seed:** `D09E8800291CB85396CC6717393284AAA0DA64BA`

This matches the published seed in [SEC 2, Section 2.6.1](https://www.secg.org/sec2-v2.pdf?utm_source=chatgpt.com).

-------------------------

rysk | 2026-12-24 02:34:29 UTC | #3

(post deleted by author)

-------------------------

rysk | 2026-12-24 02:34:57 UTC | #4

This still leaves unanswered questions, according to the link you posted

1. Why that timestamp? All (but one) of the curves generated use different timestamps over the course of a year.
2. The 256 bit curve uses the second prime candidate, why did they skip the first?


Sure, they could have set the RNG seed to the current timestamp and just used whatever it spat out, but whos to say those specific timestamps weren’t chosen because of an inherent weakness to the first prime candidate they spat out.

-------------------------

HypnoKitty | 2026-12-24 03:13:49 UTC | #5

[quote="rysk, post:3, topic:3997"]
1. the course of a year.
2. The 256 bit curve uses the second prime candidate, why did they skip the first?

Sure, they could have set the RNG seed to the current timestamp and just used whatever it spat out, but whos to say those specific timestamps weren’t chosen because of an inherent weakness to the first prime candidate they spat out.

[/quote]

Filippo Valsorda addressed these arguments in the post linked below.  Bottom line: the timestamps fall within the expected historical development period, between May 1997 and April 1998 and given these date constraints, the resulting options make deliberate backdoor creation implausible.  But he explains it better.

https://words.filippo.io/seeds-solved/?utm_source=chatgpt.com

-------------------------

gmaxwell | 2026-12-24 07:11:22 UTC | #6

[quote="rysk, post:4, topic:3997"]
2. The 256 bit curve uses the second prime candidate, why did they skip the first?
[/quote]

What is the relevance of P256 here?

[quote="bkeroack, post:1, topic:3997"]
Neither curve has an endomorphism, so verification is several times the cost of secp256k1
[/quote]
GLV is a fairly modest speed difference, not 'several times', so this doesn't follow. Slowdown is expected due to larger field and larger group.

Fortunately most ECC code is indifferent to b so most of a truly optimized 521r implementation would work here. If not for the extreme use of computing G multiplies, and a need to know the order an implementation could potentially be b-value agile!

Twist security is close to irrelevant in bitcoin  as an x-only ladder is more or less only useful for ECDH, and IIRC these curves don't have a particularly efficient x-only ladder.  If you're not x-only then you're not free from decompressing (which guarantees you're on the right group) or validating because if you take arbitrary x,y you can end up on arbitrary groups of small order. For j-inv=0/1728 curves there are only a small number of isomorphism available, so it could be possible to choose the field to make invalid point attacks infeasible but obviously those curves have other issues.

In any case requiring that both be prime is an incredibly limiting requirement which I don't recall ever seeing before, and one might worry that it could imply some other undesirable property, and so the addition of it could be a potential attack vector for a very mathematically sophisticated attacker.

(order of the group + order of the twist = 2^522 exactly.. so the numbers are compliments in binary, weird)

More generally I question the wisdom in specifying new curves at a time when our understanding of the conditions around ECC security is rapidly changing. A week ago, I cautioned against new GLV curves only to get insistence that the extra structure was of limited security impact, only to have the (galactic)  L_(1/2) attacks come out a few days later that showed very significant speedups for GLV.

**EDIT**: One piece of good news: w-521-mers https://www.microsoft.com/en-us/research/wp-content/uploads/2014/02/curves.pdf

-------------------------

