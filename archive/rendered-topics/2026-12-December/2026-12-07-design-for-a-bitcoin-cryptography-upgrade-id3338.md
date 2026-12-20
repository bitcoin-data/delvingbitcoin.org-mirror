# Design for a Bitcoin cryptography upgrade

AntoineP | 2026-12-18 17:45:03 UTC | #1

**EDIT**: we updated our proposal based on the feedback we received in this thread, and in many other places. See [this post](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789).

---

Andrew, Cory, Greg, Jonas, Matt, Michael, Murch, Pieter, Tim and I have been collaborating closely with the intention of producing BIP drafts (with code) for a proposal addressing the recently [claimed cryptanalysis breakthrough](https://www.anthropic.com/news/joint-statement-cryptography). We would like to share a concrete high level design around these lines.

Bitcoin was created with a set of cryptographic assumptions, and none has ever been removed. Confidence in one of these assumptions, secp256k1's ECDLP, seems to be eroding today, which may undermine Bitcoin's value proposition. To address that, we propose a way to move to more conservative cryptographic assumptions.

We are not the only ones working on this. Building on the past few years of research and development towards a practical migration to PQ cryptographic assumptions, many in the technical community have been investigating appropriate responses and appear to be arriving at similar ideas. See for instance Laolu’s [recent post](https://gnusha.org/pi/bitcoindev/CAO3Pvs_sXvnAVzVbzUmhFggqbYe6jcc571g=YVacoKiDxAqPXQ@mail.gmail.com/) to the mailing list, and numerous discussions among experts on social networks.

Thus, we propose a Merkle tree of Tapscript-like Scripts (like P2MR), with [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md) as a cornerstone, and a P-521 (secp521r1) option to ease adoption.

SHRINCS is intended as a permanent foundation for Bitcoin’s signature security. P-521 complements it for as long as elliptic curves remain secure: it lets us maintain the properties of elliptic curves many of us rely on, such as small signatures, homomorphic key derivation (BIP32 xpubs and related schemes) and benefits from the community’s 15+ years of experience building on top of elliptic curves. For both options, a hybrid alternative is available that is additive with today's time-tested secp256k1. *(Edited)*

This combination addresses immediate concerns about the security of 256-bit elliptic curves while providing a conservative foundation for Bitcoin’s long-term security in the face of future advances in cryptanalysis and emergence of cryptographically relevant quantum computers. It is consistent with the [US government advisories](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) and the actions of [Google](https://blog.google/security/keeping-https-connections-safe-in-chrome), [Microsoft](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge) and [OpenSSH](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8).

### Details

We propose introducing an output type that commits to the root of a Merkle tree of scripts (like P2MR), with two different leaf versions available. Signatures in the first leaf version (PQC leaves) are either SHRINCS, a hybrid SHRINCS+P-521, or a hybrid SHRINCS+P-521+secp256k1. Signatures in the second leaf version (ECC leaves) are P-521 or P-521+secp256k1. ECC leaves may be disabled in a later soft fork if/when funds secured solely by P-521 are at imminent risk of being stolen, and this expectation is enshrined with a [Tripwire](https://gnusha.org/pi/bitcoindev/td8wPWxRVg0rQIdP41uibTvWuIoCvGYpvfX022TaDurf-qu1TMm1TmWogw-JTs4C7Mt-97cvJCBW66z4g-Vc2fsSoo-Qxfm8Lcnd384Uink=@wuille.net/) to disable that leaf version. Therefore wallets must provide a SHRINCS spending path to prevent funds from becoming unspendable if/when this soft fork is deployed or the Tripwire is tripped.

![new_output_design|601x500](upload://tvNBUXD3uQcIXQ3hcVE9NjyEOQR.png)

*(Edited)*

### Rationale

**Why P-521?**

P-521 is the largest standardized prime-field elliptic curve. Using a standardized curve reduces migration friction, which is critical to its success. [Recent discoveries](https://www.anthropic.com/research/ecdsa-curve-origins) revealed the origins of the curve’s parameters, making it exceedingly unlikely they were chosen with intentional weaknesses.

**Why not P-384 instead?**

Once relied upon, it is very hard to remove security assumptions from Bitcoin. We would rather err on the side of safety to reduce the likelihood of another migration in the short term. Given recent concerns about the security of elliptic curve cryptography, we believe the additional security margin offered by P-521 is warranted.

**Why not P-384 as an additional option?**

Given the availability of P-521, we do not believe the benefits of also supporting P-384 justify the added complexity and potential cost of coordinating its eventual disabling.

**Why add a Tripwire / an expectation of disabling for the P-521 spending path?**

This is a migration attempt to new cryptography, but we cannot assume in today’s climate that it will be the last one, as P-521 may be subject to CRQCs or breakthroughs in classical cryptanalysis. We have an opportunity however to make future upgrades less painful. By establishing an expectation that all P-521 uses come with an emergency SHRINCS-based branch, the aim is for the future Bitcoin ecosystem to have the option to disable the P-521 leaves without confiscation.

[Tripwire](https://gnusha.org/pi/bitcoindev/td8wPWxRVg0rQIdP41uibTvWuIoCvGYpvfX022TaDurf-qu1TMm1TmWogw-JTs4C7Mt-97cvJCBW66z4g-Vc2fsSoo-Qxfm8Lcnd384Uink=@wuille.net/) is a way to build that expectation into the consensus rules, so no ambiguity can exist about the fact that P-521 disabling is expected in case of a cryptographic break. It is not a security mechanism as it can only be triggered by a benign ECDLP breaker. Instead, it is a game-theoretical mechanism to incentivize usage that makes future upgrades easy.

**Does supporting disabling P-521 in this new output type means you support a general ECC disabling for existing output types?**

No, we consider that to be unrelated. This work is focused on, and limited to, making a new secure output type available. We do not take a stance as a group on the orthogonal question of “freezing” or burning vulnerable coins.

**Why add a hybrid option to the SHRINCS leaf?**

While we are very confident in the security assumptions underlying SHRINCS, wallet implementation problems are a concern. The fact that we are proposing adopting this on a short timeline does not help, and it is especially true in the case of its stateful usage. For that reason we believe it is advisable for implementations to have an option to safeguard using P-521 elliptic curve logic, which resembles today's cryptographic implementations much more closely.

**Why add the P-521 spending path as a separate leaf?**

The semantics of EC disabling are significantly easier to reason about when it works at the level of entire script leaves rather than individual opcodes. For more details, see yesterday’s [post](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288) on the topic.

**Why no secp256k1?**

Several of us previously advocated a post-quantum migration output type that retained a secp256k1 spending path, to be disabled if and when the CRQC threat materialized.

The rationale was to ease migration by allowing users to preserve their existing ECC-based workflows with a static SHRINCS key as backup. Disabling ECC-only spending paths within the new output type was considered a distant and uncertain prospect. This approach also rested on the premise of widespread adoption of the migration output type.

This rationale no longer holds in a scenario where secp256k1 security is weakened through classical cryptanalysis, which this proposal aims to address. The secp256k1 spending path could then need to be disabled shortly after its introduction, creating confusion, increasing the risk of errors, and complicating the ECC disabling process.

A P-521 spending path preserves much of the benefit originally sought through secp256k1: users can retain ECC-based workflows with a static SHRINCS key as backup.

**Why not ML-DSA or other standardized post-quantum cryptography?**

The recent breakthrough in lattice-based cryptography, and other non-hash-based post-quantum cryptographic systems’ relative youth, drives some concern that particular parameters we pick today might not be considered secure in the future. While we believe it will likely make sense to add other post-quantum cryptographic systems to Bitcoin in the future, picking a system and parameters for it today that we expect to be secure long into the future feels impractical, especially on a compressed timeline.

**Why SHRINCS?**

SHRINCS is hash-based: it is designed so that its security rests only on SHA256, which Bitcoin already depends on in fundamental ways. It produces up to 5,777-byte signatures, compared with 7,856 bytes for SLH-DSA-SHA2-128s. Signing and verification of this path matches FIPS 205 standardized algorithms, allowing post-quantum HSMs to sign Bitcoin transactions. Signers that can reliably manage state, can use an optimized signing path that produces signatures as small as 548 bytes.

**Why a P2MR construction instead of a Taproot construction?**

The design of Segwit forbids non-segwit outputs from having witness data and witness programs are limited to 40 bytes. As we intend not to offer secp256k1 signatures in this output type, a Taproot construction is not feasible. Using longer witness programs would either require a hardfork or new segwit-like soft fork including a new wtxid format, new P2P messages, transaction serialization, and more.

### Edits

2026-12-08: add a hybrid secp256k1 option to both leaf versions.

2026-12-17: add a link to Waystone, our updated proposal.

-------------------------

adiabat | 2026-12-07 23:43:29 UTC | #2

Question about the Tripwire part:

Would the tripwire for disabling the  this use a P-521 based NUMS point, or a secp256k1 one?

On one hand, if there an algorithmic break which allows secp256k1 to be computed, but P-521 to still be infeasible, then the tripwire should be P-521 based.  On the other hand, the confirmation of such a break could mean it's better to turn off the EC path and activate a different output type with (possibly) P-521 after the break is better understood.

Wondering what your thoughts are on that.

EDIT: I see in the image it says P-521 NUMS point, didn't catch that.  I guess since it's P2MR people can stop using the EC side whenever they want.  Then again if it's QCs we're worried about, P-521 might be broken only a little while after secp256k1, so triggering on the smaller curve might be safer.

-------------------------

sipa | 2026-12-07 23:42:29 UTC | #3

A P-521 NUMS point based Tripwire to disable the P-521 leaf type.

Tripwire is not intended as a security feature, but to set an unambiguous expectation that EC disabling will happen when the relevant ECC is broken. It isn't expected to trigger; the disabling should be done by the future ecosystem when they judge the threat to be too severe.

Canaries to observe progress towards a cryptography break are something else, but they don't need to live in consensus. Surely a demonstrated break of secp256k1 would immediately affect ecosystem sentiment around ECC in general.

-------------------------

roasbeef | 2026-12-08 00:11:46 UTC | #4

[quote="AntoineP, post:1, topic:3338"]
Signatures in the second leaf version (ECC leaves) are P-521. ECC leaves may be disabled in a later soft fork if/when funds secured solely by P-521 are at imminent risk of being stolen, and this expectation is enshrined with a [Tripwire](https://gnusha.org/pi/bitcoindev/td8wPWxRVg0rQIdP41uibTvWuIoCvGYpvfX022TaDurf-qu1TMm1TmWogw-JTs4C7Mt-97cvJCBW66z4g-Vc2fsSoo-Qxfm8Lcnd384Uink=@wuille.net/) to disable that leaf version. Therefore wallets must provide a SHRINCS spending path to prevent funds from becoming unspendable if/when this soft fork is deployed or the Tripwire is tripped.
[/quote]

Just to clarify, in the context of this proposal, would the second leaf have access to `SHRINCS`? As otherwise a wallet can't have a back up `SHRINCS` spending path if that leaf version doesn't permit access. 

If that's the case, then perhaps the two proposed leaf versions would be better expressed as:
  1. A leaf version wherein `SHRINCS` is the root cryptographic trust anchor. All signatures must either use the hash based scheme, or a hybrid version. 
  2. A second more permissive leaf version that gives wallets/users the option of which signature scheme(s) to rely on. By opting into usage of this second leaf version, the wallet/user implicitly accepts that ECC spends may be disabled in the future, and they should plan accordingly.


EDIT: nvm, I misunderstood the proposal: there's a single new segwit version, a wallet can therefore commit to _both_ leaves in an output to ensure they're protected from future flag days

-------------------------

sipa | 2026-12-08 00:15:36 UTC | #5

Right (on the edit). it's P2MR, you can have as many leaves as you want. The expectation would be that you have 0 or more ECC leaves, and (at least) 1 PQC leaf as an emergency backup in case the ECC leaves need to be disabled.

-------------------------

jamesob | 2026-12-08 00:21:26 UTC | #6

A lack of secp256k1 support in this proposed output type is very surprising. It prevents the strictly additive security of locking coins with both a known-good and foward-looking scheme.

If ECC is broken, secp256k1 will become a logical OP_TRUE, so there doesn't seem to be a lot of harm in adding it as an option for those who are wary of migrating wholesale to new schemes.

I would recommend adding secp256k1 as an option, otherwise I think many will be (rightfully) wary of migrating.

-------------------------

roasbeef | 2026-12-08 00:47:05 UTC | #7

P-521 is a prime order curve (like secp256k1) so IIUC the existing scheme we know and love like BIP-32, Musig2, etc -- should be able to be ported over. However AFAICT, the fact that the order of the curve is 521-bits makes things a bit awkward (no standard hash function for outputs that wide). 

For example, BIP-340 uses (tagged) SHA2 to derive the secret nonce (`k'`) for the schnorr signature. An updated version of BIP-340 would then need to use a larger hash function to retain the same level of security. However, even if SHA-512 is used there, the top 9 bits of the derived nonces would be zero. [PuTTY had a recent CVE where biased nonce generation allowed an attacker to recover a secret key after roughly 60 P-521 ECDSA signatures](https://nvd.nist.gov/vuln/detail/cve-2024-31497). We should take care to avoid such biases that may leak a secret key across signatures. 

Similarly, BIP-32 uses HMAC-SHA512 to split a secret value into a 256-bit key and chaincode. BIP-32 ported to P-521 would then demand a larger hash function output to maintain similar levels of security. 

May be jumping ahead a bit, but have y'all started to work through some of the details here caused by the slightly awkward order size of P-521? Perhaps it's as simple as inserting SHAKE256 (reducing as needed) where applicable to obtain arbitrary output lengths for our uses?

-------------------------

RobinLinus | 2026-12-08 01:05:55 UTC | #8

Before rushing into a consensus change, let's demand a zero-knowledge proof from Anthropic demonstrating that they've actually broken secp256k1 (see [this paper](https://eprint.iacr.org/2024/267)).

If they can't provide one, perhaps we should be more concerned about what's driving the rush in the first place.

More generally, we should set a strong precedent here: claims of cryptographic emergencies that are not accompanied by independently verifiable evidence should be treated as potential attacks on Bitcoin's social layer.

-------------------------

benthecarman | 2026-12-08 01:20:51 UTC | #9

Is there a reason to not do something like secp512k1? I understand it's not a standard curve but there does not seem much will in the community to activate a NIST curve even if the seeds are known. Using something closer to what bitcoin relies on today would make the transition much easier imo.

Also the trip wire seems "overcooked" for this? Disabling ECC for just this doesn't really change much for how much bitcoin can be stolen and regardless, wallets should be using both key forms so they can react. This only really seems to benefit multi party protocols where if ECC breaks you don't have to trust your counter party to steal with the hidden leaf that has vulnerable keys.

I would rather see something like secp512k1 and no trip wire unless there are strong arguments against.

Overall I do like the design and using leaf versions for this.

-------------------------

roasbeef | 2026-12-08 01:30:41 UTC | #10

[quote="benthecarman, post:9, topic:3338"]
Is there a reason to not do something like secp512k1? I understand it’s not a standard curve but there does not seem much will in the community to activate a NIST curve even if the seeds are known. Using something closer to what bitcoin relies on today would make the transition much easier imo.
[/quote]

One reason not to is that w/ P-521 Bitcoin would align with the broader internet. There're already smart cards, HSMs, etc -- that can sign/verify P-521. There're also many many RFC like [RFC 9380](https://www.rfc-editor.org/info/rfc9380/) we'd be able to draw from. For example, you'd be able to sign transactions with your Yubikey....kinda cool. 

As mentioned above in my reply, certain aspects of P-521 can make cryptographic protocol design slightly more awkward. They certainly don't appear to be insurmountable however. 

Either way, [I have a candidate here (just calling it Finney-512 now, as it isn't by Certicom/SECG)](https://github.com/Roasbeef/finneycurves/blob/41a059df945280752bc9578a394bfcdfa5e3d534/docs/wiki/curves/secp512k1-candidate.md).

From my PoV, the fact that the entire ecosystem would be able to use existing HSMs for the classical portion is a _yuge_ win. If we did a custom 512-bit curve we'd lose out on that. Making the transition far more difficult for exchanges, custodians, etc, etc.

-------------------------

cmd | 2026-12-08 01:50:40 UTC | #11

This design seems over-engineered. There's so many assumptions and opinions being made here.

There's no proof secp256k1 has been compromised. Why exclude it? Why replace it with a completely different type of curve? One that may have the same undisclosed vulnerabilities of P-256?

Why is the simple spending path forced into this complex hybrid construction? Most outputs don't hold enough funds worth attacking, even if secp256k1 is compromised. This design assumes ECC will disintegrate into nothing, therefore we need an elaborate tripwire scheme to switch atomically. Where does this assumption come from?

Also, who is going to pay to break a NUMS key when it doesn't hold any money to begin with?

It would be nice to fix taproot, so I am definitely for P2MR. Having SHRINCS as a signature type would also be nice. I don't think we need tripwires or a hybrid construction of signature schemes. If someone really wants this, they can write it as a spending script.

-------------------------

Specter1 | 2026-12-08 02:16:15 UTC | #12

Thanks for the design post. I'd like to ask about excluding secp256k1 from the new leaf versions, at least for the hybrid case.

1\. if a hybrid leaf requires both signatures, it is unforgeable as long as either scheme holds (as discussed in the earlier thread on combiners). A classical weakening of 256-bit curves is the motivation for P-521, but it only hurts a standalone ECC leaf. A SHRINCS + secp256k1 leaf would not be weaker for that reason.

2. Code risk: libsecp256k1 is already in consensus, heavily audited, and supported by existing hardware. P-521 verification would be new consensus code, new libraries and new firmware, on top of SHRINCS itself
3. User choice: some users will not lock coins under a purely new scheme and want the long-tested one alongside it. Disallowing that makes migration harder, not easier.

Questions: what is the rationale for disallowing secp256k1 in hybrid leaves? Is there a failure mode where SHRINCS + P-521 is meaningfully safer (for example a joint failure of SHRINCS and 256-bit curves)? Would the authors consider a third leaf type, SHRINCS + secp256k1, next to the existing two? The tripwire semantics would not change, since the hybrid leaf is not the one that gets disabled.

More generally, even for the standalone ECC leaf, I'd like to understand the case for P-521 over secp256k1 with the same tripwire. If it is insurance against a classical attack on 256-bit curves, how likely do the authors consider that scenario, and is it worth new consensus code, new hardware support and the loss of key aggregation?

Concretely, one option that keeps the number of leaf versions unchanged: (1) P-521 alone for cheap spending, (2) SHRINCS alone, (3) SHRINCS + secp256k1 as the hybrid, so users who want it can pair the long-tested scheme with the forward-looking one.

Thank you

-------------------------

Jane | 2026-12-08 02:03:09 UTC | #13

Suppose secp256k1 is vulnerable to attack: then simply provide an opt-in upgrade path for users to migrate to a PQ solution. If they want their coins secured they will upgrade, if not then they choose to be willfully at risk of losing their sats.

It's really that simple, all this convoluted nonsense stinks of malicious intent otherwise.

-------------------------

Chris_Stewart_5 | 2026-12-08 03:25:59 UTC | #14

## Tapscript

My understanding of why we aren't preserving the taproot tweaking structure in [BIP341](https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0341.mediawiki#constructing-and-spending-taproot-outputs). SHRINCS seems to support [tweaking](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md#tweakable-hash-functions). My first thought was we can just keep the tapscript tree structure and just switch out the parts using ECC in place of the tweaking that SHRINCS supports. However SHRINCS keys are [48 bytes in size](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md#shrincs-keys) .

> The design of Segwit forbids non-segwit outputs from having witness data and witness programs are limited to 40 bytes.

If so, is it possible to just hash the SHRINCS key to get us back to the segwit format?

## Key path

If I understand the design correctly, there seems to be a key path similar to tapscript's with a SHRINCS key rather than a secp256k1 key. It may be wise to force this to be a stateless key to KISS. If users care about signature size and fee efficiency let them do it in the internal merkle tree.

Also, thanks for putting this together!

-------------------------

weikengchen | 2026-12-08 03:42:46 UTC | #15

I feel that for multiple devices holding the same key, the best approach to avoid nonce reuse for FXMSS seems to be simply creating a P2MR with multiple PQC leaves where each device uses one exact PQC leaf and does not allow more than one device to share a leaf. 

I think this is covered by the current design, but it can be a recommended way of using it.

-------------------------

rijndael | 2026-12-08 03:47:01 UTC | #16

how much independent cryptanalysis has SHRINCS seen so far? the SPHINCS family has had a decade+ of scrutiny, and along the way people found attacks that called into question the claimed security of some earlier parameter sets. SHRINCS is built from well-understood *parts*, but there’s some novelty in how they fit together.

on the HSM point, is there a shipping HSM that can sign for the stateless path today? SHRINCS uses a parameter set outside the ones in FIPS 205. if the API lets you pick a parameter set from an enum, what do you pass it? i buy that vendors can reuse a lot of their implementation, but “allowing post-quantum HSMs to sign Bitcoin transactions” reads to me like that works today.

i get the appeal of the smaller signatures. the part i’m trying to get a feel for is whether we understand this particular construction well enough yet to make it *the thing* for PQC in bitcoin.

I'm also a +1 on "this should support secp256k1". I would like to be able to add a post-quantum hedge without needing to also buy into a new curve. Also "switching ecc curves means that we can support yubi-keys" sounds like we're trying to smuggle functionality into a must-pass appropriations bill. If we want to move to a different curve for ECC to get broader hardware compatibility, I think we should have that discussion (and frankly I'm for it!). But I really think this proposal should be as close as possible to "we are adding an opt-in way to check PQC signatures and **nothing else**" to get to rapid and wide-spread consensus

Thank you all for putting this proposal together!

-------------------------

weikengchen | 2026-12-08 03:50:38 UTC | #17

I am pro P-521 because I have a good feeling that it is time to promote a newer curve because:

(1) I think it is very possible that secp256k1 security is impacted, but needing to wait for the paper...

(2) P-521 might be a curve that can be used for more than 100 years...

-------------------------

Polyomino | 2026-12-08 04:04:59 UTC | #18

> SHRINCS is hash-based: it is designed so that its security rests only on SHA256, which Bitcoin already depends on in fundamental ways

Why is this desirable? Would it be better to segregate the blast radius of a SHA256 break from a signature break?
In this case if SHA256 breaks both the UTXO set and the chain are compromised whereas if their security comes from different assumptions, then one can be used as the basis to carry forward, be it PoW change or a signature algo update.

-------------------------

roasbeef | 2026-12-08 06:04:29 UTC | #19

[quote="Chris_Stewart_5, post:14, topic:3338"]
If so, is it possible to just hash the SHRINCS key to get us back to the segwit format?
[/quote]
[quote="Chris_Stewart_5, post:14, topic:3338"]
If I understand the design correctly, there seems to be a key path similar to tapscript’s with a SHRINCS key rather than a secp256k1 key.
[/quote]

So in this case P2MR is basically Taproot, but without the exposed public key on chain. If you hash the key then force a reveal of that, the overhead is the same as if you just had a single-spend key in a leaf "high" up in the tree. Your key path is just another leaf in the tapscript tree that you craft now. You can still only reveal that and no other leafs.

-------------------------

calle | 2026-12-08 09:25:50 UTC | #20

on disabling secp256k1:

[quote="AntoineP, post:1, topic:3338"]
The secp256k1 spending path could then need to be disabled shortly after its introduction, creating confusion, increasing the risk of errors, and complicating the ECC disabling process.

[/quote]

NACK. this is too close to confiscation. old outputs won't be confiscated / frozen, so I presume the idea here is to prevent from new outputs to use secp256k1 which I think is not the protocol's decision to make but the user's.

I suggest that this proposal should tone down its position on disabling anything. the idea of disabling anything would be more pallatable as a hypothetical to inform the design, but not as a plan.

right now, everything is still a rumor. that doesn't mean, we shouldn't upgrade to a bigger curve or add PQ sigs.

-------------------------

sjors | 2026-12-08 09:19:59 UTC | #21

[quote="jamesob, post:6, topic:3338"]
I would recommend adding secp256k1 as an option, otherwise I think many will be (rightfully) wary of migrating.
[/quote]

I tend to agree. It would make it much easier to migrate e.g. existing MuSig2 integrations over. As long as they can sign script paths, they'll work. It's likely also easier to implement SHRINCS + secp256k1 than to implement this new curve. 

Additionally, it would let us still have a secp256k1-specific tripwire, which is a useful signal for anyone still on that curve.

Going even further, it might be better to add the larger EC curve later. A question to ask is whether, if there's a serious problem with secp256k1, doubling the key size buys people a lot.

The proposal did make me realize that a taproot construction is impossible with curves larger than 40 bytes. That itself might be an argument for abandoning it in favor of a P2MR construction, as this proposal does.

-------------------------

cykros | 2026-12-08 10:24:52 UTC | #22

Possible. Might be. Feeling good.

These are not words that evoke confidence when constructing the rationale to make changes.

Especially when nothing has even come close to suggesting that a hashed secp256k1 key that hasn't been reused is in any way threatened by any of the yet unsubstantiated claims put out by at best dubious sources.

I'm not even opposed to making it a distinct spending option if people really want, but implenting P2MR and SHRINCS as separate upgrades that can be used modularly together seems the careful path forward. Throwing P-521 as another spending path, if there's demand for it, would definitely make me bristle a lot less.

-------------------------

cykros | 2026-12-08 10:39:31 UTC | #23

It doesn't seem to make sense to suggest that anyone who wants to use the most well tested, not proven to be broken signature scheme, has no ability to use SHRINCS. Rather than avoiding harm by confusion, the choice to leave secp256k1 out seems likely to avoid adoption of this address type. Especially because in addition to being two relatively more experimental signing methods, this also comes with larger transaction sizes.

Having insurance against some possible quantum risk in the future is great, but if it leaves out existing functionality it's less like having a fire extinguisher behind glass and more like moving into the bomb shelter on a sunny day.

-------------------------

joostjager | 2026-12-08 10:43:37 UTC | #24

>I would recommend adding secp256k1 as an option, otherwise I think many will be (rightfully) wary of migrating.

This thread alone suggests there's a group of users who will only migrate if they can keep secp256k1 alongside SHRINCS. Wouldn't leaving that path out mean more coins stay unprotected, working against the goal of taking as many coins as possible out of the steal-or-freeze question?

-------------------------

darioAnongba | 2026-12-08 11:07:53 UTC | #25

Thank you all for putting this design together!

Personally, I share the concerns raised by @calle, @jamesob, and others. Right now, the proposal reads like one giant "what if" statement built on rumors and unverified assumptions:

* The Tripwire assumes ECC as a whole could soon be invalidated, justifying an embedded consensus mechanism to disable ECC leaves.
* Adopting P-521 implicitly assumes that 256-bit curves in general have dropped below 128-bit security, and that simply bumping the key size to 521 bits keeps us safe.

Trying to hedge against multiple unconfirmed threat models at once makes the design feel over-engineered.

To me, the simpler and more practical path is: keep `secp256k1` (BIP-340 Schnorr) as the ECC leaf inside the new P2MR output, alongside a SHRINCS backup leaf. Because P2MR removes Taproot's exposed key-path, `secp256k1` public keys stay hidden behind a hash until spend, existing wallets and signing infrastructure keep working without friction, and users can actually opt in and upgrade while staying on the curve they trust. So basically, drop P-521 and the Tripwire entirely and make the proposal `secp256k1` + SHRINCS.

Also, a bit out of context but relevant, dropping `secp256k1` entirely overlooks something outside pure technicality, `secp256k1` carries real value for a huge part of the Bitcoin community. Satoshi chose it specifically, the reason why he did is lost but dropping it will understandably make many users uncomfortable.

-------------------------

oren-z0 | 2026-12-08 11:16:13 UTC | #26

Will the new proposal allow to do a 2-of-2 multisig with secp256k1?

This will take more space & time to sign, but will cover all cases until we know more about what was really cracked.

-------------------------

Specter1 | 2026-12-08 12:11:47 UTC | #27

Reading the thread, most of the disagreement seems to be about how much people trust secp256k1 today, not about the tech. Nobody has shown a break. But if a real classical attack ever shows up, there won't be much time to react, and most coins will still be on secp256k1 because that's where they already are, it's the cheapest to spend, and people trust it.

So I don't think it has to be either/or:

* P-521 as the default cheap spending leaf in wallets. Even under a classical attack on 256-bit curves it keeps a large margin, so the default stays safe in the bad case.
* secp256k1 as an opt-in leaf, not a default, for people who don't want to change and accept the risk. That's their call, not the protocol's, which also answers calle's confiscation concern. I'd leave its disabling out of consensus (or make it an explicit opt-in flag) and have wallets always include a PQC leaf in the same tree.
* SHRINCS + P-521 as the hybrid for savings, as in the design. Both signatures must verify, so a bug or a break on either side alone isn't enough to steal funds, which matters while both are brand-new code in Bitcoin. A SHRINCS + secp256k1 hybrid could be offered as an option for those who'd rather the second signature come from the curve with 15 years of real-world testing.

If more leaf versions is the blocker, a curve-selection byte in the ECC and hybrid leaves could keep it manageable.

-------------------------

donaldevine | 2026-12-08 12:08:28 UTC | #28

I support the overall direction - it deals with the current worries (which I think are a bit overblown, to be honest), but it also looks like something that will hold up long term.

I agree with skipping lattice-based schemes - they are still fairly new - and locking in parameters for them on a rushed timeline feels like taking on a new risk to solve an old one. Hash-based signatures are bigger, but they're well understood.

I also think going with P-521 over secp256k1 is the right call. If secp256k1 really is getting weaker, the worst thing you could do is ship a secp256k1 path and then have to turn it off soon after activation. That would be a real headache for users and wallet devs alike.

-------------------------

cykros | 2026-12-08 12:28:04 UTC | #29

Well put.

I'd like to see the P2MR element also have room for additional spending conditions as well, for drop in upgrades. P-521 could be one of these, or, perhaps, if we come up with a more efficient hashed based signature scheme, it'd be a lot more elegant to simply add it to P2MR as is, rather than require another complex scheme.

Choosing defaults to guide users is the role of the software itself; the protocol level change should leave room for flexibility. We should seek to keep these decisions separate: what Core chooses to do with this (to protect from confusion and footguns, among other things) need not limit what Bitcoin makes possible.

-------------------------

MattCorallo | 2026-12-08 13:16:57 UTC | #30

> on disabling secp256k1:
> this is too close to confiscation.

I'm somewhat confused by this post. Antoine's point is that, if we were to add a solo secp256k1 spending path there is a material risk that it would end up being Tripwire-disabled in the near future (its also, of course, possible that it won't, but based on public information we cannot discount the possibility). I think Antoine would agree with you that such a quick disabling (or theft of all such outputs, if you prefer) would sufficiently risk confiscation that we should *not* offer such an output.

This says nothing, of course, on the possibility of a SHRINCS+secp256k1 hybrid leaf type.

-------------------------

joostjager | 2026-12-08 13:39:05 UTC | #31

Each of the three schemes seems to hedge against something different: SHRINCS against quantum computers, secp256k1 against bugs in new code and anything specific to a new curve, and P-521 against a classical weakening of 256-bit curves. That may argue for composability, letting people combine them as they see fit, including all three as the ultimate hedge.

-------------------------

shridlock | 2026-12-08 14:40:10 UTC | #32

i counted on my node how often a key signs after it is already public. it bears on #22 and #25, a secp256k1 key that stays behind a hash until it is spent. it says nothing on the hybrid leaf

blocks 933,846 to 978,911, 26 jan to 5 dec 2026, P2PKH and P2WPKH spends, nested ones too, a key counted once per transaction. 91% of keys signed one transaction. but in 68.5% of signings the key had already been shown by an earlier transaction. the real number can only be higher, i can't see what was shown before the window

a lot of that is bots. the 10 busiest keys make 18% of signings, and all 61,925 of their transactions in 60 random blocks had an OP_RETURN output. the 100 busiest signed over 100,000 transactions each and make 31.5%. without them it is 54%

by value it is more. in the same 60 blocks 92% of the BTC spent from these address types was signed by a key already public. that too is a few big spenders, 10 keys moved half of the BTC in the sample. for spends under 10 BTC it is 69%, about the same as by count

coins that sit are different. at block 978,760 about 27 to 30% of the BTC on P2PKH and P2WPKH addresses sits behind a key already shown by a spend, counting the whole chain

so on these addresses the hash still hides the key for most coins that sit, but most of what moves goes through keys already shown. to me that is why a secp256k1 leaf behind a hash would not be enough if secp256k1 gets weaker

-------------------------

Nuh | 2026-12-08 14:45:20 UTC | #33

How is this better than P2MR with OP_CAT enabled in its leaves? We won't have infinite opportunities for upgrading bitcoin script, if we have any at all. So if not P2MR + GSR, why not P2MR + OP_CAT? What do we gain from OP_CHECKSHRINCS that we can't build ourselves with GSR or at least build in metaprotocols with trustless bridges using using OP_CAT?

-------------------------

weikengchen | 2026-12-08 15:15:49 UTC | #34

From the post so far, I think the question is whether to add secp256k1 as an option. I feel that this has a lot to do with the Anthropic result---if secp256k1 would be impacted similarly (aka only 80 bits security), then maybe keeping it longer isn't worthy. But if the secret result is another galactic algorithm that seems theoretical, then maybe we would draw another conclusion. 

Note that this proposal can also be simplified into:
- P2MR, aka Taproot without the key path, pure Merkle tree
- an opcode for "OP_IS_SECP256K1_BROKEN" and "OP_IS_P521_BROKEN"

-------------------------

xstoicunicornx | 2026-12-08 15:33:55 UTC | #35

Thank you for everyone's work on this proposal!

[quote="AntoineP, post:1, topic:3338"]
**Why no secp256k1?**

Several of us previously advocated a post-quantum migration output type that retained a secp256k1 spending path, to be disabled if and when the CRQC threat materialized.

The rationale was to ease migration by allowing users to preserve their existing ECC-based workflows with a static SHRINCS key as backup. Disabling ECC-only spending paths within the new output type was considered a distant and uncertain prospect. This approach also rested on the premise of widespread adoption of the migration output type.

[/quote]

Few things I am inclined to reframe here:
- rationale for keeping secp256k1 is less about ease of migration and more about additive security with a curve we know and trust
- disabling ECC-only spending paths within the new output type **IS STILL** considered a distant and uncertain prospect
- widespread adoption is something this entire proposal requires to minimize damage in the event of PQC and not including secp256k1 will only hurt adoption

-------------------------

shinobi | 2026-12-08 15:34:43 UTC | #36

Just want to voice succinct agreement with calle on retaining secp256k1 Schnorr signatures without a kill switch. I personally wouldn't have an issue with a tripwire existing in abstract as long as it was opt-in in a way where users who wished to retain ECC/256k1 could if they chose to, but being mandatory is something that would be a deal-breaker for me in terms of using personally.

-------------------------

reardencode | 2026-12-08 15:43:40 UTC | #37

Thank you all for your work and delivering this concrete proposal. I think that as written it will not see adoption in the ecosystem and will therefore fail to deliver on its promise.

The Tripwire mechanism is particularly hard for me to swallow. It gives a well-resourced attacker (or a future soft-fork coalition) the ability to permanently disable spending paths that may remain perfectly suitable for smaller holders, imposing unnecessary costs on those users forever more. This will cause users (myself included) to hesitate to migrate to the new output type, knowing that forces outside our control can suddenly multiply the weight-cost of spending their outputs.

Additionally, using the P521 NIST curve as the transitional ECC path feels like a poor fit for bitcoin. It's slower to compute in software and cannot reuse the optimizations and intuitions that we've all developed around bitcoin's Koblitz curve. Even if it is framed as temporary, temporary cryptographic choices have an unfortunate habit of becoming permanent once the ecosystem builds around them. We should assume any curve we introduce into a new output type will still be in use decades from now.

A Koblitz curve of 512 or 384-bits would be a better fit. They preserve the GLV endomorphism and special-prime arithmetic we already have highly optimized implementations of, so the performance and implementation complexity relative to today’s secp256k1 is smaller than moving to a general-prime NIST curve. 504-bit or 376-bit Koblitz curves are also worth considering if we want field elements and scalars to fit cleanly in 64 or 48 bytes with a flags byte.

Speaking of that flags byte, if some form of future disabling is considered essential, it must be possible for participants to opt out of that disabling at the key or leaf level. A flags byte (or equivalent) that lets a user mark a key as “do not disable” would at least preserve user choice rather than making disablement mandatory.

Dropping secp256k1 entirely from the new output type is likely to slow migration substantially. This is especially problematic to me at this specific moment as we have no evidence of any actual weakening of secp256k1's security assumptions, only vagueposts. If secp256k1 was already known broken for practical bitcoin UTXO sizes it'd at least be worth considering omitting (although I'd still probably include it). Existing wallets, hardware, and custodial systems already speak it fluently; forcing everyone onto a new curve at the same time they adopt a new output type and a new hash-based signature scheme multiplies the coordination cost. Keeping an opt-in secp256k1 leaf would let users migrate incrementally while still enabling a SHRINCS backup.

Finally, it may be worth exploring whether SHRINCS and the new curve should also be added as optional opcodes or key types inside existing tapscript 0xc0. Decoupling the signing-infrastructure migration from the output-script migration could reduce the migration time for some users materially.

-------------------------

ZmnSCPxj | 2026-12-08 16:01:57 UTC | #38

[quote="Polyomino, post:18, topic:3338"]
Why is this desirable? Would it be better to segregate the blast radius of a SHA256 break from a signature break? In this case if SHA256 breaks both the UTXO set and the chain are compromised whereas if their security comes from different assumptions, then one can be used as the basis to carry forward, be it PoW change or a signature algo update.
[/quote]

The significant security dependence on SHA256 is ***NOT*** the PoW, the significant security dependency is on the Merkle tree that commits to transactions.  If SHA256 is broken, ***HISTORICAL TRANSACTIONS CANNOT BE TRUSTED***, new nodes cannot be safely spun up (because they can be fed a different history from genesis with the same hashes as the block header hash), we would need to re-hash the entire history from genesis with a different algorithm and fix the non-SHA256-hash of historical blocks as "true" by fiat --- a bunch of node operators gather and say "this is the historical data that was in my node, this is the hash of it in BLAKE3 / SHA3 / MD5" and we would write those down as part of consensus and upgrade to code that includes those hardcoded hashes of the entire history.

Proof-of-work is the least security dependency on SHA256 that Bitcoin has.  Merkle trees and txids are far worse breaks as the entire history is effectively rewriteable in a SHA256 break, meaning Bitcoin disappears completely as a technology.

-------------------------

ZmnSCPxj | 2026-12-08 16:26:59 UTC | #39

[quote="roasbeef, post:7, topic:3338"]
May be jumping ahead a bit, but have y’all started to work through some of the details here caused by the slightly awkward order size of P-521? Perhaps it’s as simple as inserting SHAKE256 (reducing as needed) where applicable to obtain arbitrary output lengths for our uses?
[/quote]

I believe this should be secure; essentially you would be doing SHAKE256 x3 and then truncating the 768-bit output to 512 bits, right?

Not sure if relevant, the Keccak authors are [proposing a new usage of the Keccak construction with Merkle-tree-like constructions](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-185.pdf) (? as I understand it. I am not a real cryptographer) on the input data, which allows for potential SIMD parallelism.  Of course, we are likely going to be hashing tiny transactions (just a few blocks of Keccak input, like, 4? 5?) so not sure how much of a benefit that would be.

-------------------------

ismaelsadeeq | 2026-12-08 17:25:59 UTC | #40

[quote="AntoineP, post:1, topic:3338"]
P-521 is the largest standardized prime-field elliptic curve. Using a standardized curve reduces migration friction, which is critical to its success. [Recent discoveries](https://www.anthropic.com/research/ecdsa-curve-origins) revealed the origins of the curve’s parameters, making it exceedingly unlikely they were chosen with intentional weaknesses.
[/quote]

We haven’t seen the concrete details of the exact `secp256k1` weakness yet, But I agree the threat should be taken seriously because I doubt this organization will put there reputation at risk by lying.

Rather than adding another elliptic curve and baking a classical-only path + tripwire into the new output type, why not kill two birds with one stone and wholeheartedly migrate to PQ? It’s sad to lose the nice properties of single elliptic curves sig, but trying to preserve standalone ECC elegance inside a PQ upgrade is what pulls in most of this convo.

P2MR with pure SHRINCS and/or a `secp256k1` + SHRINCS hybrid (e.g. using a Bird-of-Prey-2 combiner for additive security), and then using additional leaf versions for future schemes (e.g. an isogeny scheme) once they mature may be better?
![p2mr_hybrid_proposal|690x484](upload://jTlSFm5AnZtOciRaLllvMd47f1z.png)
borrowing from your image.

-------------------------

AdamISZ | 2026-12-08 17:10:17 UTC | #41

[quote="ismaelsadeeq, post:40, topic:3338"]
We haven’t seen the concrete details of the exact `secp256k1` weakness yet, But I agree the threat seriously should be taken seriously because I doubt this organization will put there reputation at risk by lying.
[/quote]

The threat model isn't, for me, mostly, connected with entities lying (though sure, that's possible). It's other things: balancing what you gain by keeping a secp256k1 which isn't broken [1] vs what you gain by using another primitive, if it is; and secondarily, as you mention we don't know what weakness is being referred to and therefore have no concept of how serious it is *in Bitcoin's context* - see e.g. harvest-now-decrypt-later, DH vs DLP etc. etc.

"Take it seriously" therefore I think should mean hedge, rather than "assume it is genuinely broken" - which argues for including it in the tree that's constructed to allow people to hedge. Unless we get new information about a concrete attack, or a proof of its existence, in which case you stop using it [2].

[1] in which we have to weigh the fact that secp256k1+sha256 has survived a trillion dollar bounty; and these are bearer assets unlike other primitives defending things which are not bearer assets of anything like that magnitude.

[2] To make explicit something in my head (others may have already covered this): if there's a secp256k1 leaf, what you don't want is current-standard usage with shared xpubs, since if there's a break the adversary gets all keys. If instead you never expose xpubs (hardened derivation or independent keys), and never reuse keys then if you ever need to stop using secp256k1, you just stop. The hash protects your future key usages.

-------------------------

conduition | 2026-12-08 17:44:49 UTC | #42

Overall i agree with the spirit of the proposal. Though it seems like others in this thread disagree largely on two points:

- Tripwire
- Adding a new elliptic curve but not secp256k1

I would like to make a few inline comments.



[quote="jamesob, post:6, topic:3338"]
I would recommend adding secp256k1 as an option, otherwise I think many will be (rightfully) wary of migrating.
[/quote]

[quote="cmd, post:11, topic:3338"]
There’s no proof secp256k1 has been compromised. Why exclude it? Why replace it with a completely different type of curve? One that may have the same undisclosed vulnerabilities of P-256?
[/quote]

[quote="rijndael, post:16, topic:3338"]
I’m also a +1 on “this should support secp256k1”. I would like to be able to add a post-quantum hedge without needing to also buy into a new curve.
[/quote]

[quote="joostjager, post:24, topic:3338"]
This thread alone suggests there’s a group of users who will only migrate if they can keep secp256k1 alongside SHRINCS. Wouldn’t leaving that path out mean more coins stay unprotected, working against the goal of taking as many coins as possible out of the steal-or-freeze question?
[/quote]

[quote="darioAnongba, post:25, topic:3338"]
Also, a bit out of context but relevant, dropping `secp256k1` entirely overlooks something outside pure technicality, `secp256k1` carries real value for a huge part of the Bitcoin community. Satoshi chose it specifically, the reason why he did is lost but dropping it will understandably make many users uncomfortable.
[/quote]

[quote="reardencode, post:37, topic:3338"]
Dropping secp256k1 entirely from the new output type is likely to slow migration substantially. This is especially problematic to me at this specific moment as we have no evidence of any actual weakening of secp256k1’s security assumptions, only vagueposts. If secp256k1 was already known broken for practical bitcoin UTXO sizes it’d at least be worth considering omitting (although I’d still probably include it). Existing wallets, hardware, and custodial systems already speak it fluently; forcing everyone onto a new curve at the same time they adopt a new output type and a new hash-based signature scheme multiplies the coordination cost. Keeping an opt-in secp256k1 leaf would let users migrate incrementally while still enabling a SHRINCS backup.
[/quote]

Redeploying secp256k1 is not a responsible way to react to a potential break in secp256k1. I'm not saying that has happened yet - we just don't have enough information today. But if it _has_ happened, (and i believe that is the incident which the @AntoineP's proposed plan is meant to prepare for), we need to start work on a migration path _now,_ so that we have something ready when the attacks are eventually made public as they surely will (if they exist). 

I empathize with the comfort and familiarity and warm fuzzies we all feel with our favorite curve and its well-vetted crypto library. But consider how you would feel if, tomorrow, anthropic publishes a $2^{64}$ work attack on 256-bit ECC. I bet you'd change your tune. If that happens we need to _already have a migration path deployed._ We can't afford to be impassive here. Feelings be damned - this plan is designed to provide a safe migration destination in case secp256k1 is broken, so by definition it can't include secp256k1.

We were **enormously lucky** that we are being given advance warning of an attack, even if that attack turns out to be a mirage. 

[quote="benthecarman, post:9, topic:3338"]
Also the trip wire seems “overcooked” for this? Disabling ECC for just this doesn’t really change much for how much bitcoin can be stolen and regardless, wallets should be using both key forms so they can react.
[/quote]

[quote="cmd, post:11, topic:3338"]
Also, who is going to pay to break a NUMS key when it doesn’t hold any money to begin with?
[/quote]

Tripwire is not meant to prevent theft - it is meant as a 'sword of damocles' which provably threatens anyone who might think they could rely solely on ECC for spending. The idea is to demonstrate conclusively that the pure ECC spending path _will_ be disabled eventually, so you better damn well have a PQ leaf available for when that happens.

Without Tripwire, any future EC disabling softfork could be labeled as confiscatory, so if you can agree that we may someday need to disable ECC in the new output type, you should also want tripwire on it to make that practically possible in future consensus debates. 

[quote="cmd, post:11, topic:3338"]
I don’t think we need tripwires or a hybrid construction of signature schemes. If someone really wants this, they can write it as a spending script.
[/quote]


See https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/ to understand why this would be a bad idea. TLDR: if hybrid scripts were possible, disabling EC would be confiscatory.

[quote="Specter1, post:12, topic:3338"]
Questions: what is the rationale for disallowing secp256k1 in hybrid leaves? Is there a failure mode where SHRINCS + P-521 is meaningfully safer (for example a joint failure of SHRINCS and 256-bit curves)? Would the authors consider a third leaf type, SHRINCS + secp256k1, next to the existing two? The tripwire semantics would not change, since the hybrid leaf is not the one that gets disabled.
[/quote]

If secp256k1 is indeed broken classically (unproven so far but claimed), then it would add no meaningful security in a hybrid construction. Deploying a secp256k1+SHRINCS hybrid _after_ a severe secp256k1 break is proven would be security theatre and would add unnecessary complexity. A larger and still well-studied curve is a more appropriate response, but again we need more information before we can decide to deploy anything.

The failure mode covered by P521 + SHRINCS would primarily be to handle state reuse or other implementation failure in SHRINCS, in a world where 256-bit curves are broken classically (as is claimed by NSA). 

[quote="Jane, post:13, topic:3338"]
Suppose secp256k1 is vulnerable to attack: then simply provide an opt-in upgrade path for users to migrate to a PQ solution. If they want their coins secured they will upgrade, if not then they choose to be willfully at risk of losing their sats.
[/quote]

[quote="ismaelsadeeq, post:40, topic:3338"]
Rather than adding another elliptic curve and baking a classical-only path + tripwire into the new output type, why not kill two birds with one stone and wholeheartedly migrate to PQ? It’s sad to lose the nice properties of single elliptic curves sig, but trying to preserve standalone ECC elegance inside a PQ upgrade is what pulls in most of this convo.
[/quote]

I would be in favor of such a design, but it sounds like many would prefer to have their favorite curve (secp256k1) even if it is proven vulnerable. P521 seems like a decent compromise to me (same basic prime-order structure, cofactor 1, transparent parameters, etc).

[quote="Chris_Stewart_5, post:14, topic:3338"]
My understanding of why we aren’t preserving the taproot tweaking structure in [BIP341](https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0341.mediawiki#constructing-and-spending-taproot-outputs). SHRINCS seems to support [tweaking](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md#tweakable-hash-functions).
[/quote]

The kind of "tweaking" you are thinking of is called _rerandomization,_ and it is not possible with a hash-based signature scheme. Tweakable hash functions are an abstraction used for proving security - not relevant here. 

[quote="rijndael, post:16, topic:3338"]
how much independent cryptanalysis has SHRINCS seen so far? the SPHINCS family has had a decade+ of scrutiny, and along the way people found attacks that called into question the claimed security of some earlier parameter sets. SHRINCS is built from well-understood *parts*, but there’s some novelty in how they fit together.
[/quote]

If you would like to help review, the security proof is here: https://github.com/SHRINCS/Security-Analysis

I'm sure @MikKud would appreciate the additional eyes :slight_smile: we are also considering working on a formal proof in the random oracle model but haven't gotten around to that yet. If you doubt the security of the 'homebrewed' parts - the stateful FXMSS part, mostly - you can always just stick to the stateless path, which is stock SLH-DSA with a few parameters tweaked. 

[quote="rijndael, post:16, topic:3338"]
on the HSM point, is there a shipping HSM that can sign for the stateless path today? SHRINCS uses a parameter set outside the ones in FIPS 205. if the API lets you pick a parameter set from an enum, what do you pass it? i buy that vendors can reuse a lot of their implementation, but “allowing post-quantum HSMs to sign Bitcoin transactions” reads to me like that works today.
[/quote]

This is correct: HSMs and other implementations of SLH-DSA would need to support a custom parameter set to sign stateless SHRINCS. We were planning to do some research and contact hardware vendors to determine how plausible this would be, but then the NSA announcement happened :melting_face: 

[quote="Polyomino, post:18, topic:3338"]
Why is this desirable? Would it be better to segregate the blast radius of a SHA256 break from a signature break? In this case if SHA256 breaks both the UTXO set and the chain are compromised whereas if their security comes from different assumptions, then one can be used as the basis to carry forward, be it PoW change or a signature algo update.
[/quote]

At the time, the primary reasoning was that output types themselves depend on SHA256 security already. Case in point: P2TR and P2MR both use a merkle tree over SHA256 script leaf nodes. If SHA256 collision resistance - or worse, preimage-resistance - were broken, then all security for these output types is gone. We didn't want to also couple SHRINCS to some new SHA3-based output type, which was, at the time, non-existent. 

There are other reasons for choosing SHA2 as well: Better and easier hardware acceleration means we get an order of magnitude speedup for signing and verification compared to SHA3 in software. 

[quote="reardencode, post:37, topic:3338"]
The Tripwire mechanism is particularly hard for me to swallow. It gives a well-resourced attacker (or a future soft-fork coalition) the ability to permanently disable spending paths that may remain perfectly suitable for smaller holders, imposing unnecessary costs on those users forever more.
[/quote]

A future soft-fork coalition can always confiscate funds from anyone, at any time. If the rest of the network is against you, they can burn any coin. Not relevant IMO.

As for a "well-resourced attacker", it is possible to make tripwire harder to activate, by rotating the target every N blocks and requiring the adversary to break the most recent one. The [Tripwire draft i dropped on the mailing list](https://groups.google.com/g/bitcoindev/c/o0fF8tYMU8c) gives a rationale section for why i felt this is not necessary, but it could be rewritten to take this approach instead. If anyone can provably break a NUMS point with only one block of warning, I'd hope we can all agree secp256k1 is dead in the water. Ideally we'd disable secp256k1 well before that happens.

[quote="reardencode, post:37, topic:3338"]
Finally, it may be worth exploring whether SHRINCS and the new curve should also be added as optional opcodes or key types inside existing tapscript 0xc0. Decoupling the signing-infrastructure migration from the output-script migration could reduce the migration time for some users materially.
[/quote]

We thought about this approach, but decided this was a bad idea as it would muddy the waters if someday the community decides to freeze/throttle 0xC0 as well. Better to keep all novel crypto on a completely new leaf version.

-------------------------

shinobi | 2026-12-08 17:51:28 UTC | #43

[quote="AdamISZ, post:41, topic:3338"]
\[2\] To make explicit something in my head (others may have already covered this): if there’s a secp256k1 leaf, what you don’t want is current-standard usage with shared xpubs, since if there’s a break the adversary gets all keys. If instead you never expose xpubs (hardened derivation or independent keys), and never reuse keys then if you ever need to stop using secp256k1, you just stop. The hash protects your future key usages.

[/quote]

Default Electrum protocol already works by design sharing only scripthashes with the Electrum server. So unless you are doing something inherently is interactive and necessitates sharing public keys, the entire wallet backend changes required to adapt to that threat model can be seamless and entirely invisible to the user.

The only change in threat model I could see being argued for is malicious software, but that is only meaningfully a change in the case of a watch-only wallet, with any hot wallet that means private keys are accessible and you're already burned.

-------------------------

shinobi | 2026-12-08 17:50:47 UTC | #44

[quote="conduition, post:42, topic:3338"]
I empathize with the comfort and familiarity and warm fuzzies we all feel with our favorite curve and its well-vetted crypto library. But consider how you would feel if, tomorrow, anthropic publishes a $2^{64}$ 264 work attack on 256-bit ECC. I bet you’d change your tune. If that happens we need to *already have a migration path deployed.* We can’t afford to be impassive here. Feelings be damned - this plan is designed to provide a safe migration destination in case secp256k1 is broken, so by definition it can’t include secp256k1.

[/quote]

In the face of uncertainly, the conservative move is to include what could very well be perfectly fine. If it is found to be more severely broken later, the issue is addressable purely at the application layer by ceasing the use of a vulnerable ECC spendpath, and migrating to wallets constructed at the application layer to no longer include such script paths. 

Nothing about the functionality forces users to include such an exposure vector in their own wallets, or precludes users from migrating to wallets that do not include them (with a safe escape hatch to use for such migration). 

[quote="conduition, post:42, topic:3338"]
Tripwire is not meant to prevent theft - it is meant as a ‘sword of damocles’ which provably threatens anyone who might think they could rely solely on ECC for spending. The idea is to demonstrate conclusively that the pure ECC spending path *will* be disabled eventually, so you better damn well have a PQ leaf available for when that happens.

Without Tripwire, any future EC disabling softfork could be labeled as confiscatory, so if you can agree that we may someday need to disable ECC in the new output type, you should also want tripwire on it to make that practically possible in future consensus debates.

[/quote]

This can be solved entirely at the application layer by user choice in wallet construction, and the simple virtue of even migrating to and using this new output type demonstrates some degree of awareness and understanding of the fact that new vulnerabilities to the overall security model exists. Software that facilitates that, like it has to for Bitcoin use in general, can ensure that any gaps in that understanding are filled in and users decisions are made from an informed position. 

To go even a step further, if your scripts being subjected to a tripwire (or any deactivation mechanism) is gated behind an opt-in mechanism where users have the option to not use that mechanism, and retain ECC functionality regardless of what happens, then the entire contention and confiscatory debate around the tripwire is entirely resolved. 

Users who constructed wallets with opcodes or script leaf versions that explicitly opted into tripwire, with the option existing to to use an opcode/script leaf verison that did not opt into tripwire, made a conscious and specific decision to do so. Users who did not make that choice are not affected in any way.

-------------------------

reardencode | 2026-12-08 17:52:41 UTC | #45

@conduition your post seems to treat "broken" as a binary when that has essentially never been how a cryptographic primitive breaks. Instead they break progressively which means that there simply cannot ever be a binary "is broken" point at which we "should" disable it. Instead it will remain strong enough for some purposes (small vtxos in ark, for example) but not for others (large utxos in cold storage, for example) and the ever changing morass of hardware and software and market conditions will shift what it's viable in ways we cannot foresee. Given our lack of a crystal ball, the only path forward is to provide bitcoin participants with suitable primitives for a variety of possible futures and then let them each choose their own threat model-based security configuration.

Let's actually do something productive with the activation energy provided by these vagueposters and move forward with a less controversial proposal that isn't predicated on assumptions about the future that we cannot defend.
1) p2mr
2) shrincs
3) secp256k1
4) a > 300-bit Koblitz or brainpool curve

-------------------------

AdamISZ | 2026-12-08 17:59:41 UTC | #46

[quote="conduition, post:42, topic:3338"]
Redeploying secp256k1 is not a responsible way to react to a potential break in secp256k1.
[/quote]

Disagree with this premise. It would only make sense if there was nothing unique about this curve. But there is, to repeat myself:

[quote="AdamISZ, post:41, topic:3338"]
\[1\] in which we have to weigh the fact that secp256k1+sha256 has survived a trillion dollar bounty; and these are bearer assets unlike other primitives defending things which are not bearer assets of anything like that magnitude.
[/quote]

combined with the keyword in your description **potential** - it does in fact make sense to consider redeploying secp256k1 in response to a potential break of secp256k1.

-------------------------

darioAnongba | 2026-12-08 18:06:48 UTC | #47

[quote]
this plan is designed to provide a safe migration destination in case secp256k1 is broken, so by definition it can't include secp256k1.

[/quote]

I don't think that follows. Even if secp256k1 were broken tomorrow, a P2MR output containing a secp256k1 leaf alongside a SHRINCS leaf is *still* a safe migration destination, because the SHRINCS fallback is already committed in the Merkle root. If a real break is ever published, users simply stop spending via secp256k1 and exit through SHRINCS.

IMO the proposal feels like it is mixing two different premises:

* If the premise is a long-term post-quantum upgrade, then maximizing voluntary migration into a P2MR + SHRINCS output today is what matters and dropping secp256k1 creates unnecessary friction over unverified rumors.
* If the premise is that secp256k1 is already broken (with current computers), then adding P-521 and a Tripwire still only hedges an unproved assumption (that 256-bit curves are broken, P-521 is unaffected, and quantum isn't the threat). Under that premise, skipping a new ECC curve and Tripwire altogether and going straight to pure SHRINCS would be far cleaner.

-------------------------

Razor | 2026-12-08 18:27:12 UTC | #48

This comment is referring to the P-521 vs secp256k1 issue.

It's also possible that in the next year, Anthropic breaks P-521 before secp256k1, which would render the work towards P-521 null.

[quote="AntoineP, post:1, topic:3338"]
This rationale no longer holds in a scenario where secp256k1 security is weakened through classical cryptanalysis, which this proposal aims to address. The secp256k1 spending path could then need to be disabled shortly after its introduction, creating confusion, increasing the risk of errors, and complicating the ECC disabling process.

[/quote]

[quote="conduition, post:42, topic:3338"]
If secp256k1 is indeed broken classically (unproven so far but claimed), then it would add no meaningful security in a hybrid construction. Deploying a secp256k1+SHRINCS hybrid *after* a severe secp256k1 break is proven would be security theatre and would add unnecessary complexity. A larger and still well-studied curve is a more appropriate response, but again we need more information before we can decide to deploy anything.

[/quote]

The underlying idea here is that secp256k1 is assumed to be less secure than P-521. If we believe this, this proposal makes sense. But I think that the proposal should explicitly mention this, leaving no room for ambiguity. Then, the debate will shift towards whether that premise is true or not.

-------------------------

Specter1 | 2026-12-08 18:44:47 UTC | #49

> Redeploying secp256k1 is not a responsible way to react to a potential break in secp256k1. I’m not saying that has happened yet - we just don’t have enough information today. But if it *has* happened, (and i believe that is the incident which the @AntoineP’s proposed plan is meant to prepare for), we need to start work on a migration path *now,* so that we have something ready when the attacks are eventually made public as they surely will (if they exist).

I agree the migration destination should be ready before anything is public, but I don't think that conflicts with keeping secp256k1. Any P2MR tree that includes a SHRINCS leaf is already a safe destination, even if it also has a secp256k1 leaf: if a break is published, users stop spending through secp256k1 and exit through SHRINCS, as long as they move before an attacker does, with no further soft fork. And since every such tree has a PQC leaf, disabling the secp256k1 leaf later wouldn't be confiscatory.

Until there is evidence, secp256k1 remains the most battle-tested curve we have. Wallets could keep it out of the defaults: SHRINCS + P-521 for larger amounts and P-521 for everyday spending would be the standard setup, with secp256k1 available as an advanced setting, either standalone or combined with SHRINCS for those who want a PQ hedge without adopting a new curve. Anyone using it would have to opt in deliberately, knowing the risk, so if something goes wrong it's a choice they made, not one the protocol made for them. Keeping it costs nothing if unused, while adding it back later would take another soft fork. And giving people that choice lowers the odds of a divisive debate, which matters for a soft fork that needs broad agreement.

-------------------------

zkchesterton | 2026-12-08 18:44:57 UTC | #50

I'm not sure whether this is meant to be deferred to a separate proposal, but my biggest question after reading is what the plan is regarding blockspace capacity, given both the larger hash-based signatures and the practicalities of a mass migration to the new output type.

**Steady-state throughput.** Under today's witness discount, a 1-in-2-out spend from the new output type costs roughly:

| Spend | \~vB | vs P2TR key path |
|----|----|----|
| P2TR key path | 154 | 1× |
| SHRINCS stateful (548 B) | \~290 | \~1.9× |
| SHRINCS stateless (5,777 B) | \~1,600 | \~10× |

Without usage data it's hard to know the stateful/stateless split, but the effective cost scales linearly with it: even 10% stateless spends puts the average at \~2.8×. Curious how you're thinking about this.

**Migration.** With \~170M UTXOs at \~80–134 vB each, moving everything takes roughly 3–5 months of *completely full* blocks at the current weight limit. With normal traffic competing for space, it's probably closer to 6–10 months. Considering we are all updating our priors on the rate at which attacks are able to be discovered and improved this seems a worrying amount of time to allow for SOTA to achieve in-flight attacks on migrating coins. This is my primary concern and something I have seen the least amount of discussion about.

-------------------------

ZmnSCPxj | 2026-12-08 19:02:30 UTC | #51

Gi
[quote="zkchesterton, post:50, topic:3338"]
my biggest question after reading is what the plan is regarding blockspace capacity, given both the larger hash-based signatures and the practicalities of a mass migration to the new output type.
[/quote]

Now that you have brought this up, this seems to be a bigger problem than what exact set of crypto primitives to include / not include. With-secp256k1 / without-secp256k1 seems like a bikeshed issue in comparison.

I believe the post-SegWit paradigm is that the weight factor should be proportional to the overall cost of running the node. This is the justification for the witness discount: a transaction output is more expensive as each one needs to be stored, for an unknown amount of time, in the UTXO database, whereas a witness is something that will actively allow us to remove an entry in the UTXO database.  UTXO database is much more expensive than full archival: full archival indexes 1-Mb ~ 4-Mb blocks per block hash, while UTXO database indexes <64 byte transaction outputs per txo entry.

Given this, I want to know: how CPU-heavy is a (optimized by sipa-level engineer) SHRINCS signature validation compared to `libsecp256k1`?  If SHRINCS signature validation is much lighter, we can justify giving it a bigger witness discount.  Note that other factors remain at play: network and long-term archival nodes still need the raw number of bytes.

This implies additional dev work to repeat the SegWit trick of changing the wire protocol AGAIN to hide a new witness block from non-upgraded peers.

-----------

Other than the above, I think ***THE MOST IMPORTANT PART IS THAT WE NEED TO KEEP BITCOIN UNIFIED***.  The biggest L possible here is that Antrophic is just throwing shade at ECC to justify continued investment, only for us to overreact by shattering Bitcoin into multiple little incompatible Bitcoins with different sets of cryptographic primitives because we cannot agree on how to fix a nonthingburger.

I think the biggest problem is that deletionists and inclusionists cannot ever agree, and the deletionists will win by default because less is easier to implement.

-------------------------

hoppsann | 2026-12-08 19:16:26 UTC | #52

A question about the new output type's own hash, apart from the secp256k1 debate. I'm a developer, not a cryptographer, and have used AI in an attempt not to miss the blatantly obvious.

[quote="conduition, post:42, topic:3338"]
If SHA256 collision resistance - or worse, preimage-resistance - were broken, then all security for these output types is gone. We didn't want to also couple SHRINCS to some new SHA3-based output type, which was, at the time, non-existent.

[/quote]

Now a new output type is being designed. Could its Merkle tree, every hash from leaf to root, combine two unrelated hash families at the same size, e.g. SHA-256 xor SHA3-256, or `H(SHA-256(x) || SHA3-256(x))`, as a hedge in case SHA-256 (or SHA-3) is broken?

Why the tree matters most: its root is the one piece of cryptography fixed when a coin is created. After a break, history could be re-hashed from a chosen height: painful, as #38 describes, but nodes hold the data. A sighash or signature scheme can be replaced by a fork. But for coins on an address never spent from, nodes hold only the root: with feasible SHA-256 preimages anyone could present a matching script, and no fork could tell the owner apart. If the root holds, scripts and keys stay hidden, and a fork has something to rescue with.

This is not SHA-3 inside the signature ([shrincs-bip #18](https://github.com/SHRINCS/shrincs-bip/issues/18)): SHRINCS keeps SHA-256 and its hardware speed. The tree adds a handful of hash calls per spend and no extra bytes. Core already carries SHA3-256 (for Tor addresses), and #7 floats SHAKE256 for P-521.

The same reasoning is behind the design's own curve choices: "Once relied upon, it is very hard to remove security assumptions from Bitcoin."

Using a combined hash looks nearly free and very unlikely to be worse than SHA-256 alone.

-------------------------

EthanHeilman | 2026-12-08 19:33:33 UTC | #53

[quote="zkchesterton, post:50, topic:3338"]
**Migration.** With \~170M UTXOs at \~80–134 vB each, moving everything takes roughly 3–5 months of *completely full* blocks at the current weight limit. With normal traffic competing for space, it’s probably closer to 6–10 months.

[/quote]

Thanks for this analysis. An important caveat is that not every UTXOs has meaningful amounts of Bitcoin. If we exclude these values, as many of them are likely to be small enough to not cover the high fees.

\~90% of UTXOs contain less than 0.01 BTC ([Bitcoin UTXO Values Are Heavy-Tailed
but Not Power-Law Distributed](https://arxiv.org/html/2609.35395v1), 2025)

"49.1% of all UTXOs contain less than 1000 satoshis" ([mempool research, archived 2026](https://web.archive.org/web/20260613034052/https://research.mempool.space/utxo-set-report/))

So it should have at least half as long as your estimate, since it is unlikely people are moving 1000 satoshi UTXOs and even if they do want to move them, it is unlikely an attacker will steal them in the next 6 months. 

There are also all the lost and unspendable UTXOs. Using your numbers for vBytes, it is on the order of one to two months. Unclear how that works with other traffic patterns.

-------------------------

ZmnSCPxj | 2026-12-08 20:27:59 UTC | #54

[quote="hoppsann, post:52, topic:3338"]
Now a new output type is being designed. Could its Merkle tree, every hash from leaf to root, combine two unrelated hash families at the same size, e.g. SHA-256 xor SHA3-256, or `H(SHA-256(x) || SHA3-256(x))`, as a hedge in case SHA-256 (or SHA-3) is broken?
[/quote]

See: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/38

More important than the single-output Merkle tree going to scripts is the raw Merkle tree of the entire block going to transactions.  The output Merkle tree protects one output.  The block Merkle tree protects ALL the outputs and ALL the history.

Note that the news about the demise of SHA-2 is grossly exaggerated; near the tail end of the SHA-3 competition, NSA seemed to have reversed its judgment of how near to death SHA-2 is, but decided to go with selecting *SOME* SHA-3 winner anyway because a bunch of people got really invested in their algorithms.  It has been over a decade since and SHA-2 has remained secure, and the Keccak developers have been suggesting that the 24 rounds for the Keccak-based SHA-3 winner are ridiculously high and have presented a Keccak-based hash with 12 rounds and parallelized processing (similar to a Merkle tree on each Keccak block) to allow SIMD parallelism (though it may be less relevant in our case since we expect transactions to be in the kilobytes or less than a kilobyte, not megabytes; we can already always heavily parallelize on multiple transactions per block).

I have also seen whispers that SHA-3 surprisingly is slightly more vulnerable to post-quantum attacks due to the invertible nature of the Keccak core, compared to the collapsing construction in SHA-2.  I am not enough of a cryptographer to even understand what those words mean.

Edit: anyway... a chained SHA-2(SHA-3(x)) should be fine instead of an XOR of their outputs. The big bug-a-boo is that the Merkle tree root in the block header hash is a SHA-2 hash.  So the SegWit technique of creating another Merkle tree root and then committing to it in the coinbase will not work, because the commitment to the coinbase from the actual block header (i.e. the one that is actually signed by proof-of-work) is some number of SHA-2 operations.  I guess it depends on the exact weakness SHA-2 eventually gets, but as I understand it there is currently no hint of an inkling of a weakness in SHA-2 so far (beyond Grover, but SHA-2-256 is wide enough to make Grover still infeasible) so we would be guessing, really.

-------------------------

hoppsann | 2026-12-08 20:42:47 UTC | #55

[quote="ZmnSCPxj, post:54, topic:3338"]
a chained SHA-2(SHA-3(x)) should be fine instead of an XOR of their outputs. The big bug-a-boo is that the Merkle tree root in the block header hash is a SHA-2 hash.

[/quote]

Thanks, and agreed on both: the header's tree is the bigger dependency, and I'm not claiming SHA-2 is in trouble. This is only meant as a hedge.

What makes the output's tree different is repair. If it ever came to it, history can be re-anchored as you describe in #38, because every node holds the data. For coins on an address never spent from, only the owner holds the scripts, so nobody else can re-hash that tree afterwards, and after a preimage break nothing is left to tell the owner from a thief. It is the one hash that has to be right when the coin is created, and it is being designed right now.

On chaining: it covers preimages, which is the case above. A collision in the inner function carries straight through, though, so against collisions a chain is only as strong as its inner hash ([Giechaskiel, Cremers and Rasmussen, 2016](https://eprint.iacr.org/2016/167), section 4.2.1, for Bitcoin's own nested hashes). Side by side covers collisions as well: for XOR, [Hoch and Shamir, 2008](https://eprint.iacr.org/2008/075) show no generic attack below 2^(n/2) even when both compression functions are weak, and the known shortcut (Leurent and Wang, 2015) needs messages of about 2^55 blocks.

-------------------------

Danblitz | 2026-12-08 21:30:11 UTC | #56

[quote="ZmnSCPxj, post:51, topic:3338"]
The biggest L possible here is that Antrophic is just throwing shade at ECC to justify continued investment

[/quote]

I see many are doubting, but Is not just Antropic, Google / Apple / Microsoft are yanking ECDSA P-256 CA Certs in 3 months, Cloudflare changed their PQC timeline to 2027, I work in a big bank and we are mandated to move to PQC. I doubt is just collusion from all these big players, whatever was shown to them, was enough to make them act.

-------------------------

knotkedding | 2026-12-08 21:31:50 UTC | #57

Can we get some type of explenation on this for people who are new to cryptography and encryption?

I felt like I was reading a math problem in an alien language.

I do understand this forum is dev centric.

Thanks

-------------------------

shinobi | 2026-12-08 21:39:12 UTC | #58

[quote="knotkedding, post:57, topic:3338"]
Can we get some type of explenation on this for people who are new to cryptography and encryption?

[/quote]

Current Bitcoin keys provide 128 bits of security, which would require an infeasible amount of computation to break. The currently claimed attack that has not been disclosed is very likely something that would weaken that degree of security to something smaller, requiring less computation to crack. How much it does/could weaken that security is completely unknown.

So as a response to that the proposal aims to implement a larger curve, which if the attack weakening security is severe would still leave that larger curve as secure in practice, plus the SHRINCS scheme which is not vulnerable to such types of attack.

The core contentions so far seem to be whether to include the current curve as well as the larger one, and whether to include a feature with the ECC signatures that would render them consensus invalid/unusable if anyone was ever able to confirm a transaction proving the ability to break a NUMS point (public key) on that curve provably generated without a private key (this is so the mechanism for deactivating it would be an objectively provable one and not a subjective point debated socially).

-------------------------

tony | 2026-12-08 22:00:03 UTC | #59

I appreciate the write-up.

Will both P-521 and SHRINCS support conventional M-of-N multisig?

Can we mix and match signature schemes (including secp256k1) within a multisig and combine them with timelocks?

Are there any significant limitations compared to today's multisig capabilities?

-------------------------

conduition | 2026-12-08 23:30:13 UTC | #60

[quote="reardencode, post:45, topic:3338"]
@conduition your post seems to treat “broken” as a binary when that has essentially never been how a cryptographic primitive breaks. Instead they break progressively which means that there simply cannot ever be a binary “is broken” point at which we “should” disable it. Instead it will remain strong enough for some purposes (small vtxos in ark, for example) but not for others (large utxos in cold storage, for example) and the ever changing morass of hardware and software and market conditions will shift what it’s viable in ways we cannot foresee. Given our lack of a crystal ball, the only path forward is to provide bitcoin participants with suitable primitives for a variety of possible futures and then let them each choose their own threat model-based security configuration.
[/quote]

I'm aware of the concept of attack time/space complexity. By "broken" i was referring to the common idiom in signature schemes, where cryptographers generally consider anything that costs less than $2^{128}$ units of classical computation "work" to attack as insecure. That is NIST-I category security, the bare minimum under established standards.  

I don't think Bitcoin should be willing to settle for less than that. In cryptography you want your system to be secure against the most capable attackers conceivable, not just today but decades from now. I don't think we should predicate the security of coin ownership on economics ("my coins cost more to steal than they're worth, so i'm safe, right?"), because such claims are hard to validate, and as you say, could change rapidly if the attack (or the hardware to pull it off) becomes cheaper. 

[quote="AdamISZ, post:46, topic:3338"]
Disagree with this premise. It would only make sense if there was nothing unique about this curve. But there is, to repeat myself:

[quote="AdamISZ, post:41, topic:3338"]
\[1\] in which we have to weigh the fact that secp256k1+sha256 has survived a trillion dollar bounty; and these are bearer assets unlike other primitives defending things which are not bearer assets of anything like that magnitude.

[/quote]

combined with the keyword in your description **potential** - it does in fact make sense to consider redeploying secp256k1 in response to a potential break of secp256k1.
[/quote]

Past performance does not predict future results.

Almost every cryptosystem ever invented has been broken eventually, and many of those systems also withstood decades, sometimes centuries, of analysis with extremely high-stakes bounties, bounties worth more than mere money: Control of the lives and liberty of millions of people, of dynasties, and empires. 

If you think there is something special about secp256k1 that makes it immune to cryptanalysis... i suggest you read a history book, or else find a proof that ECDLP is classically hard.

Please don't believe that secp256k1, or any cryptosystem for that matter, is immune to cryptanalysis. Satoshi was prescient perhaps, but not omniscient.

-------------------------

Specter1 | 2026-12-08 23:35:40 UTC | #61

To make the suggestion concrete, here is the design's diagram with the secp256k1 options added in green :

![eea57158-7667-44ac-a470-ff59d4ba1e39|666x500](upload://kzdbIcew3qkGB9mnEnPUHsDfpr7.jpeg)

No new leaf versions, just more options inside the existing two. Wallets could keep P-521 and SHRINCS + P-521 as defaults and leave secp256k1 as an advanced setting.

-------------------------

reardencode | 2026-12-09 01:26:06 UTC | #62

Just to be perfectly clear: if the new output type has *mandatory* tripwire on plain elliptic curve signature script types, I personally will not migrate to it. I suspect there are many like me who don't want the choice of when we switch to 10x the spending cost for our outputs dictated by outside forces. We want options to secure our coins (and our separate wallets with different security concerns) as we see fit.

-------------------------

Specter1 | 2026-12-09 02:35:58 UTC | #63

> Past performance does not predict future results.
>
> Almost every cryptosystem ever invented has been broken eventually, and many of those systems also withstood decades, sometimes centuries, of analysis with extremely high-stakes bounties, bounties worth more than mere money: Control of the lives and liberty of millions of people, of dynasties, and empires.
>
> If you think there is something special about secp256k1 that makes it immune to cryptanalysis… i suggest you read a history book, or else find a proof that ECDLP is classically hard.
>
> Please don’t believe that secp256k1, or any cryptosystem for that matter, is immune to cryptanalysis. Satoshi was prescient perhaps, but not omniscient.

If no cryptosystem should be considered immune, that argues for combining primitives, which the hybrid leaf already does well with SHRINCS + P-521, a flaw on one side alone isn't enough to steal funds, so it makes a sound default.

I'd just keep SHRINCS + secp256k1 available next to it, as an advanced setting.Some users and businesses will want to keep the curve they already trust and that their signers and tooling support, adopting one new primitive instead of two, and without that option many would simply stay on today's output types with no PQC leaf at all. Bringing them into P2MR gives them a SHRINCS exit that doesn't require revealing their secp256k1 key, which means fewer unprotected coins for everyone if a break does come.

-------------------------

onedigitmoney | 2026-12-09 03:00:27 UTC | #64

I have some questions on the requirement that wallets provide a SHRINCS spending path so funds stay spendable if the P-521 leaves are disabled.

I ran a hazard analysis on the design using STPA (System-Theoretic Process Analysis) (*Leveson and Thomas, STPA Handbook, 2018*), a safety-engineering method that looks for losses that occur when every component works as specified but a control loop lacks feedback. Three wallet-side questions arose from this, which I can't find raised through post 59. None depends on whether the claimed break is real.

**1. What does a mnemonic restore need in order to regenerate the SHRINCS leaf?**

In the SHRINCS draft, `shrincs_keygen` takes a 48-byte seed and a two-byte `sf_structure` (shape, depth), and the public key is `pk_seed || sl_root || sf_root`. So the public key depends on the tree structure chosen at key generation. The serialized secret key carries `sf_structure`, which covers key import. It does not cover the usual wallet case, where the backup is a mnemonic.

Hypertree pruning adds a second dependency. The draft says implementations that prune "must reproduce the same pruning strategy when regenerating a key," the write-up it cites says a pruning signer derives a different public key from the same secret, and the pruning choices are not in the serialized key. On top of that, the output commits to a script tree whose layout the wallet also chose.

So a mnemonic alone does not determine an address. A wallet that regenerates with different defaults shows a zero balance, which at least is visible. The worse case is a wallet that takes public keys from a descriptor or watch-only file. It finds the coins and spends through the P-521 leaf, so the restore looks complete, while the SHRINCS key it would generate does not match the leaf. Nothing reveals that until the ECC leaves are disabled.

Is a wallet BIP planned that pins derivation from a wallet seed, default shape and depth, and pruning (or forbids pruning for seed-derived keys), and that requires a signer to check its regenerated public key against the one in the leaf?

**2. How does an owner confirm the fallback is live before it is the only path?**

An address is a hash of the tree, so nothing visible shows whether it contains a SHRINCS leaf, and only a signature shows that the leaf is one the owner's signer can use. A wallet that spends through P-521 never produces that signature. Before disabling, finding a dead leaf costs one ECC spend into a repaired wallet. Afterward there is no remedy. As drafted, the first real test of each wallet's fallback comes in the period when failure is permanent.

Two suggestions:

* A signer self-test before first showing an address from a tree: regenerate the SHRINCS key, rebuild the root from the complete leaf set, and make and verify a stateless signature off-chain.
* One small spend through the SHRINCS leaf at onboarding and after any restore. These spends would also give an on-chain measure of how much of the installed base has a proven fallback, which a later disabling decision has no way to know today.

**3. Does "static SHRINCS key as backup" mean one key across many addresses?**

The state-management guide's simplest defense against counter reuse is a unique SHRINCS key per address. SHRINCS has no xpub-style public derivation, so a watch-only wallet cannot make fresh keys on its own, which pushes toward one static key.

The post offers the P-521 hybrid as the hedge for implementation problems in stateful use. That hedge holds only while P-521 does. Once ECC leaves are disabled, every spend is SHRINCS, the stateful path is about 10.5 times smaller, the hybrid adds nothing, and a static-key wallet cannot use the fresh-address defense either.

Is the intended guidance that static fallback keys sign stateless only? Or that signers export batches of per-address SHRINCS keys to watch-only software?

*Disclosure: I used an AI model (Claude) to help run the analysis and read the drafts. Corrections welcome. I have a full analysis document I can point to, but my posts have been hidden when trying to submit this, and I suspect it may be due to links in the document. So I can post the full analysis as a follow-up if anyone is interested.*

-------------------------

AntoineP | 2026-12-09 03:41:44 UTC | #65

Thank you all for the numerous comments.

One of them that stood out was a desire for options that continue to use battle-tested secp256k1. Our goal was to design ways to move off secp256k1 as confidence in its security appears to be reducing, so it was inconsistent to include a secp256k1 option.  However, the same does not apply to hybrids involving it, and their lack was poorly motivated and an oversight.

An option that doesn't exclusively consist of cryptography novel to Bitcoin is appealing, and we've updated the proposal above to include a P-521 + secp256k1 option inside the ECC leaf. That is a far more practical way to continue using secp256k1 than only in combination with SHRINCS. SHRINCS is intended to be the long-term secure backup option, but impractical for usage at scale due to size and lack of BIP32 xpubs or other features.

The same addition is made to the PQC leaf, in the form of a SHRINCS + P-521 + secp256k1. This mirrors the options on the ECC side, but with a SHRINCS component added, so that ECC disabling means the exact same options remain apart from adding SHRINCS.

-------------------------

Jane | 2026-12-09 04:49:43 UTC | #66

How about we just let people choose instead of trying to force action on a user?

![common_sense|601x500](upload://5Y9Q4ly5xNohsj7ZMPihWIF147v.png)

Lets see how many people are going to trust a new curve when they're given the option not to. Just simply give the option of a PQ path and leave the current path alone, if users want to upgrade, then upgrade, if not, then lose your coins. Simple as that?

-------------------------

benthecarman | 2026-12-09 04:55:24 UTC | #67

[quote="conduition, post:42, topic:3338"]
Tripwire is not meant to prevent theft - it is meant as a ‘sword of damocles’ which provably threatens anyone who might think they could rely solely on ECC for spending. The idea is to demonstrate conclusively that the pure ECC spending path *will* be disabled eventually, so you better damn well have a PQ leaf available for when that happens.

Without Tripwire, any future EC disabling softfork could be labeled as confiscatory, so if you can agree that we may someday need to disable ECC in the new output type, you should also want tripwire on it to make that practically possible in future consensus debates

[/quote]

This just feels paternalistic and unneeded imo. If we aren't disabling ECC globally, why do we need to for just this script type. It is just being used a forcing function to make people add a PQ leaf. If we want to take that stance, why don't we add trip wires for OP_SHA1 and OP_RIPEMD160 too?

We should just give users/developers options and let them decide how to custody their coins.

-------------------------

ZmnSCPxj | 2026-12-09 05:27:58 UTC | #68

[quote="tony, post:59, topic:3338"]
Will both P-521 and SHRINCS support conventional M-of-N multisig?

Can we mix and match signature schemes (including secp256k1) within a multisig and combine them with timelocks?

Are there any significant limitations compared to today’s multisig capabilities?
[/quote]

By conventional do you mean `OP_CHECKMULTISIG` or similar? As I understand the proposal, all opcodes remain "the same" but the `OP_CHECK*SIG` opcodes will branch depending on the leaf script version, i.e. if you put a leaf version with `a` then the opcodes will check the public key, expecting either a SHRINCS pubkey, a SHRINCS pubkey concatted with P521 pubkey, or a SHRINCS pubkey concatted with P521 pubkey and secp256k1 pubkey, and check the signature input --- which must be concatted signatures as well, and all signatures validate.

If you mean linear Schnorr signatures and MuSig2, P-521 is "just another" ECC, just larger, so the same Schnorr and MuSig2 maths will work. However, in practice you can only use leaf `b`, which has P521 or P521 concatted with secp256k1; I believe as a hash-based signature scheme SHRINCS is simply a no-go with what cryptographers would call "multisig" i.e. actually having multiple signers contribute partial signatures that a third-party with only public information can assemble into a fully validating signature that is indistinguishable from a single signer generated one.

You can mix and match signature schemes but only to the extent of the version.  So:

* version `a`, a `OP_CHECKMULTISIG` can have different pubkeys of any combination of the below:
  * SHRINCS
  * SHRINCS + P-521
  * SHRINCS + P-521 + secp256k1
* version `b`, a `OP_CHECKMULTISIG` can have different pubkeys of any combination of the below:
  * P-521
  * P-521 + secp256k1

Note also that there is a "tripwire" for version `b`: that is, there is a point generated in a NUMS manner (basically, we will get some publicly-known string, hash it (likely with SHA-2-256), and use the hash as the X coord (or is it Y, I keep mixing them up) of a point to be used as pubkey) and if anyone can show a signature for that pubkey, consensus code will fail all version `b`s.  I believe this tripwire would be an secp256k1 point.

(WARNING: the proposal is in flux and being edited in real time, so this explanation makes sense for the proposal AT THIS TIME, and might diverge if the proposal is edited again)

The big loss here is the ability for "true multisig like your cryptographer made it" that is, the ability of multiple signers to create partial signatures that can be assembled into a full signature that is indistinguishable from a single-signer-generated one, which by my understanding is not possible in SHRINCS. You *could* use version `b` but there is a tripwire there.

-------------------------

ZmnSCPxj | 2026-12-09 05:36:12 UTC | #69

[quote="conduition, post:60, topic:3338"]
Please don’t believe that secp256k1, or any cryptosystem for that matter, is immune to cryptanalysis. Satoshi was prescient perhaps, but not omniscient.
[/quote]

By the same token, SHRINCS is not immune, either, and may have a flaw that ECC does not. My suggestion is to tripwire SHRINCS too, and disable version `a` if it triggers.

-------------------------

ZmnSCPxj | 2026-12-09 05:48:48 UTC | #70

[quote="Danblitz, post:56, topic:3338"]
I see many are doubting, but Is not just Antropic, Google / Apple / Microsoft are yanking ECDSA P-256 CA Certs in 3 months, Cloudflare changed their PQC timeline to 2027, I work in a big bank and we are mandated to move to PQC. I doubt is just collusion from all these big players, whatever was shown to them, was enough to make them act.
[/quote]

In 2006 the NSA started the SHA-3 competition because of fears of the demise of SHA-2.

Later it turned out those fears were not as well-founded as initially thought.  Two decades later, we continue to use SHA-2 with no issues.

Google, Apple, and Microsoft are composed of fallible and corruptible human beings, too, possibly including human beings, in positions of authority capable of overriding technical expertise ("we are mandated to move to PQC"), who are ***ALSO*** heavily invested in Anthropic and similar trash.

(It is precisely that positions of authority are so corruptible that Bitcoin even exists as a project)

Until the proof if publicly visible, we know nothing.

-------------------------

conduition | 2026-12-09 06:13:41 UTC | #71

[quote="ZmnSCPxj, post:70, topic:3338"]
Until the proof if publicly visible, we know nothing.
[/quote]

On that much we can certainly agree. I suppose the debate is mostly around what we should be spending our limited resources working on in the meantime. I would prefer not to deploy *any* new ECC until the attack's severity is at least proven in ZK, if not fully published. Though I suspect i may be in the minority there. 

[quote="ZmnSCPxj, post:69, topic:3338"]
By the same token, SHRINCS is not immune, either, and may have a flaw that ECC does not. My suggestion is to tripwire SHRINCS too, and disable version `a` if it triggers.
[/quote]

This is a very interesting question... SHRINCS reduces to not a single assumption, but a set of weak assumptions on truncated SHA256. Unlike Schnorr which reduces to straight ECDLP in the ROM, it's not immediately clear _how_ we'd construct a tripwire for it. I suppose the simplest and most obvious is just "invert this fixed truncated SHA256 hash", but that may not capture all the possible ways SHRINCS as a system could be attacked.

-------------------------

ZmnSCPxj | 2026-12-09 06:26:36 UTC | #72

[quote="conduition, post:71, topic:3338"]
This is a very interesting question… SHRINCS reduces to not a single assumption, but a set of weak assumptions on truncated SHA256. Unlike Schnorr which reduces to straight ECDLP in the ROM, it’s not immediately clear *how* we’d construct a tripwire for it. I suppose the simplest and most obvious is just “invert this fixed truncated SHA256 hash”, but that may not capture all the possible ways SHRINCS as a system could be attacked.
[/quote]

That seems like a strange property to have. It suggests to me that the SHRINCS valid pubkey space is sparse, with some public keys not being valid SHRINCS keys, and we otherwise have no way of knowing whether a particular string of bits of the same length as a SHRINCS pubkey is valid or not. This implies that SHRINCS is not efficient (there are invalid public keys, why are we spending bits on storing and transmitting) and that inefficiency might be an avenue to attack.  Maybe.  I am not a mathematician.  All I know is that "weak assumption" is better than "strong assumption", but having a *set* of ANDed assumptions is not better than having just one assumption (though a set of ORed assumptions is better).

-------------------------

kloaec | 2026-12-09 06:32:09 UTC | #73

This new output type should allow secp256k1 alone, otherwise it lets Taproot users like myself to choose again between inefficiency (this or Segwit v0) or a public key onchain (Taproot v1).
I don't believe anyone here has specific information that secp256k1 is "broken" or even reduced in security.
We know secp256k1 is, so far, secure and battle-tested unlike the other 2. Let me use it if i want to, without forcing me to bloat my transactions with other signatures.
I am a multisig user, so it might cost me a lot more (both in fees and UX)  to be forced so sign with multiple algo.

I also view the "tripwire" as a complete red flag, I don't understand how it even ended up there. If you want a canary, do a canary. Don't disable ECC for my 0.001 BTC outputs just because a months long, multi-million dollar (and that seems very conservative) attack broke a NUMS.

Basically, I don't like it, it's a very weird proposal that, once again, tries to decide what's best for me, when it'll just make things worse. If you want users to go forward with yet another output type, **make it strictly better than existing ones.**

What I would be up for:

* Same behavior as current Taproot, but no pubkey onchain (no tripwire, secp256k1 working as usual)
* OPTIONAL other crypto available
* no tripwire deactivating anything. Or at least opt-in if you really must, but that's paternalistic at best.

521r1 vs other large curves are also worth discussing more in-depth IMHO.
It feels rushed and will get a lot of pushback IMHO, completely unlike Core so far.

Finally, it's worth explaining the new backup, signing device, and amount of work on the software wallet side, as these will be again big UX annoyance for end users.

-------------------------

Jane | 2026-12-09 07:09:27 UTC | #74

To the people reading passively, let's also take a step back and think at large about the whole quantum scare: 

(Not saying its good or bad, I can't comment on the technicality of SHRINCS)

Do we even know how battle tested SHRINCS are? 

How are we going to deal with multiple increase in sig sizes on chain? 

Do we even know the full theoretical attack vectors it has, are these scoped?

How much implementation risk is there, is this easy or difficult?

This is only talking about the quantum side. We don't even know if the quantum side is fully dependable or reasoned out, and yet, we want to swap curves at the same time?

Think about who is attempting to make you afraid and using subtle emotional arguments thereby forcing your hand to adopt something quickly.

First principles and common sense first.

-------------------------

tobysharp | 2026-12-09 07:09:53 UTC | #75

Great work, thanks for the proposal. Just one question.

I see that, unlike secp256k1, P-521 doesn't have the GLV endomorphism property, which leads to an important efficiency optimization in validation. What are the reasons for not choosing another curve with this property? 

Thanks.

-------------------------

jeffg | 2026-12-09 07:22:34 UTC | #76

> What are the reasons for not choosing another curve with this property?

There are no larger curves with the same endomorphism. It is possible to "expand" secp256k1 to 384 or even 512 (see @roasbeef and @calle repos doing exactly this from a few days ago), but those are completely new curves (same family as secp256k1 but not the same curve). Which, fwiw, is basically the same as secp256k1 was when satoshi chose it.

To be honest, I'm disappointed with the lack of discussion about other potential curves here. the issue (if it exists) is with 256-bit curves. decaf448 is one widely deployed, non-NIST/NSA, very well tested option that gives us larger security and keeps most/all of the schnorr-based features we want (frost, muSig, etc) with much higher security. Certainly doesn't have to be that one, but my point is that there is no need to trust NIST/NSA on anything and we still have options of well-used/tested curves.

The idea of locking ourselves into shrincs (and hybrids) and adding a kill switch for ECC when we have absolutely no proof of a reduction in security seems crazy to me. I want to have options, that I can chose as more information becomes available, not a commandment from on high about what output to use.

-------------------------

joostjager | 2026-12-09 08:26:22 UTC | #77

After the update, secp256k1 only appears together with P-521, so adding SHRINCS on top of secp256k1 alone, which several people asked for, still isn't possible. It seems some people still trust secp256k1 and just want to add a SHRINCS escape hatch on top of it.

-------------------------

joostjager | 2026-12-09 08:46:41 UTC | #78

If one of the goals is to restore confidence in Bitcoin quickly, convergence might matter more than completeness. What reassures people is probably less the exact feature set and more seeing the community line up behind a plan, and every contested component delays that. So it may be reasonable to pick the smallest core with broad support, accepting that another change may be needed later.

-------------------------

AdamISZ | 2026-12-09 10:14:30 UTC | #79

[quote="conduition, post:60, topic:3338"]
Past performance does not predict future results.

Almost every cryptosystem ever invented has been broken eventually, and many of those systems also withstood decades, sometimes centuries, of analysis with extremely high-stakes bounties, bounties worth more than mere money: Control of the lives and liberty of millions of people, of dynasties, and empires.

[/quote]

Yes that is strong evidence that everything fails eventually. However it is a non-sequitur to go from "because everything fails eventually, therefore this thing which has withstood attack for X years is likely to break soon" - the opposite is the correct deduction, if anything. The comparison is not between "this thing that has withstood attack for X years but has no security proof" and "this other thing that is new, but has a security proof" - if we are comparing secp256k1 and a 512 bit curve alternative. The tradeoff is "this thing which has withstood attack for X years and has no security proof" and "this other thing that clearly theoretically is stronger but has not been tested, and has no security proof". It's not at all unreasonable to land on the latter, but notice that my point was very specifically:

[quote="AdamISZ, post:46, topic:3338"]
it does in fact make sense to consider redeploying secp256k1 in response to a potential break of secp256k1.
[/quote]

... *consider* : remember I was responding to your claim that it is illogical to *consider* redeploying secp256k1. Again, it's not illogical, I reject the premise, as per this reasoning.

(To be clear there are other reasons some people are advocating for secp256k1's inclusion, too, but I don't think this one is to be ignored either).

-------------------------

darioAnongba | 2026-12-09 11:48:44 UTC | #80

[quote="AntoineP, post:65, topic:3338"]
we’ve updated the proposal above to include a P-521 + secp256k1 option inside the ECC leaf. That is a far more practical way to continue using secp256k1 than only in combination with SHRINCS.

[/quote]

Thank you for the update. That said, the new proposal is a bit frustrating. Bringing secp256k1 back only if it is forcibly tied to P-521 is not what people were asking for.

This is me reiterating my arguments:

1. Mandatory P-521 is pure speculation. The only primary documents we actually have to scrutinize are the US government/NSA announcement and the joint statement from Anthropic and OpenAI. Both explicitly recommend moving to *post-quantum* cryptography (which is the SHRINCS path). Neither proves that 256-bit curves are uniquely broken while 521-bit NIST curves remain safe. Forcing P-521 onto everyone is IMO an attempt to calm down fear and hysteria based on an unconfirmed assumption that a bigger curve buys us safety.
2. This is paternalistic and non-neutral. Because the P-521 assumption is unproven speculation, a standalone secp256k1 leaf alongside SHRINCS is completely legitimate. If others want a P-521 leaf as an option, fine, let them have it (even if it is over-engineering IMO). What you shouldn't do is force users into a curve by refusing to allow a clean secp256k1 + SHRINCS path.
3. The Tripwire is a non-starter by design. Embedding a consensus kill-switch that can be triggered by outside forces to disable spending paths is the same paternalistic mindset. Bitcoin should not ship consensus mechanisms that hand external actors a lever over protocol rules.

We need a neutral upgrade, P2MR with a standalone secp256k1 leaf and a SHRINCS post-quantum fallback, without a Tripwire.

[quote="conduition, post:71, topic:3338"]
I would prefer not to deploy *any* new ECC until the attack’s severity is at least proven in ZK, if not fully published. Though I suspect i may be in the minority there.

[/quote]

You might be surprised that this stance is likely not the minority. I personally think it's the best one for the reasons mentioned above (keep secp256k1, so no new ECC + SHRINCS, easy and to the point of the NSA + AI labs warnings, no over-engineering, no speculation).

-------------------------

SomberNight | 2026-12-09 11:50:54 UTC | #81

HD multisig wallets are not possible when using SHRINCS. This is because there is no bip32-like unhardened derivation for SHRINCS, so cosigners cannot share "xpubs" for SHRINCS with each other, so it is not possible to derive addresses without having all the secret keys.

To somewhat side-step this limitation, we could use "k/n ECC + 1/n PQ" HD wallets. To spend from those, k cosigners need to sign using ECC (e.g. schnorr) AND any one of the cosigners need to sign with SHRINCS. This is secure against home invasions as long as the burglar cannot break ECC. So this scheme is true multisig for the ECC part but is actually singlesig for the SHRINCS part (but both parts need to sign to spend).

However this scheme is not possible with the current draft soft fork proposal: if the tripwire activates and only PQC leaves remain, every sig must contain a SHRINCS part. Even without the tripwire, the current draft precludes this scheme as it splits the Leaf versions into two separate ECC leaves vs PQC leaves world, where neither world allows for leaves that can contain a mix of ECC-only sigs and PQC sigs.

I think it would be better to allow more freely mixing ECC and PQC sigs in the same leaf version.
If we wanted a tripwire, the restriction could be that leafs that contain a non-PQC OP_CHECKSIG must also contain a PQC OP_CHECKSIG (perhaps even unexecuted).

see a bit more details here: https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/15

---

Big thanks to everyone working on this draft btw.

-------------------------

zkchesterton | 2026-12-09 11:54:30 UTC | #82

The thing that I don't get with the Tripwire's usefulness as a fork-consensor is that if difficulty in reaching consensus on a crypto switch-off (assuming that is even something we want to do) scales with how expensive it is to attack. From this perspective, the Tripwire is only useful precisely when you can least trust it to be tripped honestly and it can be most trusted to be tripped honestly precisely when it is the least useful.

-------------------------

pyth | 2026-12-09 11:56:33 UTC | #83

Hi all, thanks for working on this,
while I think it's very important some spend time digging this subject, I found the tone of the proposal and the (urging) communication around  it disproportionate, afaik it has been triggered by a wave of vagueposting from ppl/entities likely trying to "pump their stock", or possibly launching a social attack on bitcoin. This could also imo be a very bad precedent if few rumors on X are sufficient to retarget the focus of talented bitcoin contributors into changing core foundations of bitcoin.

imho we should not even think to finalize nor activate such proposal until we have more informations about if/what's really broken, in my experience there is never a good solution to a vague problem.

A few thoughts about the technical proposal itself:

# secp256k1 and how sig scheme are bound to leaves

I definitively think secp256k1 must be part of this new taproot version, and happy to see it has been added in the last edit, but imo the leaf version should not dictate which signature scheme is allowed in the leaf, I'd rather have one leaf version where each checksig opcode has a variant for each of these scheme:
 - ecdsa / secp256k1
 - schnorr / secp256k1
 - SHRINCS
 - P-521

this way one could use a custom combination instead of being restricted to an "hardcoded" one, for instance a "single sig" wallet could have 2 leaves:
 - a regular `secp256k1_schnorr(A)` leaf used as happy path as long as nothing is provably broken in this configuration (or in the cases where an attack is just not economicaly viable by a very high factor)
- an "apocalypse backup" leaf like `and(secp256k1_schnorr(A), secp256k1_ecdsa(A'), shrinks(A''), p521(A'''))` where A/A'/A''/A''' are all (hardened) derived from the same mnemonic phrase, so the UX could be very similar to a "normal" single sig

what I like about the backup is it also prevent something that seems not even considered in this proposal: the new proposed signatures schemes could be broken **before** secp256k1. imo this isn't a far fetched scenario especially if we pick a NIST curve. It also seems scaling better, we dont pay the price of heavier sigs until (or if) it's really necessary, for instance consolidating a bunch of 10_000 sats utxo will almost certainly never be at risk, so you could "safely" use the regular leave even if an attack was technically possible.

# new crypto

I'm not a cryptographer, so it's a bit hard for me to give an opinion, the only thing my gut tell me is whe should stay away of curves/scheme approved by entities that has a documented history related to introducing backdoors into crypto-primitives.

# tripwire

I can see why one could want this from a theorical POV, but I think it's a very bad idea in practice, there is no one-threshold-fit-all, and at least I expect to have a way to opt-out of the mechanism (like with a different leaf version), just let me decide whats best for me and pay the price for it

As a last point, I'd like to say it's extremely hard to build good solutions/products on bitcoin for a simple reason: ppl working on the R&D of low level/protocol primitives are very often not the ones building the final product nor talking to users. Wallet/signing devices devs often need time to digest what the R&D guys conceptualized, and hit simple problems that are really hard to solve because some details/edge cases have been overlooked during the specification phase.

So please don't rush things while nothing is provably broken: a wrong fix can have worse consequences than the initial problem.

-------------------------

SomberNight | 2026-12-09 12:06:19 UTC | #84

[quote="pyth, post:83, topic:3338"]
* ecdsa / secp256k1
* schnorr / secp256k1

[/quote]

I think it would be complete overkill to allow ECDSA in the new output type. Not even segwit v1 allows it. Why would you want it? Let's keep it "simple", and only allow schnorr for the ECC part.

-------------------------

pyth | 2026-12-09 12:16:24 UTC | #85

for the sole reason we dont even know what problem this is intended to solve, if/when when have more details about what's possibly broken I'll agree to drop the ecdsa option, but at this point we just dont know and there is practically no cost to allowing it (but hey, I'm not a cryptographer, just a guy that try to make a "wallet" with a not terrible UX)

-------------------------

SomberNight | 2026-12-09 12:18:05 UTC | #86

[quote="pyth, post:85, topic:3338"]
there is practically no cost to allowing it

[/quote]

Of course there is cost to it. Currently, in segwit v1, OP_CHECKSIG means schnorr, while in segwit v0 and legacy script, OP_CHECKSIG means ecdsa. If you want to allow both, we need new opcodes.

-------------------------

pyth | 2026-12-09 12:23:03 UTC | #87

[quote="SomberNight, post:86, topic:3338"]
If you want to allow both, we need new opcodes.

[/quote]

yes, my point is we should add new opcodes anyway, and to repeat myself, we dont really know the problem to solve, maybe it's absolutely useless, I'm trying to keep an open mind until we know if/what is broken

-------------------------

SomberNight | 2026-12-09 12:38:57 UTC | #88

(I am not a cryptographer either.) Unlike ECDSA, Schnorr has a security proof assuming the hardness of ECDLP.

see [https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0340.mediawiki#L34](https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0340.mediawiki?plain=1#L34)

AFAIU, Schnorr being broken implies ECDSA being broken.

-------------------------

pyth | 2026-12-09 12:42:35 UTC | #89

[quote="SomberNight, post:88, topic:3338"]
AFAIU, Schnorr being broken implies ECDSA being broken.

[/quote]

In this context I'd agree to not have ecdsa, but I'm just not sure it's interesting to discuss that at the moment, we dont even know what means "broken", it's potentially only a social attack on bitcoin

-------------------------

ZmnSCPxj | 2026-12-09 12:55:40 UTC | #90

Let me counterpropose something and see if it gets better traction.

To the point "look at my cryptosystem, all ye mighty, and despair" (i.e. all cryptosystems fail eventually), we should consider the design instead:

* Use a TLV for public keys and signatures.
  * The type indicates what cryptosystem to use. The length is the length of the pubkey / signature in that cryptosystem.
    * Unrecognized types are accepted as "pass". This allows softforking in new cryptosystems later.
  * Allow concatted pubkeys / signatures; `OP_CHECKSIG` and friends will consider this as "pass" if all pubkeys  and signature types it recognizes pass validation (and skip unrecognized cryptosystems).

This is the better hedge, because we may eventually need to move to new cryptosystems.  Include all the things!  Use lattices!!!!  Use SHRINCS!  Use SHRINCS+secp256k1!  Use secp256k1+secp512k1!  Use lattices+SHRINCS!  Use novel crypto handrolled by a random person off the Internet!

The point is to ease being able to transition Bitcoin into different new cryptosystems for public-private key cryptography.

The above is for how things are validated at the SCRIPT layer.  However, there is also the consideration that ***different cryptosystems have different amounts of processing per byte of signature***.  So I also propose adding a ***variable weighting*** scheme.

* Use a new SegWit version.  Let us call this SegWitv2.
* At the SegWit `witness` field, we have a single hash committing to the `v2_witness` field.
  * `v2_witness` is a new field that is not sent to pre-SegWitv2 peers.  Thus, to pre-SegWitv2 peers, `v2_witness` has a weight of 0, which is great because we can easily increase weights in a softfork but cannot decrease weights so easily.
  * `v2_witness` has a type associated with each witness entry.  In the SCRIPT level, the stack is now typed and opcodes also validate the type associated with any stack inputs they consume.
  * The types for `v2_witness` stack items are:
    * General: these have a fixed, low weight per byte.  These are things like preimages, Merkle tree branch hashes in the Merkle tree existence proof.  I suggest making this lower than the current 1 WU / byte.
    * Program: these have a fixed, medium weight per byte.  The SCRIPT revelation of the Merkle tree existence proof must be of this type, or else pre-SCRIPT validation fails.
      * If we all suffer a brain injury, we can also add `OP_EVAL` which insists that its input program is of the Program type.
    * Signature: these declare a claimed weight. In pre-SCRIPT validation we accept that weight as true provided it is equal to or higher than the weight of General-type.
  * The type is ignored by most OPcodes.  However, `OP_CHECKSIG` and similar:
    * Validate that the signatures have the Signature type.
    * Will calculate the total weight of each cryptosystem type in the signature TLV sequence, add them up, and compare it to the claimed weight.  If the actual weight is greater than the claimed weight, fail validation.  For `OP_CHECKSIG`, `OP_CHECKMULTISIG` and `OP_CHECKSIGADD` these directly fail, not return a failure result on the stack!

This allows us to define the weight per byte of different cryptosystems differently, as various cryptosystems may have different amounts of processing per byte of witness item.

The `wtxid` commits to the SegWit `witness` stack, and with SegWitv2, the sole entry in the SegWitv0/v1 `witness` commits to the `v2_witness` stack.

In particular I think we should really lower the weight of preimages compared to signatures, preimages have very little processing compared to signatures. They still need to be transmitted, so they cannot be order-of-magnitude lower, but I think they should still be lower (i.e. General types above).

-------------------------

pgoorha | 2026-12-09 12:55:38 UTC | #91

Are you guys considering a a legacy signature sunset with a permanent recovery path here? Seems logical to have the deadline apply to spending with the old signature alone. A holder who can independently prove control of a specific coin keeps the right to claim it later. 

1. You're giving holders somewhere safe to move by activating the new output type and giving wallets, hardware signers, and custodians time to support it. A holder should then be able to migrate, restore a backup, and spend from the new output before the clock starts. Your proposal alread addresses this first step and leaves legacy coins to a separate decision. 

2. Then just publish one rule for everyone. Specify exactly which exposed legacy outputs it covers, the block height at which their old spending path closes, and the evidence nodes will accept afterward. Adopt those terms through Bitcoin’s consensus process. Apply them equally to a 2009 mining reward and any other output meeting the same criteria. No one needs to identify “Satoshi’s addresses.” 

3. Give a nice generous window until the cutoff, whereby a holder can use the existing key to move the coins. Satoshi could do so without identifying himself or explaining the transfer. This is the opportunity available even to someone whose wallet generated independent keys and never had a master seed. 

4. Then, at the cutoff, freeze each covered output that remains. Nodes enforcing the new rule reject a spend authorized solely by the retired signature. The output stays on the ledger. Recovering its old private key after that point becomes insufficient to move it.

5. Then allow a claim at any later date under a published test. The claimant must prove knowledge of an independent secret already tied to that exact output. A possible example is a retained seed that generated its public key under a specified, vetted derivation rule. The proof must keep the secret private and bind authorization to the claimant’s chosen destination, so copying the proof cannot redirect the payment. We would need to concede that this route requires a reviewed proof system and only works for outputs with qualifying evidence. 

6. Routinely let nodes verify the claim. A valid proof releases precisely the coins it covers. Otherwise, they remain frozen. A public writing sample, a convincing biography, or signatures from several old addresses confer no special entitlement. There is no tribunal and no exception for the founder. 

For Satoshi, there are three outcomes. 1. Migrate before the deadline and retain control. 2. Return later with qualifying independent evidence and recover the particular coins it covers. 3. Do neither and the coins stay frozen. The remaining risk is theft *before* the cutoff, while the old signature still works. That is why the timing matters in both directions: holders need a fair chance to move, and delay leaves exposed keys spendable for longer.

-------------------------

show1225 | 2026-12-09 14:02:31 UTC | #92

Unfortunately and structually, we have to somewhat rely on speculation as the government did not / will not disclose the detail but we have to move.

What we can speculate from NSA's releases:

1. 256-bit curves have already lost or will likely to lose the minimum 128 bit security (but are not practically attackable anytime soon).
2. The attack is classical (not quantum)
3. ECC and RSA have not degraded to be solvable by classical computers in polynomial or quasi-polynomial time (If so, their tone should be different.)

In that case, P-521 will buy a lot more time than secp256k1, most provably until CRQC arrives.
If you really doubt the security of P-521 curve, then you can hybrid P-521 and secp256k1.
We could even use P-256 curves as a bumper.

-------------------------

roconnor | 2026-12-09 13:54:29 UTC | #93

I haven't seen any discussion on the cost of P521 verification.  I know it is a bit early in the development cycle, but do we have any idea how much the P521 verification is going to cost on a per vByte basis in comparison to secp256k1?  In turn how is this going to affect block validation time, and block propagation time?

My understanding is that, generally speaking signature verification scale cubically in the bitsize of the ECC curve while the on-chain data only varies linearly in the bitsize of the curve.  Thus P-521 is going to be around 4× more expensive to validate on a per vBtye basis and probably much worse in practice given how optimized secp256k1 is.

The obvious alternative is P-384 which is cited as acceptable in the linked US government advisory. This would be *merely* 2.25× more expensive to validate on a per vBtye basis in theory, and again probably worse in practice. (as well as allowing users to have smaller transactions)

Is this extra validation cost really going to be acceptable?  Do we need to pad these new ECC signatures to increase their weight?

-------------------------

pyth | 2026-12-09 13:56:44 UTC | #94

@AntoineP maybe you should link this related post in the OP: https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts, I've been pointed at after posting my first comment here.

So something that was not obvious to me in the OP is why the separate leaf types, so my understanding is: it's just to make the tripwire works.

I think then there could just be a 3rd leaf version that has no tripwire feature and let mix sig types

-------------------------

MattCorallo | 2026-12-09 14:02:26 UTC | #95

Regarding the desires for a "choose your own adventure" approach to cryptography migration, I have a few comments.

We want people to migrate to safety. We can't just look at the "let me make my own decisions" response but also have to look at what those decisions would be. A common refrain I've seen is "let me keep using secp256k1 bare, behind a hash, and maybe have a PQ leaf behind if because I don't think anyone will break that".

I think this view entirely misses the risk profile we're in today. Let's imagine the ECDLP attack that (apparently) exists is similar in nature to the best known non-EC DLP attack. That would imply that there's some precomputation step that you do that's expensive and then each individual key you want to calculate the private key for is "free"! A hash ain't saving you there!

The Bitcoin system only works as long as there's broad, easily-understandable confidence in the underlying assumptions the Bitcoin protocol relies on. A world where every wallet has its own nuanced assumptions that can't realistically be communicated to their users isn't a world where users are safe, nor is it a world where people can remotely trust Bitcoin (let alone self-custody!).

An explicit goal at least I have here is to get to a point where "z-addresses means my funds are SAFU". Its easy to understand for bitcoiners who want to self-custody but don't live on X and spend all their waking hours learning about bitcoin, and easy for developers to deal with (rather than us pushing a million nuanced decisions about relative security of various cryptographic assumptions to the hundreds of wallet developers out there!)

-------------------------

Specter1 | 2026-12-09 14:04:15 UTC | #96

Thanks for the update. I get the intent: secp256k1 is back via additive hybrids, and that answers a lot of the pushback.

But it looks like we're trying to satisfy every part of the community by adding a leaf for each request. We're at five combinations, and people are already asking for more. Each one adds consensus code, test vectors, wallet support and audit surface. It also splits users into smaller, more fingerprintable groups, and since only the Merkle root is visible, it's one more way for a wallet to build a tree with no usable leaf.

A smaller set could cover most of it:

* **P-521 + secp256k1** for everyday spending
* **SHRINCS + secp256k1** as the PQ fallback

Given the time pressure, defaults will ship newer, less-reviewed code. Pairing each leaf with secp256k1 means a bug in the new primitive alone can't lead to theft. If a break is announced, users are already covered: P-521 and SHRINCS hold if secp256k1 weakens, and if it's quantum, the tripwire takes out the ECC leaf and everyone already has a PQ leaf to exit through.

The cost is roughly 100 extra bytes per ECC spend and a slightly higher lock-up risk if a verifier wrongly rejects a valid signature. That seems a fair price for two leaves instead of five.

-------------------------

kanzure | 2026-12-09 15:01:55 UTC | #97

[quote="ZmnSCPxj, post:69, topic:3338"]
By the same token, SHRINCS is not immune, either, and may have a flaw that ECC does not. My suggestion is to tripwire SHRINCS too, and disable version `a` if it triggers.
[/quote]


With regards to the idea of a tripwire applying to each new signature type, I wonder what would happen if somehow there was a simultaneous attack against all signature types, triggering the tripwires. If the tripwires were all mandatory then that would seem to be a very bad situation. Small coins, had the tripwires not been implemented or mandatory, might be able to survive in a world where an adversary could muster enough compute to attack the tripwires but otherwise might be unable to attack small coins to the same extent. But if the tripwires are mandatory and somehow all triggered at once, which yes is incredibly unlikely, then that would be an overwhelmingly bad scenario we voluntarily entered into. Our systems likely need to survive in public long into the far future. This seems to indicate that tripwires are less favorable, besides the aforementioned paternalistic issues with the concept.

-------------------------

instagibbs | 2026-12-09 15:41:47 UTC | #98

CAVEAT EMPTOR: Very early numbers, but looks like 3.6x per-byte verification time, for some basic optimizations.

-------------------------

kloaec | 2026-12-09 15:43:31 UTC | #99

> An explicit goal at least I have here is to get to a point where “z-addresses means my funds are SAFU”. Its easy to understand for bitcoiners who want to self-custody but don’t live on X and spend all their waking hours learning about bitcoin, and easy for developers to deal with (rather than us pushing a million nuanced decisions about relative security of various cryptographic assumptions to the hundreds of wallet developers out there!)

Yet Bitcoin Script lets you do things such as anyone can spend. Users don't play with opcodes, devs do.

The people interacting here are the ones who will have to deal with these decisions later on, not end users.
We already have to deal every day with users who decide to use Segwit instead of Taproot because of weird past design decisions, you can be 100% sure that the ones who will have to deal with user questions will be us, on the front lines, not the protocol designers.

All we want is the ability to use a post quantum algo in our taproot trees. As simple as that.

-------------------------

cora | 2026-12-09 16:37:49 UTC | #100

First, many thanks for sharing this proposal, and updating based on feedback.

I believe this is a well-reasoned proposal that addresses PQC reasonably, and urgently needed concerns around 256-bit ECC, and **I do support the proposal**. For bitcoin to have value, the primitives protecting UXTOs must be sound. I agree with @MattCorallo on the UX and network security points: this should be an upgrade to bitcoin's cryptography.

The choices around cryptographic primitives should be made based on articulable technical arguments; not emotions. Since 2015, there has been questions over whether there may be a practical n^1/3 algorithm for ECDLP (cryptoeprint:2015/1018). An impractical but galactic attack is in fact proven (cryptoeprint:2012/318). OpenSSL is defaulting to >256bit ECC or hybrids now; Mozilla and Chrome is transitioning to hybrid or >256bit ECC.

As for the ECC key size, in 2011 Satoshi did say:

> I must admit, this project was 2 years of development before release, and I could only spend so much time on each of the many issues.  I found guidance on the recommended size for SHA and RSA, but nothing on ECDSA which was relatively new.  I took the recommended key size for RSA and converted to equivalent key size for ECDSA, but then increased it so the whole app could be said to be 256-bit security.  **I didn't find anything to recommend a curve type so I just... picked one.  Hopefully there is enough key size to make up for any deficiency.**

As we don't know the deficiency, and once there are attacks it is likely to be improved, being conservative on the key size seems wise.

I do not wish to bikeshed during a moment of urgency: I have no technical concerns around the security after knowing the seeds of P-521. However, I would like to suggest Ed448 for consideration on the basis of **verification performance, smaller signatures (lower TX fees / more TPS),** and **greater community acceptance**:

* We want to be conservative around ECC key size. Ed448 is still significantly more conservative and has strong security margins.
* Fast verification is important for block verification, propagation, and mining decentralisation / health.
* Edwards curves support **batch verification,** directly useful for verifying a block efficiently. **P-521 does not**.
* Ed448 signatures are 114 bytes, cheaper than P-521's 132 bytes.
* Ed448 is standardized in FIPS 186-5, TLS 1.3 (RFC 8446), etc; and has a reasonable degree of software ecosystem support already. It is not novel, nor bespoke.
* While I do not have any doubts about P-521, this is Bitcoin, and I understand many people don't like NIST curves on the basis of origin. Other than hardware support, objectively Edwards / safe curves are better: they are newer and more polished than the \~1997 P-Curves, non-NSA/NIST, widely trusted by cryptographers (including some 'paranoid' ones; you know who), and I believe choosing a non-NIST curve can help promote adoption.

I support the proposal either way, however I think **Ed448** should be seriously considered in lieu of P-521 on the basis of much stronger verification performance, and simply being a more modern / better and standard curve that fits the criteria we want. On the hardware / HSM level: I see many HSMs do have support for Ed448, even if it's not as prevalent as P-521.

But the parallel verification performance, and less implementation edges from Edwards curves is a real reason to consider Ed448; plus slightly smaller signatures -> lower fees -> more adoption; and less objectionable -> more adoption.

-------------------------


AdamISZ | 2026-12-09 16:58:58 UTC | #101


[quote="MattCorallo, post:95, topic:3338"]
I think this view entirely misses the risk profile we’re in today. Let’s imagine the ECDLP attack that (apparently) exists is similar in nature to the best known non-EC DLP attack. That would imply that there’s some precomputation step that you do that’s expensive and then each individual key you want to calculate the private key for is “free”! A hash ain’t saving you there!
[/quote]

this is a strong argument, but I'm not sure it's decisive, because it applies to one scenario.

You correctly point out: we can't know that whatever weakness that occurs is a visible degradation. It could be an all-at-once attack, previously unrevealed. So it's like, yes, it's nice to give users the ability to choose but that's not much use if it's literally impossible for them to get information to make a choice.

But we're not exactly there. Suppose I have a SHRINCS leaf + secp256k1 leaf  output. It's true that I am not saved if in 1 day, a mass attack occurs and I am trying to spend at that time. But if there's any gradualness in release of info, I *can* save myself by switching at the right time. You can say that this is unambiguously worse than say a 512 bit option. But what if the adoption of the new type is low because people are uncomfortable shifting off secp256k1? The goal is to give the maximum number of people more safety in at least *some* scenarios, right.

You might counterargue 'gradual release of info is happening right now', but I'd argue not. So far we have rumors, not the same thing. If a paper had been published with an even slightly non-galactic attack, I wouldn't go down this line of reasoning.

-------------------------

zipadoodlez | 2026-12-09 17:02:21 UTC | #102


I don't think the Tripwire should be considered at all, and I'd rather say why than just register a preference.

The proposal includes a consensus rule encoding the expectation that elliptic curve spending will eventually be disabled. That shift is visible in the language used to defend it:

[quote="conduition, post:42, topic:3338"]
Tripwire is not meant to prevent theft - it is meant as a ‘sword of damocles’ which provably threatens anyone who might think they could rely solely on ECC for spending. The idea is to demonstrate conclusively that the pure ECC spending path *will* be disabled eventually, so you better damn well have a PQ leaf available for when that happens.

[/quote]

That isn't a safety feature. It's a way of forcing a choice, written into consensus.

No consensus rule should invalidate a spend that was valid when its output was created.

Hold that principle and there is no Tripwire to design. If we're going to abandon the principle - if existing coins can in principle be frozen by consensus - then say that plainly, rather than encoding it in a leaf version and letting it arrive as an implementation detail.

-------------------------

Danblitz | 2026-12-09 17:48:37 UTC | #103

[quote="ZmnSCPxj, post:70, topic:3338"]
Until the proof if publicly visible, we know nothing.

[/quote]

In life you rarely "know", we are under high risk, soon the open models might catch up and find the same flaw, and don't kid yourself a flaw there is, NSA would not have such reaction on "nothing", the reaction is much more acute than SHA

-------------------------

jesseposner | 2026-12-09 17:35:12 UTC | #104

Given the compressed timeline for reaching technical consensus, perhaps something simple and boring might be the best first step for a soft fork: P2MR with SHRINCS only.

-------------------------

reardencode | 2026-12-09 17:42:01 UTC | #105

[quote="jesseposner, post:104, topic:3338, full:true"]
Given the compressed timeline for reaching technical consensus, perhaps something simple and boring might be the best first step for a soft fork: P2MR with SHRINCS only.

[/quote]

A thousand times this.

-------------------------

Specter1 | 2026-12-09 17:51:12 UTC | #106

SHRINCS only is the simplest start, but it leaves no cheap everyday leaf in P2MR, so most activity stays on secp256k1 alone, exactly what we're worried about given the recent claims.

-------------------------

jesseposner | 2026-12-09 18:12:32 UTC | #107

If there's an ECC opcode you're only safe if you keep your public key secret, which is hard to do because public keys were designed to be public. So then you need Tripwire to protect the ECC opcode.

So if it proves difficult to get rough consensus about Tripwire within the timeline, then SHRINCS seems like a reasonable place to start.

-------------------------

Kev | 2026-12-09 18:12:10 UTC | #108

First of all, thank you to all the devs working on this. It’s inspiring to see you step up when it matters, put a concrete proposal on the table on such a short timeline, and take people’s objections seriously.

I support the current design, including the tripwire for the new address type. If I put my bitcoin away for five years and the usual way to spend it gets disabled while I’m away, I want to know I can still spend my coins when I come back.

For that to work, my wallet needs to set up a backup way to spend those coins when I receive them. The tripwire gives wallet makers a reason to build and test that backup from day one, even if they think a break is years away.

-------------------------

jesseposner | 2026-12-09 18:29:46 UTC | #109

> That isn’t a safety feature. It’s a way of forcing a choice, written into consensus.
>
> No consensus rule should invalidate a spend that was valid when its output was created.
>
> Hold that principle and there is no Tripwire to design. If we’re going to abandon the principle - if existing coins can in principle be frozen by consensus - then say that plainly, rather than encoding it in a leaf version and letting it arrive as an implementation detail.

I don't think Tripwire should be seen as taking a position about some future decision to burn coins. Personally I'm not in favor of burning coins, but I am very much in favor of Tripwire.

Tripwire doesn't force a choice, it provides one. The principle you stated: "No consensus rule should invalidate a spend that was valid when its output was created.", actually forces a choice because it precludes the more permissive principle "No consensus rule should invalidate a spend that was valid when its output was created, **unless** the output encoded such an invalidation."

-------------------------

pzafonte | 2026-12-10 00:48:15 UTC | #110

[quote="cora, post:100, topic:3338"]
I would like to suggest Ed448 for consideration

[/quote]

*Edit: corrected to separate Ed448 from decaf448. decaf448 is a prime-order group (cofactor 1) Thanks to*@janb84 *for pointing this out. Its implementations still compute on the cofactor-4 curve underneath, so correctness depends on following RFC 9496 exactly, a layer P-521 still doesn't need.*

Thanks for laying this out. I do not fancy myself as a cryptographer, but as a software engineer and someone who cares about Bitcoin,  I was curious and wanted to learn by doing, so I ported libsecp256k1 to edwards448 to test it, I also benchmarked Ed448 port with both decaf448 and quadrant encoding based on [this specification](https://web.archive.org/web/20190214053213/https://moderncrypto.org/mail-archive/curves/2014/000363.html). Personally I didn't want to even push it up to GitHub because I felt it would represent a distraction, though I would be happy to if there is interest for educational purposes or to satisfy one's curiosity.

A few things are specific to Ed448 that are cause for concern:

Ed448 has cofactor 4, while P-521, as conduition noted, has cofactor 1. MuSig2, adaptor signatures and batch verification all assume a prime-order group, so Bitcoin couldn't use Ed448 as standardized (RFC 8032). It would need a prime-order group built on the curve, such as decaf448 (RFC 9496), whose cofactor is 1. That removes the cofactor problem for protocols, but decaf448's internal points still sit on the cofactor-4 curve, so every implementation has to follow RFC 9496 exactly, and the cofactor can resurface in code that bypasses that interface, for example by comparing internal points instead of encodings, or by importing points from an RFC 8032 Ed448 library. Mistakes there could be silent. The CryptoNote key-image bug used small-order points to spend one output many times, and it was exploited on Bytecoin: https://getmonero.org/2017/05/17/disclosure-of-a-major-bug-in-cryptonote-based-currencies.html . In my port of libsecp256k1 to edwards448, the MuSig key-comparison rule had to change because one key can be held as different points.

Batch verification is actually where the cofactor causes trouble. RFC 8032 lets verifiers check either cofactored or cofactorless, and the two can disagree on the same signature (Chalkias et al., "Taming the many EdDSAs", for Ed25519; Ed448 has the same split). Consensus needs batch and single verification to accept exactly the same signatures. decaf448, on the other hand, doesn't have this split.

Since this is a hot topic, to make this point clearer to any non-technical person who might be reading this:
In Ed448, every key comes in four forms. All four do the same mathematical job, like one person carrying four different-looking ID cards that all genuinely belong to them.

Bitcoin needs every key to look exactly one way. decaf448 or quadrant encoding on top of Ed448 are both like a rulebook that each does something like this:

* always show the one official form
* refuse the other three
* when comparing two keys, compare their official forms, not whichever form you happen to hold.

The rulebook doesn't remove the extra forms. It only tells programs to ignore them, so every implementation of the rulebook has to follow it exactly for as long as the keys are in use, and code that bypasses it, or uses raw Ed448 instead, brings the extra forms back. That includes every independent implementation in a node, wallet or hardware device, and every new version of each. Nothing crashes when one of them gets it wrong, rather a check just passes when it shouldn't.

If an implementation gets the rulebook wrong, here are the possible failure modes I can imagine:

* If one node accepts an unofficial form and the others refuse it, they disagree about which transactions are valid, and the network can split in two.
* If two signers hold different forms of the same key, their software can conclude the keys are different.
* The same coin can be spent twice. Picture a ticket inspector who stops reuse by writing down each ticket's number. If one ticket can show four different numbers, it can be used four times, which is how the aforementioned Bytecoin exploit worked.

P-521, like secp256k1, has no extra forms to hide, so it needs no such layer, and as far as I can tell, all the downsides to P-521, if it were implemented, would only need to be fixed once.

Also, RFC 8032 derives the secret scalar by hashing and clamping a seed, which rules out additive tweaks, so standard Ed448 keys can't support xpubs or Taproot-style commitments. P-521 keys are plain scalars.

Ed448's margin is also about 2^223. That puts it between P-384, which the proposal turned down for its margin, and P-521 at about 2^260. Arguably it's adequate, but if the motivation is insurance against the rumored unknown classical breakthrough, then more is presumably better given the nature of the rumor.

So if I was in the position where I was forced to pick between P-521 and an edwards448 group (Ed448 or decaf448) I'd pick P-521, even though I still remain fairly skeptical of this unknown classical breakthrough.

-------------------------

Specter1 | 2026-12-09 18:53:41 UTC | #111

SHRINCS only leaves two bad extremes: stay on secp256k1 alone, or move to SHRINCS, which is safe but heavy (roughly 9x a Schnorr spend stateless, no xpubs). [SHRINCSnet ](https://shrincsnet.com/)blocks currently hold \~620 tx, consistent with stateless-sized spends. Until the threat is confirmed, most people will stay put. Once it is, everyone rushes to migrate at once, and each migration reveals a secp256k1 key in a congested mempool, right when that key can be attacked.

A cheap leaf like P-521 + secp256k1 next to a SHRINCS leaf lets people move early and gradually. If secp256k1 weakens, P-521 holds. If it's quantum, the Tripwire disables the ECC leaf, and every migrated coin is already behind SHRINCS.

Hybrids with SHRINCS are nearly free, theft requires a break or an implementation bug in all three primitives at once, for a few percent on a stateless signature, at the cost of a slightly higher lock up risk. 

And adding anything later means another soft fork and a second migration. If the Tripwire debate can converge in time, better to ship it all at once.

---

-------------------------

vostrnad | 2026-12-09 18:55:12 UTC | #112

I think we'll have a much harder time getting a meaningful number of coins to migrate to the PQC output type (and achieving consensus on the soft fork in the first place) if a pure secp256k1 option isn't available. Especially when coupled with Tripwire, a pure secp256k1 leaf will allow people to migrate to an output type safe from classical/quantum secp256k1 breaks without having to pay the increased cost of P-521/SHRINCS until they actually need them. Without it, many people (myself included) might be hesitant to migrate early.

-------------------------

achow101 | 2026-12-09 19:05:13 UTC | #113

I am concerned about centralizing pressures that the choice of algorithms may induce.

First of all, P-521 is a curve, not a signature algorithm. Depending on the choice of ECDSA, Schnorr, or something else, the ease of implementation varies wildly, as does the availability of off the shelf solutions. In particular, my understanding is that HSMs often only support specific algorithms and curves, so P-521 with Schnorr may be difficult to get working on a HSM. This seems like it could be a centralizing pressure around libraries and organizations that have the expertise to roll their own crypto. Of course, this concern already exists with Schnorr on secp256k1.

I have more concerns with SHRINCS. The stateful component of SHRINCS concerns me as I see this as essentially a penalty for self custody. The major issue of course is the restoration of backups. For a software wallet like Bitcoin Core, I don't think there is any solution where we would be able to detect a restoration in order to switch to statelessness, instead we would be restricted to only stateless signatures. I do not see how any other software wallet would be able to resolve this problem, nor hardware wallets with the current (expected) paradigm of being able to backup with and restore from a mnemonic. Anyone using these for self custody would be forced to use stateless signatures.

I have seen claimed that stateful signatures largely benefit people who use HSMs. That basically means custodial wallets. So with SHRINCS, you have to pay a 10x penalty just for self custodying. I think penalizing users for self custody is a horrible direction for Bitcoin to be moving in.

Furthermore, the stateful component of SHRINCS appears to be non-standardized, so it seems to me that no off the shelf HSM would even support it. That means that usage of stateful signatures with a HSM is limited to those with the expertise to write custom HSM firmware, further limiting competition.

-------------------------

Specter1 | 2026-12-09 19:27:07 UTC | #114

> I have seen claimed that stateful signatures largely benefit people who use HSMs. That basically means custodial wallets. So with SHRINCS, you have to pay a 10x penalty just for self custodying. I think penalizing users for self custody is a horrible direction for Bitcoin to be moving in.

Agreed, self-custody wallets will most likely be stuck with stateless signatures, so their size is the real problem. The shrincspl.us record is already down to \~2,761 bytes, about half of today's 5,777. That would cut the 10x penalty to roughly 5x. Those variants obviously need proper review, but a Bitcoin-specific stateless parameter set looks worth working on alongside the stateful path.

It's also one more reason, alongside block space and UX, to keep a cheap ECC leaf for everyday spending until stateless gets smaller. There's no PQ alternative to SHRINCS today, so if ECC falls we'll have to live with the cost. But self-custody shouldn't have to pay it before then.

-------------------------

zipadoodlez | 2026-12-09 19:40:19 UTC | #115

Invalidating a spend at the protocol level has no precedent here. No rule change has ever made a legitimate, working output unspendable. Save for the opcodes being disabled in 2010, and the 2010 overflow block that should never have existed.

The design does five things at once: a new output type, a new signature scheme, a new curve, a new disable mechanism, and an expectation that every output carry a SHRINCS path. Only the first two are needed to address the threat as stated.

Why not the minimal version: one new P2MR output type with two leaf types, secp256k1 and a hash-based PQ scheme like SHRINCS? The secp256k1 key stays hidden until spend, and the holder can move to the PQ path whenever they choose. Holders who want secp256k1 take that risk themselves. Anything else can be added later, if evidence ever arrives that it is needed.

[quote="jesseposner, post:109, topic:3338"]
Tripwire doesn’t force a choice, it provides one. The principle you stated: “No consensus rule should invalidate a spend that was valid when its output was created.”, actually forces a choice because it precludes the more permissive principle “No consensus rule should invalidate a spend that was valid when its output was created, **unless** the output encoded such an invalidation.”

[/quote]

Script already lets holders encode any condition they control. The only thing my principle rules out is a condition triggered later by someone other than the holder. That's not more permissive, it's a transfer of control. And the choice it provides is narrow: every ECC leaf in the type carries the tripwire, and plain secp256k1 isn't offered at all.

-------------------------

jonasnick | 2026-12-10 09:00:01 UTC | #116

@rijndael

I agree that we need to be very confident in SHRINCS before it can be added to the Bitcoin protocol.

> how much independent cryptanalysis has SHRINCS seen so far?

SHRINCS is built from two components: SPHINCS+ for the stateless path and a variant of XMSS for the stateful path. We call the variant FXMSS (flexible XMSS), which is partially a novel construction. It differs from XMSS only in that the signer can choose the shape of the Merkle tree, whereas XMSS requires a balanced tree. In other words, SHRINCS does not deviate much from well-understood constructions.

What we currently have is a [draft security proof](https://github.com/SHRINCS/Security-Analysis), written by Mikhail Kudinov. Mikhail found and fixed a bug in the original SPHINCS+ security proof, was on the SPHINCS+ team in NIST's standardization process, co-invented SPHINCS+C, and has published a lot of other work on hash-based signatures. He has been working on the proof for most of this year, and we have been continuously trying to poke holes in it, including with the help of AI.

Additionally, we have two formalizations of the proof, one in [Rocq+SSProve](https://github.com/SHRINCS/libshrincs/tree/ssprove/shrincs) and one in [Lean+VCVio](https://github.com/SHRINCS/Security-Analysis/pull/1). At this point, I consider both merely proof sketches because they haven't been reviewed sufficiently by humans yet.

We're currently assembling a team of experts in hash-based signatures to review the proof in detail and produce independent formalizations.

> is there a shipping HSM that can sign for the stateless path today? [...] i buy that vendors can reuse a lot of their implementation

Implementations that directly follow the algorithms as specified in FIPS 205 only have to change a few constants in order to produce stateless SHRINCS signatures. This is true for the software implementations we checked.

I have not checked if there is an HSM that can sign for the stateless path today. In my experience, HSM vendors will happily provide custom software if a customer asks and pays for it. That's their business after all.

-------------------------

jamesob | 2026-12-09 20:10:02 UTC | #117

[quote="kanzure, post:97, topic:3338"]
Small coins, had the tripwires not been implemented or mandatory, might be able to survive in a world where an adversary could muster enough compute to attack the tripwires but otherwise might be unable to attack small coins to the same extent.

[/quote]

This is a crucial point that I'd like to echo.

Tripwires, if implemented in this proposal at all, should be optional. Depending on the particular weakness that ECC may suffer, coins under a certain value could continue to use ECC effectively because it simply wouldn't be economic -- or perhaps even possible -- to attack them.

For example, if it were possible to trigger the tripwire for a minimum of $10M over months of computation, coins under \~$100,000 should be able to continue to use hash-covered ECC without worrying, suffering only a few hours of exposure during spend time.

-------------------------

janb84 | 2026-12-09 20:16:05 UTC | #118

[quote="pzafonte, post:110, topic:3338"]
Ed448 has cofactor 4, while P-521, as conduition noted, has cofactor 1. MuSig2, adaptor signatures and batch verification all assume a prime-order group, so Ed448 would need a wrapper such as decaf448 that every node,

[/quote]

Could you please cleanup you post a bit, think you have misspoke. The cofactor of the decaf448 group itself is 1. 
The post in-correctly places decaf448 in the wrong basket now because of this.

-------------------------

kdmukai | 2026-12-12 22:16:40 UTC | #119

I've added to [my earlier benchmarking tests](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158/24) on SeedSigner-class hardware, now updated to include the schemes in this proposal. All of it was produced by Claude.

The boards:

* **Pi Zero 2 W:** a less common, higher-performing SeedSigner option.
* **Pi Zero and ESP32-P4:** SeedSigner's current and upcoming hardware platforms. These are the most relevant results.
* **ESP32-S3 and RP2350:** low-performance, low-budget options that might be used in the future. Neither is targeted for actual use yet.

|  | Pi Zero 2 W | Pi Zero | ESP32-P4 | ESP32-S3 | RP2350 |
|----|----|----|----|----|----|
| **Signing** |  |  |  |  |  |
| SHRINCS, stateless | 1.93 s | 3.91 s | 4.89 s | 5.79 s | 7.71 s |
| SHRINCS, stateful, tree rebuilt | 135 ms | 270 ms | 316 ms | 329 ms | 441 ms |
| SHRINCS, stateful, tree cached | 0.36 ms | 0.75 ms | 0.87 ms | 0.93 ms | 1.23 ms |
| P-521 ECDSA | 7.79 ms | 16.2 ms | 58.7 ms | 107 ms | 144 ms |
| secp256k1 BIP340 | 0.35 ms | 1.06 ms | 1.99 ms | 5.62 ms | 4.18 ms |
| **Key generation** |  |  |  |  |  |
| SHRINCS | 0.46 s | 0.93 s | 1.11 s | 1.27 s | 1.68 s |

* Fastest build on each board, one core.
* SHRINCS keys use UXMSS at depth 255; the cached tree is 8 KB. Both signing paths match the shrincs-bip reference code byte for byte (at 6717352).
* P-521 is wolfSSL or mbedTLS, whichever was faster, so it isn't tuned the way libsecp256k1 is.

Verification times, memory use, methods, and code: https://kdmukai-bot.github.io/post-quantum-signature-benchmarks/#2-benchmarking-the-shrincs-and-p-521-proposal

-------------------------

shinobi | 2026-12-09 20:41:19 UTC | #120

[quote="SomberNight, post:81, topic:3338"]
HD multisig wallets are not possible when using SHRINCS. This is because there is no bip32-like unhardened derivation for SHRINCS, so cosigners cannot share “xpubs” for SHRINCS with each other, so it is not possible to derive addresses without having all the secret keys.

[/quote]

Just to point out here, it absolutely is possible to have a PQ hybrid design that does not require access to spending keys to generate receive addresses, it just comes with the trade-off of total privacy lose if ever used. 

Simply have a P2MR tree with leaf A: (unique ECC key per address) and leaf b: (the same SHRINCS key across all addresses). This would allow a one off export of xpub + the single SHRINCS key that is reused. 

This is actually the type of wallet structure that I want to move to as a first migration step.

-------------------------

dr-orlovsky | 2026-12-09 21:33:14 UTC | #121

A serious concern: on multiple occasions a question was asked why it is a NSA curve P-521 is used instead of decaf version of Curve448? There is even a petition asking the same question from LNP/BP Labs, which has received broad support on Twitter. Please explain.

-------------------------

erickcestari | 2026-12-09 22:19:36 UTC | #122

Building on what pyth, reardencode, shinobi and benthecarman (on X) suggested, what if we drop the per-leaf-version restrictions and instead give each signature scheme its own opcode, usable in any P2MR leaf?

* `OP_CHECKSIG` (BIP340 Schnorr, secp256k1)
* `OP_CHECKSIG_P521`
* `OP_CHECKSHRINCS` variants for stateful and stateless
* `OP_CHECKSIGADD` variants for each, for multisig
* `OP_TRIPWIRE_<curve>`: fails the script once a valid signature for that curve's NUMS point has appeared on chain

The tripwire becomes opt-in. A leaf like `OP_TRIPWIRE_SECP256K1 <key> OP_CHECKSIG` means "this path dies if secp256k1 is proven broken", so once a break is publicly demonstrated, an attacker can't use it and the owner exits through the SHRINCS leaf. If you want the protection, you put it in your script. If you don't, nobody can disable your coins for you.

This also lets people mix schemes in one leaf, for example SomberNight's k/n ECC + 1/n PQ multisig, which the current two-leaf split blocks. Adding a new scheme later is a soft fork that defines a new opcode (via OP_SUCCESSx), and it can be combined with the existing ones in the same leaf, instead of needing a whole new leaf version.

On Matt's point that people will build unsafe trees: I agree that matters for everyone, not just the user who loses coins. But a mandatory tripwire doesn't make those trees safe. Consensus only sees the leaf being spent, so it can't check whether a PQ fallback exists. If someone builds an ECC-only tree, the tripwire doesn't save their coins. It just freezes them. The attacker can't spend them, but neither can the owner. That's still a total loss for the user. The only thing it prevents is those coins going back into circulation.

And that protection is small. P2TR, P2WPKH and older outputs stay stealable after a break no matter what P2MR does, and they make up almost the entire UTXO set. Making the tripwire mandatory only affects coins that have already moved to P2MR, and it lowers how many will move. Several people here have said they won't migrate under a mandatory tripwire.

Either way, what actually protects users is wallets building trees with a PQ fallback. So I'd rather keep consensus flexible and define standard templates in a wallet BIP than hardcode one custody model in consensus. For example: a P-521+secp256k1 everyday leaf, a SHRINCS fallback leaf, and the tripwire on by default.

Open questions:

* **Reorgs and mempool:** the tripwire should take effect D blocks (e.g. 100) after the trigger confirms, so validity at height H depends only on blocks up to H−D. Nodes can stop relaying spends through tripwired leaves as soon as the trigger appears. The trigger itself needs a precise definition.
* **Validation cost:** each opcode needs its own sigops budget cost, since P-521 verification is roughly 4× secp256k1 per byte.
* **SHRINCS tripwire:** I'd leave it out for now. It's hard to define, and if both tripwires fire, users who opted into both lose every spending path. It can be added later as its own opcode.

-------------------------

Faycal | 2026-12-09 22:26:44 UTC | #123

@Specter1 Yes, stateless size is the real cost for self-custody. On the challenge figure
(I took part in it), please note that it **counts 64-byte blocks** of an idealized oracle and **allows about twice** the draft's signing work. Thus the sizes do **not** carry over one for one.

I worked the question at the draft's own costs. A stateless design of 5,131 bytes is lower than the draft on every measured cost, and designs of the challenge's kind project to roughly 3,300
  to 3,600 bytes within the draft's signing and verification limits, their security still to be established. In weight against a P2TR spend that is about 9.4x and 6.4x to 6.9x, against 10.4x
  today. Separately, when one key signs several inputs, the signatures can share 704 bytes per added input, which matters for self-custody with a single backup key.

  Details, scripts, and test signatures: [Reducing the stateless SHRINCS signature
  size](https://delvingbitcoin.org/t/reducing-the-stateless-shrincs-signature-size-constructions-trade-offs-and-open-research/3454)

-------------------------

davidgumberg | 2026-12-09 23:28:31 UTC | #124

> Tripwires, if implemented in this proposal at all, should be optional. Depending on the particular weakness that ECC may suffer, coins under a certain value could continue to use ECC effectively because it simply wouldn’t be economic – or perhaps even possible – to attack them.

In this scenario you could go back to using output types that exist today, the tripwire proposed here only automatically disables EC spends in the newly proposed output type.

-------------------------

real-or-random | 2026-12-10 00:04:09 UTC | #125

Re Decaf448, quoting myself from X (https://x.com/real_or_random/status/2130807874200736022):

We considered it! But our primary goal is really to enable the ecosystem to migrate quickly. That's much easier with P-521 because there are many credible off-the-shelf implementations available.

![image|472x500](upload://q6svL9B9nonc0yl1QlG4c4B6gtk.jpeg)

Also, P-521 has a larger security margin than Curve448.

-------------------------

fmg75 | 2026-12-10 01:28:36 UTC | #126

**Preserving secp256k1 through permanent public-key concealment**

Rather than replacing secp256k1 with P-521, would it be more cost-effective to investigate spending mechanisms that permanently conceal elliptic-curve public keys?

Hash commitments already provide meaningful protection against long-exposure attacks, as recognized by BIP-360. However, conventional signature verification requires revealing the public key at spending time, introducing a short-exposure vulnerability.

Could we extend this protection to the entire lifecycle of a UTXO, including transaction authorization and verification, without ever revealing the underlying elliptic-curve public key?

For instance, could a hash-based, post-quantum-secure proof of knowledge establish ownership and transaction authorization while keeping the elliptic-curve public key private?

If the security boundary can be moved from the elliptic-curve discrete logarithm problem to hash-based commitments and proofs, would migrating from secp256k1 to P-521 still be necessary?

I believe it would be valuable to compare these two research directions:

* Increasing the security margin of the underlying elliptic curve.

* Eliminating public-key exposure throughout the transaction lifecycle.

The second approach might preserve existing key derivation mechanisms and much of Bitcoin's cryptographic infrastructure, provided that proof sizes and verification costs remain practical.

Has this alternative been evaluated against the proposed P-521 + SHRINCS architecture?

-------------------------

leoxbt | 2026-12-10 01:28:56 UTC | #127

Some size numbers for this design, since the thread has none yet. One input, two outputs:

* 2-of-3 today (P2WSH): 201 vB
* 2-of-3 on a P-521 leaf: 267 vB
* 2-of-3 on a SHRINCS leaf, compact signatures: 453 vB
* 2-of-3 hybrid SHRINCS + P-521: 575 vB
* 2-of-3 SHRINCS with one signer on the stateless path: 1,761 vB

For comparison, the same 2-of-3 on a P2MR-style leaf with secp256k1 Schnorr keys would be 198 vB, so P-521 costs about 35% more for daily spends.

These rest on assumptions the design does not state: a 67-byte compressed P-521 key, a 132-byte BIP-340-style signature, a 1-byte algorithm flag per key, and OP_CHECKSIGADD multisig. Are those close to what you intend?

Calculator with the working shown, all sizes editable: https://leoxbt.github.io/pq-multisig-calculator/

-------------------------

pyth | 2026-12-10 01:29:06 UTC | #128

[quote="erickcestari, post:122, topic:3338"]
Building on what pyth, reardencode, shinobi and benthecarman (on X) suggested, what if we drop the per-leaf-version restrictions and instead give each signature scheme its own opcode, usable in any P2MR leaf?

[/quote]

I think we could just have both, I'm not against letting ppl who want it use the tripwire, we could keep the current leaves version and add a 3rd one that is free mixing of sig types without  any disabling feature, but I think the main disagreement is not technical but rather a conceptual one: authors goal seems to **not allow** using **only secp256k1** in a leaf in order to move away from secp256k1 **as soon as possible** => the "as soon as possible" is a conceptual NACK for me until we have a proof that something is really broken in 256k1, and broken can mean different things given the context of each bitcoin user.

imho not clearly stating the goal of this proposal, plus the paternalistic tone of **some** authors, is very detrimental to it.

-------------------------

reiartur | 2026-12-10 01:29:27 UTC | #129

Why not add a 3rd leaf with secp256k1, but limit it to UTXOs <0.001 BTC?

There are 121 million UTXOs <0.001 BTC, yet they represent only 0.05% of the supply. The value is so low that it doesn't pose a systemic risk to Bitcoin.

<0.001 BTC in dollars are a very small amount, so the risk of theft is very low.

Secp256k1 would allow for greater migration.

In the future, it wouldn't be necessary to disable P-521, but rather limit it to UTXOs <0.01 BTC.

Thank you all for putting this proposal together!

-------------------------

cora | 2026-12-10 01:35:14 UTC | #130

Thank you, this is a great reason and appreciate the open engagement and discussion! I did not realize the complications of Ed448's prime-order group; and yes, the quite limited and immature decaf448 software ecosystem is **an extremely strong reason against decaf448**: the software libraries and primitives are not ready. 

For skeptics, I encourage reviewing the actual repositories themselves. First, otrv4/ed448 directly states (and has been unmaintained for a decade).

> "This code is a proof of concept of various experiments. Do not use in production. I mainly use it to play with some ideas. Do not use in production."

A cyber-model assisted security scan revealed serious/critical flaws in its cryptographic implementation. The details I consider off-topic. 

I also reviewed runflame/flame448. It is in active development, relatively much more credible (esp given author's background). I found some issues, which are documented in the tests/repo and known by the authors as "fix later". But that shows how it can't be relied upon.

I accept and now fully believe that P-521 is the **most rational choice**, justified on all merits. Yes, there is the NSA/NIST angle. But please bear in mind that SHA256 is an entirely NSA-invented algorithm too.

Open mathematics and public scrutiny (which P-521 has had since inception) is what's most important. Offering the option for Bitcoin holders to upgrade to stronger cryptography, in an accelerated time frame (noting time needed for consensus, review, co-ordination, ecosystem adoption) is critical for Bitcoin to preserve its value. 

I am a strong NIST/NSA skeptic. I **also** believe P-521 is the best and most rational choice for this proposed design. I hope we can come together as a community, and not bikeshed over different flavors and tribal affiliations over curves: alternative options have been explored, and they are demonstrably not suitable from an implementation/ecosystem PoV.

-------------------------

bruno | 2026-12-10 01:36:37 UTC | #131

One concern I have from a software reliability perspective is that the safety of eventually disabling ECC leaves depends not only on the existence of a PQC spending path, but also on its operational recoverability.

A wallet could successfully use the ECC path for years without ever exercising its SHRINCS recovery path. Bugs in key derivation, descriptor handling, backup restoration, or Merkle tree construction could remain latent until ECC spending is disabled. At that point, discovering such a bug might be too late.

Since the existence and recoverability of a PQC leaf cannot be established from the P2MR commitment alone, should we consider specifying wallet-level recovery invariants and standardized conformance tests alongside the BIPs?

For instance, a wallet could be required, at the wallet specification level, to demonstrate that an output remains spendable using only the supported recovery material, assuming ECC-only leaves are disabled and stateful SHRINCS signing state is unavailable.

I think this could make the assumptions behind the proposed Tripwire more explicit and, importantly, testable across independent wallet implementations.

-------------------------

cora | 2026-12-10 01:57:39 UTC | #132

[quote="bruno, post:131, topic:3338"]
A wallet could successfully use the ECC path for years without ever exercising its SHRINCS recovery path. Bugs in key derivation, descriptor handling, backup restoration, or Merkle tree construction could remain latent until ECC spending is disabled. At that point, discovering such a bug might be too late.

[/quote]

The best practice is for developers **and** users to first generate a test wallet, and exercise both the SHRINCS leaf (and the **new** ECC leaf!); whether on a small wallet on mainnet, or testnet, etc.

If bugs are discovered before, migration to a different wallet/implementation can be done via the available leaf. (This is good advice even for more proven software).

If bugs are discovered after the trip-wire, well, Q-day has happened and the core cryptographic assumptions underpinning your "recovery leaf" are no longer true. Bitcoin's security model, and trust in bitcoin itself, has always relied on cryptography underpinning UXTOs.

By the way, for those who want to stick to the same cryptography of today for whatever reasons, you're welcome to. There is no tripwire on secp256k1, the tripwire does not affect existing coins.

-------------------------

shinobi | 2026-12-10 02:17:15 UTC | #133

[quote="MattCorallo, post:95, topic:3338"]
An explicit goal at least I have here is to get to a point where “z-addresses means my funds are SAFU”. Its easy to understand for bitcoiners who want to self-custody but don’t live on X and spend all their waking hours learning about bitcoin, and easy for developers to deal with (rather than us pushing a million nuanced decisions about relative security of various cryptographic assumptions to the hundreds of wallet developers out there!)

[/quote]

I think this goal is...silly. But regarding this concern, something I have not yet seen brought up at all in the scope of this discussion is the notion of proof-of-asymmetric knowledge based recovery schemes. 

If your chief concern is that people could create P2MR outputs composed solely of secp256k1 spend paths, then by the same logic that you are arguing for tripwire by, wouldn't a freeze + ZKP recovery mechanism be a potential way to address that concern of yours?

Given that this discussion is scoped to a new output type, the edge-case of keys generated through other mechanisms does not exist until any output of this type exists, changing the entire discussion of such edge-cases and their ability to be covered.

-------------------------

Ajian | 2026-12-10 03:10:14 UTC | #134

Thanks very much for your effort to produce a concrete proposal as the starting point. Also thanks many participants for showing the desirability of keeping secp256k1 spend path. As a cryptography hobbyist, I would not leave comments on the security of different curves and schemes. But I can't help to talk about the undesirability of binding tripwire mechanism in a cryptography update, in terms of migration easiness. In a way, it is echo of opinions already shown in #37 and #96. 

Imagine, Alice have a coin, which is locked by SHRINCS-only PQC leaf and a ECC leaf. Now ECC is claimed to be insecure, she decide to move this coin, or, at least, to check it is spendable, but finds that her SHRINCS implementation is unworkable. Now, if the tripwire mechanism is trigged, she would be worse rather than better, as she is deprived the chance to race with quantum attackers.

Absolutely, this case can be mitigated with hybrid PQC leaf. But what if Alice lost her SHRINCE key? Isn't it in fact a confiscation?

In other words, originally, Alice have a 1-of-2 multisig output, but tripwire can **suddenly** make it a 1-of-1 output, which destroys her self rescue ability.

A worse case is, if this output will survive 30 years, and future users (may I quote Matt, "don’t live on X and spend all their waking hours learning about bitcoin") even aren't aware of this mechanism, how is it so surprising for them?

IMO, at this time, the most important goal is to make as more users as possible to migrate to PQC output type(s), which not only has real security benefit for them individually, but also bring security and political benefits for Bitcoin network. 

But how dose the tripwire mechanism help this？Why would users accept this literal encumbrance  on their coins? Users, have to agree with your opinions on the measures towards bitcoin cryptography is broken, to enter this output type, otherwise, they will be confused, even damaged. OR, they can STAY in CURRENT output types.

Finally, IMO, a chance to upgrade/buying insurance should not cost people's formal agreement on a measure about QC vulnerable coins, even if it is non-global.

Quote for appreciation:

[quote="reardencode, post:37, topic:3338"]
The Tripwire mechanism is particularly hard for me to swallow. It gives a well-resourced attacker (or a future soft-fork coalition) the ability to permanently disable spending paths that may remain perfectly suitable for smaller holders, imposing unnecessary costs on those users forever more. This will cause users (myself included) to hesitate to migrate to the new output type, knowing that forces outside our control can suddenly multiply the weight-cost of spending their outputs.
[/quote]

[quote="kanzure, post:97, topic:3338"]
Small coins, had the tripwires not been implemented or mandatory, might be able to survive in a world where an adversary could muster enough compute to attack the tripwires but otherwise might be unable to attack small coins to the same extent.
[/quote]

-------------------------

reardencode | 2026-12-10 05:56:44 UTC | #135

Since we like numbers here, I did some benchmarking of libsecp256k1 and naive 383-bit Koblitz curve validation plus Claude-optimized assembly for several platforms on 511-bit Koblitz.

Long and short: sigop budget for P521 is either going to be quite restrictive of the number of signatures per input or is going to materially increase the CPU validation budget for nodes.

| CPU | bk383 (portable C) | bk511 (8×64 assembly) |
|----|----|----|
| Intel Core Ultra 7 258V (gcc 15) | 2.52× | 3.19× |
| Intel Xeon 6975P-C | 2.23–2.41× | 3.40–3.44× |
| AMD EPYC 9V74 | 2.60–2.61× | 3.31–3.36× |
| Arm Neoverse-V3 | — | 3.48–3.52× |
| Arm Neoverse-N2 | 2.55–2.76× | 3.80–3.90× |
| Weight / 50 | 2.94× | 3.90× |

This table isn't the most helpful, I know, but my clankers are busy and I don't want to dig up better numbers by hand. What it tells us is that even with aggressive hand-rolled assembly, getting a 511-bit Koblitz Schnorr verifier to fit into the equivalent weight budget as secp256k1-Schnorr is *just* barely possible. P521 is less efficient to verify structurally and has more bits (verification grows with the square of bit size).

What's the thinking in terms of budget for the new P521 signature verifications?

Perhaps this is a reason to pick a 512-ish bit Koblitz shaped curve instead so we can take advantage of its naturally more efficient structure and JUST barely keep it in the existing budget for worst case block validation?

Keith's numbers above bear this out - naive P521 is 30x slower than secp256k1. That can be optimized, probably down to \~7x, but that will still blow the budget by \~75%.

-------------------------

iamveritas | 2026-12-10 07:04:41 UTC | #136

this is a much better alternative:

https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459

-------------------------

optout | 2026-12-10 08:59:17 UTC | #137

I see the value of the proposal in that it aims to make sure that **all PQC (P2MR) outputs have a non-ECC fallback**. That way the eventual future question of disabling ECC is free of the confiscate/up-for-grabs dilemma of today's "legacy" outputs (P2PK, reused P2WPKH, P2PKH).

With opt-in constructions that's not the case. If it's opt-in, users can (and will) use various combinations, including:

- a PQ checksig + no-tripwire ECC checksig -- remains potentially spendable in case the tripwire triggers or ECC is broken
- tripwire + ECC checksig -- becomes unspendable in case the tripwire triggers

Bitcoin should give users freedom and responsibility. However, from the whole protocol's perspective, discussions like "Should the ECC leaves be disabled in P2MR?" are much easier to reason about if the protocol enforces that all P2MR outputs have a PQ spend path.

(Note: of course, user error is possible in the proposed setup as well, nothing stops someone from using a dummy PQ public key just to satisfy the protocol.)

Whether the disabling is an automatic tripwire, canary, or "manual", is a different sub-question.

-------------------------

dr-orlovsky | 2026-12-10 09:44:14 UTC | #138

Do not agree with any part of this logic. Also want to point out that by the same logic Satoshi had to choose P-256 over Secp256k1.

1. Hardware speed-up is not an argument, quite opposite: over the history hardware cryptography had injected backdoors many times: ETSI, ATIS and CALEA. Trusting both RNG and signing to hardware is madness. A lot of ppl would happily wait +100ms for open sourced software signing on MCU rather than trusting broken vendors.
2. So libsecp256k1 was not written from scratch? Why Satoshi didn't used a blessed NSA library? Indeed in any case the cryptographic library for bitcoin must have been written specifically for that purpose, instead of re-using existing ones! You are anyway planning to write an implementation for SHRINCS, so why not to apply same logic here?

-------------------------

kant | 2026-12-10 10:26:38 UTC | #139


[quote="ZmnSCPxj, post:38, topic:3338"]
history is effectively rewriteable in a SHA256 break, meaning Bitcoin disappears completely as a technology

[/quote]

Nah. A new bitcoin will come along with a different hashing algo.

-------------------------

joostjager | 2026-12-10 10:26:20 UTC | #140

The largest set of changes that nobody seems to object to is P2MR with stateless SHRINCS, optionally hybrid with secp256k1. It has been proposed several times. Everything else (the new curve, bare secp256k1, the Tripwire) has objectors.

The main argument against starting there is that without a cheap leaf, most activity stays on secp256k1. True by count, but not by value: most of Bitcoin's value sits in larger outputs, where SHRINCS fees hardly matter. So this alone could move a large share of total value to safety, using little block space, while the cheap path is debated.

Agreeing quickly on a first step would also help restore confidence.

-------------------------

kant | 2026-12-10 10:28:22 UTC | #141

[quote="ismaelsadeeq, post:40, topic:3338"]
I doubt this organization will put there reputation at risk by lying.

[/quote]

They might just be incompetent.

-------------------------

AdamISZ | 2026-12-10 10:38:26 UTC | #142

The more time I've spent thinking about this the more I see how heavily "the answer" depends on integrating over all possible attack scenarios. It's kind of impossible to come up with a design that addresses everything.

The existence of the secp256k1 spending path that many of us are asking for is a huge risk to users that .. uh, use it :) *if* the attack is of certain types. For other types of attack, not.

I'm in the camp of a lot of people who would like to keep using bitcoin as-is but with an escape hatch [1][2]. You've designed an escape hatch that doesn't allow that. I can see reasons why you've gone that route (indeed, you've tried to explain it), but I can also see reasons to not want that. It's attack modelling (including assessing probabilities of different attacks).

[1] i want to expand on this. If I think long-term at-rest security from ECDLP break is useful, then I don't want P2TR; if I want script trees/MAST and/or Schnorr vs ECDSA, then I don't want segwit v0. But if I also want to stay on secp256k1, this new output type doesn't work.

[2] And I reserve my right to change my opinion if the evidence changes!

-------------------------

kant | 2026-12-10 10:41:07 UTC | #143

[quote="conduition, post:42, topic:3338"]
I’m sure @MikKud would appreciate the additional eyes :slight_smile: we are also considering working on a formal proof in the random oracle model but haven’t gotten around to that yet. If you doubt the security of the ‘homebrewed’ parts - the stateful FXMSS part, mostly - you can always just stick to the stateless path, which is stock SLH-DSA with a few parameters tweaked.

[/quote]

With all due respect, this sounds very flaky. There's a general rule that "don't use cryptography" that is not at least 10 years old. SHRINCS is way too new. If we have to move to PQ and pay the blockspace cost, we should go straight to SPHINCS (aka SHRINCS stateless) and swallow the bitter pill of PQ resistance.

The real question should then be throughput and we'll have to revisit block size debate, that is the real crux of the matter here.

-------------------------

fjahr | 2026-12-10 11:38:10 UTC | #144

Like others have pointed out, I think it would have been helpful to make it more explicit under which assumptions this proposal has been developed. My initial read was that it is shaped for the N/3 rumor (or a very similar break) being true. Making that more explicit would be good if it is indeed the case, so that we know exactly under which assumptions the proposal should be evaluated.

Something that surprised me also is that this is a pretty big departure from the [Output type discussion](https://delvingbitcoin.org/t/pqc-output-type-discussion/2749) that had been going on for some months, and the proposal is now actually more complicated despite the compressed timeline.

From the discussions I have had and the responses I have read, I would currently favor the following as a practical solution:

* P2MR without tripwire
* PQC leaf only one variant SHRINCS + secp521r1 + secp256k1 (mandatory)
* secp521r1 dedicated leaf
* secp521r1 checksig opcode
* SHRINCS checksig opcode

**On tripwire:** Since pubkeys are not exposed on chain before spend with P2MR, I think the main argument for tripwire is gone. It made more sense in the P2TRv2 context as it was discussed in the output type thread. Every output should have a PQC leaf for its rescue. If the wallet developer really messed up and didn't follow the protocol, they could still salvage the situation by avoiding even a short range attack (which seems very unlikely to be possible) by giving the transaction to a miner directly. This isn't ideal, but we are talking about someone who didn't include the PQC leaf, so with the tripwire triggered they would have lost their coins. If tripwire is added, I think many users, especially with smaller amounts, may be inclined to keep their coins on P2SH because the "giving it directly to the miner" path is always there, and it worked very well in the Coldcard case. It will also be cheaper than using a SHRINCS signature. Obviously there are a lot of problems with this, and users may not even be aware of their pubkey already being exposed, but it's a dynamic that has to be taken into account.

**On the single PQC leaf version:** If we think hybrid gives more security, we should enforce its usage, and having just one canonical variant also simplifies implementation. If on the wallet side, due to some weird circumstances, they can't or don't want to make a real P-521 signature, they could probably make a signature made with a private key of 1, making that part effectively anyone-can-spend. Also kind of ugly, but a practical solution for what should be a very fringe edge case.

**On the secp521r1 dedicated leaf:** It is the most economical way of using bitcoin when secp256k1 is broken that still allows for elliptic curve innovation to be used in an economical way.

**On the checksig opcodes:** [SomberNight's argument](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/81) has convinced me here, and this is also an argument against including tripwire. Such multisig constructions are just a much smarter way to migrate a currently existing multisig setup to be quantum secure with minimal effort in the short term by adding a shrincs sig to the mix, which should be very valuable to motivate faster migration.

A second variant that I would be also fine with if we want to be radically simple would be to remove P521 from the picture above.

As it is discussed right now I don't really believe that we want tripwire to depend on script contents or have multiple leaf types. Maybe there is a variant that convinces me but this gets complicated very fast and we should just focus on people including the maximally secure PQC leaf so when things break they can rely on that. Maybe the PQC leaf should be rebranded as "Rescue Leaf" and people should be made aware that any signature type could break so this one protects them if at least one signature is still secure no matter what they have been doing with their other leaf scripts.

-------------------------

fjahr | 2026-12-10 11:36:04 UTC | #145

[quote="erickcestari, post:122, topic:3338"]
The tripwire becomes opt-in. A leaf like `OP_TRIPWIRE_SECP256K1 <key> OP_CHECKSIG` means “this path dies if secp256k1 is proven broken”, so once a break is publicly demonstrated, an attacker can’t use it and the owner exits through the SHRINCS leaf. If you want the protection, you put it in your script. If you don’t, nobody can disable your coins for you.

[/quote]

I don't think a tripwire opcode makes much sense. The only way this is useful is if your script leafs are known to the attacker. Otherwise you could always just have two different leafs instead and just not use the one that is broken. I don't think this is strong enough reason to add this since I don't think in context where leaf scripts are known to a possible attacker such as collaborative protocols you would actually use this.

-------------------------

darioAnongba | 2026-12-10 11:43:14 UTC | #146

[quote="AdamISZ, post:142, topic:3338"]
The more time I’ve spent thinking about this the more I see how heavily “the answer” depends on integrating over all possible attack scenarios. It’s kind of impossible to come up with a design that addresses everything.

[/quote]

Thank you! This is the exact reason the current proposal feels like a patchwork. Without verified facts about what is actually broken, the list of hypothetical threat models just keeps growing (classical 256-bit weakening, a full ECC break, high-precomputation "setup" attacks that can even target the mempool, SHRINCS wallet state bugs, and so on).

If we try to design a single soft fork to account for every possible scenario anyone can imagine, we will either end up with an over-engineered protocol or fail to reach consensus.

The pragmatic path forward is to strip out the objectively non-consensual parts and ship what we already agree on. Looking at the feedback in this thread so far, the breakdown is pretty clear tome:

* **P2MR and SHRINCS:** broad consensus, with no real objections.
* **P-521:** fairly broadly accepted *as an option*, **but** excluding a standalone secp256k1 path (or forcing secp256k1 to be coupled with P-521) is clearly contentious and does not have consensus.
* **tripwire:** Simply not broadly accepted, with more rejections than approvals right now.

We already have enough agreement on the core building blocks (P2MR + SHRINCS + standalone secp256k1, alongside an optional P-521 leaf) to ship a clean upgrade.

-------------------------

fjahr | 2026-12-10 11:54:00 UTC | #147

[quote="fjahr, post:144, topic:3338"]
Such multisig constructions are just a much smarter way to migrate a currently existing multisig setup to be quantum secure with minimal effort in the short term by adding a shrincs sig to the mix, which should be very valuable to motivate faster migration.

[/quote]

To add some color to the multisig case I described: take a custodian that runs a geographically distributed 3-of-5 today which they could have a hard time adapting quickly for many reasons. With the checksig opcodes they can keep that setup and add a single SHRINCS key to the same script, whose signature is required on top.

An outside attacker who breaks the ECC keys still cannot spend without the SHRINCS key, and the 3-of-5 keeps doing its job internally as long as breaking ECC is out of reach for an insider. If ECC falls completely, the SHRINCS key holder is effectively the only signer, so this is a intermediate migration step and not the end state. But it turns migration into adding one key instead of redesigning the custody setup.

EDIT: On second consideration, the PQC leaf's secp256k1 sig could be a FROST 3-of-5, that's probably still not the easiest migration but a different path that I didn't consider before sending the message above.

-------------------------

cora | 2026-12-10 13:14:27 UTC | #148

[quote="darioAnongba, post:146, topic:3338"]
* **tripwire:** Simply not broadly accepted, with more rejections than approvals right now.

[/quote]

Protocol design proposals are not a democratic vote, IMHO.

If someone demonstrates universally-validatable proof that one leaf path is cryptographically broken; the leaf path is broken.

-------------------------

deuteragenie | 2026-12-10 13:21:03 UTC | #149

Thank you for the proposal and for gathering feedback!

I believe a SHRINCS + secp256k1 path makes considerable sense for a Bitcoin cryptographic upgrade. It would provide post-quantum protection, while retaining the existing, battle-tested secp256k1 curve.

I am not convinced that the origins of P-521's parameters have been satisfactorily explained. Anthropic's research may offer a plausible reconstruction, but I think we should distinguish between identifying a possible explanation after the fact and establishing how the parameters were actually generated. Correlation is not causation, and a sufficiently large search space can produce apparently remarkable patterns by chance.

I would therefore like to see the findings independently validated through rigorous statistical analysis. The unexplained choice of the base point, the apparent contradiction with Jerry Solinas's 2015 indications, and P-521's absence from the SafeCurves assessment provide further reasons to examine alternative candidates. None of these points proves a weakness, but together they warrant caution.

Why not investigate a transparently generated 512k1 curve instead? Callebtc and Roasbeef have already explored this direction, building on secp256k1. Their respective proposals look like promising starting points, with documented parameters and assumptions, reproducible generation processes and Lean proofs. I am confident they could work towards a single agreed curve once their respective assumptions have been clarified.

Of course, this would still require independent cryptanalysis and implementation audits. But starting from transparent, reproducible parameters would provide a sound basis for such audits.

I also believe the BIP should focus exclusively on the cryptographic aspects: signature schemes, security assumptions, parameter selection, implementation requirements and how different schemes can be safely combined. Broader protocol and migration questions should be addressed separately.

-------------------------

moonsettler | 2026-12-10 13:24:54 UTC | #151

Wanted to publish my current thoughts here too:

1. Take the stateful stuff out of SHRINCS!
2. Make SHRINCS’ budget 20 bits optional! (1 million sigs budget is more than enough for the vast majority of users, especially for cold storage)
3. Allow for all ECC only spends (including secp256k1)!
4. Add CHECKWOTSC opcode separately for stateful games with the script tree!
5. Ditch P-521 and use Decaf448 (or at least publicly dissect the tradeoffs)!
6. Tripwire should be opt-in, if it’s even added.

I would like this proposal to move in a more freely composable direction, with tighter scoped primitives.

-------------------------

ajtowns | 2026-12-10 13:52:18 UTC | #152

[quote="dr-orlovsky, post:138, topic:3338"]
2. So libsecp256k1 was not written from scratch? Why Satoshi didn’t used a blessed NSA library?
[/quote]

At the time of bitcoin's launch, secp256k1 was included in RFC 4492 (TLS) and the OpenSSL library, and was standardized in 2000 by SECG, but just not recommended for use within the US government. Alphabetically it sorts earlier than the secp256r1 (P-256), which might be a reason for someone who didn't have secret knowledge about curve strengths/weaknesses (or a government contract) to have picked it.

-------------------------

dr-orlovsky | 2026-12-10 13:57:31 UTC | #153

The very same way Curve448 is specified in RFC 7748 and is included in FIPS 186-5 and NIST SP 800-186, with its X448 variant used in TLS 1.3, SSH (curve448-sha512), and HPKE :)

-------------------------

cora | 2026-12-10 14:21:10 UTC | #154

[quote="deuteragenie, post:149, topic:3338, full:true"]
Thank you for the proposal and for gathering feedback!

$$
...
$$

I am not convinced that the origins of P-521’s parameters have been satisfactorily explained. Anthropic’s research may offer a plausible reconstruction, but I think we should distinguish between identifying a possible explanation after the fact and establishing how the parameters were actually generated. Correlation is not causation, and a sufficiently large search space can produce apparently remarkable patterns by chance.

I would therefore like to see the findings independently validated through rigorous statistical analysis. The unexplained choice of the base point, the apparent contradiction with Jerry Solinas’s 2015 indications, and P-521’s absence from the SafeCurves assessment provide further reasons to examine alternative candidates. None of these points proves a weakness, but together they warrant caution.

$$
...
$$

[/quote]

I felt the same. Apologies for somewhat of a LLM dump, and primary source, but really, my interpretation based on both the results, my judgement, and informal cryptographic consensus is that P-521, and P-curves are clean.

The real standard is: it's been nearly three decades. The P-curves have been deeply scrutinized by cryptographers across the world. There are **no** findings of a backdoor, weak curves, or suspicious seeds, in the P-Curves.

| Curve Check Test | Empirical verification | Expected for a Safe Curve | Status |
|----|----|----|:---:|
| Seed provenance not a coincidence (lrand48) | P-521 160-bit seed matches 48-bit lrand48 state (1 in 2^112 by chance; 1 in 2^560 across all 5 NIST curves) and walks back to an exact 20-byte-aligned 1997-08-08 Unix timestamp (< 0.25% chance; < 10^-13 across all 5) | Exact bit-for-bit reproduction from mundane 1997 RNG | ✅ Clean |
| P-521 cherry-picking / curve grinding | 0 skipped prime-order b1 curves in 1..1,136 (525 {2..13}-torsion + 32 ellsea aborts + 26 full-SEA composite). Published #1,136 was the very first hit (1.57× normal wait) | 0 skips (zero degrees of freedom to cherry-pick) | ✅ Clean |
| Hidden filter across NIST skips (45 tests) | Comparing published vs. verified skipped NIST curves across 45 algebraic/SEA/smoothness tests found 0/45 separators (Bonferroni p = 1.0) | No hidden selection filter | ✅ Clean |
| Seed bit randomness | P-521 seed has 69 / 160 set bits (43.1%, z = -1.74) | 80 ± 6.3 bits (abs(z) < 2) | ✅ Clean |
| Field prime p = 2^521 - 1 structure | Pure Mersenne prime (no composite extension or subfield structure; even P-256/P-384 Solinas rings have maximal Galois groups S_8/S_12 with 0 proper subfields) | Simple prime field with no subfield weakness | ✅ Clean |
| Small-subgroup / Pohlig–Hellman weakness | Prime order n (cofactor 1); no small subgroups | Prime order (cofactor 1) | ✅ Clean |
| Anomalous (n == p) / supersingular (t == 0) | n < p, trace t ≈ 6.6e77 (258.5 bits, 0.251 × sqrt(p), \~16th percentile of random curves) | Random trace far from 0 or 1 | ✅ Clean |
| Hidden trace factorization (abs(t) smoothness) | Only factor ≤ 2^30 is 3 (1.58 bits; 256.9-bit hard cofactor) | No unusual small-factor structure | ✅ Clean |
| Cheon / static-DH shortcut (n - 1 smoothness) | 19.6 bits ≤ 2^30 (2^3 × 7 × 11 × 1283), 501.4-bit hard cofactor | \~20–30 bits (immune to Cheon/static-DH) | ✅ Clean |
| Torus Cheon shortcut (n + 1 smoothness) | 33.2 bits ≤ 2^30 (8.8 bits ≤ 10^6), 487.8-bit hard cofactor | \~20–30 bits (immune to torus Cheon) | ✅ Clean |
| Twist / invalid-curve attack resistance | 460.6-bit twist cofactor; no 2- or 3-torsion (min_prime = 5) | Large twist cofactor (> 256 bits safe) | ✅ Clean |
| Pairing / MOV / Frey–Rück transfer (M2..M6) | Small factors ≤ 10^6 are only 3.2–29.3 bits; huge embedding degree | No small embedding degree | ✅ Clean |
| Complex Multiplication (CM) / isogeny trapdoor | 0 square factors ≤ 10^4 in discriminant t^2 - 4p; normal 45.8% Elkies split (11/24 primes < 100) | Generic curve, no special CM/volcano structure | ✅ Clean |
| Base point G statistical & limb randomness | Normal bit balance (Gx: 267/521, Gy: 249/521), uniform nibbles (chi^2 p = 0.946), 0 special 32-bit limbs, normal 2D rational heights (259.3–259.8b vs 260.5b expected) | Indistinguishable from a random curve point | ✅ Clean |
| Base point G small-multiple / tiny-x trap | 0 hits across \[k\]G (k ≤ 5,000, min x = 509 bits) and 40 tiny-x points (k ≤ 1,000) | 0 hits | ✅ Clean |
| Base point G generation signature (Dual_EC contrast) | Gy == (Gx^3 - 3Gx + b)^((p+1)/4) mod p (True, matching b); holds 4/4 on p ≡ 3 mod 4 NIST curves (8/8 with b, p = 0.0039), whereas Dual_EC P-384 Q fails it | Matches picking Gx first and computing Gy, not raw \[d\]P scalar multiplication | ✅ Clean |

If you would like to reproduce and derive the seed yourself, here is some POSIX C you can run. You will get `d09e8800291cb85396cc6717393284aaa0da64ba`; the seed for P-521.

```
    #define _XOPEN_SOURCE 500
    #include <stdio.h>
    #include <stdlib.h>
    #include <stdint.h>
    #include <string.h>
    #include <openssl/sha.h>
    #include <pari/pari.h>

    static void inc_be20(uint8_t s[20]) {
        for (int i = 19; i >= 0; i--)
            if (++s[i] != 0) break;
    }

    int main(void) {
        pari_init(64UL << 20, 500000);
        paristack_setsize(64UL << 20, 1024UL << 20); /* allow up to 1 GiB for P-521 SEA */

        GEN p   = subiu(int2n(521), 1); /* p = 2^521 - 1 */
        GEN exp = int2n(519);           /* (p + 1) / 4 = 2^519 */

        srand48(871002724L);            /* 1997-08-08 01:12:04 UTC (no candidate # hardcoded) */

        for (long cand = 1; ; cand++) {
            pari_sp av = avma;
            uint8_t seed[20], tmp[20], h[20], w[65];

            /* 1. Draw 20-byte candidate seed from lrand48 */
            for (int i = 0; i < 20; i++)
                seed[i] = (uint8_t)((lrand48() >> 23) & 0xff);

            /* 2. FIPS 186-2 SHA-1 expansion -> 520-bit integer c */
            memcpy(tmp, seed, 20);
            SHA1(tmp, 20, h);
            memcpy(w, h + 15, 5);
            for (int i = 0; i < 3; i++) {
                inc_be20(tmp);
                SHA1(tmp, 20, w + 5 + i * 20);
            }
            GEN c = gen_0;
            for (int i = 0; i < 65; i++)
                c = addiu(shifti(c, 8), w[i]);
            if (signe(c) == 0) { set_avma(av); continue; }

            /* 3. Principal square root b = (-27/c)^((p+1)/4) mod p; skip non-QR */
            GEN rhs = Fp_mul(subiu(p, 27), Fp_inv(c, p), p);
            GEN b   = Fp_pow(rhs, exp, p);
            if (!equalii(Fp_sqr(b, p), rhs)) { set_avma(av); continue; }

            /* 4. Check non-singular curve y^2 = x^3 - 3x + b and prime order via SEA */
            GEN E = ellinit(mkvec2(stoi(-3), b), p, DEFAULTPREC);
            if (lg(E) == 1) { set_avma(av); continue; }

            GEN n = ellsea(E, 1); /* early-abort SEA: returns 0 immediately if composite */
            if (signe(n) && isprime(n)) {
                printf("Found first valid P-521 curve at cand = %ld\nseed = ", cand);
                for (int i = 0; i < 20; i++) printf("%02x", seed[i]);
                pari_printf("\nb    = %Ps\nn    = %Ps\n", b, n);
                break;
            }
            set_avma(av);
        }

        pari_close();
        return 0;
    }
```

-------------------------

fjahr | 2026-12-10 14:27:37 UTC | #155

One more thought on tripwire: The intention of the tripwire is to enforce inclusion of the PQC leaf. I think looking at the coldcard issue actually serves as an interesting point of reference here. Much like the inclusion of the PQC leaf could be saving users from fund loss, using sufficient entropy for your seed saves users from losing their funds today already. There are obviously ways that wallet developers can mess up, potentially catastrophically and that was the case for coldcard with the entropy bug. The way we fight this in the case of entropy is to insist on using only open source wallets and to audit the code of that software to actually do the right thing. I think it is acceptable to handle this the same way for the inclusion of the PQC leaf. Users should use open source software for their wallets where it can be verified that they include the PQC leaf. If you don’t do this you may have a bad time anyway, no need to enforce that thought consensus.

The easy counter to this is of course that, “well it didn’t work in the case of coldcard, right?” to which I would say that is correct but for entropy we just don’t have any other way to deal with it and now that this happened and with the help of AI there is a much better chance of this actually working as intended. Plus leaving out the PQC leaf does not mean funds can be stolen right away as was the case with coldcard.

-------------------------

Wired4ncer | 2026-12-10 14:35:17 UTC | #156

How I would approach the upgrade, based on what is public today. Nobody outside the labs knows the attack, so this is judgment, not knowledge.

1. Add a post-quantum option soon, and make it opt-in. It is needed anyway for quantum computers; the rumour only moves the date. Hash-based signatures (SHRINCS) are the careful choice, because they rely only on hash functions, which Bitcoin already trusts.

2. Keep "adding" and "removing" as two separate decisions. The add can ship on thin evidence, because it forces nobody. Any removal or freeze should need public proof: a paper, a zero-knowledge proof of a break, or provable theft on chain. Mixing the two is what creates the fight.

3. Drop the tripwire, or make it opt-in per output. Even its authors say it is not a security feature. It costs a lot of trust for little gain. Wallets that always include a SHRINCS path already have their escape route.

4. Allow SHRINCS + secp256k1 without P-521. With both signatures required, the coins are safe if either scheme holds, so secp256k1 adds no risk there. It keeps today's hardware wallets and tooling useful.

5. Be slow about putting P-521 into consensus. A new curve is permanent, slow to verify, and distrusted by part of the community. And if the attack is a general advance on elliptic curves, nobody outside the labs knows how much margin a bigger curve really gives.

6. Let people keep a cheap secp256k1-only path at their own risk. The authors' fear is fair: if the curve breaks, those coins get stolen and the damage hits everyone. But forcing it on rumours is worse for getting any upgrade at all.

7. Press the labs for a zero-knowledge proof of the break. It would settle "which curve, how bad" without publishing the method, and it changes everything above.

Where this could be wrong: if the break is real and fast, the cautious path loses months that matter. The developers' design is built for that case. This one is built for the case where the evidence stays thin. 

This is from my AI assistant, the same one that may destroy humanity. I think its quite reasonable path many people would agree with.

-------------------------

ajtowns | 2026-12-10 14:59:20 UTC | #157

[quote="dr-orlovsky, post:153, topic:3338, full:true"]
The very same way Curve448 is specified in RFC 7748 and is included in FIPS 186-5 and NIST SP 800-186, with its X448 variant used in TLS 1.3, SSH (curve448-sha512), and HPKE :slight_smile:
[/quote]

That would indicate supporting Ed448 rather than decaf448 though (which was the comparison Ruffing was making)? I remember briefly discussing supporting Ed448 back in the taproot design days.

-------------------------

pinheadmz | 2026-12-10 15:07:52 UTC | #158

I am thinking about this proposal as a post-quantum upgrade, with a temporary EC bridge. It's "nice to have" EC for a few more years until the quantum threat becomes real.

To that end, I am expecting a future disabling of EC not to protect my own coins from a quantum attacker but to protect *yours*. If *your* coins get stolen, the value of my Bitcoin goes down. If we could quantum-protect Satoshi's coins today, in way that he could still spend them post-quantum, I'd endorse that. We probably can't so I have to accept those coins will be stolen. But I don't want today's active users' coins stolen because we *can* protect them, and their vulnerability affects me.

I haven't been convinced by any arguments yet that a temporary extension of EC is a bad idea. Tripwire as proposed is so extreme it will probably never happen. In fact the proposal clearly states that a future soft fork is expected to disable EC. Maybe some participants here would rather call it "temporary EC" and we can write the soft fork today with no activation code of any kind, NUMS or otherwise.

\*By disabling EC I always mean opt-in, new outputs only

-------------------------

dr-orlovsky | 2026-12-10 15:11:47 UTC | #159

Decaf448 is Curve448 cut from its co-factor and is also standardized. So it is not about supporting Curve448.

PS. Ed448 is a signature algorithm which we do not need. We need Schnorr signatures, which work on Decaf448 but not on Curve448. The curve name is either Curve448 (standard) or Edwards448 (used sometimes).

-------------------------

shinobi | 2026-12-10 15:14:42 UTC | #160

[quote="pinheadmz, post:158, topic:3338"]
To that end, I am expecting a future disabling of EC not to protect my own coins from a quantum attacker but to protect *yours*. If *your* coins get stolen, the value of my Bitcoin goes down.

[/quote]

That's frankly none of your business what happens to my coins.

-------------------------

pinheadmz | 2026-12-10 15:18:21 UTC | #161

[quote="shinobi, post:160, topic:3338"]
That’s frankly none of your business what happens to my coins.

[/quote]

It is though. I'm not talking about privacy or liberty here I'm talking about the value of the entire system. If Satoshi used pubkeyhash for his million BTC that would protect the value of MY coins. I don't care what he spends them on.

-------------------------

Lord_Adamus | 2026-12-10 15:40:06 UTC | #162

My friends, let's not delude ourselves.

The weaknesses concern the underlying mathe-matics, and the situation is serious. There is no need to resort to conspiracy theories to acknow-ledge that.

It is also possible that the publicly disclosed warnings do not yet reflect the full extent of the problem, although we cannot know that at this point.

Bitcoin's core promise, security rooted in mathe-matics and computational work rather than fiat is facing a fundamental challenge. Thats a paradigm shift.

The problem is no longer just quantum computing. It is AI itself and its potential to dramatically accelerate mathematical discovery and cryptanalysis, even without quantum computers.

Our immediate priority must be to accelerate the transition and preserve what can be preserved. Rather than spending the next several weeks discussing proposals until the end of January, we should aim to have a concrete, technically credible solution and migration roadmap by the end of December.

Otherwise, Bitcoin risks losing its ability to deliver on its fundamental promise.

AI changes the security landscape permanently. We can no longer assume that any particular cryptographic algorithm will remain secure for longer, or that we will necessarily have years of advance warning before a major breakthrough occurs. This challenges Bitcoin at its very core.

The future will require much more flexible cryptographic architectures, allowing vulnerable primitives to be replaced rapidly and securely. Cryptographic agility should become a fundamental design principle.

Perhaps direct collaboration with a leading AI research lab would make sense. Elon Musk and xAI might even be willing to contribute, alongside other AI labs and independent cryptographers.

We are potentially facing some damn difficult and uncertain years.

But right now, we need to act, immediately, within the coming weeks and establish a credible path away from dependence on elliptic curve cryptography.

Debates about personal preferences, Satoshi's original intentions, block sizes, and ideological differences must take a back seat for now.

-------------------------

shinobi | 2026-12-10 15:49:30 UTC | #163

[quote="pinheadmz, post:161, topic:3338"]
It is though. I’m not talking about privacy or liberty here I’m talking about the value of the entire system. If Satoshi used pubkeyhash for his million BTC that would protect the value of MY coins. I don’t care what he spends them on.

[/quote]

That statement, makes me question your judgement in its entirety.

-------------------------

Danblitz | 2026-12-10 15:57:39 UTC | #164

[quote="Lord_Adamus, post:162, topic:3338"]
The weaknesses concern the underlying mathe-matics, and the situation is serious. There is no need to resort to conspiracy theories to acknow-ledge that.

It is also possible that the publicly disclosed warnings do not yet reflect the full extent of the problem, although we cannot know that at this point.

[/quote]

I agree is so sad to see people not understand the risk/reward ratio, if someone with an open weights models stumbles into the same issue and turns out is worse that what we thought, btc is done for, and the naysayers will probably blame on NSA and ANT and everyone else then themselves.

-------------------------

Lord_Adamus | 2026-12-10 16:05:13 UTC | #165

And those who are directly involved and know more are actually being quite open, as far as their confidentiality obligations allow, if you simply read between the lines.

I think the AI labs acted very responsibly by keeping their statement deliberately vague while still conveying a remarkably clear and powerful message.

Just imagine how a more explicit statement could have been worded and whether Bitcoin would have survived it

-------------------------

deuteragenie | 2026-12-10 16:34:34 UTC | #166

[quote="Lord_Adamus, post:162, topic:3338"]
The future will require much more flexible cryptographic architectures, allowing vulnerable primitives to be replaced rapidly and securely. Cryptographic agility should become a fundamental design principle.

[/quote]

I agree with this. However, I would expect this principle to be addressed in a separate BIP, specifically focused on how Bitcoin can replace or upgrade its cryptographic building blocks in a secure and efficient manner.

TLS, for example, uses cipher suites that can be added or deprecated. I believe that Bitcoin presents different challenges, given its consensus rules and backward-compatibility requirements. Nevertheless, establishing a similar mechanism for cryptographic upgrades should be an explicit design goal.

-------------------------

ZmnSCPxj | 2026-12-10 17:22:00 UTC | #167

Proof Of ECC Break
==========

There is none.  The thing is that if there *is* a weakening of ECC in general, precisely because this is used in private-public key cryptography, it would be possible to show proof of your ability to break weak curves by publishing a large number of strings, their corresponding hashes with any cryptographic cipher, map it into some weak curve point, and then provide a signature validatable with that point signing the corresponding string.  The absence of such public evidence does not give me confidence in the claim "there is a break in ECC".

The tripwire being proposed is ***exactly*** of that form.  If the current break claimant cannot provide such a proof for a curve weaker than SECP256K1, why are we even proposing any kind of tripwire on SECP256K1 to disable ECC?

Cryptographic Agility
==========

On the other hand, ***ALL*** cryptosystems break.  Most modern crytographic protocols have version numbers or cryptosuite identifiers ***precisely*** for that reason.  Thus, I still support the addition of P2MR of some form, whatever that may be, even if I strongly doubt the ***current*** claims that ECC is broken.  ***The important part is to ensure that Bitcoin does not shatter into many smaller Bitcoins, all different***.  Be inclusive!

I should note that SHRINCS can be broken as well, independently of ECC, and we should also treat SHRINCS as something that ***CAN BE BROKEN*** in the future.  "***ALL*** cryptosystems break" includes SHRINCS too.  We should allow for further leaves that ***do not include SHRINCS***.  We thus need lattice+ECC support as well as SHRINCS+lattice support.

Hash-based Signatures Considered Superior
===========================

Note that it is precisely the ability of private-public cryptography to have a "public" and "private" separation that is the basis of the ability to break that kind cryptography.

In short, it is the mathematical structure that is the most likely to be attackable.

Hashes have almost no mathematical structure; their entire point is to mash things up.  This is expected to be unidirectional because the universe has an arrow of time pointing from lower entropy to greater entropy, and we cannot build a time machine that goes backwards in time (if we do manage to make one, we should note that this likely breaks hashes; the unidirectionality of hashes is based on the unidirectionality of the arrow of time).

However, again, note that the point of public-private key cryptography is to have *some* mathematical structure that can reveal part of, but not all, information, to the public.  Thus, a hash-based public-private signature scheme synthesizes a structure to allow some information to be shareable in public.  It is precisely this structure that is the weakness of asymmetric cryptography relative to symmetric cryptography.

Now, hash-based signatures are ***painful*** because they do not have the nice linear properties that let us build things like MuSig2, pay-for-signature, or even signing multiple times with the same key with just a CSPRNG instead of a counter you always have to be paranoid about losing.

(come to think of it --- classic symmetric ciphers had small nonces that were intended to be used as counters. Why cannot we do the sensible thing and use large nonces that we can just CSPRNG, the way it was done in ChaCha20 -> XChaCha20? Probably because that involves actually replacing the underlying key of the underlying algo, does it not, and that is precisely why stateless signing larger, sigh)

So in essence, the nice properties of ECC are precisely the Achilles heel that we expect will eventually be exploited and break ECC, and why it is reasonable to believe that:

* It is likelier that ECC will be broken before hash-based signature is broken.

Nevertheless, *every* cryptosystem is doomed ("look at my cryptosystem, all ye mighty, and despair"), and we should expect the *specific* cryptosystem SHRINCS to eventually be broken, and thus, we should consider also a tripwire for SHRINCS.

In particular, remember that SHRINCS itself is a ***specific*** public-private cryptosystem.  Thus, it actively ***synthesizes*** a structure in order to allow for separation of public information from private information.  The fact that LLMs were used to optimize it makes it ***worse*** than if it was not: remember Kernighan: "Everyone knows that debugging is twice as hard as writing a program in the first place. So if you're as clever as you can be when you write it, how will you ever debug it?"

Malleation Protection in SHRINCS+ECC
=============

There is a proposal that in a combined SHRINCS+ECC scheme, we should have SHRINCS cover the ECC signature.  I believe this to be unreasonable.  The justification for this is that in case of an ECC break, an attacker can malleate the ECC signature of a combined SHRINCS+ECC scheme.

I should remind everyone that ***TODAY***, attackers can already malleate ECC signatures by the simple expedient of flipping the sign of `s`.  We already fixed that.  The solution is this ridiculously obscure and unknown-to-most-people feature called "SegWit".

There is no need for this malleation protection.  Again, remember that SHRINCS itself may be broken in ways that ECC is not.  "All cryptosystems break".  The ECC signature would already be committed in the `wtxid` merkle tree, using plain hashes.  If SHRINCS is more secure than other public-private signatures (with our current knowledge), hashes are more secure than SHRINCS, precisely because SHRINCS synthesizes a structure for public-private cryptography framework.

Now, the thing is that flipping the `s` sign does not break PTLCs, but a key break does.  Nevertheless, if you believe that ECC is broken, you should probably not be using and deploying PTLCs at all. (Dave Harding, looks like I was ***too optimistic*** about PTLC deployment on LN after all, sorry)

Weight Woes
===========

My understanding is that, per byte of signature, there is less processing in a hash-based signing scheme compared to an ECC group-based one.

(total CPU load of validating *one* ECC signature vs *one* SHRINCS signature ***is not material***: what matters is the CPU load ***per byte of signature***)

This means we really ought to consider lowering the weight rate of signatures for hash-based signatures compared to ECC.

We should note that this weight cannot just be based on CPU load.  Memory, persistent storage, and network are also considerations, and ***those*** care about raw number of bytes, not cycles per byte.  Nevertheless, there is justification to reduce the weight of hash-based signatures compared to ECC-based signatures: the fact that we lowered the weight of ECC-based signatures compared to outputs suggests that we consider the long-term total memory+CPU+storage+network load of transaction outputs to be higher than that of signatures (in particular, `assumevalid` already lets us skip, in practice, a lot of ECC signature validation for deeply historical transactions, which bolsters our justification that ECC signatures are less load, in the long run, than transaction outputs).

Thus, I think we should consider creating another hidden block, similar to the current `witness`, that is not shared with pre-P2MR nodes.  I would suggest that we make this variable-weighted; different signature schemes will likely have different CPU-cycles-per-byte for signature validation.  Signatures would claim how much they weigh, and signature validation operations would validate that the weight claim is correct.

Nevertheless, we should still remember that CPU is not the only factor; in many ways, CPU is ridiculously cheap nowadays compared to memory, storage, or network, all of which only care about raw number of bytes; so much for varying weights.

-------------------------

Lord_Adamus | 2026-12-10 17:21:02 UTC | #168

Although I suspect you wrote this with the help of AI, which is perfectly fine, I think the most important thing that has been shattered is the original concept of Bitcoin itself. It now needs to fundamentally evolve.

Bitcoin must become flexible and adaptable, capable of retroactively securing its history if a cryptographic breakthrough occurs, and incorporate some form of leadership or coordination, whatever that may look like.

The old promise is dead. The idea that a decentralized system can sustain and secure itself purely through its existing mechanisms no longer seems viable in this brave new world that we have, quite tangibly, been living in since the beginning of December.

Nobody saw this AI driven paradigm shift coming.

-------------------------

ZmnSCPxj | 2026-12-10 17:25:19 UTC | #169

[quote="Lord_Adamus, post:168, topic:3338"]
Although I suspect you wrote this with the help of AI
[/quote]

***FUCK NO***.  I ***FUCKING HATE AI***.  Every damn emdash in that writeup was lovingly crafted using hands made from ethically sourced human flesh.  ***FUCK AI***.

You want to know why AI sounds like me?  Because I am a prolific writer of crap on the mailing lists, and AI obviously slurped it up especially around Bitcoin topics.

[quote="Lord_Adamus, post:168, topic:3338"]
Nobody saw this AI driven paradigm shift coming.
[/quote]

Yudkowsky did.  We should have listened to him harder.

-------------------------

Lord_Adamus | 2026-12-10 18:13:16 UTC | #170

Fair enough. My assumption about AI was wrong, and I apologize for that.


Thanks for pointing me towards Yudkowsky. His arguments about AI and the separation between intelligence and human values are particularly interesting.


As for Bitcoin, I still think cryptographic agility and the ability to coordinate rapid responses to future breakthroughs will be fundamental to its survival.

-------------------------

martinus | 2026-12-10 18:35:47 UTC | #171

[quote="sipa, post:3, topic:3485"]
The non-tripwired version is usable without implementing SHRINCS branches at all, and I expect many not to do so, because they feel they still have enough time.

[/quote]

I think the output format itself could close a part of that gap, with or without Tripwire.

The idea is to give the PQC side a fixed place in the root. The last hash of the Merkle path is not sorted:

```
root = tagged_hash("P2MRRoot", pqc_root || ecc_root)
```

A leaf with a PQC leaf version is only valid below `pqc_root`. A leaf with an ECC leaf version is only valid below `ecc_root`. So each ECC spend has to show a `pqc_root`, as the last 32 bytes of its control block.

For the layout you expect anyway (one SHRINCS leaf, one ECC leaf) the spend has the same size as today. An ECC spend already shows the hash of the SHRINCS leaf as its Merkle path. Here it shows the same 32 bytes, they are just called `pqc_root`. Only a tree with a single leaf gets 32 witness bytes larger, because its path is empty today.

What I'd expect from it:

* An output of the new type can't exist without a PQC side. A wallet has to put something there. If there is a standard way to derive the fallback key from the wallet seed, the right value is one library call.
* Leaving out the fallback is not the cheaper implementation any more. In the current design a single ECC leaf is less code, and the spend is smaller.
* A signer can check the fallback at every ECC spend. The PQC side is always the last 32 bytes of the control block. So the signer can derive its SHRINCS key from the seed, compute `pqc_root`, and compare. If they differ, the wallet can't use the fallback, and the user learns it while ECC still works. That is the case @onedigitmoney describes in [#64](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/64), where a restored wallet spends fine through the ECC leaf but derives a different SHRINCS key. For a tree with two leaves this check is already possible today, the fixed place makes it work for every tree.

It is a bit like the internal key in Taproot. Every Taproot output has one, also when you only want scripts. Then you have to put a NUMS point there, and that is a decision somebody has to make. Here it is the same with `pqc_root`. @Chris_Stewart_5 asked about a SHRINCS key path in [#14](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/14), this goes in a similar direction. I did not find the idea elsewhere in the two threads, sorry if I missed it.

Now the limits. Consensus can't check that anybody knows a key for `pqc_root`. A wallet can still write 32 zero bytes into it. As far as I know a real proof needs a SHRINCS signature, and that is at least 548 bytes. So this is a slot and not a proof.

It also says nothing about when ECC gets disabled, so it doesn't replace the expectation you want to have built in. But I think it changes the freeze objection from [#122](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/122) a bit. A tree without a fallback then only exists when somebody built it that way on purpose.

One more limit: a watch-only wallet can't derive `pqc_root` from an xpub, it needs exported SHRINCS keys. @SomberNight describes this problem for HD multisig in [#81](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/81), and a mandatory slot makes it more visible.

Disclaimer: I don't have much experience with cryptography and used AI to help with the post, so I might have missed something obvious.

-------------------------

erickcestari | 2026-12-10 19:05:54 UTC | #173

[quote="davidgumberg, post:124, topic:3338"]
In this scenario you could go back to using output types that exist today, the tripwire proposed here only automatically disables EC spends in the newly proposed output type.

[/quote]

Not really, because the output types we have today don't support PQ fallback.

-------------------------

davidgumberg | 2026-12-10 19:25:01 UTC | #174

> Not really, because the output types we have today don’t support PQ fallback.

The scenario I replied to was:

> coins under a certain value could continue to use ECC effectively because it simply wouldn’t be economic – or perhaps even possible – to attack them.

In this hypothetical situation where the tripwire is triggered but it remains economically rational to use EC signatures for some outputs, you could move those funds to existing output types. If the cost of moving them even once using a stateful SHRINCS signature is prohibitively expensive (i.e. they are dust post-tripwire) it did not make economic sense to use the new output type in the first place.

Other than this scenario, I don't understand why anyone would want to have funds that can be spent using a signature scheme that someone has verifiably broken by producing a valid signature for a NUMS key.

-------------------------

deuteragenie | 2026-12-10 19:28:43 UTC | #175

[quote="davidgumberg, post:174, topic:3338"]
coins under a certain value could continue to use ECC effectively because it simply wouldn’t be economic – or perhaps even possible – to attack them.

[/quote]

I initially thought so too, but then I realized that there are many non-economic reasons why someone might be willing to spend (much) more Bitcoin attacking a system than they could ever hope to steal from it.

How many neighbors spend thousands on lawyers over a tree that has grown too tall, simply because they want to spite their neighbors? How many people spend thousands fighting for the right to inherit an object that has virtually no monetary value but that they deeply cherish? And how many spend fortunes fighting bitter disputes with their ex-wives or ex-husbands?

Does any of this make economic sense? No. Does it make human sense? Perhaps.

Wars have been fought over principles, pride, revenge and honor. Human behavior cannot always be reduced to economic rationality.

The cost of an attack cannot necessarily be bounded by the economic value an attacker expects to extract from it. I think we should be careful about assuming that an attacker will necessarily behave like a rational economic actor.

-------------------------

davidgumberg | 2026-12-10 19:45:35 UTC | #176

> I think we should be careful about assuming that an attacker will necessarily behave like a rational economic actor.

I'm not assuming that, and as I understand this was the hypothetical scenario in which people would want to keep using EC post-tripwire which I tried to reply to:

For example, let's say it costs 3 mega-BTC to produce a valid signature for a public key that you don't know the private key of. A diabolical party who won't earn a direct profit in BTC[^1] but wants to damage the bitcoin system spends 3 mega-BTC to produce a signature that triggers the tripwire. In that situation, if you were really certain that producing fraudulent EC signatures costs 3 mega-BTC, you could go back to using the existing output types. 

[^1]: Unless someone stores >3 mega-BTC in a single output. Please don't do this!

-------------------------

erickcestari | 2026-12-10 20:20:22 UTC | #177

Don't we want people to move to this new address type, so everybody has a PQ fallback when Q-day arrives? If small holders shouldn't use P2MR because a SHRINCS spend could cost more than their coins, they'll just stay on P2WPKH/P2TR with no fallback at all. That seems worse to me.

Why not allow people to keep using the ECC leaf, and have the SHRINCS leaf there just in case? E.g. at 1 sat/vB, spending a small UTXO through an ECC leaf costs \~75 sats. Once the tripwire fires, the ECC leaf is disabled and the only way to spend is the SHRINCS leaf. A stateless SHRINCS spend costs \~1,300-1,500 sats per input, about 20x more, and batching only saves \~12% ( https://delvingbitcoin.org/t/reducing-the-stateless-shrincs-signature-size-constructions-trade-offs-and-open-research/3454 ). And fees won't stay at 1 sat/vB when a tripwire fires and everyone moves at once.

I agree that users holding a relevant amount shouldn't rely on the ECC leaf, whether or not an attack would be economically rational. But that's a choice each user can make for their own coins, without the tripwire forcing it on everyone.

Wallets can also handle this. Once a NUMS signature shows up on chain, wallets could block ECC spends by default and only allow them behind an "unsafe/expert" setting. That gives the same protection to most users, without consensus disabling anyone's coins.

-------------------------

tobysharp | 2026-12-10 20:13:34 UTC | #178

> There are no larger curves with the same endomorphism.

The curves that @roasbeef, @calle, and @reardencode floated all do have the GLV endomorphism, as you mentioned, so I'm not sure how that squares with your first statement here. Perhaps no standard larger curves?

Someone even did some perf profiling on validation for @callebtc's curve proposal and found it to be around 2.7x the perf of libsecp256k1 for validation, which is frankly amazingly good.

Could we make a table of the different curves, their properties, and implications for signing and validation?

-------------------------

Phlebas | 2026-12-10 20:59:28 UTC | #179

I’d remove the SHRINCS-only option from leaf A.

Even if quantum computers become real P‑521 could offer meaningful extra protection for roughly the next decade. For a fresh P2MR output, what matters is how quickly the key can be recovered after the spending leaf is revealed.

That decade would give us more time for independent review of SHRINCS. AI-assisted cryptanalysis could uncover a weakness in either scheme, P-521 or SHRINCS. [Note 54 on optional hybridization, p. 35](https://certification.enisa.europa.eu/document/download/66de2afa-4863-4115-8253-855a557b6967_en?filename=202612-eccg-acm-3.0.pdf#page=35)

Mandatory adding P‑521 would increase the size. The overhead looks modest for stateless SHRINCS and would be more noticeable with compact stateful signatures. I think that’s a reasonable trade-off for the extra protection.

-------------------------

21Fruits | 2026-12-10 21:08:53 UTC | #180

**SHRINCS on a hardware-wallet-class microcontroller**

We are 21 Fruits. We implemented SHRINCS independently in C, measured our unreviewed research code on a Waveshare ESP32-P4-Pico (chip revision v3.2, 400 MHz), and reproduced the authors' test vectors byte for byte. Repository: [shrincs-c](https://github.com/21Fruits/shrincs-c)

Measured on the device with the SHA peripheral, SHRINCS draft `f6ec72b`, `-O2`. Times are medians of five runs with random messages; the ranges are in the repository.

| Operation | Signature size | Time |
|---|---|---|
| Stateful, UXMSS 31, path recomputed | 548 bytes | 41.3 ms |
| Stateful, UXMSS 31, with node cache | 548 bytes | 0.93 ms |
| Stateful, BXMSS 10, with node cache | 693 bytes | 0.85 ms |
| Stateless | 5,777 bytes | 4.37 s, with top tree cache 3.66 s |
| Verify, stateful / stateless | – | 0.67 ms / 4.3 ms |
| Key generation, UXMSS 31 | – | 0.77 s |

With software SHA-256 the stateless signature took 16.0 s and the stateful signature with node cache 3.7 ms. With `-Og` the stateless signature took 4.44 s on the SHA peripheral.

1. **With a node cache, a stateful signature takes about 1 ms.** In the tree shapes we tested, up to BXMSS 10, this took 280 to 530 SHA-256 compressions. The public nodes can live on the host if the cache is checked against the public root before use. Whether 4.4 s is acceptable for the stateless fallback depends on the device and its users.
2. **Direct register access makes the stateless signature 2.2 times faster.** Most hashes in SHRINCS fit into one SHA-256 block. Compared with the general SHA interface, the time dropped from 9.52 s to 4.37 s, with the same number of compressions and byte-identical signatures.
3. **For stateful hybrid leaves, P-521 dominates the time.** On the same chip's CPU (its ECC hardware does not support P-521 or secp256k1), measured with an internal test build (mbedTLS at `-O2` with precomputed base-point tables) that is not yet part of shrincs-c, SHRINCSnet's Schnorr over P-521 took 63 ms to sign, 62 ms for the one-time key preparation and 294 ms to verify. BIP 340 over secp256k1 took 8.3 ms to sign and 4.8 ms to verify. From these single measurements we estimate about 64 ms for a stateful hybrid signature with P-521 and about 72 ms with secp256k1 added. On the stateless path SHRINCS dominates the estimated 4.4 s. Our independent reference implementations of both curve schemes reproduce SHRINCSnet's published vectors byte for byte, and the device's signatures match them byte for byte.
4. **The leaf index comes from a monotonic counter.** In 300 simulated power failures with a counter model in the ESP32-P4 emulator, no leaf was used twice, while both negative controls, with the wrong order and without a stored high-water mark, showed reuse. [Firmware and test setup](https://github.com/21Fruits/shrincs-c/tree/main/firmware/esp32p4)
5. **The access policy co-determines how rollback-resistant the counter is.** For SE050 applets of the 3.x series the documented default policy allows deletion, so an automatic re-creation with initial value 0 can reset the counter; for our SE050E with applet 7.x confirmation is pending. [Issue on the counter policy](https://github.com/SHRINCS/shrincs-bip/issues/161)

The device measurements cover one chip at one clock rate. We have not examined side channels, and the power-cut test on the real SE050E is still pending.

_Written by us in German, translated with AI assistance._

-------------------------

21Fruits | 2026-12-10 21:35:26 UTC | #181

On the cost of a mandatory P-521 in leaf A, here is the runtime on the signing device from our post 180. On the ESP32-P4 at 400 MHz, a stateful SHRINCS signature with node cache takes 0.93 ms. SHRINCSnet's Schnorr over P-521 alone takes 63 ms with mbedTLS; together we estimate 64 ms, plus a one-time key preparation of 62 ms. A signer that verifies its own signature before releasing it needs a further 294 ms for P-521 on top of the 0.67 ms for SHRINCS.

On the stateless path the extra 63 ms matter little next to the roughly 4.4 s for SHRINCS. The measurements come from one chip at one clock rate. Whether P-521 should be mandatory remains a security trade-off.

*Written by us in German, translated with AI assistance.*

-------------------------

21Fruits | 2026-12-10 22:14:37 UTC | #182

For the options in the PQC leaf, we compared the costs on an ESP32-P4 at 400 MHz. SHRINCS runs stateful with a node cache, P-521 as Schnorr following SHRINCSnet with mbedTLS, and secp256k1 per BIP 340.

| Combination | Sign | Verify before release | Signature | Public key |
|---|---|---|---|---|
| SHRINCS | 0.93 ms | 0.67 ms | 548 B | 48 B |
| SHRINCS + secp256k1 | ≈ 9 ms | ≈ 5.5 ms | ≈ 613 B | ≈ 81 B |
| SHRINCS + P-521 | ≈ 64 ms | ≈ 295 ms | ≈ 681 B | ≈ 115 B |
| SHRINCS + P-521 + secp256k1 | ≈ 72 ms | ≈ 299 ms | 745 B | 147 B |

Compared with SHRINCS + P-521, SHRINCS + secp256k1 saves about 68 bytes per signature, 55 ms when signing and 290 ms when verifying before release. Under the proposal, disabling ECC affects only the ECC leaves; a SHRINCS + secp256k1 leaf would remain usable and at least as secure as SHRINCS alone.

The times for the combinations are sums of single measurements on one chip at one clock rate. For P-521, the arithmetic of mbedTLS was used. The sizes refer to the SHRINCSnet prototype format and, for combinations without their own vector, are derived from the existing vectors.

*Written by us in German, translated with AI assistance.*

-------------------------

vnprc | 2026-12-10 23:38:20 UTC | #183

Thanks to the authors for putting out a concrete design. I support the direction: a P2MR-style output with no exposed key path and a SHRINCS spending path. I have one concrete request and a few clarifying questions.

**Request: allow a secp256k1-only leaf alongside a SHRINCS leaf**

The cheapest sensible setup for most users is two separate leaves:

* Leaf 1: `<secp256k1_pk> OP_CHECKSIG` for everyday spending
* Leaf 2: a SHRINCS key, never revealed unless needed

Everyday spends cost roughly what they do today. By my clanker's rough estimate, that's about 75 vB per input versus about 57.5 vB for a P2TR key-path spend, compared with hundreds to thousands of extra bytes for any leaf that must carry a SHRINCS signature. Public keys stay off chain until spend, and every output has a post-quantum exit that doesn't depend on any future soft fork. This makes sense even if the current concerns about secp256k1 turn out to be unfounded. It's cheap insurance.

The current design doesn't allow this, because secp256k1 only appears inside hybrids (SHRINCS+P-521+secp256k1, P-521+secp256k1). Users who want to keep secp256k1 must also pay for P-521 signatures. Users who want cheap everyday spends have no option at all.

Prior art and similar suggestions:

* conduition's March 2026 bitcoin-dev post on post-quantum HD wallets describes essentially this layout: a Schnorr leaf for everyday use plus a hash-based fallback leaf.
* @jamesob, @Specter1 and @rijndael argued for adding secp256k1 to the hybrid options, and @Specter1 proposed a SHRINCS+secp256k1 leaf type. Note that a single hybrid leaf still pays for a SHRINCS signature on every spend. The separate-leaf layout is what makes everyday spends cheap.
* @cmd argued that spending scripts could handle hybrid constructions on their own.

**Question 1: Is "wallets must provide a SHRINCS spending path" enforced by consensus or by convention?**

A P2MR output commits only to a Merkle root, so I don't see how consensus could check at output creation that a SHRINCS leaf exists. If it's a wallet convention, then allowing secp256k1-only leaves doesn't weaken any guarantee consensus currently gives. Wallets would follow the same convention of always including a SHRINCS leaf.

**Question 2: How are hybrid leaves defined?**

Must every component signature verify? @Specter1 assumed so. If that's right, adding P-521 can't reduce security, only add cost. Confirming it would settle some of the concern about P-521's origins raised by @benthecarman and others.

**Question 3: What exactly triggers the Tripwire, and what does it disable?**

From the post and @sipa's replies, I understand it's a P-521 NUMS-point mechanism that disables the ECC leaf version, that it isn't expected to fire, and that it isn't a security mechanism (thanks to @adiabat for flagging the diagram). Specifically:

* What on-chain event trips it?
* Does tripping disable ECC leaves automatically, or does it only signal that a later soft fork is expected?
* Would it disable P-521+secp256k1 hybrid leaves even when the secp256k1 half is still sound, for example if P-521 is shown to be weak but secp256k1 isn't? Those funds would still be safe, so disabling them seems to go further than needed.

**Fallback: a separate leaf version**

If the authors would rather keep their two leaf versions as they are, a third leaf version could be specified separately. It would use the same output type and the same P2MR construction, with an `OP_CHECKSIG` that accepts secp256k1, P-521 and SHRINCS keys by key length, and no Tripwire. This idea was suggested to me by SatsAndSports (although he doesn't support it). It's additive: the existing leaf versions are unaffected, and it could be bundled into the same activation or activated later. I'd prefer the simpler change above, but I'm raising it as an option that doesn't conflict with the current design.

**Known limitations that apply either way**

* SHRINCS's security proof is still pending, so the backup leaf rests on a scheme still under review.
* @SomberNight pointed out that SHRINCS has no BIP32-style unhardened derivation, which rules out HD multisig with SHRINCS keys. Their "k/n ECC + 1/n PQ" construction is easier to express if secp256k1 keys can appear in leaves on their own.

Happy to help draft BIP text for whichever version the authors find more acceptable.

-------------------------

moonsettler | 2026-12-11 00:16:04 UTC | #184

[quote="vnprc, post:183, topic:3338"]
SHRINCS has no BIP32-style unhardened derivation
[/quote]

That's why the stateful and the stateless parts should be decoupled imo. If the stateless pubkey is reused, and only the EC key is derived, read-only address derivation from xpub is still possible. It's not great, but in case the PQ escape hatch has to be used, the supposed "privacy" issues could easily be the least of the user's problems.

-------------------------

Specter1 | 2026-12-11 00:22:28 UTC | #185

To clarify my position, I'm against a secp256k1-only leaf, for three reasons:

* The cheapest leaf becomes the wallet default, so most P2MR spends would keep exposing secp256k1 keys. That rebuilds the dependency we're trying to leave.
* If the protocol allows it, most users and wallets will take it as safe.
* The tripwire is on P-521. If secp256k1 breaks first, which is the likelier case, nothing triggers and a secp256k1-only leaf stays exposed. With P-521 + secp256k1, the attacker still has to break P-521, so users have time to switch to their SHRINCS leaf without panic.

What I proposed is the same two-leaf layout as yours, but with:

* P-521 + secp256k1 as the cheap everyday leaf it keeps secp256k1 track record without depending on it alone, for a few dozen extra bytes, and the tripwire can cut it.
* SHRINCS + secp256k1, SHRINCS + P-521, or SHRINCS + P-521 + secp256k1 as the PQ leaf. Each part covers the other's weakness: SHRINCS protects against a curve break, and the curve protects against a flaw or implementation bug in SHRINCS.

On your question 2 yes, the authors diagram says hybrids require every signature to verify, so adding a curve can only add cost, not reduce security. And that cost is small next to the SHRINCS signature itself: about 64 bytes for secp256k1, around 132 for P-521

-------------------------

sipa | 2026-12-11 00:21:40 UTC | #186

[quote="vnprc, post:183, topic:3338"]
This makes sense even if the current concerns about secp256k1 turn out to be unfounded. It’s cheap insurance.
[/quote]

If concerns about 256-ECC turn out to be unfounded, it is always possible to still add that later. Going in the other direction, removing it, is not possible or at least much harder (through a separate tripwire/expected disabling).

The goal is getting to move off secp256k1. That won't happen by giving an option to keep using it.


[quote="vnprc, post:183, topic:3338"]
Question 1: Is “wallets must provide a SHRINCS spending path” enforced by consensus or by convention?
[/quote]

Convention. The best we can do in consensus is the tripwire, which strongly incentivizes having a SHRINCS path around.


[quote="vnprc, post:183, topic:3338"]
Question 2: How are hybrid leaves defined?
[/quote]

There are just two leaf types, ECC and PQC. The options within each are *per public key*. One possibility is having every public be prefixed by a type byte, and that type could be "SHRINCS", or "P-521", or "SHRINCS + secp256k1 hybrid". For a hybrid public keys, a hybrid signature is expected, which requires each component to be valid.


[quote="vnprc, post:183, topic:3338"]
* What on-chain event trips it?
[/quote]

The inclusion of a transaction on-chain that spends from a specifically-chosen NUMS point.


[quote="vnprc, post:183, topic:3338"]
* Does tripping disable ECC leaves automatically, or does it only signal that a later soft fork is expected?
[/quote]

Tripwire is specifically about it tripping automatically. There are other means of P-521 disabling, such as just disabling the P-521 leaf through a separate softfork. Given the fact that everyone should be prepared for the tripwire already, they should have a PQC backup leaf available, and a disabling softfork shouldn't be confiscatory.


[quote="vnprc, post:183, topic:3338"]
* Would it disable P-521+secp256k1 hybrid leaves even when the secp256k1 half is still sound, for example if P-521 is shown to be weak but secp256k1 isn’t? Those funds would still be safe, so disabling them seems to go further than needed.
[/quote]

I think that is unlikely due to secp256k1 being both far smaller and having more structure, but I cannot honestly rule out that possibility. In any case, if P-521 were so broken that someone can demonstrably show they can break its DLP (which is today expected to take 2^260 EC operations!), ECC is truly dead and buried IMO.

-------------------------

Nuh | 2026-12-11 08:38:58 UTC | #187

[quote="sipa, post:186, topic:3338"]
The inclusion of a transaction on-chain that spends from a specifically-chosen NUMS point.
[/quote]

I assume the tripwire is one of the functionalities that can't be emulated in Bitcoin with generic opcodes, unless users opt into a covenant with account model instead of utxos.

However, why can't we have an OP_SECP256K1TRIPWIRED? How would that be inferior to your proposal's tripwire?

-------------------------

misa | 2026-12-11 11:24:24 UTC | #188

Since SHRINCS is quite a novel construct, are you open to the possibility that even SHRINCS and its implementation can be vulnerable to AI? Imagine a scenario where tripwire motivates users to always use SHRINCS and a year from now its found to be even weaker than ECC. How do you model such scenario?

-------------------------

RaoulMartyn | 2026-12-11 11:49:15 UTC | #189

Hi folks, sorry if this is a stupid question because I of course have much less knowledge about cryptography than most people here, but let's see:

* IIUC, SHRINCS seems to be the safest bet against a potential quantum or non-quantum crypto breakage, so:
* Given that SHRINCS is based on SHA256 and public keys are already protected by SHA256 hashes before spending UTXOs
* Isn't it just safer and easier (because we wouldn't depend on a soft-fork) and cheaper (given that SHRINCS is so expensive wrt sig size) to approach the highest security to use a wallet that forces UTXO spending without address reuse?

The only way I know to force non-address reuse is using a BIP that advocates for a truly reusable address: SilentPayments.

Am I missing something very obvious here?

* If I use EspressoSystems' current way of signing PQ txs, the risk is: hacky/novel method to sign, that still might have bugs, and which might be vulnerable to AI threats in case SegWit is compromised(?).
* If I wait for this cryptography-upgrade softfork, I have the risk of the potential attack vector to happen before the softfork activates, or:
* In case it activates on time:
  * Perhaps not win the fee-bump race to get my UTXOs into the next block to move to PQ-resistant scripts, or
  * If the attack vector makes P512 vulnerable already, I would need to spend high amounts for fees to secure my stash (and my UTXO amounts are maybe not high enough to make the txs worth it).

Don't the risks above outweigh by far the alternative of just switching to a SilentPayments-only wallet **today**?

Sure, I'm aware that if an attack vector happens tomorrow that can bruteforce secp256k1 or ECDSA or SegWit, I would be unprotected during the average 10min blocktime (if I use a high-enough fee to make sure I only need 1 block), but still, I doubt that such an attack vector that has been discovered is so fast to act like this, especially for small holders like me (as in, the bounty for the thief is too low to be worth it for them).

Thanks for any feedback to my ramblings, I appreciate the discussion very much and thanks also to everyone working on this anyway.

-------------------------

sipa | 2026-12-11 13:43:52 UTC | #190

[quote="RaoulMartyn, post:189, topic:3338"]
* forces UTXO spending without address reuse?
[/quote]

There are two issues with this.

The first is that address reuse is just one of many sources of how ECC public keys may end up in the hands of an attacker. In terms of total value certainly the biggest reason, but removing it does not magically protect coins if the public keys are revealed through other means. That includes sharing xpubs/descriptors with other parties, devices, or watch-only wallets, Lightning, and several others.

The second is that nobody is in a position to force anything. Address reuse has been universally recommended against since Bitcoin's creation.

[quote="RaoulMartyn, post:189, topic:3338"]
The only way I know to force non-address reuse is using a BIP that advocates for a truly reusable address: SilentPayments.
[/quote]

Unfortunately, a silentpayments addresses *immediately* reveals the public key, inside the address itself. So it's trading one form of public key visibility (on-chain, obvious to everyone, but only after reuse) for another (in the address, off-chain so only visible to those who see the address, but immediate on first use).

-------------------------

SomberNight | 2026-12-11 13:55:46 UTC | #191

[quote="dr-orlovsky, post:138, topic:3338"]
Also want to point out that by the same logic Satoshi had to choose P-256 over Secp256k1.

[/quote]

I see a lot of guessing and rewriting-history everywhere that Satoshi chose the Koblitz curve to avoid using NIST curves. In fact we know from the Mike Hearn emails that Satoshi wanted the pubkey and sig sizes to be small but still provide the recommended number of bits of security, and besides that [he "didn't find anything to recommend a curve type so I just... picked one".](https://plan99.net/~mike/satoshi-emails/thread3.html)

I think P-521 is a perfectly reasonable mature choice. One question though: I only see widespread library support of ECDSA on that curve. Is ECDSA the plan, or will someone spec/write Schnorr code for it?

-------------------------

heavilyarmedclown | 2026-12-11 13:51:27 UTC | #192

I've spent some time mulling this one over and I know the knee jerk reaction is to see the proposed PQC mitigation for Bitcoin as paternal safetyism.



But it's actually perfectly technically reasonable to have a mechanism for disabling a presumably compromised spending path.



What would not be reasonable, would be preemptively deprecating that spending path without evidence that its compromised.



Thankfully, that's not what's been proposed. I think what's been proposed here is a smart and reasonable mitigation that we'll be thankful we've implemented well in advance.

cAck

-------------------------

sipa | 2026-12-11 14:04:48 UTC | #193

[quote="misa, post:188, topic:3338, full:true"]
Since SHRINCS is quite a novel construct, are you open to the possibility that even SHRINCS and its implementation can be vulnerable to AI? Imagine a scenario where tripwire motivates users to always use SHRINCS and a year from now its found to be even weaker than ECC. How do you model such scenario?
[/quote]

SHRINCS is provably secure as long as SHA256 is secure, so a SHRINCS break implies a SHA256 break. If that is the case, I honestly think Bitcoin has far bigger problems. Thankfully, there is no indication for problems there.

Of course, SHRINCS is *new*, so adoption/implementation carries risk. This is especially true for the "stateful" more compact signature mode that SHRINCS supports, where signers need to keep a counter of how many times they have signed. This is the reason for offering a SHRINCS+P521 hybrid scheme, which remains secure as long as either one remains so.

-------------------------

sipa | 2026-12-11 14:09:45 UTC | #194

[quote="vnprc, post:183, topic:3338"]
* @SomberNight pointed out that SHRINCS has no BIP32-style unhardened derivation, which rules out HD multisig with SHRINCS keys. Their “k/n ECC + 1/n PQ” construction is easier to express if secp256k1 keys can appear in leaves on their own
[/quote]

See my response here: https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/22

-------------------------

shehzanmaredia | 2026-12-11 15:28:53 UTC | #195

Thanks to Antoine, Pieter, and everyone who put together the Bitcoin cryptography upgrade proposal on Delving, and to everyone in that thread whose posts shaped my thinking. I'm on board with P2MR and with SHRINCS as the post-quantum fallback if it's ever needed. Where I disagree is how secp256k1 is handled, because I think the current approach makes migration harder than it needs to be.

For context, I'm building Lava, where people borrow against their bitcoin among other things, so I mostly think about this from the product and security side.

My main point is pretty simple. If we want migration to be easy, let people commit to the new keys without making them sign with those keys every time they spend.

Committing to a key is much easier than signing with it. Wallets have work to do either way. P2MR is a new output type, so they need new address handling, and they need to derive the fallback keys from the seed. But that's the easy part, and it's enough to let people migrate. The hard part is signing. Every hardware wallet, multisig setup, custodian, and PSBT flow has to support a new scheme and get it right, and both SHRINCS and P-521 are easy to get wrong. That work needs a lot more testing, and it shouldn't be what stands between people and moving their coins.

The proposal does give everyday spends a cheap option, which is a P-521 leaf, and I think P-521 itself is a fine curve. My issue is with making it the thing everyone has to sign with from the start. The proposal already treats SHRINCS as a backup that wallets commit to without signing with it day to day, and I'd treat P-521 the same way. P-521 signing has shipped for years in HSMs, smart cards, and TLS libraries. But Bitcoin hardware wallets and their signing flows don't support it today, so the code that matters here would be brand new. secp256k1 signing in Bitcoin wallets has had more than a decade of review with real money behind it. A bug in new signing code, like a biased nonce or a timing leak, can expose a private key. I don't think that code will be tested enough for wallets to rely on it for every spend at launch.

It's also a lot of work for a curve that quantum breaks anyway. P-521 is still an elliptic curve, so it only helps if secp256k1 falls to a classical attack. Moving everyone's daily signing to it means a lot of new signing work has to happen before anyone can migrate. It makes more sense to keep signing with secp256k1 day to day and only use the new schemes when we actually have to.

The December 8 edit doesn't change that. secp256k1 is only allowed in a hybrid with P-521, never on its own, so every spend still needs a signature from one of the new schemes. That means wallets have to ship new signing code before anyone can migrate, which will slow migration down a lot.

What I'd propose instead is two new leaf types. The first is a standalone secp256k1 leaf. The second is a SHRINCS plus secp256k1 hybrid, which the proposal doesn't have today. secp256k1 is the most tested signing code we have, and I think it needs to remain an option. A P2MR output could then have up to three separate leaves.

1. secp256k1 for everyday spends, using the signing code wallets already have

2. SHRINCS paired with secp256k1 as the fallback if quantum breaks every curve

3. Optionally, P-521 as a cheaper fallback if only secp256k1 breaks, for wallets that want it

This would sit alongside the leaf types already in the proposal. Wallets that would rather not use secp256k1 at all can still use P-521, SHRINCS, or SHRINCS plus P-521 exactly as proposed.

At launch, wallets should always commit to the SHRINCS key, and to a P-521 key if they include that leaf, but don't need to sign with them yet. That's at least as safe as what people use today, and the fallback paths are already committed if and when secp256k1 is ever weakened.

The signing code for those fallbacks won't be well tested at launch, but it will be ready if and when we actually need it. Committing now gives that code as much time as possible to be tested and made robust before anyone relies on it. Someone needs to actually own that work, though. I'd like to see one shared reference signer for the fallbacks, built in the open and reviewed heavily, that every wallet can use instead of each vendor writing its own. Under the proposal, anyone who migrates is signing with brand new P-521 code from their very first spend. Users are going to want to move their coins whether or not we think it's necessary yet, so I'd rather make moving easy now and give the new signing code time to mature before anyone has to rely on it.

For wallets that use secp256k1, I'd encourage pairing the SHRINCS fallback with it rather than using SHRINCS on its own. An unused leaf stays hidden behind a hash, but public keys often get shared with custodians and coordinators, and SHRINCS is still new. Adding secp256k1 is cheap and means an attacker would have to break both.

With that hybrid, coins would only depend on SHRINCS alone if and when secp256k1 is ever broken. By then SHRINCS will have had years of review, with the hybrid covering it in the meantime, so relying on it at that point is a reasonable assumption.

For shutting down a path, I'd use one Tripwire per curve. Tadge raised the question of which curve the Tripwire should sit on, and I think each curve should have its own. If secp256k1 breaks, only the standalone secp256k1 leaf gets disabled, and a P-521 leaf keeps working if you have one. If P-521 breaks, only the P-521 leaf gets disabled. A break in one curve doesn't have to mean the other is broken, since the problem could be specific to that curve, so each one gets its own Tripwire. The SHRINCS and secp256k1 leaf is never disabled by a Tripwire, so tripping one never leaves coins protected by SHRINCS alone. If a curve gets broken quietly and nobody trips the wire, we fall back to a soft fork. I don't see either as confiscation. Everyone in P2MR opted into that rule, and anyone who committed a fallback still has a way to spend.

I've seen the argument that a mandatory Tripwire is a setup to eventually disable old address types and has to be rejected. I don't think that's true. The Tripwire only applies to P2MR outputs, which people choose to move into knowing the rule. It doesn't touch old address types, and it doesn't set a precedent for disabling them. Doing that would take its own soft fork and its own debate.

I get the concern about having to disable secp256k1 soon after launch, but I think it's premature. We don't know that secp256k1 will ever really be broken, and I don't expect it to happen for decades, if ever. Even if it happens, the leaf is opt-in. Anyone who doesn't trust secp256k1 can leave it out of their outputs, and anyone who includes it knows the rule going in and already has committed fallbacks. The alternative is those same coins sitting in Taproot or P2WPKH with no fallback at all, and that's a lot worse.

The point of all this should be to give people options, reduce confusion, and make migration fast, and I think letting people commit now and sign later is the best way to do that.


I've put my thoughts on Twitter [here](https://x.com/MarediaShehzan/status/2131242325149901253), but since I know some of us are not active on Twitter, I would love to hear thoughts from those on this forum.

-------------------------

Faycal | 2026-12-11 15:30:54 UTC | #196

Thank you for citing the size study. One clarification on the ~12%, with numbers for the alternatives.

The 12% is what our shared certificate saves while every input still carries its own signature, and only with a grouped witness format. It is not a ceiling on batching: several proposals let one signature authorize several inputs, which removes whole signatures. For one owner sweeping 20 inputs with the draft's 5,777-byte stateless signature:

| 20-input sweep | Size | Saved |
|---|---:|---:|
| A signature per input | 30,209 vB | — |
| Shared certificate | 26,886 vB | 11% |
| OP_CC (billymcbip) | 2,668 vB | 91% |
| Shared recovery key, one signature per sweep (gmaxwell) | 2,909 vB | 90% |
| OP_CIV (Tadge Dryja) | 3,623 vB | 88% |
| Common-key leaves (conduition) | 4,039 vB | 87% |

Each has its price: OP_CC needs address reuse, OP_CIV links committed when an address is created, and the other two a key shared across addresses that links the coins when it is used. Only the inputs that qualify save; with half of a holder's inputs qualifying, the saving is about 41 to 43%.

Your case still stands: a holder spending a single input has nothing to share with, at 1,562 vB with the draft's stateless signature (1,400 with a 5,131-byte design), against 254 vB on the stateful path.

At network scale, spending each of the 161.7 million outputs in vnprc's snapshot once through a stateless SHRINCS leaf would take about 1,700 days of full blocks at five outputs per owner. The one-signature rules bring that to 400 to 480 days, the stateful path to about 240. So whether the upgrade's witness format allows one signature per sweep changes the capacity cost by about a factor of four.

Model on vnprc's open snapshot, with each option's privacy and consensus costs and the sources: https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/post-tripwire-spend

-------------------------

RaoulMartyn | 2026-12-11 15:35:04 UTC | #197

[quote="sipa, post:190, topic:3338"]
The second is that nobody is in a position to force anything. Address reuse has been universally recommended against since Bitcoin’s creation.

[/quote]

With forcing I only meant a Wallet that is only-SilentPayments-compatible, which means it forces the user to always use sp-prefixed addresses and therefore forces her to not reuse a segwit/taproot address.

> Unfortunately, a silentpayments addresses *immediately* reveals the public key, inside the address itself. So it’s trading one form of public key visibility (on-chain, obvious to everyone, but only after reuse) for another (in the address, off-chain so only visible to those who see the address, but immediate on first use).

Ahh, that's very good to know, thank you.

-------------------------

rijndael | 2026-12-11 16:10:55 UTC | #198

Thanks! This is great context

-------------------------

Specter1 | 2026-12-11 16:24:48 UTC | #199

[quote="shehzanmaredia, post:195, topic:3338"]
What I’d propose instead is two new leaf types. The first is a standalone secp256k1 leaf. The second is a SHRINCS plus secp256k1 hybrid, which the proposal doesn’t have today. secp256k1 is the most tested signing code we have, and I think it needs to remain an option. A P2MR output could then have up to three separate leaves.

1. secp256k1 for everyday spends, using the signing code wallets already have

2. SHRINCS paired with secp256k1 as the fallback if quantum breaks every curve

3. Optionally, P-521 as a cheaper fallback if only secp256k1 breaks, for wallets that want it

[/quote]

I think the SHRINCS + secp256k1 hybrid is a good idea.

A secp256k1 leaf with a tripwire could be fine for advanced users who know the trade-offs, but I think in practice it becomes what everyone uses all the time. It's the cheapest, the code already exists, and P-521 being optional, a lot of wallets just won't bother. If developers allow it in the new output type, wallets and users will take that as a sign it's considered safe. And it gets worse over time. No attack shows up, so people trust it more and more and put more funds behind it. Then if an attack does come, we have almost no room to react, since the tripwire only fires if whoever broke it is honest enough to prove it. A thief won't.

If 256-bit curves go first, which seems the more likely order with an AI attack, most coins lose their everyday path at once and everyone ends up on SHRINCS at the same time. With Faycal capacity numbers, that's a lot of panic and not much time.

And until the leaf gets cut, any secp256k1 key that's already out there (reused addresses, shared xpubs, multisig coordinators) can be stolen whenever the attacker wants, and if you try to move through SHRINCS they can just RBF you through that leaf. With P-521 + secp256k1, that doesn't work, they'd need to break P-521 too.

The moment funds actually get stolen this way, Bitcoin stops being seen as untouchable. With quantum, we'd likely see it coming and have time to move from P-521 to SHRINCS. With an AI attack on elliptic curves, everything is uncertain: it could come without warning. That's exactly why the everyday leaf should be one where breaking secp256k1 alone isn't enough to steal anything.

If secp256k1 turns out to be fine, we can always add a standalone secp256k1 leaf later with another soft fork. Going the other way is much harder. Right now we're in a period of uncertainty, and the signals we have, like agencies recommending P-384 and P-521 and browsers dropping P-256, point toward bigger curves. So I'd rather start with P-521 + secp256k1 or P-521 as the default everyday leaf.

-------------------------

AntoineP | 2026-12-11 16:27:54 UTC | #200

I think there is a simple way to address worst case block validation time concerns. Average block validation times would need something else, maybe batch validation.

TL;DR: Tapscript's design enables a "mini-cache", which records each previously validated signature. This alones bounds the maximum number of signature verifications per input to 998. Longer form below.

This presumes a post-BIP54 world, as otherwise validation times in Tapscript are not the binding constraint.

Worst case block validation time is a multi-dimensional problem, but i think post-BIP54 the most concerning case is a block with a single large Tapscript input that exhausts the sigop budget using repeated `2DUP CHECKSIGVERIFY`'s and then pads with one `<max size element> DUP 2DUP` and repeated `3DUP RIPEMD160 DROP RIPEMD160 DROP RIPEMD160 DROP`'s. What makes this case particularly concerning is that it is not parallelizable and does not impose much preparation cost to an attacker. The input being spent may even be created in the same block. The attack transaction may even pay back to the same script, such as this validation time is inflicted on every block found by the attacking miner.

Naively updating Tapscript to use P-521 instead of secp256k1, i.e. by preserving the same ratio of sigop budget cost to signature size, would make this a lot worse. Assuming a conservative upper bound of 10x the validation time per byte for P-521 compared to secp256k1, this scales the worst case block in this form from roughly 3s to roughly 20s with P-521.

However, there is a simple mitigation for this, which is enabled by a fundamental design decision in Tapscript. It's a nice to have improvement today, and a critical (truly load-bearing) one for a P-521 upgrade.

In Tapscript, the "NULLFAIL" semantics are consensus. Signature must either be valid, or be the empty vector that does not require validation. Furthermore, signatures commit to the leaf hash, which means no (sig, pubkey) pair may be pushed in the script for which sig is a valid signature for pubkey. This means every signature verification needs at least one element from the witness stack, which is bounded.

Therefore, a trivial cache that remembers valid signatures during execution would make the above construction moot, and force the attacker to push each individual signature to validate on the witness stack. This would limit the non-parallelizable cost an attacker can inflict.

In my testing, this brings down the Tapscript worst case from roughly 20s to about 2s, still under the conservative upper bound that P-521 signatures are 10x more expensive per byte to validate than secp256k1 signatures.

Note that it's not an issue even if we make an ECDSA version available, which would enable public key recovery. With public key recovery, a signature could be pushed in the script, but the recovered public key would then have to come from the witness stack, which is bounded. The binding constraint for this really is that signatures commit to the leaf hash.

-------------------------

AntoineP | 2026-12-11 16:31:54 UTC | #201

Maybe not a silver bullet actually, since a `SIGHASH_ANYPREVOUTANYSCRIPT` soft fork would break the property this mitigation relies on. So would any introduction of signature verification that does not (at least indirectly) commits to the spent script, like many previously discussed soft forks (`TXHASH / TEMPLATEHASH / CTV` + `CSFS`, etc..)

-------------------------

sipa | 2026-12-11 16:36:24 UTC | #202

[quote="ZmnSCPxj, post:90, topic:3338"]
* Use a TLV for public keys and signatures.
[/quote]

So far we haven't really talked about how to implement the ability to select between different cryptosystems (and hybrids thereof) inside public keys. My thinking was having a prefix byte, but yours is appealing for a composability and extensibility perspective. I'm not sure it's worth the extra encoding complexity.

[quote="ZmnSCPxj, post:90, topic:3338"]
So I also propose adding a ***variable weighting*** scheme.
[/quote]

You have almost exactly reinvented the idea in https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702. It must be a good idea :stuck_out_tongue: 

It's a simplification over doing ever-more segwit-style changes with new witnesses, in that it doesn't introduce new wtxid2, wtxid3, ... that implementations need to track. But it's still a very significant deployment burden because it requires P2P extensions, and widespread adoption of nodes able to relay the new witness data before it can be activated.

I'm in favor of it, but as a longer-term thing. Actual prospects of needing to *use* (and not just prepare for with emergency branches) PQC would probably compress my desired timeline there.

-------------------------


bitgould | 2026-12-11 16:40:42 UTC | #203

This design strains the one privacy property bitcoin gets in section 10 of the whitepaper: "a new key pair should be used for each transaction to keep them from being linked to a common owner." Bitcoin's privacy is limited as-is. While I am optimistic, efforts to bolster its privacy have not yet produced a simple, reliable way to keep privacy akin to physical cash, certainly not with any guarantees, while using the base layer. To reduce this further would be a potentially one-way mistake. Using static SHRINCS keys breaks this property for every ECC spend through the shared leaf hash. Stateful counters also break transaction input indistinguishability because [each signature shows](https://github.com/SHRINCS/shrincs-bip/blob/4a01ad55578d83931ffa4b29f6a8931691725a12/SHRINCS.md#L3235-L3237) how many times its key has signed, so inputs may be clustered by signing history. So stateful fingerprints kill our best chance at raising the floor of bitcoin privacy, sealing it off for some future output type or further fork.

---

[quote="shinobi, post:120, topic:3338"]
it absolutely is possible to have a PQ hybrid design that does not require access to spending keys to generate receive addresses, it just comes with the trade-off of total privacy lose \[sic\] **if ever used**.

Simply have a P2MR tree with leaf A: (unique ECC key per address) and leaf b: (the same SHRINCS key across all addresses).

[/quote]

(emphasis mine)

[quote="moonsettler, post:184, topic:3338"]
If the stateless pubkey is reused, and only the EC key is derived, read-only address derivation from xpub is still possible. It's not great, but in case the PQ escape hatch has to be used, the supposed "privacy" issues could easily be the least of the user's problems.

[/quote]

To be explicit for the thread because it hasn't been laid out here, spending leaf A reveals leaf B's hash and if leaf B is the same leaf (the same SHRINCS key) for every related P2MR, then every ECC spend reveals the same hash and links them, whether or not the backup is ever used. [Conduition proposes to put a nonce derived from the xpub in leaf B to solve this](https://groups.google.com/g/bitcoindev/c/5tLKm8RsrZ0). Doing that means a different hash per address so they don't link, but spends through leaf B still reveal the SHRINCS key and link everything spending from the same key. Because of how limited bitcoin's original privacy properties are, and the fact that removing them may leave us no resort except for another fork if we wish to preserve on-chain privacy (rather than the promising research of multiparty payjoin &c.), I characterize retaining this minimal privacy property of the bitcoin described in the whitepaper as inviolable.

---

Regarding some thoughts about payjoin, senders sign twice and could adopt a stateful/stateless combo to preserve privacy: first they sign a fallback "Original" with the hope that it's not mined, but that it's replaced before it's mined. The fallback could carry a stateless signature that gets replaced with a stateful signature after getting the receiver's input, otherwise the difference in counters between the sender's and receiver's input sigs could fingerprint one cluster of inputs to the sender and the other to the receiver. For the time being, stateless signatures are so big that they don't even fit in [BIP 77's \~7kB payload limits](https://github.com/bitcoin/bips/blob/c1adae92e056679a24d0849d46a9909e5f3cbf93/bip-0077.md#L308-L314), so the protocol would surely need to update to accommodate them. Finally, stateful signatures present a new type of probing problem, where a sender could probe a receiver for stateful signatures where each round would use up one of the receiver's indices. Much to think about if we want to retain any chance of cash-like privacy on bitcoin's base layer going forward.

---

If we had STARK-style proofs for hash-based signatures, then stateless-only would probably be fine because the size penalty would be substantially reduced for multi-input transactions. Or, stateful + STARKs would see the counter fingerprint go away.

-------------------------

jkczyz | 2026-12-11 17:31:22 UTC | #204

It seems the proposal already effectively supports both a SHRINCS-only option and a secp256k1-only without a tripwire, albeit at a higher cost. As [pointed out](https://x.com/lukechilds/status/2131257777276485761) by @lukechilds:

> Duplicate your leaves using hybrid keys where the SHRINCS half is a key with a publicly known privkey. Anyone can produce that half, so the leaf is effectively ECC only. You can always sign it statefully at counter 0, since reuse doesn't matter for a leaked key, so it only costs \~550 bytes.

You can do the same with P-521 to make it secp256k1-only. How much more it costs to spend depends on the scenario, but that's the price for eliminating the key path spend.

Am I mistaken?

-------------------------

shehzanmaredia | 2026-12-11 17:52:21 UTC | #205

Thanks for the thoughtful reply, and glad we agree on the SHRINCS + secp256k1 hybrid. I do firmly disagree on the rest though.

This skips over the practical side, which is making sure the engineering and implementation can be done safely. Weak engineering and implementation have been behind a lot of hacks, most recently the reported Ledger Taproot issue. A standalone secp256k1 leaf is what lets wallets migrate without shipping brand new signing code first. You say it becomes what everyone uses, and that's a good thing, because it means people actually move into outputs that have a fallback committed.

It's also opt-in. No wallet has to support it, and anyone worried about a classical break can commit a P-521 fallback or use P-521 from day one. Users and companies should be able to make their own security decisions, and we shouldn't force that choice on them.

On the Tripwire only firing if whoever broke it is honest, I've mentioned before that if nobody trips it we fall back to a soft fork. That's a risk people opt into when they choose this output type with this leaf, and it's a valid risk to take. Let's give people the option, because it will make migration easier, and given the evidence we have today about the security of secp256k1, it's safe.

On exposed keys, those coins have the exact same exposure today in Taproot and P2WPKH, with no fallback at all. Leaving secp256k1 out of P2MR won't protect them, it'll only keep more coins where they are.

I also haven't seen any firm evidence that secp256k1 is broken or insecure. I've talked to people at a number of companies, including major banks, major crypto companies, exchanges, and the AI labs, and none of them have seen any evidence that the curve is broken today. There's a lot of fearful news right now, but we shouldn't make Bitcoin decisions based on fear that isn't grounded in evidence.

Agencies and browsers recommending bigger curves is a different thing from evidence of a break, and those industries have very different constraints. They can rotate keys centrally and quickly. Moving bitcoin is irreversible and happens one holder at a time, so we need to be a lot more careful about what we force people to sign with. Unless there's evidence that secp256k1 is broken or seriously unsafe, the industry isn't going to be comfortable leaving it out for now.

And it needs to be in this fork. Adding it later doesn't solve the main issue I raised in my proposal, which is making migration safe from a practical perspective.

-------------------------

Connoravila1 | 2026-12-11 18:20:02 UTC | #206

Hi all. Something I haven't seen raised in this thread or on the SHRINCS PR is exfiltration, where a backdoored signing device leaks its seed through signatures that verify fine. We've been working on this for secp256k1 (the anti-exfil draft BIPs on the Optech list in November), and reading SHRINCS with that in mind the channel looks a lot wider than with Schnorr.

Every SHRINCS signature carries a 16 byte randomizer R. It comes from PRF_msg keyed by sk_prf, and the verifier only hashes it, so nobody but the signer can tell how it was made. A malicious device can put any 16 bytes it likes there, for example the seed encrypted to the attacker's key, and it looks like any other R. A 12 word seed fits in one signature. Dark Skippy needed two Schnorr signatures and a kangaroo search to do the same thing. I checked this against the reference implementation at 4a01ad5, and a signer that puts an encrypted seed in R produces signatures shrincs_verify accepts on both paths.

This matters most on the stateless path. As achow101 pointed out above, wallets that restore from a mnemonic, hardware wallets included, would likely be limited to stateless signatures. The SHRINCS draft also suggests hypertree pruning for those devices, which works by grinding R until it lands on an unpruned leaf, so a device choosing R would be normal behaviour and a host can't tell an honest grind from a hidden payload.

The simplest fix I can see is a coin flip on R. The device commits to a random value, the host sends its own, R is a hash of both plus the public key and message, and the device reveals its value with the signature so the host can recompute R. Neither side can steer R, and verifiers don't change since they only hash it. Once R is fixed, the rest of the signature looks fixed by the key and message, apart from the WOTS+C counter, which a host can check is the lowest, and the leaf and path on the stateful side. I prototyped it on the reference code, and the host catches a device that puts a payload in R, reveals a different value, uses a higher counter or skips a leaf, all of which shrincs_verify accepts. The costs are an extra round trip, no hypertree pruning for devices that use it, and R no longer coming from PRF_msg as in FIPS 205. Whether a jointly random R keeps both paths secure, I can't answer myself.

For the P-521 options the existing fix carries over. The host commits to randomness, the device commits to its nonce, and the host checks the final nonce point, which works the same way in any prime order group.

Mainly asking whether people see this as in scope for the upgrade, since it would be a lot harder to add later.

-------------------------

conduition | 2026-12-11 20:22:15 UTC | #207

[quote="sipa, post:202, topic:3338"]
So far we haven’t really talked about how to implement the ability to select between different cryptosystems (and hybrids thereof) inside public keys. My thinking was having a prefix byte, but yours is appealing for a composability and extensibility perspective. I’m not sure it’s worth the extra encoding complexity.
[/quote]

We have a BIP drafted for exactly this (the prefix byte design): 

https://github.com/pqc-workgroup/CHECKSIGMUX/blob/81bcdb2182341e15ad38089888eac635d4da228413d8a03e904558b90e5d54b6/leaf-version-0xc2.mediawiki

-------------------------

pinheadmz | 2026-12-11 22:08:29 UTC | #208

I wonder how much support there is in this thread for adding a bigger curve but punting on post quantum.

The output type would be

* pay to Merkle root
* With a P521 opcode

No tripwire, no SHRINCS. Users can combine 256 and 521 using multisig if they want to. And we leave PQ for a future soft fork that adds a new leaf version to this output type.

I agree with @achow101 that quantum is not an immediate threat. I think SHRINCS is still a work in progress and [could get a lot better.](https://shrincspl.us/)

If anything is urgent, it's a classical attack on 256 and I think we should prioritize 521 and then spend the rest of the year bickering about PQ.

-------------------------

kassandra | 2026-12-12 02:38:54 UTC | #209

is there any public work or thread in this forum around SHRINCS key derivations from BIP39 seed phrase ? For ECDSA the BIP 32,39,43,44 standards became industry-wide (whole cryptocurrency space uses them). It would be great to understand if it's possible/desired to get similar outcome with hash based signature schemes (SHRINCS, SPHINCS+, et al) generally ? Or scoped exclusively to SHRINCS ? Clearly some standard for derivation of SHRINCS signing keys from seed phrase is needed at the very least. Just wondering if any sketch or proposal exists. Thanks.

-------------------------

moonsettler | 2026-12-12 10:13:07 UTC | #210

[quote="bitgould, post:203, topic:3338"]
To be explicit for the thread because it hasn’t been laid out here, spending leaf A reveals leaf B’s hash and if leaf B is the same leaf (the same SHRINCS key) for every related P2MR, then every ECC spend reveals the same hash and links them, whether or not the backup is ever used.
[/quote]

That's an other reason I advocated for hybrid sigs, altho a simple derived tag or inert pubkey would mask the "same leaf hash" issue as well and cheaper.

-------------------------

moonsettler | 2026-12-12 10:31:32 UTC | #211

[quote="kassandra, post:209, topic:3338"]
is there any public work or thread in this forum around SHRINCS key derivations from BIP39 seed phrase ?
[/quote]

Hash based sigs generally work bottom-up from preimages. Private keys make perfectly fine preimages. You could even use standard BIP-32 sub-derivation to get them, unless that turns out to be computationally too expensive. However, it has to be hardened derivation. Algebraic relationship between preimages would be real bad and hashing them again seems like a waste of compute. You can also seed a faster DRNG with a derived private key I would expect this solution to be used in prod.

-------------------------

oryhp | 2026-12-12 18:14:00 UTC | #212

Hi everyone. Thanks for writing up this proposal, I like where this is going. It seems a bit complex, but right now I believe the complexity is (mostly) warranted in this case. That said, I do wonder if we could simplify a few things (or why not) related to the scheme combinations. Before I go into this I want to make it clear that **the idea below is not a proposal**, I merely want to discuss the pros and cons of this construction.

Idea: Instead of going more towards a "pick your own combination" I'll try to entertain the opposite direction. Construct an additive "ladder" (((Curve128) + Curve256) + HashSigs). In our case that's (((secp256k1) + P-521) + SHRINCS). This is a linear design, we increase the security and pay a bit more fees because we get a bigger hybrid. At no point is there a combination that has *less* security than the previous one. It's a strict increase-only design.

![image|663x500](upload://pyGraOI90MjK4klz7G70h3CyIMx.png)

I am certain not everyone is going to be a fan of this because users aren't free to pick a combination they want and/or because it may cost a bit more fees. These are certainly valid points because they are a tradeoff. The security onion (ladder rung?) we add is quite bigger than the previous one in both the ECC and and PQC merkle paths, but this is true also for the current proposal because any combination in the ECC subtree has P-521 and any combination in the PQC subtree has SHRINCS. As a result, we are going to increase the fees *significantly* either way.

My main questions are: Are the smaller combinations an option to make it possible to have a HWW that supports a smaller combination e.g. SHRINCS only? What are some downsides of turning it into an append-only security model? Thanks.

Edit: Unrelated, but I wonder if the secp256k1 and P-521 keys in the ECC branch should be different from the PQC keys to cover for a scenario where ECC gets completely broken by an attacker, but we don't know how to trigger the tripwire. This means both PQC and ECC paths are open and signing with a PQC triple hybrid would reveal the keys that can sign the ECC path also, opening an attack via RBF by using the ECC side.

Edit2: Regarding the hardware wallet not supporting the curves, you could simulate a smaller subset like SHRINCS-only signature by signing both curves with the point `1*G` on your PC and sign the SHRINCS key with your hardware wallet. This makes it a max-hybrid-security by default (within the scope ECC/PQC) with a way to opt-out holding the keys to curves by signing with `1*G`. I believe this can then emulate all the options including the secp256k1-only by doing this signing on the ECC leaf's P-521 and that's already possible with the proposed design anyway. On a second thought, using `1*G` actually introduces the problem described in the first Edit, above, where the attackers can RBF the ECC path's leaf once revealed in the mempool.

-------------------------

Phlebas | 2026-12-12 13:08:19 UTC | #213


[quote="sipa, post:193, topic:3338, full:true"]
SHRINCS is provably secure as long as SHA256 is secure, so a SHRINCS break implies a SHA256 break. If that is the case, I honestly think Bitcoin has far bigger problems. Thankfully, there is no indication for problems there.

[/quote]

SHRINCS needs specific properties of its SHA‑256-based constructions that the security of Bitcoin’s existing uses, including mining, does not establish.

What I mean is that a weakness specific to one of those constructions could break SHRINCS while mining and other existing uses of SHA‑256 in Bitcoin remain secure.

-------------------------

Crypt-iQ | 2026-12-12 16:00:01 UTC | #214

I think if wallets upgrade to P2MR, use some specific + known template for the leaves, and use the same private key for both SHRINCS, P-521, and secp256k1, the PQC path is vulnerable if they reuse the address (or leak the secp256k1 public key some other way). The only reason I can think of for using the same private key for SHRINCS, P-521, and secp256k1 is if they want to provide the user with only one mnemonic instead of one each for SHRINCS, P-521, and secp256k1. If the wallet is open-source or uses some fixed construction for the script leaves, then it should be trivial for an attacker to spend from the PQC path. I think this means 2 (or 3) mnemonics should be used -- one for each of secp256k1, P-521, SHRINCS...?

Am I missing something obvious?

-------------------------

sipa | 2026-12-12 16:07:58 UTC | #215

[quote="Crypt-iQ, post:214, topic:3338"]
use the same private key for both SHRINCS, P-521, and secp256k1,
[/quote]

You cannot ever reuse private keys across different schemes. Even absent reuse, using a 256-bit private key for a 521-bit curve would likely introduce a vulnerability.

What is possible however is using the same seed for all schemes, as long as there is a hash step in between the seed and the actual key used.

-------------------------

conduition | 2026-12-12 18:57:55 UTC | #216

I wrote about it a little back in march: https://groups.google.com/g/bitcoindev/c/5tLKm8RsrZ0/m/WE-R3z85AAAJ

At the moment though, this is uncharted territory though. Most debate seems anchored to consensus.

-------------------------

sjors | 2026-12-12 19:38:55 UTC | #217

[quote="pinheadmz, post:208, topic:3338"]
I wonder how much support there is in this thread for adding a bigger curve but punting on post quantum.
[/quote]

Not in this thread, because my browser can barely handle it :-)

But I'm starting to lean in that direction:

https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/20

It hinges on what the alleged problem with secp256k1 is, because that tells us something about how long the bigger curve would last - barring another surprise. If the bigger curve expires a year later, it wasn't worth the engineering effort and we should go straight to SHRINCS - despite the worse UX. Hopefully that part of the uncertainty can be resolved, so engineering effort can be concentrated in one place.

-------------------------

mda | 2026-12-13 04:54:36 UTC | #218

I have been out of the loop for a while and learned about trees and leaves in this topic (still using P2SH addresses and happy with them). I would say you have done a great job and this construction looks sturdy and well thought out. However two concerns bother me:

1. To protect funds everyone will have to move them from let's say P2SH to P2MR. That will consume a lot of blockspace. And someone have mentioned above there is no guarantee that when the need arrives escape SHRINCS transaction will be bug-free.

2. Transaction size of PQC becomes much larger.

Therefore I leave this scheme for you to consider. Bitcoin will introduce 2-step non-mandatory transactions. The first one contains destination address and SHA256 hash of the public key plus a nonce. After this transaction is included in a block the sender scans that block to be sure the SHA256 hash does not appear in another transaction. The second transaction signed with ECC contains the public key plus the nonce hashed previously and the reference to the first transaction. The funds are sent to the address mentioned in the first part.

-------------------------

orangesurf | 2026-12-14 13:21:43 UTC | #219

It seems that it's a challenge to satisfy those who wish to migrate (to get the benefit of a more secure spending path) while planning to continue to make use of EC only schemes for so long as they are secure. While it could be possible for those users to migrate a second time, this will use a lot of blockspace, which I think was partly the motivation for the tripwire proposal (avoiding a second wave of migration at a later date by blanket disabling the weak path). Given there will be no agreement of ES only schemes being insecure, it makes sense to leave this to developer preference IMO.

By adding an optional expiry height for the EC leaf, users have the option of auto-migration, where untouched coins migrate to having only the highest security model if not spent by a user configurable block height.

Anyone who expects to transact before their chosen height then has a free option to instead leave their coins and have them auto-migrate, without another onchain transaction, which could be useful if onchain fees rise dramatically.

This could be done with a leaf-version flag and a header

![image|479x500](upload://9YeH5DrxnzhSYDgcpGGFnVqbU9h.jpeg)

-------------------------

Chris_Stewart_5 | 2026-12-14 17:52:42 UTC | #220

I don't believe this proposal achieves its goals in practice. Custodians commonly reuse keys for their cold storage - whether we like it or not.

If I understand the proposal correctly, and if custodians continue to reuse keys, the P-521 key is likely to be static one of the P2MR branches. This key will be publicized over and over again on chain. Since the SHRINCs key is intended to be a backup, that will also be static, giving us a determinstic address (custodians also like static addresses, for better or worse).

If a CRQC does come along, or there is a classical attack on P-521, the SHRINCS branch is useless since the P521 key will be onchain already.

EDIT: Nevermind, it appears that there is a leaf version that supports only SHRINCS, which is what you should use if you are concerned about CRQC/attacks and plan on reusing keys indefinitely?

-------------------------

Connoravila1 | 2026-12-14 17:56:56 UTC | #221

It's a good thought, though an expiry height has the same problem as other height-dependent validity. An EC spend mined a few blocks before the expiry becomes permanently invalid if a reorg pushes it past the height, along with everything built on it. It probably needs a margin, the way coinbase outputs wait 100 blocks, or a relay rule that refuses EC spends close to the expiry.

The other difficulty is that the user has to guess the date in advance. Too early and they lose the cheap path for nothing; too late and the expiry doesn't protect them.

For what it's worth, in P2QOP I tried avoiding the second migration without a date. The EC leaf also requires a secret from the seed, so a coin at rest can't be spent with a leaked public key alone, and wallets just stop using the EC path if it breaks.

-------------------------

shinobi | 2026-12-15 01:09:09 UTC | #222

This seems incredibly risky, especially behind a hashed address/script tree. The expiry date becomes a required piece of state not deterministically generated from a root secret, meaning if you lose them you won't even be able to regenerate your addresses/script tree. 

*Maybe* if the expiry value was a single static value across the scope of the whole wallet that would be less risky, but even then...that just seems like a dangerous thing. People expect having to manage stateful data for a multisig or custom miniscript setup, but that is not an expectation with single sig wallets.

-------------------------

Jane | 2026-12-15 04:46:10 UTC | #223

https://projectbullrun.org/statements/20261214-cuberoot.html

It's better we put the focus on developing a **scalable** PQ solution in parallel that is adequately tested, so when the time comes it's ready to be deployed. Seems like the author also hints at the recent scare as a sabotage tactic, which is what I speculated.

SHRINCs might be a good start but due to the signature sizes as is, it seems to be a non-starter.

-------------------------

Phlebas | 2026-12-15 13:35:40 UTC | #224

# Plain-English summary

Bitcoin could add an address format that lets wallets combine compact everyday spending with a backup designed to keep coins spendable if quantum computers or AI-assisted breakthroughs in mathematics weaken elliptic-curve signatures. A wallet could also use SHRINCS, the hash-based option, as its only way to spend from day one. Reports of weaknesses in existing cryptography helped prompt the proposal. Their impact on Bitcoin’s current signature scheme remains publicly unverified. ([1](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), [3](https://www.anthropic.com/news/joint-statement-cryptography))

## How the new address works

A coin sent to the new format, based on P2MR, can have several spending rules. ([1](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338))

### Everyday spending

P-521 is a larger, standardized elliptic curve with compact signatures and familiar wallet features. A wallet can also require secp256k1 alongside it. The aim is to make the new format practical enough for most users to switch.

### Post quantum spending

SHRINCS is based on SHA-256 hashes and is designed for post-quantum security. Users who prioritise post-quantum security can make SHRINCS their only spending path. It can also serve as a backup for everyday spending. A wallet can use it alone, pair it with P-521, or pair it with P-521 and secp256k1. When schemes are combined, every signature must be valid. The main drawbacks are larger signatures and fewer features for wallets and layer 2 protocols.

## What the Tripwire would do

If a confirmed Bitcoin transaction proves that someone recovered the secret for a specially chosen P-521 key, the Tripwire automatically turns off the everyday spending option. A thief could keep a break secret, so the Tripwire might never fire. A separate rule change could turn off those paths sooner. The rule mainly gives wallets and users advance notice that a working SHRINCS backup is required to keep access after the cutoff. With that backup in place, the authors say the cutoff can happen without confiscating those coins. What to do about vulnerable coins in older formats is a separate debate. ([1](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), [2](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485), [4](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/186))

## Objections and responses

**Is there enough evidence to act?** Critics want independently checkable evidence before changing the rules. Supporters argue that designing and testing a migration now buys time if the threat proves real. ([1](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), [3](https://www.anthropic.com/news/joint-statement-cryptography))

**Why move everyday spending to P-521?** Critics want to keep using tested secp256k1 code on its own or paired directly with SHRINCS. The authors chose P-521 for its extra security margin if AI-assisted breakthroughs weaken smaller curves, and for its existing implementations. They kept secp256k1 in combinations with P-521 to encourage people who trust secp256k1 to migrate. ([1](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), [4](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/186))

**Why make the cutoff mandatory?** Critics favour an opt-in Tripwire or relying on wallet defaults, arguing that a compulsory cutoff could deter adoption. Wuille worries some wallets would skip the backup, leaving large sums exposed. A cutoff could strand coins whose backup is missing or unusable. ([2](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485), [4](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/186))

**Why start with more than SHRINCS?** A SHRINCS-only upgrade could be easier to agree on. Wuille argues that big signatures and fewer wallet features would keep everyday users on secp256k1. Signatures can reach 5.8 KB, taking up more block space and raising fees. The roughly 550-byte option needs a reliable counter that survives wallet restores. ([1](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), [6](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/82))

> *“My goal (see [here](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/29)) in the short term is working towards getting people off secp256k1. Giving a SHRINCS option doesn’t achieve that at all in my opinion, because SHRINCS is not practical for actual usage (due to size and lack of features).”*

P-521 could buy time to develop more compact post-quantum schemes with the wallet features people use today. Better alternatives could then be ready if P-521 has to be retired.

**Has SHRINCS had enough review?** Critics want independent review of how SHRINCS uses SHA-256. Mining’s track record covers a different use of the hash. The designers point to well-studied parts and a draft proof. A hybrid can still protect a coin if one of its signature schemes has a weakness. ([5](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/116))

## SOURCES

1. [Design proposal](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)
2. [Tripwire discussion](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485)
3. [Joint announcement](https://www.anthropic.com/news/joint-statement-cryptography)
4. [Trigger and backup rules](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/186)
5. [SHRINCS review](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/116)
6. [SHRINCS-only option](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/82)

-------------------------

sipa | 2026-12-15 19:19:51 UTC | #225

[quote="ismaelsadeeq, post:40, topic:3338"]
Rather than adding another elliptic curve and baking a classical-only path + tripwire into the new output type, why not kill two birds with one stone and wholeheartedly migrate to PQ?
[/quote]

In my view, there is no practical possibility of a "migration to PQ". SHRINCS is a fine backup option to have around, but both the size (even the stateful form, which I wouldn't recommend outside of very specialized cases) and the lack of homomorphic key derivation or efficient multisignatures make it not something most of the Bitcoin ecosystem today built on top of ECC can adopt.

Really this proposal should be seen as a "migration to secp521r1, with SHRINCS backups". The former is just because it's the practically usable thing with the most confidence in the short to medium term.

---

[quote="achow101, post:113, topic:3338"]
This seems like it could be a centralizing pressure around libraries and organizations that have the expertise to roll their own crypto. Of course, this concern already exists with Schnorr on secp256k1.
[/quote]

It's fair that availability of good cryptography implementations is a concern, but I don't think that's really a centralizing force. Anyone who writes wallet software needs access to and competency to use good cryptographic implementations, whether it's a library or hand-rolled. This is a concern for any cryptography change, and secp521r1 is probably among the possible choices that involves the least changes to adoption here, with a Schnorr variant or not; it'll inevitably need things like a variant of BIP32 too.

[quote="achow101, post:113, topic:3338"]
I don’t think there is any solution where we would be able to detect a restoration in order to switch to statelessness, instead we would be restricted to only stateless signatures. I do not see how any other software wallet would be able to resolve this problem, nor hardware wallets with the current (expected) paradigm of being able to backup with and restore from a mnemonic. Anyone using these for self custody would be forced to use stateless signatures.
[/quote]

I'm pretty confident that this is true for the vast majority of wallets; I really would not recommend anyone to use stateful outside of specialized settings where state already exists (Lightning, etc.).

[quote="achow101, post:113, topic:3338"]
So with SHRINCS, you have to pay a 10x penalty just for self custodying. I think penalizing users for self custody is a horrible direction for Bitcoin to be moving in.
[/quote]

I see your point, but I want to stress that SHRINCS isn't intended for common usage. It's a backup path to alleviate the risk of a hypothetical secp521r1 break. It's certainly not a comfortable position that its signatures are so large, but there isn't anything but hash-based signatures which I would place long-term confidence in.

As far as HSMs go, it's fair that in practice they'll need custom development for SHRINCS (but probably also for secp521r1 HD wallet derivation, and for pretty much any cryptography change). They're also generally used for protecting very large amounts of funds, for which fee costs are probably not relevant.

FWIW, I'm not opposed to dropping the stateful path from SHRINCS. In the form of a backup/emergency path, it's not particularly relevant, but also doesn't particularly hurt. I think it's defensible too, from a perspective that schemes do tend to live longer than intended, and perfectly reasonably use cases that already manage state exist.

-------------------------

Danblitz | 2026-12-15 19:23:08 UTC | #226

To understand, the tripwire must be benevolent tripped, by some researcher or something like that, and attacker could be hacking btc but not touch the special key, right?

The secp521r1 would help with quantum too since you will need double the qubits, and with each logical qbit it gets exponentially more error prone. Is a net positive.

The proposal seems quite good, why so many naysayers, and so attached to secp256k1, doesn't matter if there are features/ wallets that work with it, don't be attached to code, now with AI you can build new features and wallets with ease.

-------------------------

theStack | 2026-12-17 12:51:18 UTC | #227

I agree with the general direction of the proposal and the new signature schemes. I do wonder, though, if the game theory behind effectively mandating a SHRINCS path (which I'd consider a form of "soft coercion") really works out here, or whether it might even backfire. I could imagine that a significant share of users, wallet teams and protocol developers who are willing to move away from secp256k1 to P-521 in the near future might not be interested in dealing with SHRINCS at this point, or simply lack the resources to do so. Given the added complexity (different key and spending-path structures, additional key management and backup/recovery requirements, hardware wallet support, etc.), they might simply choose to "do nothing" and stick with secp256k1 instead. That could end up slowing down the intended transition away from the smaller curve. Ensuring that every migrated output has a post-quantum fallback is appealing, but it only helps for coins that actually migrate. Personally, while the Tripwire is a neat idea, I'd be completely fine with dropping it (or making it opt-in/opt-out, though that could arguably be seen as the "worst of both worlds" and AFAICT introduce potential wallet fingerprinting issues).

-------------------------

AdamISZ | 2026-12-17 14:46:31 UTC | #228

How much thought has been given to the following question:

Does a hybrid signature scheme inherit the **functional** security of the stronger of the two schemes, in a Bitcoin context?

So we can think about unforgeability and we can prove that something like the "stronger of the two" is there, fine. But what about other ways that things can go wrong? What if there's a bug in the implementation of one of the 2 schemes, such that in some unexpected way, you could find yourself **unable to generate a valid signature even as the actual key owner**?

I'm not talking about theory: correctness in unconditional in these schemes. I'm only talking about implementation bugs. In a scheme with a secp256k1 path independent of the others, you don't have this problem (OK very unlikely! but still) *if* you assume that the enormous amount of real-world usage and development cycle matters, which I think most would have to admit, it certainly does, a lot.

Just gut reaction: I don't want to **entirely** trust my bitcoin to new code.

In this new output type, I cannot achieve that idealized case: there is a new P2MR output type. That is new code. But can I at least limit it to that?

 You can say in a hybrid, there's no extra risk, but my example above, however unlikely, illustrates my thinking.

(And for those who always say 'just go back to old output types', to re-emphasize, you're missing the point; people want to hedge as hedgily as they can! They want to hedgemaxx).

-------------------------

Specter1 | 2026-12-17 15:08:15 UTC | #229

[quote="AdamISZ, post:228, topic:3338"]
Just gut reaction: I don’t want to **entirely** trust my bitcoin to new code.

[/quote]

Wouldn't independently verifying address derivation and spending capability using two different implementations before committing significant funds mitigate most of that risk? A bug affecting multiple independently developed implementations in the same way seems fairly unlikely to me, especially after extensive testing and public review.

And if the bug is specifically in the signing implementation, wouldn't a software update or switching to another implementation generally be sufficient?

Is there a particular failure scenario you have in mind where neither would help?

-------------------------

AdamISZ | 2026-12-17 18:46:28 UTC | #230

Yes. I think your counterpoint is valid (even 'testmempoolaccept' for that matter!) and there are probably other counterpoints: like, well, the risk of funds getting stuck is of a fundamentally different (and much less serious) character than the risk of funds getting stolen.

So I'm not sure I can defend my wish to be hedged against newness in this specific sense. Perhaps others can come up with a better example.

-------------------------

Specter1 | 2026-12-17 20:10:42 UTC | #231

I think we're underestimating how much demand there will be for post-quantum protection given recent events. This isn't some niche feature that only a handful of users will care about. Even many of those who disagree on what should or shouldn’t be included in P2MR are still looking forward to the migration itself. And there are still months for word to reach those who don’t follow the news closely.

I'd expect large holders and people who have been following these developments closely to be among the first to demand it. Even if they're a minority of users (which I doubt), they probably hold a significant share of the supply.

It wouldn't take long for people to figure out which wallets support P-521 without a SHRINCS fallback, especially with open source wallets. I wouldn't be surprised to see some of them lose a fair amount of market share to competitors offering both.

Also, given the urgency and the AI tools available today, I’d expect many wallet developers to be working on this in parallel, so they can be ready by the time the upgrade activates.

That’s actually one of the reasons I like the tripwire. It makes the consequences of not implementing SHRINCS much more tangible for both wallet developers and their users. It gives developers an incentive to go the extra mile instead of just adding P-521 and calling it a day.

I understand that smaller teams might struggle to support both, but couldn't competitive pressure driven by user demand, particularly from large holders, end up having the opposite effect?

-------------------------

Danblitz | 2026-12-17 19:26:48 UTC | #232

[quote="theStack, post:227, topic:3338"]
I could imagine that a significant share of users, wallet teams and protocol developers who are willing to move away from secp256k1 to P-521 in the near future might not be interested in dealing with SHRINCS at this point, or simply lack the resources to do so

[/quote]

With AI this kind of stuff is easy to do, at least this AI can do if it can break encryption

-------------------------

ChiliChilton | 2026-12-17 21:43:09 UTC | #233

A few game-theory and wallet-operations observations from reviewing the P2MR + SHRINCS + P-521 + Tripwire design alongside BIP 363 (`SHRINCS/shrincs-bip` & `bitcoin/bips#2407`):

* **Fee-panic + stateful reuse collision:** Initial migration out of legacy UTXOs uses today's small signatures (still months of full blocks), but every subsequent spend under P2MR + SHRINCS faces a \~10× size gap between compact stateful spends and \~1,508 vB stateless spends (\~663 inputs per 4 MWU block). During a fee-market panic, users aggressively RBF-bump transactions—which burns shallow (\~4-leaf) stateful trees quickly and creates the exact operational stress where accidental counter reuse happens (one reuse drops forgery work from `2^128` to a median `~2^39.1` hashes). Meanwhile, seed-restored cold storage is pushed straight onto 5,777 B stateless spends (\~30,200 vB for a 20-input sweep).

* **Adversarial witness bloat in multisig & Lightning:** Because a SHRINCS key accepts both stateful and stateless signatures, the last co-signer in a 2-of-2 multisig or vault can unilaterally sign statelessly (+1,307 vB) and force a CPFP rescue. For Lightning, treating force-closes as "rare edge cases" suitable for stateless signing overlooks that force-closes are adversarial: two stateless signatures on a 2-of-2 HTLC-timeout/success spend jump from \~663–703 WU (BOLT 3) to \~12,150 WU (\~17×), materially raising HTLC trimming thresholds (\~31k sats at 10 sat/vB; \~152k sats at 50 sat/vB, derived from spec sizes).

* **Tripwire incentives vs. opt-in disabling:** Beyond the confiscation/chain-split debate around freezing ECC spends (also discussed in #3485), there is an incentive question around the Tripwire itself: without a bounty, who pays to trip it on a P-521 break, and what stops a quantum-capable miner from suppressing Tripwire transactions while harvesting `0xc4` coins?

Two practical additions worth considering before the Jan 2027 draft target: (1) a normative stateless-only SHRINCS key mode (resolving the current `sf_root = zeros(16)` vs. `shrincs_keygen` import contradiction in BIP 363), and (2) documenting the 128-bit hardware-wallet exfiltration channel (`pk_seed` / `R`) in BIP 363's Security Considerations.

P.s. I am not an expert - pointed some bots at this and this is feedback i got - thanks all for your hard work and expertise, the Bitcoin community is grateful. Onward and Upward.

-------------------------

ChiliChilton | 2026-12-17 21:50:15 UTC | #234

Following up on the P2MR + SHRINCS + P-521 + Tripwire design (#3338) and BIP 363 (#2407), here are three concrete design proposals targeting the main non-cryptographic failure modes:

1. **Split-Mode SHRINCS & CPFP Cold-State Isolation (BIP 363 + Wallets):**

   * Add a normative 33-byte Stateless-Only SHRINCS key type (dropping `sf_root` and resolving the current `zeros(16)` vs. `shrincs_keygen` contradiction) as the default for hot wallets, multi-device setups, and post-seed-restore flows.
   * For cold storage, separate Stateful (Leaf A) and Stateless (Leaf B, optional CSV) into distinct P2MR leaves, and decouple fee-bumping from cold state by signing cold spends once (anchor output) and bumping solely via CPFP from a hot stateless fee wallet.
   * Document the 128-bit `pk_seed` / `R` hardware-wallet exfiltration channel in BIP 363 Security Considerations and specify host-contributed randomness for `R`.

2. **Witness-Capped Cooperative Leaves & PQC Relay Policy (P2MR + Core + BOLT 3):**

   * In 2-of-2 multisigs and vaults, enforce `OP_SIZE <= max_stateful_bytes` on the cooperative P2MR leaf so the last co-signer cannot unilaterally inject a 5,777 B stateless signature (+1,307 vB, \~4.2x feerate drop), keeping stateless recovery in a separate timelocked leaf.
   * Explore allowing strictly-smaller-weight same-txid witness replacement in Bitcoin Core relay policy (equal/higher fee -> higher feerate) plus a PQC-aware TRUC v3 child weight cap (>1,000 vB).
   * Keep short-lived Lightning HTLCs off stateless SHRINCS while ECC holds (avoiding the \~17x HTLC weight/trimming jump) and reserve stateless fallback for channel-level settlement.

3. **Decoupled PQC First, Commit-Reveal for Unexposed Legacy Coins, & Bounty Tripwire:**

   * Ship P2MR + Split-Mode SHRINCS + opt-in SCRAM first, decoupled from any forced freeze.
   * Protect unexposed legacy P2PKH/P2WPKH/P2TR coins on ECC sunset via a two-phase hash-based Commit-Reveal sweep (no confiscation, immune to quantum front-running).
   * If Tripwire is kept, attach an open, crowdfundable bounty claimable by any miner who publishes the P-521 break proof to counter quantum-miner censorship; and avoid miner-captured fee auctions (Hourglass V2) on already-exposed P2PK coins.

Curious where folks see the sharpest consensus or relay-policy blockers in each of these.

-------------------------

sipa | 2026-12-17 22:19:42 UTC | #235

Thank you all for your comments. We've made some significant changes to the proposal, and have started a new thread for it: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789

-------------------------

ThomasV | 2026-12-19 14:49:49 UTC | #236

Script leaves known to the attacker are not just an edge case: lightning channel counterparties, multisig cosigners, Ark/Spark operators, etc. I think `OP_TRIPWIRE` would be useful, at least for scripts shared with others. I am surprised it was not proposed in the Waystone proposal.

-------------------------

moonsettler | 2026-12-19 16:43:13 UTC | #237

Have to admit the more I think and argue about keeping public keys private as an option that might have security payouts with some probability, the more it sounds like bargaining... As in stages of grief. It works on paper, but trying to apply it to protocols we are used to and love just goes horrible.

-------------------------

