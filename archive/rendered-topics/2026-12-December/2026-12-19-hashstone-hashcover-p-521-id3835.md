# Hashstone: Hashcover + P-521

jamesob | 2026-12-19 20:16:08 UTC | #1

[Hashstone](https://hashstone.org) is [Hashcover](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559) with the addition of P-521. The addition comes after significant community demand for additional ECC options.

## Philosophy

1. The right approach is the most minimal change that solves for a possible secp256k1 failure.
2. secp256k1 could still be very useful even under weakened security.
3. P2MR is a useful concept in its own right.
4. Making use of a hash-based signature scheme or a larger ECC system should not
   require users to adopt new, unrelated assumptions or rules.

## Details

Hashstone is a simple proposal that implements three changes in Bitcoin:

1. Pay-to-merkle-root (`P2MR`): a way to
   efficiently hide script trees under a hash
   ([BIP-360](https://github.com/bitcoin/bips/blob/0920e60638546bbb982dd5f2b7ad21a9f4617ea6/bip-0360.mediawiki)).
2. [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/72c56c18557e030ac49fe7ade8ba054685540d03/SHRINCS.md)
   signature verification: a compact hash-based signature
   scheme that is quantum-resistant.
3. 521r curve verification will be added to
   `CHECKSIG` et al. in segwit v2 scripts using a Schnorr-based secp521r1
   signature scheme (66-byte public keys and 131-byte signatures).

There will be no other major changes included in the proposal.

## Differences from Waystone

[The Waystone
proposal](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789),
is an alternate soft-fork design that also attempts to prepare for a possible secp256k1
weakness.

There are a number of differences between the two proposals that are
important to highlight.

### Standalone secp256k1

Hashstone allows standalone secp256k1 usage in P2MR. 

Waystone on the other hand requires every P2MR key to include secp521r1, SHRINCS, or a
hybrid of those. Its changes effectively retire secp256k1 in new output types, despite
the fact that there are currently no known weaknesses with Bitcoin's existing ECC
scheme.

We believe it's important to give users full, unconstrained access to the existing
crypto primitives (libsecp256k1) for a few reasons.

The most utilitarian is that one highly economical mode of both (i) protecting from a
libsecp break and (ii) making efficient chain use is to have a P2MR output with a
secp-alone leaf and then an alternate leaf that is some combination of 521r and/or
SPHINCS.

Provided the user is not reusing addreses, this allows them to spend bitcoin as they do
today -- with a highly efficient signature scheme -- while having automatic fallbacks to
different crypto systems which are allegedly harder to attack but have larger witness
sizes.

Preserving secp256k1 in the new output types also allows existing L2s and wallets to
easily port into the new output type, while adding defensive crypto leaves.

Bringing k1 along also ensures that future consensus participants can't incidentally
retire Bitcoin's original crypto system by, for example, freezing "old, unsafe"
output types.

We believe that if users want to make use of k1, it should remain their choice to do
so. There is no strong technical benefit or complexity argument for removing it from
the new scripting environment.

### Familiar verification opcodes

Hashstone extends signature check verification semantics in a way that is cohesive with
existing script design and usage. In the case of 521r ECC, we simply "overload"
`CHECKSIG` to differentiate verification behavior based on signature size. 

For SHRINCS, we add a dedicated opcode. This allows us to keep the large witness
elements necessary for SHRINCS confined to a single opcode, and makes all changes
backwards compatible to a P2TR environment.

Waystone, on the other hand, defines "blessed" combined key and signature types for
P-521 + SHRINCS and for variants that add secp256k1. We find this to be needlessly
[complicated and constrained](https://x.com/reardencode/status/2134317495909769548).


## Plans

We're in the process of finalizing BIP drafts, and will soon offer binaries across the 3 implementations that we're targeting (Bitcoin Core, rbitcoin, libbitcoin).

-------------------------

Specter1 | 2026-12-19 20:24:46 UTC | #2

I appreciate the addition of P-521. Waystone and Hashstone seem to be converging, with the most contentious issue remaining whether standalone secp256k1 should be allowed in P2MR.

Would you be open to leaving standalone secp256k1 out of P2MR for a year, giving us time to better understand the implications of the developments reported by Anthropic and OpenAI, as well as any further research involving open-source models?

If, a year from now, no serious weakness has been demonstrated and further research gives us good reason to remain confident in secp256k1, we could revisit its inclusion through a subsequent soft fork. I think reaching consensus on that would be considerably easier under those circumstances.

In the meantime, those who consider secp256k1 sufficiently secure in the medium term could continue using existing output types for everyday transactions, although I acknowledge that this comes at the cost of not having a SHRINCS fallback for those funds.

The advantage of this approach is that we retain the option to add standalone secp256k1 later, whereas removing it once millions of users have adopted it would be considerably more difficult.

-------------------------

FrancisPouliot | 2026-12-19 20:29:49 UTC | #3

I support this proposal as is

-------------------------

darioAnongba | 2026-12-19 20:49:23 UTC | #4

Strong cACK.

Early Hashcover had the right consensus philosophy (neutral, minimal, no forced steering), but leaving out p521 created a real migration bottleneck given stateless SHRINCS signature sizes. Waystone got p521 Schnorr and dropping Tripwire right, but kept the consensus ban on standalone secp256k1 to try to preserve bc1z as an on-chain signal.

Hashstone solves both problems in one shot.

Technically, keeping standalone secp256k1 leaves alongside p521 and SHRINCS inside P2MR gives us three concrete properties that Waystone gives up:

1. Lower migration friction and better blockspace efficiency today. Users and fee-sensitive wallets can move off P2TR (eliminating exposed output pubkeys) without immediately taking the p521 weight hit or staying stranded on legacy outputs with no PQ exit.
2. Spend-time cryptographic choice. If k1 weakens or a freeze fork is threatened, holders with unrevealed keys can exit through the p521 or SHRINCS branch without having had to guess the right tradeoff beforehand.
3. Clean separation between consensus and wallet policy. Any wallet that wants to deploy Waystone's exact security model (p521 defaults, hybrids, or warning against bare k1) can ship that on day one under Hashstone. Consensus just provides the primitives instead of trying to enforce defaults that can be bypassed with dummy keys anyway ("my p521 key is 3").

cACK. Now let's cook on the code.

-------------------------

MattCorallo | 2026-12-19 21:23:53 UTC | #5

[quote="jamesob, post:1, topic:3835"]
The most utilitarian is that one highly economical mode of both (i) protecting from a libsecp break and (ii) making efficient chain use is to have a P2MR output with a secp-alone leaf and then an alternate leaf that is some combination of 521r and/or SPHINCS.

[/quote]

This proposal does not accomplish this goal. Instead, it doubles down on the popular fallacy that Bitcoin can be "protected" by simply wishing hard enough that the Bitcoin ecosystem will be rewritten to avoid exposing public keys. As you're well aware this is entirely unrealistic outside of fairly constrained scenarios - the Bitcoin system today relies on sharing public keys in many, many, many ways - hardware wallets share xpubs with potentially-compromised host systems, multisig setups share xpubs with potentially-malicious co-signers, layer-two networks are only possible with effecient multisig and public key derivation and mixing, addresses reuse is rampant in many popular wallets and considered "best practice" in enterprise security environments to allow for address whitelisting.

I'm incredibly concerned about the apparent willingness to sell snake oil as the security model for the future of the Bitcoin system.

[quote="jamesob, post:1, topic:3835"]
Bringing k1 along also ensures that future consensus participants can’t incidentally retire Bitcoin’s original crypto system by, for example, freezing “old, unsafe” output types.

[/quote]

This proposal does nothing to address or change the status quo in this regard. While I share your concern that people might push for the disabling of secp256k1 spending paths in a way that leads to seizure of Bitcoin and damages the Bitcoin system as a result, having more or less secp256k1 spending paths available in the system does not change that - any such proposed fork would simply disable them in new spending paths as much as they would old ones.

-------------------------

darioAnongba | 2026-12-19 22:22:11 UTC | #6

[quote="MattCorallo, post:5, topic:3835"]
This proposal does not accomplish this goal. Instead, it doubles down on the popular fallacy that Bitcoin can be “protected” by simply wishing hard enough that the Bitcoin ecosystem will be rewritten to avoid exposing public keys

[/quote]

Once Waystone dropped tripwire, any p521 leaf with a hidden SHRINCS fallback relies on the exact same pubkey-secrecy model against a broader ECC break. Is the argument that p521 can have exposed pubkeys and not k1 for some reason?

> any such proposed fork would simply disable them in new spending paths as much as they would old ones

you're right that a fork targeting secp256k1 would disable k1 leaves inside P2MR too. As gmaxwell clarified on the Waystone thread, the point isn't keeping the k1 path alive on a freezer fork. It's giving k1 skeptics and fee-sensitive users a reason to move into P2MR now with a hidden SHRINCS branch, so their coins can't be frozen if someone pushes that fork later.

What you're warning against is bad wallet policy, which Waystone also cannot fix.

-------------------------

MattCorallo | 2026-12-19 22:23:20 UTC | #7

[quote="darioAnongba, post:6, topic:3835"]
Once Waystone dropped tripwire, any p521 leaf with a hidden SHRINCS fallback relies on the exact same pubkey-secrecy model against a broader ECC break. Is the argument that p521 can have exposed pubkeys and not k1 for some reason?

[/quote]

I do not believe that there are current proposals for quantum- (or full-EC-break-)proof changes to Bitcoin. What Waystone (and now Hashstone) purport to provide is an option for those who are worried about the latest claims of breakthroughs in 256-bit EC cryptanalysis. There is no reason to think that these breakthroughs apply to 521-bit EC.

[quote="darioAnongba, post:6, topic:3835"]
On freeze forks: you’re right that a fork targeting secp256k1 would disable k1 leaves inside P2MR too. As gmaxwell clarified on the Waystone thread, the point isn’t keeping the k1 path alive on a freezer fork. It’s giving k1 skeptics and fee-sensitive users a reason to move into P2MR now with a hidden SHRINCS branch, so their coins can’t be frozen if someone pushes that fork later.

[/quote]

I do not think either this or Waystone has a material difference here, and I do not think we should be optimizing for enabling a "freezer fork", rather seeking to migrate so many coins that there is no need for anyone to consider such a fork because the funds theft is immaterial.

[quote="darioAnongba, post:6, topic:3835"]
What you’re warning against is bad wallet policy, which Waystone also cannot fix.

[/quote]

No, nothing can prevent wallets from doing stupid things, but we can make it clear to bitcoiners what their wallet is doing - having an address type which is clearly identified as safe from the 256-bit EC attack Anthropic, OpenAI, and others say they have is a very useful property in the context of many arguing that we should sell them snakeoil under the same banner :).

-------------------------

AdamISZ | 2026-12-19 22:33:18 UTC | #8

[quote="jamesob, post:1, topic:3835"]
Hashstone extends signature check verification semantics in a way that is cohesive with existing script design and usage. In the case of 521r ECC, we simply “overload” `CHECKSIG` to differentiate verification behavior based on signature size.
[/quote]

Isn't it based on key size, not signature size, as per BIP 342? https://github.com/bitcoin/bips/blob/0920e60638546bbb982dd5f2b7ad21a9f4617ea6/bip-0342.mediawiki#cite_note-6 (forgive me for interrupting with an obscure detail, but I just got curious about this whole overloading thing; I didn't remember/know that detail about taproot).

-------------------------

conicalflask | 2026-12-19 22:38:53 UTC | #9

cAck. As I stated in the Waystone proposal, I'd suggest the BIP require safe 'clueless user' defaults for implementations, for a wallet to be considered compliant.

As to Matt's arguments:

1. Deriving addresses ahead of time vs on demand is utterly trivial in effort (implementational, and user), but has a significantly different risk profile.
2. xpubs are secret information. Their leakage destroys forward privacy (invisibly, where not done voluntarily), forever for that wallet, as well as reducing security in the event of any descendant private key being leaked, *as well* as scheme breakage, be it by classical or quantum computers.
3. Multisig setups do not *need* to share xpubs.
4. Single-party multisig is incredibly common.
5. Multisig setups sharing xpubs for cost savings, and layer 2s are a genuinely worthwhile tradeoff to consider. This would be an argument against a proposal to *not* introduce additional signing schemes. That's not what this proposal is.
6. Address reuse is bad practice, and not difficult to avoid.
7. Address whitelisting does not require address reuse.
8. Address whitelisting via xpub vs address lists is, like address derivation, trivial in implementational difference.

That many people engage in bad practice does not mean bad practice is good practice. That many people engage in bad practice does not mean that good practice is impossible. It doesn't even mean that good practice is *difficult*.

It is quite trivial to avoid public key exposure for the most common use-cases. The problem is that people have been told, repeatedly, that they shouldn't care. Your calling it snake-oil is actively encouraging bad practice.

-------------------------

MattCorallo | 2026-12-19 22:45:57 UTC | #10

[quote="conicalflask, post:9, topic:3835"]
1. Deriving addresses ahead of time vs on demand is utterly trivial in effort (implementational, and user), but has a significantly different risk profile.

[/quote]

This is how Bitcoin used to work, it was incredibly painful for a ton of reasons and the transition to things like BIP 32 is what enabled things like watch-only wallets to be practical.

[quote="conicalflask, post:9, topic:3835"]
2. xpubs are secret information. Their leakage destroys forward privacy (invisibly, where not done voluntarily), forever for that wallet, as well as reducing security in the event of any descendant private key being leaked, *as well* as scheme breakage, be it by classical or quantum computers.

[/quote]

There is a difference between "I do not wish to reveal this publicly for privacy reasons" and "I do not wish to reveal this to any co-signers, watch-only wallets, or any other piece of my infrastructure". These are totally different things, in fact.

[quote="conicalflask, post:9, topic:3835"]
3. Multisig setups do not *need* to share xpubs.

[/quote]

Sure, they can just reuse addresses, but somehow I think you prefer not to do that too...

[quote="conicalflask, post:9, topic:3835"]
4. Single-party multisig is incredibly common.

[/quote]

Indeed, not sure what this has to do with my argument - single-party multisig also shares xpubs between mutually-distrusted devices.

[quote="conicalflask, post:9, topic:3835"]
5. Multisig setups sharing xpubs, and layer 2s are a genuinely worthwhile tradeoff. This would be an argument against a proposal to *not* introduce additional signing schemes. That’s not what this proposal is.

[/quote]

This is a fair point in a vacuum. But in practice we've had several years of experience of bitcoin developers deciding that keeping public keys private is a reasonable trust model as a consequence of it being the only option available to them. Coinbase just this week announced they were going to make all their cold wallets "quantum-safe" by just keeping the public key behind a hash, nevermind that its not possible to ever spend it in a way that's quantum safe, so they just as well could have `OP_RETURN`ed their coins. This proposal includes some of the same developers arguing that this trust model is something Bitcoin should consider as a "good way" to secure coins. It implicitly, and even explicitly in its stated rationale above, blesses this security model and encourages its use.

[quote="conicalflask, post:9, topic:3835"]
6. Address reuse is bad practice, and not difficult to avoid.

[/quote]

This is fair, and I agree! But in practice I've been fighting this for nearly 15 years and so far have found zero success so I'm somewhat skeptical we're gonna fix it now. Worse, lots of the institutional world has explicitly built all of their processes around address whitelists as a way to ensure security of their exchange or brokerage deposits. You cannot fix this by wishing harder.

[quote="conicalflask, post:9, topic:3835"]
7. Address whitelisting does not require address reuse.

[/quote]

Indeed, in a world where we have BIP 32 derivation and xpubs can be freely shared you can build address whitelists without address reuse...hence why its critical to keep xpubs pub...lic.

[quote="conicalflask, post:9, topic:3835"]
8. Address whitelisting via xpub vs address lists is, like address derivation, trivial in implementational difference.

[/quote]

No, this is not at all true. The processes that exist include fixed addresses because its easy to deal with fixed addresses (think "written on a stickypad on a monitor in the office" kinda easy to deal with) even if you deposit quite regularly. Moving to a world where you have a million addresses in a list does not have the same UX.

-------------------------

conicalflask | 2026-12-19 23:17:31 UTC | #11

[quote="MattCorallo, post:10, topic:3835"]
This is how Bitcoin used to work, it was incredibly painful for a ton of reasons and the transition to things like BIP 32 is what enabled things like watch-only wallets to be practical.

[/quote]

No, it's not how Bitcoin used to work. You can use BIP32 without ever exporting an xpub.

> There is a difference between “I do not wish to reveal this publicly for privacy reasons” and “I do not wish to reveal this to any co-signers, watch-only wallets, or any other piece of my infrastructure”. These are totally different things, in fact.

Your co-signers are not meaningfully different to the public. Your co-signers could leak your xpub. Your watch-only wallet, if on an improperly secured device, could be stolen, as *you* pointed out. Leaking an xpub has both privacy, *and* security implications. There *are* scenarios where you might be comfortable with that tradeoff. That doesn't mean the tradeoff doesn't exist.

> Sure, they can just reuse addresses, but somehow I think you prefer not to do that too…
>
> Indeed, not sure what this has to do with my argument - single-party multisig also shares xpubs between mutually-distrusted devices.

Nope. Again, derivation can happen in batches, on devices already handling secrets. It's also possible to construct multisig setups which don't reveal public keys until *spend* time, but that's not well supported, and so I'll yield to 'that the Bitcoin ecosystem will be rewritten' in your original argument.

> This is a fair point in a vacuum. But in practice...

Of course it's not possible to keep your public key private forever. That doesn't change the fact that not revealing your public key prior to spending limits the attack window. It also means you can have fallback paths, like SHRINCS. It also opens up the possibility of recovery protocols.

> But in practice I’ve been fighting this for nearly 15 years and so far have found zero success so I’m somewhat skeptical we’re gonna fix it now.

Will we prevent address reuse ever occurring? No.

Can we reduce it? Yes. The ecosystem isn't even trying, but I can hardly blame them when the line has been "public key leakage doesn't matter". *Electrum* currently defaults to reusing addresses for change in a JABOA watch-only context.

> Whitelisting

You contradict yourself here. Are lists of addresses unsuitable because the process is sticky notes, or are whitelists A-OK when implemented via xpubs (very much not a sticky note solution)?

> Moving to a world where you have a million addresses in a list does not have the same UX.

This is functionally the world we live in with every single wallet. Whether those addresses are being derived on demand, or pulled from a prederived list, is immaterial to UX (just as whether you're exporting an xpub, or a list of addresses from your signing device, in a file, or animated QR code is).

-------------------------

AdamISZ | 2026-12-19 23:12:30 UTC | #12

concept ACK from me. I think maximum optionality is the way to go.

Is it going to be a bit of a cluster trying to figure out the right way to use it, and there'll be dangers? Sure. There'll be dangers whatever we do. But at least we'll be able to adjust as we go.

-------------------------

MattCorallo | 2026-12-19 23:17:52 UTC | #13

[quote="conicalflask, post:11, topic:3835"]
No, it’s not how Bitcoin used to work. You can use BIP32 without ever exporting an xpub.

[/quote]

You do know that Bitcoin existed prior to BIP 32, right?

[quote="conicalflask, post:11, topic:3835"]
Your co-signers are not meaningfully different to the public. Your co-signers could leak your xpub. Your watch-only wallet, if on an improperly secured device, could be stolen, as *you* pointed out. Leaking an xpub has both privacy, *and* security implications. There *are* scenarios where you might be comfortable with that tradeoff. That doesn’t mean the tradeoff doesn’t exist.

[/quote]

I'm unaware of any case where leaking an xpub today leads to loss-of-funds (some contrived examples aside). But I think you totally missed my point here, so let me spell it out more plainly:

The security model people expect with multisig or hardware wallets is that stealing funds requires breaking the multisig threshold of devices or compromising their hardware wallet. By moving to a world where public key material is required to be kept secret, you are breaking such systems. While its theoretically possible, as you note, to change the UX of Bitcoin and the way systems are integrated across the Bitcoin ecosystem to adapt to such a world, doing so has immense cost - we'd be throwing out nearly everything we've built over the past decade and rewriting it! Last I checked, the motivation for this and related fork proposals was to address a desire by many in the Bitcoin community to move away from relying on secp256k1 as their sole security model in the very near future. Requiring a massive retool of nearly all of Bitcoin in order to do so does not provide for this outcome.

I believe nearly all of your other points were downstream of this misunderstanding.

-------------------------

conicalflask | 2026-12-19 23:24:59 UTC | #14

[quote="MattCorallo, post:13, topic:3835"]
You do know that Bitcoin existed prior to BIP 32, right?

[/quote]

Yes, Matt. The primary benefit of BIP32 is that you don't have a bunch of unrelated **private keys**. xpub child derivation is a minor convenience.

> By moving to a world where public key material is required to be kept secret.

This is an absurdly dishonest framing.

> Last I checked, the motivation for this and related fork proposals was to address a desire by many in the Bitcoin community to move away from relying on secp256k1 as their sole security model in the very near future.

Good news.

This proposal allows that, and does not

> \[Require\] a massive retool of nearly all of Bitcoin in order to do so

-------------------------

MattCorallo | 2026-12-19 23:27:32 UTC | #15

[quote="conicalflask, post:14, topic:3835"]
Yes, Matt. The primary benefit of BIP32 is that you don’t have a bunch of unrelated **private keys**. xpub child derivation is a minor convenience.

[/quote]

These are the same thing - deriving many keys from the same private seed is exactly the same thing that makes watch-only wallets possible. Prior to the existence of BIP 32 the "address pool" approach worked in much the way you describe it, and the issue with that wasn't related to needing new entropy for each address, it was that it made things like backups and having a watch-only wallet (which is what an xpub is!) impractical.

[quote="conicalflask, post:14, topic:3835"]
This is an absurdly dishonest framing.

[/quote]

Allow me to quote the stated main reason for standalone secp256k1 from the proposal's intro:

[quote="jamesob, post:1, topic:3835"]
The most utilitarian is that one highly economical mode of both (i) protecting from a libsecp break and (ii) making efficient chain use is to have a P2MR output with a secp-alone leaf and then an alternate leaf that is some combination of 521r and/or SPHINCS.

[/quote]

This is *precisely* what this proposal suggested. I'm not sure how you came away with a different view.

-------------------------

conicalflask | 2026-12-20 02:36:24 UTC | #16

[quote="MattCorallo, post:15, topic:3835"]
These are the same thing - deriving many keys from the same private seed is exactly the same thing that makes watch-only wallets possible.

[/quote]

Yes, and you can derive many keys from the same private seed without ever exporting an xpub.

[quote="MattCorallo, post:15, topic:3835"]
Prior to the existence of BIP 32 the “address pool” approach worked in much the way you describe it

[/quote]

I know how wallets functioned prior to BIP 32.

[quote="MattCorallo, post:15, topic:3835"]
it was that it made things like backups

[/quote]

Hierarchical, deterministic wallets solve this *with or without* xpubs.

[quote="MattCorallo, post:15, topic:3835"]
having a watch-only wallet (which is what an xpub is!) impractical

[/quote]

No. A watch-only wallet tracks a set of addresses, and allows you to construct unsigned transactions, spending their UTXOs, to sign on a separate device. An xpub is *one* way of providing that set of addresses.

> Allow me to quote the stated main reason for standalone secp256k1 from the proposal’s intro

Allow me to quote the next paragraph:

> Provided the user is not reusing addreses, this allows them to spend bitcoin as they do today – with a highly efficient signature scheme – while having automatic fallbacks to different crypto systems which are allegedly harder to attack but have larger witness sizes.

What comes before both of our quotes?

A proposal to include P2MR, SHRINCS, *and* 521r. The *only* difference between this proposal, and Waystone, is this proposal allows users who have use-cases which don't require leaking their public key to continue to do so using secp256k1, with a fallback spend-path at the ready for if/when they longer feel safe using secp256k1 (plus the benefits of tr without being forced to leak public keys).

Maybe you missed it in my original message, or didn't catch what I was getting at:

> As I stated in the Waystone proposal, I’d suggest the BIP require safe ‘clueless user’ defaults for implementations, for a wallet to be considered compliant.

If you can't avoid leaking your public key ahead of spend time, and are worried about the security of secp256k1, don't use secp256k1. I agree that on average, people have been bad at that, and so think wallets should not include a secp256k1-only spend-path by default. That you might feel incapable of doing so doesn't mean I shouldn't be allowed to try. I've been doing so quite successfully for quite a while.

I'd suggest that, if you intend to use 521r out of concern for secp256k1, you avoid leaking public keys unnecessarily. Make those tradeoffs in full knowledge that the exact same principles apply, on a longer, but equally unknowable, timeframe.

While we're quoting things, earlier you stated:

> hence why its critical to keep xpubs pub…lic.

I'd like to refer you back to BIP32 itself: https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#implications . In case you, like so many others have forgotten, xpubs, despite being called 'public', are not **at all** public information, and were never intended to be.

We call public keys on Bitcoin public keys, because that's what they're referred to in the broader context of asymmetric cryptography. Bitcoin's usage of asymmetric cryptography is almost unique. We have a *very* different context to the persistent public keys used to vouch for compiled binaries, or identify a Tor hidden service, or a website.

That those keys are non-transient is a necessary *tradeoff* for those contexts. One we don't (always) have to make. What's particularly frustrating is I know you know this, and 'keeping public keys public' is bordering a thought-terminating cliche.

I'd also [like to](https://bitcoin.stackexchange.com/questions/3600/why-are-bitcoin-addresses-hashes-of-public-keys) point [out that](https://bitcoin.stackexchange.com/questions/39123/what-is-the-use-of-hashing-the-public-key-to-obtain-the-bitcoin-address) hash-[based addresses](https://bitcoin.stackexchange.com/questions/49158/why-do-you-use-bitcoin-addresses-instead-of-public-keys) (and secret public keys) offering additional defense, including against threats like quantum computers and EC breaks, used to not be a controversial idea. Perception shifted a lot around the Taproot debate. I won't speculate.

-------------------------

jonasschnelli | 2026-12-20 00:54:28 UTC | #17

I'm new to this discussion, so take this FWIW.

Adding P-521 here is a good step,…hashstone and Waystone are very close now. Looking at the remaining difference around standalone secp256k1 in bc1z, two things seem most important to me, in this order:

1\. Reaching consensus. The worst outcome is stalling over a relatively narrow disagreement and shipping nothing. With the tripwire dropped and P-521 on both sides, keeping momentum toward a clean upgrade should be the top priority.

2\. Long-term viability and calming markets. Since bc1q/bc1p remain untouched for anyone who still wants standalone secp256k1, I'm hesitant about allowing standalone k1 inside bc1z. Wallets will naturally default to it to save vBytes, which weakens the actual migration and doesn't really clear the 256-bit ECC risk markets are currently pricing in.

Soft-forking standalone k1 into P2MR later (if 256-bit curves hold up) is straightforward; removing it once wallets depend on it is not.

So while I appreciate the simplicity of Hashstone's script approach, I lean toward leaving standalone secp256k1 out of bc1z for now,… as long as getting consensus stays the main goal.

-------------------------

AdamISZ | 2026-12-20 10:42:06 UTC | #18

[quote="jonasschnelli, post:17, topic:3835"]
Long-term viability and calming markets.
[/quote]

Calming markets can't be the direct goal, no matter how attractive that is.

[quote="jonasschnelli, post:17, topic:3835"]
I’m hesitant about allowing standalone k1 inside bc1z. Wallets will naturally default to it to save vBytes, which weakens the actual migration and doesn’t really clear the 256-bit ECC risk markets are currently pricing in.
[/quote]

Again, markets (as in bitcoin price) cannot be the way to decide this.

On the substantial point: if users of wallets are deciding based on the cheapest option, they simply won't migrate at all. If they migrate it's to actually achieve some change in security. Then the question is why do you want to *prevent* them doing that if they are choosing to do a 'weaker' upgrade, i.e. one that defends against some threats but not others. Because you are specifically, here, arguing for that: to prevent users having an upgrade.

If it helps to be concrete: suppose user A currently uses taproot specifically for certain functionality (example: Liana). Suppose they want to keep using that and they don't think there is any risk of a fast, cheap break (are they dumb? maybe, heck I don't know! but do you have the right to tell them they're wrong?) on secp256k1, while they do credit a long at-rest risk, i.e. holding their funds for 6 months in not-PQAI outputs bothers them. And they like the idea of keeping the cheapest version of their existing Liana-style functionality. This user will choose a pure 256 leaf if given the option.

-------------------------

cykros | 2026-12-20 10:44:17 UTC | #19

I don't oppose the clueless user defaults, but I'm not sure how you put those in at a protoocol level. If it's a matter of guidance for wallet devs though, yes. 

The criticism about pubkeys being hard to secure I think is more valid than some who haven't used descriptor wallets sometimes can recognize. You can't just export addresses to a watch only and expect to be able to write PSBT's without some other workaround. Doing this safely does take some clever approaches, which can include clever networking for a watch only system (to be offline but connected to a node that's online), or clever use of tapscript.

But that said freedom without the freedom to ignore best practices and shoot yourself in the foot isn't freedom at all. We already handle this all the time reasonably though; I see no reason it should be any different in this case.

-------------------------

cykros | 2026-12-20 10:48:33 UTC | #20

Softforking it in later is anything but straightforward. Softforking anything ever is not straight forward. The code may be easy to write but getting it deployed most certainly is non-trivial, especially since it is expected to be something most users are not going to be making use of.

-------------------------

conicalflask | 2026-12-20 11:12:49 UTC | #21

I don't see how descriptors change anything. A descriptor tells you how to derive addresses. On an xpub-based watch-only wallet derivation happens on the hot side. On a JABOA watch-only wallet, the derivation happens on the cold side.

The issue you've probably encountered with this setup is gap limits. With xpub-based watch-only wallets, the resulting PSBTs hint to the signer how to derive the relevant key. With JABOA, you need to manually jump the gap limit(s; for change addresses and receiving addresses) on the cold wallet side (assuming you're signing for addresses beyond it), or have wallet state. There's no reason we *couldn't* support the same hinting for addresses to simplify things (the address list would contain tuples instead). We just don't.

-------------------------

Danblitz | 2026-12-20 12:47:24 UTC | #22

[quote="AdamISZ, post:18, topic:3835"]
Again, markets (as in bitcoin price) cannot be the way to decide this.

[/quote]

This is a ridiculous atitudine, if btc price goes to zero no one will care of its properties no matter how much die hard bitcoiners will scream trustless and descentalization, it may as well be internet points.

-------------------------

moonsettler | 2026-12-21 01:53:35 UTC | #23

[quote="MattCorallo, post:5, topic:3835"]
the Bitcoin system today relies on sharing public keys in many, many, many ways - hardware wallets share xpubs with potentially-compromised host systems, multisig setups share xpubs with potentially-malicious co-signers, layer-two networks are only possible with effecient multisig and public key derivation and mixing
[/quote]

I agree with this part. Sadly it would be very unwise to try handle public keys expressed in script as secrets with security impact.

I don't agree with the rest of the post. Matt is completely wrong about his assumptions. This proposal allows for constructing quantum hard at rest scripts (with all the details public) containing secp256k1 only leaves that kill quantum hardness on that particular address once used. This creates a spend time optionality that is highly desirable given the uncertainty we are currently in about the timeliness of the full PQ migration.

-------------------------

ekzyis | 2026-12-20 17:02:49 UTC | #24

cACK. I have expressed my arguments [here](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/122):

[quote="ekzyis, post:122, topic:3789"]
I support the [Hashstone](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835) proposal because I think not including a standalone secp256k1 leaf is too prescriptive for consensus, an (optional) standalone secp256k1 leaf would ease migration, and using the bc1z prefix to distinguish vulnerable coins seems antithetical to bitcoin to me. I think we could come up with better ways to know if an address we didn’t generate ourselves is safe before we send to it, instead of relying on a prefix, if we can’t agree that it’s the recipient’s responsibility to begin with.
[/quote]

Regarding xpubs: I think, despite their name, extended public keys aren't meant to be public, because that would be a privacy concern. They are also already a security concern: an xpub together with any non-hardened child private key reveals the parent private key. It's unfortunate that they now become an even bigger security concern.

-------------------------

bkeroack | 2026-12-20 19:17:35 UTC | #25

I'd like to suggest a variant with a different curve lineup, so a P2MR leaf has four options:

* secp256k1 (sig size: 64 B, security: 2^128, relative cost vs BIP340: 1x)
* Decaf448 (sig size: 112 B, security: 2^223, cost: \~5x)
* satp521d1 (sig size: 132 B, security: 2^260, cost: \~6-7x)
* SHRINCS (sig size: 548+ B, post-quantum, as specified)

Decaf448 is a middle step: most of a 521-bit curve's margin, standardized (RFC 9496), prime order, and somewhat cheaper to verify.

satp521d1 takes P-521's 66-byte slot as a transparently-derived, non-NIST curve. It uses the same field and a = −3, so the arithmetic costs the same, but b is the smallest value giving a prime-order curve and a prime-order twist (the same rule as the Bos–Costello–Longa–Naehrig NUMS curves), not a SHA-1 hash of an unexplained seed. P-521's twist has small factors.

One separate point: I'd charge each curve its measured verify cost (weights 248 and 364) instead of 201, so worst-case block validation time doesn't go up. The price is some witness padding on single-signature spends.

Drafts: [satp521d1](https://github.com/epochbtc/bips/blob/four-schemes/bip-satp521d1-tapscript.md) · [Decaf448](https://github.com/epochbtc/bips/blob/four-schemes/bip-decaf448-tapscript.md)

-------------------------

MattCorallo | 2026-12-20 21:15:09 UTC | #26

[quote="moonsettler, post:23, topic:3835"]
I agree with this part. Sadly it would be very unwise to try handle public keys expressed in script as secrets with security impact.

I don’t agree with the rest of the post. Matt is completely wrong about his assumptions. This proposal allows for constructing quantum hard at rest scripts (with all the details public) containing secp256k1 only leaves that kill quantum hardness on that particular address once used. This creates a spend time optionality that is highly desirable given the uncertainty we are currently in about the timeliness of the full PQ migration.

[/quote]

I'm honestly confused here - the "optionality" you describe *only works* in the event that the public keys in the leaf branches are kept secret. If they are somehow made known to an attacker, the fact that you have PQ keys in your merkle tree no longer matters - an attacker who can somehow compute the 256-bit EC private key can freely steal your coins.

-------------------------

oren-z0 | 2026-12-20 22:04:43 UTC | #27

[quote="jamesob, post:1, topic:3835"]
3. 521r curve verification will be added to `CHECKSIG` et al. in segwit v2 scripts using a Schnorr-based secp521r1 signature scheme (66-byte public keys and 131-byte signatures).

[/quote]

Please consider adding a hybrid of P-521 and secp256k1:

* The public key would be a concatenation of the two public keys in a fixed order (for example, secp256k1 first).
* The signature would be a concatenation of the two signatures in the same order.

This can already be done as a 2-of-2 multisig script, but the UX of a native hybrid would be simpler to implement in a "singlesig"-like wallet.

-------------------------

jonasschnelli | 2026-12-20 22:22:44 UTC | #28


[quote="AdamISZ, post:18, topic:3835, full:true"]
[quote="jonasschnelli, post:17, topic:3835"]
Long-term viability and calming markets.

[/quote]

Calming markets can't be the direct goal, no matter how attractive that is.

[/quote]

Fair point,… phrasing it as "calming markets" makes it sound like pleasing Wall Street or reacting to short-term price, which I agree shouldn't drive consensus.

Where I partially disagree is ignoring the market altogether. Bitcoin no longer exists in a pure technical vacuum: the DAA preserves liveness at lower prices, not absolute attack resistance. Bitcoin's security against both rational miners (via sunk-capex market punishment) and external attackers (via the absolute cost of honest hash vs. idle ASIC overhang) depends on real economic confidence and liquid markets. Price discovery is noisy, but pretending protocol security is completely decoupled from economic confidence ignores how Nakamoto consensus actually works. So I agree we shouldn't optimize for market sentiment, but completely tuning it out isn't realistic anymore IMO.

[quote="AdamISZ, post:18, topic:3835, full:true"]
If it helps to be concrete: suppose user A currently uses taproot specifically for certain functionality (example: Liana). Suppose they want to keep using that and they don't think there is any risk of a fast, cheap break (are they dumb? maybe, heck I don't know! but do you have the right to tell them they're wrong?) on secp256k1, while they do credit a long at-rest risk, i.e. holding their funds for 6 months in not-PQAI outputs bothers them. And they like the idea of keeping the cheapest version of their existing Liana-style functionality. This user will choose a pure 256 leaf if given the option.

[/quote]

On the P2MR / Liana point: fair enough, I wasn't aware of that specific case. That said, workarounds do exist in the meantime (e.g., Liana already supports P2WSH, which hides pubkeys at rest, even if it gives up MAST efficiency/privacy).

Also, HWWs will need firmware updates for P2MR (bc1z) anyway. So to me the real question is whether Waystone's P-521/SHRINCS signing work causes a significant extra delay compared to Hashstone,.. and whether avoiding that delay justifies weakening bc1z.

To be blunt, IMO it doesn't. If we take the 256-bit ECC risk seriously enough to ship a new output type, allowing potentially broken standalone k1 leaves inside bc1z,… effectively shipping a cryptographic fix that isn't actually a fix in all cases,…isn't a tradeoff worth making.

-------------------------

AdamISZ | 2026-12-20 22:40:44 UTC | #29

[quote="jonasschnelli, post:28, topic:3835"]
Also, HWWs will need firmware updates for P2MR (bc1z) anyway. So to me the real question is whether Waystone’s P-521/SHRINCS signing work causes a significant extra delay compared to Hashstone,.. and whether avoiding that delay justifies weakening bc1z.
[/quote]

A couple of things on that: I don't believe it's correct to characterize this as weakening bc1z, at all. The same strength is available, for however you define strength, as it's a superset of functionality over Waystone.

On HWW support, there's a thread by @arbedout under implementation which is quite striking: there's more device support for 521 than for existing Schnorr, under that survey. Well I'm sure it's a complex discussion however you look at it, but again, we're talking about a superset here, so that's an orthogonal conversation I guess.

-------------------------

moonsettler | 2026-12-20 23:22:33 UTC | #30

[quote="MattCorallo, post:26, topic:3835"]
the “optionality” you describe *only works* in the event that the public keys in the leaf branches are kept secret.
[/quote]

Hash locks are quantum hard. You spent a lot of time on LN, should be familiar with it.

-------------------------

ckuemmerle | 2026-12-20 23:26:37 UTC | #31

I support the Hashstone proposal (which could be also called Waystone plus non-hybrid secp256k1 support) as it provides, for now, the ability for a post-256k1 and post-quantum migration while retaining the ability for a fee-efficient usage of the network as long as a practical 256k1 attack is not economical (which could be, based on what is public knowledge, frankly, be the case for a very very long time especially for smaller UTXOs).

A subtlety that I have not seen discussed enough here is that it is in fact not necessary to have any public keys in any leaf branches; it is possible to encode any spending condition using hashed keys in leaves (via OP_DUP OP_SHA256 and OP_EQUALVERIFY) so that even revealing the full spending script does not reveal in any public key.

It is totally possible and reasonable to implement wallet defaults for P2MR such that they are never based on xpubs or the availability of public keys on hot devices so that elliptic-curve public keys only touch a potentially insecure environment at signing time.

Not going for this wallet model misses also another opportunity: We have talked about public perception of the soft fork here. The coming soft fork certainly can and should be seen as a step towards post-quantum signature design in the Bitcoin protocol due to the availability of SHRINCS and the hashed addresses.

Sticking and promoting a wallet design, @MattCorallo, that still makes it ok to share, for example, P-521 public keys with potentially non-trusted parties creates an attack surface that would be avoided if wallets already now transition to a design mindset that keeps elliptic curve public keys confidential (a better terminology is maybe "verification key" than "public key" in the context of mixed-architecture blockchain signature schemes). What if the cryptographically relevant quantum computer arrives more quickly than you anticipate?

From this perspective, I consider Hashstone as a proposal that promotes better post-quantum security best-practices than Waystone, which is another reason why I support such a proposal.

-------------------------

ckuemmerle | 2026-12-20 23:36:11 UTC | #32

Agreed. It makes a difference for every-day users if sharing public key information is privacy-relevant (as it used to be; it is reasonable for many bitcoin users to not care as much about privacy) or security-relevant (as it becomes in a world in which there are so far underestimated attack vectors, classical or quantum ones). 

Let's not underestimate the intelligence and changed incentives of institutions, wallet developers and Bitcoin users to deal with this new situation.

-------------------------

MattCorallo | 2026-12-20 23:40:18 UTC | #33

[quote="moonsettler, post:30, topic:3835"]
Hash locks are quantum hard. You spent a lot of time on LN, should be familiar with it.

[/quote]

You entirely ignored my comment and just responded to a random quote of it? Yes, of course I'm aware hashlocks aren't trivially broken, but if I know what's inside the hash its not "locked" anymore - if public keys are revealed to an attacker, then I know exactly what's inside the hash and its no longer providing anything at all.

-------------------------

jonasschnelli | 2026-12-20 23:58:57 UTC | #34


[quote="AdamISZ, post:29, topic:3835, full:true"]
A couple of things on that: I don't believe it's correct to characterize this as weakening bc1z, at all. The same strength is available, for however you define strength, as it's a superset of functionality over Waystone.

On HWW support, there's a thread by @arbedout under implementation which is quite striking: there's more device support for 521 than for existing Schnorr, under that survey. Well I'm sure it's a complex discussion however you look at it, but again, we're talking about a superset here, so that's an orthogonal conversation I guess.

[/quote]

Fair point on "superset",… I think we're just using "weakening" in two different senses: ceiling vs. floor.

Agreed that Hashstone doesn't lower the ceiling (users can still construct the exact same P-521/SHRINCS outputs). What it lowers is the floor of what bc1z itself guarantees.

Similar to TLS 1.3 intentionally dropping legacy ciphers even though TLS 1.2 was a superset,… the point isn't denying capability, it's establishing a clear minimum baseline for the new output type rather than relying on wallet defaults.

One small clarification on @arbedout's survey: that covers institutional HSMs, and the 11/13 support is for P-521 ECDSA. Both Waystone and Hashstone specify P-521 Schnorr (0/13) and SHRINCS (0/13), while BIP-340 sits at 2–3/13.

So at least on the HSM side, keeping standalone k1 Schnorr doesn't really avoid firmware/module updates either way.

Anyway, I think we've boiled it down to the core tradeoff (strict floor vs. superset optionality),… appreciate the back-and-forth.

-------------------------

moonsettler | 2026-12-21 01:57:39 UTC | #35

[quote="MattCorallo, post:33, topic:3835"]
if public keys are revealed to an attacker, then I know exactly what’s inside the hash and its no longer providing anything at all
[/quote]

That's not what I meant. I meant the public (script) detail is just the hash and the pubkey. The hash acts like a "fuse", once "blown" the contract is not post-quantum and the address should not be used after. Until the fuse is intact, you can always use the SHRINCS hybrid leaf and be safe. This adds spend time optionality.

Something like this at it's simplest:
```text
                      [root]
                     /      \
[seckp256k1 + hash lock]  [secp256k1 + SHRINCS]
```

-------------------------

MattCorallo | 2026-12-21 03:02:07 UTC | #36

[quote="moonsettler, post:35, topic:3835"]
That’s not what I meant.

[/quote]

Thanks for clarifying what you meant. Its worth noting that the justification for the "keep public keys private" in the OP here explicitly mentions the fee cost, which this would somewhat break, quoting:

[quote="jamesob, post:1, topic:3835"]
The most utilitarian is that one highly economical mode of both (i) protecting from a libsecp break and (ii) making efficient chain use is to have a P2MR output with a secp-alone leaf and then an alternate leaf that is some combination of 521r and/or SPHINCS.

[/quote]

However, you make a valid point for those who aren't fee-sensitive but still want to expose their public keys to untrusted devices prior to spend. Of course, now we're splitting hairs on fee-sensitivity as we're blowing something like 50 witness bytes on the hash check + preimage and if we're very marginally less fee-sensitive we could just as well sign with 521r1. Also worth pointing out that this only "fixes" the "keep public keys private" security model for those who failed to get there because they used a hardware wallet, efficient sync protocol, or a watch-only wallet, not for those who reuse addresses, so I don't think it is particularly compelling in the question of making the model workable in practice.

-------------------------

rgrant | 2026-12-21 03:16:29 UTC | #37

[quote="jonasschnelli, post:34, topic:3835"]
the floor of what bc1z itself guarantees

[/quote]

This is a surveillance argument.  Did this bc1z wallet properly vaccinate its user?

I don't think surveillance arguments should be used in Bitcoin.

I think we should be fine not knowing.  Individual users have plenty of incentive to get this right for themselves.

-------------------------

ckuemmerle | 2026-12-21 03:41:22 UTC | #38

> However, you make a valid point for those who aren’t fee-sensitive but still want to expose their public keys to untrusted devices prior to spend. Of course, now we’re splitting hairs on fee-sensitivity as we’re blowing something like 50 witness bytes on the hash check + preimage and if we’re very marginally less fee-sensitive we could just as well sign with 521r1.

I would not dismiss raising the dust limit and costs for individuals even by a few percent very lightly. Those bytes will stay on the chain forever, hurting decentralization. It would be better to design a consensus change that works well not only for the current bitcoiner (or current practices at institutions you are in touch with) but also for users which maybe have not yet joined the network but will in many years from now, when fees rates are very high, or who use that output type when a CRQC is real.

-------------------------

AdamISZ | 2026-12-21 09:48:02 UTC | #39

[quote="jonasschnelli, post:34, topic:3835"]
Anyway, I think we’ve boiled it down to the core tradeoff (strict floor vs. superset optionality),… appreciate the back-and-forth.
[/quote]

But why is a strict floor relevant?

The strict floor of p2sh or p2wsh is zero security.

Edit: I should at least address your analogy:

[quote="jonasschnelli, post:34, topic:3835"]
Similar to TLS 1.3 intentionally dropping legacy ciphers even though TLS 1.2 was a superset,… the point isn’t denying capability, it’s establishing a clear minimum baseline for the new output type rather than relying on wallet defaults.
[/quote]

Versioning in protocols like TLS has a very clear role: this is a 2 party communication protocol. Both parties' security (authentication, secrecy) is a function of the protocol chosen.

A payment protocol like Bitcoin is fundamentally different. My choice, as receiver, of the kind of lock I use for the money you send me, is none of your business, as the sender. Which is why we've happily used scripthash addresses; they were desirable for other reasons unrelated to security (size, mainly, I guess, but also privacy in a weak sense, though that only comes properly with taproot/mast/merkle roots), and they make the security of the receiver opaque. That's as it should be.

-------------------------

Franky | 2026-12-21 11:11:14 UTC | #40

cACK

Thank you for this proposal. I think it's the perfect middle-ground proposal concept with the minimal amount of changes necessary that can actually get across the finish line. 

I believe the Waystone development team includes incredibly talented developers and is well-resourced, so I encourage the Hashstone team to test, integrate, and build upon their development work as it gets released (as I believe you are already doing), with the minimal necessary changes/simplifications to allow standalone secp256k1. 

(Of course, check their work security issues too... and report any findings...)

If the fight for network adoption comes down to secp256k1 inclusion rather than how reviewed or trusted the implementations are, I genuinely believe it's possible either Hashstone is adopted exclusively and/or both Hashstone and Waystone are adopted as separate address types.

-------------------------

