# Qsecp512k1: A 512-bit alternative to P-521 for Bitcoin

kryptomacht | 2026-12-26 21:30:37 UTC | #1



Hello Bitcoin community,

MORFMOD has officially released **qsecp512k1, Schnorr512, SHA-512 integration and libqsecp512k1** under the MIT license, including mathematical certificates, formal Lean 4 proofs, benchmarking tools and verification tests.

https://github.com/evtrapper/qsecp512k1

I still recommend keeping secp256k1. However, if Bitcoin is going to adopt a larger elliptic curve, I believe we should seriously consider one built upon the same mathematical foundation Bitcoin has successfully used for nearly 18 years.

Both secp256k1 and qsecp512k1 use the same equation:

**y² = x³ + 7**

We have preserved that mathematical simplicity while constructing an entirely new 512-bit prime field with a 512-bit prime group order and a cofactor of one.

| Property | secp256k1 | qsecp512k1 | P-521 |
|----|----|----|----|
| Field size | 256 bits | 512 bits | 521 bits |
| Classical security target | 128 bits | 256 bits | 256 bits |
| Public key | 32 bytes | 64 bytes | 66 bytes |
| Schnorr signature | 64 bytes | 128 bytes | 131 bytes |

Our testing has demonstrated faster signature verification than the P-521 implementations we benchmarked against, while also providing smaller public keys and signatures. Keep in mind that our benchmarks include **qsecp512k1, Schnorr512 and SHA-512 together**, and I would hardly consider libqsecp512k1 fully optimized. There is still considerable room for improvement. I also personally prefer the simplicity and transparency of Bitcoin’s existing curve design over the NIST family of curves, why take a risk? 

This project was made possible through our earlier research into qsecp1024k1 approximately six months ago. We will continue extensively testing our implementation and welcome independent review. The mathematical proofs are publicly verifiable, although an independent implementation security audit remains outstanding.

Everything is freely available to the Bitcoin community with the MIT license.

**If Bitcoin is going to adopt a new elliptic curve, why abandon the mathematical design that has served Bitcoin so well since its inception?**

-------------------------

dplusplus1024 | 2026-12-26 22:05:47 UTC | #2

Better to use a curve without the GLV endomorphism.

[quote="gmaxwell, post:12, topic:3559"]
As one of the authors of libsecp256k1 I would strongly recommend against this. The K1 curves are a very special degenerate kind of elliptic curve which has MUCH more algebraic structure.

[/quote]

-------------------------

kryptomacht | 2026-12-27 02:18:35 UTC | #3

I have a lot of respect for Greg Maxwell, but he is using his reputation without presenting any real evidence as the means for his argument. In the security world, he is advocating for trading away proven & known security for unknown & untested security. We know what secp256k1 & qsecp512k1's GLV speed up is and it only costs around 1 bit of nominal security.

P-521(secp521r1) still has a GLV, but the "unknown to the public" part is the speed up factor among many other characteristics of that curve. I just think it's prudent that the conservative side of Bitcoin that doesn't want to take a risk on implementing a curve that allegedly has a NSA trap door  be heard & now we have an alternate & viable solution.

Additionally there is no evidence or proof that exists in the world that secp256k1 has been damaged, weakened, or anything of the sorts, only evidence that speaks to the overwhelming strength, robustness & battle proven nature of secp256k1.

Besides, there has never been a break on any Koblitz curve that's standardized(secp256k1, qsecp512k1, etc).

-------------------------

dplusplus1024 | 2026-12-27 04:42:51 UTC | #4

[quote="kryptomacht, post:3, topic:4040"]
P-521(secp521r1) still has a GLV,

[/quote]

That's not true. There are a lot of other things in your response that are also wrong, but I can't be bothered to address them all.

-------------------------

kryptomacht | 2026-12-27 05:05:04 UTC | #5

ah, the endo ring is what I meant, but it really means nothing in any case because it's 1 bit of security. This is a non factor in security because there are like 100 different things that all can deduct a bit of security from any cryptographic primitive and/or protocol. This isn't even exclusive to elliptic curve cryptography either, it impacts cryptography across the board. 

For anybody to really even mention the GLV as a reason to not choose a curve is like not drinking water because you can choke on it & die. That's how trivial it really is, but sure I had a brain fart & said GLV instead of endo ring. 

If there are other parts wrong about my post, what are they?

-------------------------

gmaxwell | 2026-12-27 14:21:11 UTC | #6

As predicted, all of the now disclosed subexpoential attacks benefit tremendously from the endomorphism.  These attacks are still galactic, to be clear, but it's a pretty good demonstration that the enormous increase in structure is useful for attacks.

E.g. https://hexagonmath.org/2612.07001v1

(don't believe concrete costs and crossovers, the accounting is dubious in all the recent papers.)

[quote="kryptomacht, post:5, topic:4040"]
it really means nothing in any case because it’s 1 bit of security
[/quote]
It's a bit over 1 bit of security loss used in the simplest way with a plain rho attack-- but if a rho attack were the attack of interest there would be nothing to discuss because a ~256 bit curve is not practical to attack with rho.  To be concerned with upgrading at all we have to be worried about something that isn't rho.

To get that endomorphism the curve has to be a very special degenerate shape, which adds a lot of symmetry to it.

There is another family of endomorphism which was popular in curves in decades past, the one in binary-field curves (also, confusingly, called Koblitz curves)-- which resulted in better-than-rho attacks that obliterated their security and we don't talk about those curves anymore, but those attacks don't work on prime field curves.  Similarly, curves over low degree extensions (popular in pairing crypto) have been subject to advancing attacks in recent years that have significantly eroded their security and necessitated bigger and bigger curves.

So it's somewhat surprising that the special structure of CM curves hasn't been a problem before now, and not at all surprising that they make a big improvement in the recently made public subexponential attack.

Will those attacks ever be made non-galactic and beat rho on k1?  No idea. But I can't fathom why someone would want to introduce a new GLV curve *now* when their security story has never been less clear. (or even generally introduce any new curve).

[quote="kryptomacht, post:3, topic:4040"]
he is advocating for trading away proven & known security for unknown & untested security
[/quote]

I'm what? No. the conservative thing to do us use k1+r1 hybrid.  Pulling some curve out of you AI's posterior is not an example of "proven and known".  521r1 is something like three decades old and has *extensive* academic analysis. And if you're using it along side k1 you're not worse off even if the current fire drill is an audacious sabotage attempt.

Is it possible that there is something unknown-- sure that applies to anything. But it applies less to things that have been extensively studied, and applies more to something that is brand new.

[quote="kryptomacht, post:3, topic:4040"]
P-521(secp521r1) still has a GLV,
[/quote]
Its j-invariant is not 0 or 1728.  It's not a question of the endomorphism being there but not being known, the group lacks that symmetry so it isn't there at all.

-------------------------

moonsettler | 2026-12-27 16:17:37 UTC | #7

What @gmaxwell is trying to say with too many words: nobody is going to take a closer look at your homecooked curve. This is a foolish endeavor and a waste of everyone's time.

-------------------------

HypnoKitty | 2026-12-27 19:49:29 UTC | #8

[quote="kryptomacht, post:3, topic:4040"]
I just think it’s prudent that the conservative side of Bitcoin that doesn’t want to take a risk on implementing a curve that allegedly has a NSA trap door be heard & now we have an alternate & viable solution.

[/quote]

Wondering if you're aware that Claude discovered the provenance of the NIST curve seeds (they were generated using a standard pseudorandom number generator initialized with Unix timestamps corresponding to the historical period during which the curves were developed) and that according to Filippo Valsorda, the guy who offered the bounty for finding the seeds' origin, this effectively rules out the possibility of introducing a backdoor: [Valsorda — The NIST Elliptic Curves Seeds Bounty Has Been Claimed](https://words.filippo.io/seeds-solved/?utm_source=chatgpt.com)

-------------------------

gmaxwell | 2026-12-28 04:26:26 UTC | #9

[quote="moonsettler, post:7, topic:4040"]
This is a foolish endeavor and a waste of everyone’s time
[/quote]

Exploration and learning is good!  Advocating people count on this? ... bad.

Aside, failing to clearly publish the actual parameters and selection criteria basically guarantee that a large swath of experts certainly won't even glance at it.  They're not going to go dig it out of the code base, especially since it's become so easy to hide malicious stuff in build scripts.

I saw in some tweets about this that the authors haven't even fully factored the quadratic twist -- I would have just gone and done it for the authors (don't send a laptop to do a cluster's job) but short of extracting the curve parameters from the code I didn't easily find them.  Their personal ECM failure is suggestive but not a proof, and at the 500 bit size there is just no need to depend on suggestions, I can just factor anything at this size.

-------------------------

