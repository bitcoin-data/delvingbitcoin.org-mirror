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

