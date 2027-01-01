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

moonsettler | 2026-12-21 13:51:27 UTC | #41

[quote="MattCorallo, post:36, topic:3835"]
Of course, now we’re splitting hairs on fee-sensitivity as we’re blowing something like 50 witness bytes on the hash check + preimage and if we’re very marginally less fee-sensitive we could just as well sign with 521r1.
[/quote]

They could if they wanted to, if their usual tools/wallets they trust supported it, if they trusted P-521, and so on... It is true, that this variant does not come for free sadly, but it gives the user high agency and does not break traditional security understanding. It is +52 bytes compared to +198 for added P-521 (isn't actually PQ), +596 bytes for SHRINCS at the cheapest.

-------------------------

AlanSchaefer | 2026-12-21 15:32:10 UTC | #42

I strongly oppose this proposal (Hashstone), which is driven by a manipulative governance agenda rather than sound security engineering principles.

The Hashstone proposal itself explicitly states:

> Bringing k1 along also ensures that future consensus participants can’t incidentally retire Bitcoin’s original crypto system by, for example, freezing “old, unsafe” output types.

There is a fundamental difference between preserving backward compatibility and deliberately creating technological lock-in.

Furthermore, a prominent supporter of Hashstone has explicitly stated that he would prefer millions of Bitcoin users to remain dependent on standalone secp256k1 ten years from now, so that they have a direct economic interest in opposing its potential retirement.

https://x.com/CorySwan/status/2135026717995471300?s=09

This is not merely an argument for user optionality. It is an argument for engineering a future political constituency through technological dependency.

As already pointed out above, Waystone does not prevent anyone from continuing to use standalone secp256k1 through existing output types. The insistence on including it in the new output type is driven by precisely this governance agenda and an underlying fear of future freezing that I consider unfounded as a justification for the present architectural choice.

This is a manipulative and unacceptable approach to protocol design. Cryptographic agility should be the priority. New BIPs should not be used to serve a governance agenda at the expense of the engineering principles. 

Our sole priority at this stage should be to facilitate a secure and effective post-quantum transition, not to embed a far-reaching governance agenda into Bitcoin's protocol architecture.

We do not need to decide today whether legacy coins should ever be frozen (for the record, I am not currently in favor of freezing any coins). Nor should we deliberately constrain the cryptographic agility of the whole network itself...

Preserving existing spending conditions is one thing. Manufacturing future resistance to cryptographic migration is quite another.

In addition, minimizing the amount of Bitcoin that remains cryptographically vulnerable reduces systemic risk and, consequently, the incentives for other network participants to support future drastic measures. Deliberately perpetuating cryptographic exposure in an attempt to prevent freezing risks achieving precisely the opposite outcome. 

Protocol design should not be used to manufacture ossification.

-------------------------

jamesob | 2026-12-21 15:47:34 UTC | #43

As is Delving tradition, there has been a big scrum in this thread so far. Rather than replying in isolation to various points, I have the following general statement to make:

---

The fundamental difference between Hashstone and Waystone at this point is simple: Hashstone allows users to continue to use secp256k1 on its own in an environment that introduces new crypto systems, and Waystone does not.

The Waystone group, based on the structure of their 3 proposals so far, seems to have drawn a line in the sand on this point. They do not want to allow the bare use of 256k1 in the new output type.

In previous discussions, it has been difficult to get them to spell out what their goals are in doing this. I think I'm able to fairly characterize the goals with two points:

1. They think it valuable to have the address prefix "bc1z" indicates something like "PQAI safety."

2. They want to make sure that wallet implementers don't "shortcut" and simply implement bare secp256k1 coins in the new output type -- even if alongside e.g. SHRINCS leaves -- and thus "endanger" users via address reuse or similar.

---

My brief responses to this are as follows:

## 1. "bc1z = safe"

Even if we assumed that normal users care about addresses (they don't), and could be relied on to pay close attention to them, the way that safely managing bitcoin works in practice is to put scrutiny on the whole wallet itself (as we have been reminded numerous times this year).

If you're using a maligned wallet that implicitly sets all your private keys to "4", you may have generated a "bc1z" address, but your coins aren't safe.

In that case, training users to think "bc1z = safe" is actually a footgun, because misconfigured uses and maligned wallets will never be safe. So we're back to the reality that safety amounts to auditing wallets, and recommending good ones. A "blessed" address prefix may be more harm than good.

The other possible reason that you may want a "safe" address prefix is to have metrics and optics around how many coins have migrated off secp256k1. I personally don't think this is a valuable measure, because (again) it doesn't tell you anything about actual safety.

Designing consensus for market optics also seems antithetical, if that is actually anyone's goal.

Additionally, others like @Rob1Ham have pointed out that if we see an ECC-general break, then 521r is broken too and all of the sudden your metric of "safe addresses" is broken as well.

## 2. "Guiding wallet developers away from harm"

Drawing the line at "no 256k1" is a strange place to put hard guardrails around guiding wallet implementers.

There are so many perilous possible uses of bitcoin script (are you going to rule out OP_TRUE as well?), and wallet implementers are the most qualified to judge how they want to construct the wallet they're offering to the public.

If the public wants a no-256k1 wallet, then someone can make that wallet and offer it.

If the public wants a `{leaf0 = 256k1, leaf1 = SHRINCS}`, which I expect will be a popular option, then someone should have the tools to offer that, too.

-------------------------

AlanSchaefer | 2026-12-21 16:15:30 UTC | #44

It doesn’t feel fair to take a concession the Waystone team made while trying to reach consensus and then use it against them.

The original design had Tripwire and a mandatory post-quantum spending path. Those requirements were relaxed specifically to address objections and make compromise possible.

Criticizing the current Waystone proposal for lacking a strict post-quantum guarantee is inconsistent, because that absence is the direct result of the concessions made to address those very objections.

A good-faith concession aimed at building consensus shouldn’t later be turned into leverage to demand still more concessions.
Otherwise the process just becomes a gradual dismantling of the original security goals instead of an actual attempt at rough consensus.

-------------------------

moonsettler | 2026-12-21 16:20:33 UTC | #45

[quote="AlanSchaefer, post:44, topic:3835"]
Criticizing the current Waystone proposal for lacking a strict post-quantum guarantee is inconsistent, because that absence is the direct result of the concessions made to address those very objections.
[/quote]

I would argue tripwire mechanism can't be seen as a **guarantee** when it comes to the security of your funds. But you have a point there about concessions being used against them.

-------------------------

Specter1 | 2026-12-21 16:58:55 UTC | #46

[quote="jamesob, post:43, topic:3835"]
In that case, training users to think “bc1z = safe” is actually a footgun, because misconfigured uses and maligned wallets will never be safe. So we’re back to the reality that safety amounts to auditing wallets, and recommending good ones. A “blessed” address prefix may be more harm than good.

[/quote]

I don’t think anyone is suggesting that a bc1z address guarantees the safety of a wallet. Obviously a malicious wallet can compromise your funds regardless of the cryptography involved.

The whole reason we’re having this discussion with such urgency is that by the time we have definitive evidence that secp256k1 is no longer safe, it might already be too late to migrate. Just look at how long it’s taking us to agree on what that migration should even look like.

Wallet developers would still be responsible for recommending appropriate configurations, and I would expect the community to call out wallets that put inexperienced users at unnecessary risk.

> Additionally, others like @Rob1Ham have pointed out that if we see an ECC-general break, then 521r is broken too and all of the sudden your metric of “safe addresses” is broken as well.

Sure, but that assumes both curves become practically vulnerable around the same time.

One of the main benefits I see in P-521 is that it could buy us time to migrate to SHRINCS if secp256k1 becomes vulnerable first. Even a few additional months could make a considerable difference. There’s obviously no guarantee we’ll get that time, but I think it’s a possibility worth accounting for.

> There are so many perilous possible uses of bitcoin script (are you going to rule out OP_TRUE as well?), and wallet implementers are the most qualified to judge how they want to construct the wallet they’re offering to the public.

How many mainstream wallets do you realistically expect to adopt OP_TRUE as their default spending condition?

Now compare that with standalone secp256k1, given its lower fees, familiarity and existing infrastructure.

> If the public wants a {leaf0 = 256k1, leaf1 = SHRINCS}, which I expect will be a popular option, then someone should have the tools to offer that, too.

This is precisely what concerns me. You expect it to be popular, and so do I.

Even Nunchuk recently shared a mockup of a potential wallet interface with P-521 + SHRINCS labelled “Recommended” and secp256k1 labelled “Low fees”.

Which option do you realistically expect ordinary users to gravitate towards, particularly during periods of high fees, when both are explicitly supported by the protocol?

And the longer we go without any apparent issues with secp256k1, the harder it will become to justify paying a premium for something users may increasingly perceive as unnecessary.

As [Faycal’s analysis](https://delvingbitcoin.org/t/what-survives-an-elliptic-curve-break-ownership-recovery-and-migration-of-existing-coins/3637) illustrates, public key hygiene across the Bitcoin ecosystem is already pretty poor. And that’s without accounting for xpubs shared with third parties.

My concern is that many users will assume that having a SHRINCS fallback makes their funds perfectly safe, without realising how much that protection depends on keeping their secp256k1 public keys undisclosed. And the longer we go without anything happening, the more likely people are to let their guard down and fall back into old habits, such as reusing addresses or sharing their xpubs.

How many ordinary Bitcoin users follow cryptographic developments closely enough to know when to stop using their secp256k1 spending path?

Experienced users who have maintained good public key hygiene may still be able to spend safely through their SHRINCS fallback. But I think we should be careful not to mistake the small minority of technically experienced users participating in these discussions for the average Bitcoin user.

Bitcoin should be designed so that the security of the system as a whole doesn’t depend on millions of users having an in-depth understanding of its underlying mechanisms.

And for those whose public keys are already exposed, what makes us think they’ll have time to react? The first public indication of a practical break could well be an attack on Bitcoin itself.

As discussed in the Waystone thread, something can be perfectly rational for an experienced Bitcoin user and still become a systemic risk when adopted at scale.

What if, five years from now, we’ve successfully migrated most users to P2MR but they’re still relying on secp256k1?

-------------------------

benthecarman | 2026-12-21 18:12:29 UTC | #47

Previously I had shown support for waystone but I've signed onto hashstone now.

I would be fine if either activates but hashstone is the objectively better proposal, it enables the same things plus bare secp256k1 while being simpler to implement.

The only reason to prefer waystone is if you want to control how other people custody coins which is against bitcoin's ethos imo.

The op codes are in the bag!

-------------------------

conicalflask | 2026-12-21 18:19:01 UTC | #48

[quote="jamesob, post:43, topic:3835"]
The other possible reason that you may want a “safe” address prefix is to have metrics and optics around how many coins have migrated off secp256k1. I personally don’t think this is a valuable measure, because (again) it doesn’t tell you anything about actual safety.

[/quote]

I've said this elsewhere, but it bears repeating here: even for those who want this, the **only** difference allowing secp256k1-only branches in bc1z makes is that you can't point at a *specific* UTXO and make a claim that it's on P521 or SHRINCS.

Anyone with one or more secp256k1-only paths is going to be spending with secp256k1. You can observe the cryptographic distribution of executed spend paths quite trivially.

-------------------------

jamesob | 2026-12-21 18:20:31 UTC | #49

[quote="Specter1, post:46, topic:3835"]
Just look at how long it’s taking us to agree on what that migration should even look like.
[/quote]

The reason it's taking so long is because the incumbent side of this discussion is trying to remove core cryptosystem functionality from the environment they're encouraging most value to move into.

[quote="Specter1, post:46, topic:3835"]
One of the main benefits I see in P-521
[/quote]

No one is arguing against the potential utility of P-521; both sides implement it.

[quote="Specter1, post:46, topic:3835"]
My concern is that many users will assume that having a SHRINCS fallback makes their funds perfectly safe
[/quote]

"My concern ..." => "you can't use secp256k1 in isolation alongside new crypto"

[quote="Specter1, post:46, topic:3835"]
And for those whose public keys are already exposed, what makes us think they’ll have time to react?
[/quote]

I don't understand how this at all relates to the difference between the two proposals.

In fact, if your concern is the number of pubkey-exposed, "vulnerable" coins currently outstanding, you should seek to make migration as easy and expeditious as possible. Allowing for the current standard (bare secp256k1) alongside the new stuff makes the move to "PQAI safety" easier -- and importantly would result in basically immediate rough consensus over this fairly consequential change to Bitcoin.

-------------------------

jonasschnelli | 2026-12-21 18:22:22 UTC | #50


[quote="jamesob, post:43, topic:3835, full:true"]
There are so many perilous possible uses of bitcoin script (are you going to rule out OP_TRUE as well?), and wallet implementers are the most qualified to judge how they want to construct the wallet they're offering to the public.

[/quote]

The OP_TRUE comparison doesn't quite fit IMO. OP_TRUE is deterministic script logic—if it stopped reliably producing TRUE, we should disable it too. Signature schemes are cryptographic security assumptions and can't be compared to a script logic.

-------------------------

jonasschnelli | 2026-12-21 18:26:13 UTC | #51


[quote="AdamISZ, post:39, topic:3835, full:true"]
[quote="jonasschnelli, post:34, topic:3835"]
Anyway, I think we’ve boiled it down to the core tradeoff (strict floor vs. superset optionality),… appreciate the back-and-forth.

[/quote]

But why is a strict floor relevant?

The strict floor of p2sh or p2wsh is zero security.

Edit: I should at least address your analogy:

[/quote]

Fair catch. I worded that loosely. You're right that P2MR (like P2SH/P2WSH/P2TR) still allows zero-signature scripts like OP_TRUE or bare hashlocks, so the literal script floor is always zero.

What I meant is a floor on supported signature primitives, not arbitrary script logic. No honest wallet is going to default to OP_TRUE to save vBytes, whereas honest, fee-minimizing wallets will rationally default to standalone k1 if it's a first-class signature option in bc1z.

So the point isn't making it impossible to write an insecure script,... it's setting the baseline cryptographic assumptions for standard signing in the new output type.

-------------------------

erickcestari | 2026-12-21 18:41:08 UTC | #52

Would it be possible to add an opt-in tripwire to Hashstone? I mean something simple, like one opcode per scheme (P-521, secp256k1) that does nothing RN, and a later soft fork could make the script fail.

It's opt-in, cheap to add now, and anyone using it knows that spend may become invalid one day. People who don't want it just don't use it. 

A few more opcodes for the bag. They'd help anyone whose keys get exposed (address reuse, xpubs, multisig, Lightning), and a later disabling fork would only touch people who opted in.

-------------------------

AlanSchaefer | 2026-12-21 18:44:45 UTC | #53

[quote="jamesob, post:49, topic:3835"]
Allowing for the current standard (bare secp256k1) alongside the new stuff makes the move to “PQAI safety” easier – and importantly would result in basically immediate rough consensus over this fairly consequential change to Bitcoin.

[/quote]

In what world? A vocal minority is not necessarily a majority, let alone evidence of rough consensus.

-------------------------

Danblitz | 2026-12-21 19:42:42 UTC | #54

This proposal feels just like nostalgic cavalry generals refusing to accept the horse has no place on the ww2 battlefield, same arguments, horse is reliable, it stood the test of time, we don't trust machinery. Tanks are heavy and costly.

Same how some of you want to handle AI and quantum with an encryption scheme obsolete 10 years ago just because it hasn't been cracked "yet" and sunk cost fallacy. Ask the polish how their cavalry did against the panzers.

-------------------------

btchodler | 2026-12-21 19:48:19 UTC | #55

I thought that adding standalone k1 would not be a big deal. But I have to agree that the nunchuk mockup strengthens the point that the waystone group brought up.


'Double protection', 'single protection', 'lowest fees' and curve names that no average users understands.
'Double protection' just sound like some multisig. It should explain that it uses a much stronger curve to resist AI advancements. P-521+secp256k1 is way stronger than a 2-of-2 multisig with the old curve. We pushed for P-521 for a reason, this undersells it.
secp256k1 should have a warning unless we are 100% sure that the NSA/AI-labs warning is a nothingburger. 'single protection' and 'low fees' are not adequate descriptions for the situation we're currently facing.

How someone can push for standalone k1 and then celebrate this horrible nunchuk proof of concept is just beyond me. The only explanation I have is that the hashstone guys just don't want to believe k1 is broken.

-------------------------

Specter1 | 2026-12-21 21:25:28 UTC | #56

[quote="jamesob, post:49, topic:3835"]
The reason it’s taking so long is because the incumbent side of this discussion is trying to remove core cryptosystem functionality from the environment they’re encouraging most value to move into.

[/quote]

What makes you confident that including standalone secp256k1 would result in basically immediate rough consensus, given that several of the Waystone authors have explicitly stated that its exclusion is one of their main design goals, and that many Bitcoin users are also opposed to introducing a spending option they consider unnecessarily risky?

Surely consensus has to work both ways.

```
“My concern …” => “you can’t use secp256k1 in isolation alongside new crypto”
```

You’re leaving out the part where an individual risk, when taken at scale, can become a systemic risk affecting everyone.

If I believed the consequences were limited to those making that choice, I wouldn’t be nearly as concerned about its inclusion.

> In fact, if your concern is the number of pubkey-exposed, “vulnerable” coins currently outstanding, you should seek to make migration as easy and expeditious as possible. Allowing for the current standard (bare secp256k1) alongside the new stuff makes the move to “PQAI safety” easier – and importantly would result in basically immediate rough consensus over this fairly consequential change to Bitcoin.

I don’t see much value in accelerating a migration if a significant portion of the ecosystem ends up continuing to rely solely on secp256k1.

If we’re comfortable relying on users to maintain good public key hygiene, monitor cryptographic developments and take individual responsibility for the risks they’re exposed to, why is there such urgency to migrate in the first place? Following that logic, users could continue using existing output types and, if necessary, attempt to migrate through private transaction submission directly to miners.

I understand that this comes at the cost of not having a SHRINCS fallback, which is a genuine benefit of your proposal. But my concern remains that individual risks taken at scale can have consequences for everyone, including those who made entirely different choices.

-------------------------

gmaxwell | 2026-12-21 21:42:25 UTC | #57

[quote="jonasschnelli, post:51, topic:3835"]
whereas honest, fee-minimizing wallets will rationally default to standalone k1

[/quote]

Where are these fee minimizing wallets? are they in the room with us right now? :stuck_out_tongue:

wallets pretty uniformly massively overpay fees, core is among the best in efficient mode and yet it's habitually recommending 5x to 10x the fee necessary for the \_next block\_ when set to 10 block target-- the cause is obvious, users pay the fees while developers get flak for stuck transactions.

This is a lot of speculation to justify removing optional functionality which is desired and can could be reasonably used... not every output is some precious life savings cold wallet that demands better than 80 bits of security.

We live in a world where the most respected hardware wallet companies can't manage to generate seeds or nonces securely, in spite of decades of BIP specs full of warnings.  But what drives that is that these are invisible and largely undetectable failures.   Focusing on using bare k1 when it would be inappropriate and detrimental is obsessing over a small concern because it's a thing people feel like they can control, even though it's completely dominated by considerations we can't tell.    If something like hashstone is deployed, loss will come not someone using k1 when that wasn't really what they wanted.  It'll come from nonces being computed insecurely, private keys being computed insecurely, reuse of stateful shrincs, etc.

and it'll come from people failing to upgrade at all because the upgrade got unnecessarily mired in drama because of people who put too much weight on controlling the actions of others to just get the tools into peoples hand and let everyone else-- who all happen to know a thing or two as well-- take care of themselves and their friends/customers/etc.    It's penny wise and pound foolish to limit functionality to at best make a dubious improvement to risk's that are dwarfed by things that we can't control.

If anything -- the potential for someone to make a deceptive footgun wallet that makes people think they're secure against recent and anticipated advances but really gives them just k1 is useful because the same irresponsible morons would just as well generate the wallet seed/nonce from a timestamp seeded PRNG,  and people would be protected by their opportunity to screw up in a way that's actually visible. :slight_smile:

The kind of logic avoiding the functionality would have refused to add CLTV/CSV because they enable payment channels, which carry their own risks and predictably will result in some funds loss (as they have). ... actually it's even worse: CLTV/CSV took real engineering work and came with some procedurally induced risk to the ecosystem... but in this case it's withholding the functionality that adds complexity to the proposals if anything does.

Difference uses have different security requirements, and we're in a particular period of uncertainty at the moment. That's a time for flexibility and avoiding any presumption that anyone knows whats best in the future much less what's best for a stranger.

If people are given less secure options, warned against them-- and they choose to use them no one will hold that against the Bitcoin system or at least no one that doesn't have an axe to grind and wasn't just looking for an insult to lob.  Funds lost to transaction fees are at least as real as funds lost to fantastic cryptographic attacks-- and with a system where the most secure signatures are 8kb and N\*8-kb for thresholds, the prospect of astronomical transaction fees is very real.  But no one in these discussions is demanding the \*choice\* to use huge signatures be withheld due to potential (even likely) ecosystem effects.  No one is demanding that r1 could only be used with k1 (due to the potential of unknown or engineered weaknesses that impact one and not the other) even though they'd be right to do so under the framework that everyone gets a say in everyone elses security.

In all likelihood I think wallet developers will tend to over-secure (e.g. recommend k1+r1 or even exclusive use of hash based signatures) for the same reason wallets tend to overpay fees, to the extent they vary from recommendations at all.  The cost of too much is on the user, while the cost of to little will tend to get heaped on the software author (unless they recommended against it).   But even if they don't over-secure people can always be warned off of solutions that don't meet their security needs, the same as they are now based on 100 other considerations.  Sometimes the advice will even be good.

-------------------------

Specter1 | 2026-12-21 21:47:37 UTC | #58

[quote="gmaxwell, post:57, topic:3835"]
Where are these fee minimizing wallets? are they in the room with us right now? :stuck_out_tongue:

wallets pretty uniformly massively overpay fees, core is among the best in efficient mode and yet it’s habitually recommending 5x to 10x the fee necessary for the \_next block\_ when set to 10 block target-- the cause is obvious, users pay the fees while developers get flak for stuck transactions.

[/quote]

I think there’s a difference between overpaying for a faster confirmation and choosing a spending path that permanently increases the size of your transactions.

If SHRINCS sees significant adoption, the additional demand for block space could put considerable upward pressure on fees. And fees don’t necessarily increase linearly as blocks fill up.

At that point, faced with several spending options supported by both the protocol and their wallet, which one do you think users will increasingly gravitate towards?

I’ll let you guess.

> It’ll come from nonces being computed insecurely, private keys being computed insecurely, reuse of stateful shrincs, etc.

I agree that insecure nonce generation, poor seed generation and SHRINCS state management are serious concerns. But wouldn’t the sooner we start migrating away from standalone secp256k1, the stronger the incentive for wallet developers to properly implement, audit and maintain P-521 and SHRINCS?

If standalone secp256k1 remains the cheapest and easiest option to implement in P2MR, what incentive do wallet developers have to invest substantial resources in getting the alternatives right, particularly if users continue to favour lower fees? I’d rather deal with these implementation risks now than in the middle of a crisis.

> Focusing on using bare k1 when it would be inappropriate and detrimental is obsessing over a small concern because it’s a thing people feel like they can control, even though it’s completely dominated by considerations we can’t tell.

How is continued reliance on standalone secp256k1 a minor concern when uncertainty around its security is precisely what prompted this whole migration in the first place?

> and it’ll come from people failing to upgrade at all because the upgrade got unnecessarily mired in drama because of people who put too much weight on controlling the actions of others to just get the tools into peoples hand and let everyone else-

That’s a perfectly legitimate position. But many other Bitcoin users are equally unwilling to accept the possibility that the security and value of their own holdings could be undermined by millions of users adopting a spending option that may be perfectly reasonable for a small minority of experienced users, but which others may assume is safe without understanding the conditions under which it actually is.

Why should their concerns carry any less weight in a discussion about consensus rules?

As I’ve said before, I think Bitcoin should be designed with the needs of the vast majority of its users in mind. We should be particularly careful about accommodating niche use cases that risk giving millions of ordinary users a false sense of security.

I mean this with no disrespect, but I think some of us need to step outside our bubble of Bitcoin developers and advanced users with 15 years of experience and spend some time talking to the average Bitcoin user. Many are nowhere near following the discussions we’re having here, let alone understanding what a public key is and the implications of exposing it.

-------------------------

Specter1 | 2026-12-21 21:55:14 UTC | #60

[quote="shinobi, post:59, topic:3835"]
Then they don’t understand Bitcoin, and they should sell their coins.

[/quote]

Will users be explicitly warned that the protection offered by a SHRINCS fallback in the event of a secp256k1 break depends on keeping their secp256k1 public keys undisclosed? Or are we going to leave that part out?

And if your answer is that they should educate themselves, do you know every component in your car and how reliable it is, or do you trust the manufacturer to have done that work before selling it to you?

Many people buying Bitcoin place a similar degree of trust in the protocol and the wallets they use. Expecting every Bitcoin user to have an in-depth understanding of the underlying cryptography is hardly realistic.

Should they all sell their coins too?

-------------------------

conicalflask | 2026-12-21 22:03:23 UTC | #61

[quote="Specter1, post:58, topic:3835"]
At that point, faced with several spending options supported by both the protocol and their wallet, which one do you think users will increasingly gravitate towards?

I’ll let you guess.

[/quote]

Ok, so users will choose lower fees over security?

Say we don't include the option of secp256k1-only spend paths in p2mr. Why would those same users not just stay on/go back to p2tr and p2wpkh?

This would *lower* their security against the threats you're worried about vs p2mr with a secp256k1-only path, because they would have no alternate SHRINCS (or P521) spend path.

-------------------------

Specter1 | 2026-12-21 22:06:36 UTC | #62

[quote="conicalflask, post:61, topic:3835"]
Ok, so users will choose lower fees over security?

Say we don’t include the option of secp256k1-only spend paths in p2mr. Why would those same users not just go back to p2tr and p2wpkh?

This would *lower* their security against the threats you’re worried about vs p2mr with a secp256k1-only path, because they would have no alternate spend path.

[/quote]

Imagine you’re a new Bitcoin user setting up your first wallet. You’re presented with three options: SHRINCS, P-521 and secp256k1 labelled “Low fees” much like in the mockup Nunchuk recently shared of what their post-quantum wallet interface could look like.

Wouldn’t you reasonably assume that if your wallet offers that option, it’s considered safe to use?

Now imagine how much more attractive that option becomes during periods of high fees, particularly if SHRINCS adoption puts additional pressure on block space.

By asking whether users will choose lower fees over security, aren’t you already acknowledging that there’s a security tradeoff here?

> Why would those same users not just go back to p2tr and p2pkh?

Some undoubtedly would. But I think there’s a meaningful difference between choosing the cheapest option within a newly recommended address type and deliberately switching back to a legacy one.

I would expect most wallets to eventually default to the new output type when creating a wallet, particularly as demand for P-521 and SHRINCS grows. Wallet developers would also have a strong incentive to avoid defaulting to older output types that offer no alternative spending path in the event of a secp256k1 break.

P-521 alone would indeed be more expensive than secp256k1, but as discussed earlier, the difference in total transaction fees is considerably smaller than the difference in signature sizes might suggest. I think that’s a reasonable premium to pay for the additional security margin.

-------------------------

moonsettler | 2026-12-21 22:06:06 UTC | #63

[quote="conicalflask, post:61, topic:3835"]
Ok, so users will choose lower fees over security?
[/quote]

Anyone would choose lower fees when there is zero indication that 10000 times bigger piles are attacked.

-------------------------

gmaxwell | 2026-12-21 22:13:43 UTC | #64

[quote="shinobi, post:59, topic:3835"]
Then they don’t understand Bitcoin, and they should sell their coins.

[/quote]

A bit harsh stated like that-- but making a wallet safe for clueless people is the task of wallets for those audiences, and that's enabled by providing the creators of those wallets with options and the a task for the ecosystem that recommends them.  It's absolutely not a task that can be done by the protocol because there are far more ways for them to screw up outside of the protocol.


If you suppose that the ecosystem will be unable to direct these users to wallets that will meet their needs then all hope for them is lost, and that audience should-- in fact-- take Shinobi's advice!  After all, if we cannot keep a group of users largely off bad wallets that foist poor tradeoffs onto them then we certainly can't keep them off wallets that would rob them outright (yet another more likely threat than whats discussed here).

-------------------------

Specter1 | 2026-12-21 22:13:32 UTC | #65

[quote="moonsettler, post:63, topic:3835"]
Anyone would choose lower fees when there is zero indication that 10000 times bigger piles are attacked.

[/quote]

What if a significant part of the work can be precomputed? In an extreme scenario, an attacker could potentially compromise a large number of UTXOs, including relatively small ones, within a very short period of time, leaving little to no warning for anyone else.

And what if the attacker’s objective isn’t financial gain, but rather to undermine confidence in Bitcoin itself?

Why should we assume that larger holders will serve as an early warning system for everyone else?

-------------------------

Specter1 | 2026-12-21 22:20:46 UTC | #66

[quote="gmaxwell, post:64, topic:3835"]
A bit harsh stated like that-- but making a wallet safe for clueless people is the task of wallets for those audiences, and that’s enabled by providing the creators of those wallets with options and the a task for the ecosystem that recommends them. It’s absolutely not a task that can be done by the protocol because there are far more ways for them to screw up outside of the protocol.

[/quote]

Would you consider Nunchuk a bad wallet? Because this is what they recently proposed:

![HZ_1xV9a8AAZxg2|666x500](upload://iRUArCcXElPCvJKo4OtEon1wNsz.jpeg)

If I’m an ordinary Bitcoin user and a reputable wallet offers me a “low fees” option, why wouldn’t I assume it’s safe to use? I’d be much more comfortable with that approach if every wallet displayed a clear warning explaining the risks of public key exposure alongside the “Low fees” label. But how confident are you that they will?

And why is it necessarily the wallet’s job to educate millions of users about the risks of something we’re explicitly choosing to include in a new output type?

Wallet developers themselves could reasonably assume that if we went through the trouble of designing a new output type over concerns about secp256k1 and still included it as a standalone option, we must consider it sufficiently safe to use.

Aren’t we just moving the problem from the protocol to the wallets?

-------------------------

gmaxwell | 2026-12-21 22:23:46 UTC | #67

[quote="Specter1, post:65, topic:3835"]
And what if the attacker’s objective isn’t financial gain, but rather to undermine confidence in Bitcoin itself?

[/quote]

then they can just reorg the crap out of bitcoin and  double-spend against merchants, etc.  Bitcoin has a hard dependency on economic security.  Obviously it's good to minimize when it's cheap to do so, but it can't be escaped.  Attacks that have a marginal cost many time the value of outputs may be a risk that some frequent transactors may choose to take-- just as people choose to take similar risks with the livelyness, online hot funds, and massive software surface increases  requirements of lightning in exchange for lower transaction costs (or routing income).

maybe they will sometimes make \*bad\* decisions-- but that isn't really your concern. If people were not allowed to make decisions that other's considered obviously bad then bitcoin would not exist!  Because in the beginning (and maybe still today!) most people consider it to be a very bad idea that will make people lose whatever they put into it.  I'm grateful many people didn't listen, but especially grateful that they had the \*choice\* available to not listen.

[quote="Specter1, post:66, topic:3835"]
Aren’t we just moving the problem from the protocol to the wallets?

[/quote]

We all share the same protocol, we all don't have to share the same wallet software.  This is a critical distinction.

As far as the advice-- it says its 'for everyday spends' -- maybe it's not disclosed well enough but what business do we have worrying if someone loses $50 to some fantastic attack when the alternative would be losing it even more assuredly to fees?

-------------------------

Specter1 | 2026-12-21 22:22:54 UTC | #68

At what point does an individual risk become a systemic one? Or do you believe that no amount of individual exposure to a potential secp256k1 break could constitute a systemic risk to Bitcoin?

-------------------------

moonsettler | 2026-12-21 22:25:18 UTC | #69

[quote="Specter1, post:65, topic:3835"]
Why should we assume that larger holders will serve as an early warning system for everyone else?
[/quote]

I'm telling you how people will make their decision when they choose how to spend if there is spend time optionality. It's entirely possible that 3 years from now we look back and laugh about the current panic.

-------------------------

Specter1 | 2026-12-21 22:26:50 UTC | #70

[quote="gmaxwell, post:67, topic:3835"]
As far as the advice-- it says its ‘for everyday spends’ – maybe it’s not disclosed well enough but what business do we have worrying if someone loses $50 to some fantastic attack when the alternative would be losing it even more assuredly to fees?

[/quote]

It’s not just about the amount lost, it’s also about confidence in Bitcoin.

What makes you think people will limit themselves to $50? If they’ve been using that wallet for years without any issues, what’s stopping them from gradually keeping larger amounts in it?

And even if it were only $50 per user, imagine millions of users losing their funds within a very short period of time, potentially without any meaningful advance warning.

Do you really think the rest of the world would look at that and conclude that those users simply made a poor individual choice, rather than question the security of Bitcoin itself?

How much is that freedom of choice worth if exercising it at scale ends up undermining confidence in the very system that makes it possible?

-------------------------

conicalflask | 2026-12-21 22:41:29 UTC | #71

[quote="Specter1, post:62, topic:3835"]
Imagine you’re a new Bitcoin user setting up your first wallet. You’re presented with three options: SHRINCS, P-521 and secp256k1 labelled “Low fees” much like in the mockup Nunchuk recently shared of what their post-quantum wallet interface could look like.

[/quote]

If Nunchuk want to offer secp256k1 as a 'low fees' option, nothing you do short of disabling sends to secp256k1-secured address formats (read: all formats other than p2mr) will stop them doing so. If you think that's a problem, recommend people not use their hardware.

> By asking whether users will choose lower fees over security, aren’t you already acknowledging that there’s a security tradeoff here?

There is a security tradeoff. Whether or not it's a *meaningful* one remains to be seen. For users who are scared of CRQCs or AI weakening EC, and who can't prevent premature pubkey exposure, my recommendation will be SHRINCS or P521 as a primary spend-path depending on what, exactly, they're trying to hedge against (I'll be recommending a SHRINCS fallback for everyone).

For users who are capable of preventing premature pubkey exposure, nothing as yet suggests that secp256k1 is no longer an option (frankly, if that happens, P521 is very likely to be at risk for those users who can't prevent pubkey exposure, and quite, though less likely to be at risk in general).

Everything is a security tradeoff. What matters is your risk model, and what you're willing to spend (in time and/or fees) to defend against it. I'm personally skeptical that secp256k1 is at serious risk today. My personal opinion doesn't change what I'd recommend to others who don't share that view, nor will I attempt to deny you the option of an alternate signing mechanism, despite the fact you might end up increasing my costs in doing so.

> But I think there’s a meaningful difference between choosing the cheapest option within a newly recommended address type and deliberately switching back to a legacy one.

That doesn't seem to be borne out by how people are using Bitcoin today.

> I would expect most wallets to eventually default to the new output type when creating a wallet, particularly as demand for P-521 and SHRINCS grows.

If demand for P-521 and SHRINCS is growing, wallets can default to them regardless of whether secp256k1 is an option in p2mr. If you're worried about wallet defaults, define defaults in the BIP for a wallet to be considered BIP XXX compliant.

> P-521 alone would indeed be more expensive than secp256k1, but as discussed earlier, the difference in total transaction fees is considerably smaller than the difference in signature sizes might suggest. I think that’s a reasonable premium to pay for the additional security margin.

You get to choose what you believe is a reasonable premium to pay for the additional security margin *for yourself*. Other people will make their own choice. You can't stop them making one you don't like.

-------------------------

gmaxwell | 2026-12-21 22:30:38 UTC | #72

[quote="Specter1, post:68, topic:3835, full:true"]
At what point does an individual risk become a systemic one? Or do you believe that no amount of individual exposure to a potential secp256k1 break could constitute a systemic risk to Bitcoin?

[/quote]

No amount of risk that a user understood and voluntarily chose is a systematic risk, and restricting the protocol is the wrong move to solve an education problem.  No matter what any of us do, users can always choose to eat the suppository in spite the big red notice.

[quote="moonsettler, post:69, topic:3835"]
spend time optionality

[/quote]

Though the text there doesn't suggest there would be an r1 option and the wallet should be encouraged otherwise to preserve spend time choice, if there is already a shrincs branch it would be free to include an r1 option under the same branch.

-------------------------

Specter1 | 2026-12-21 22:30:42 UTC | #73

[quote="moonsettler, post:69, topic:3835"]
I’m telling you how people will make their decision when they choose how to spend if there is spend time optionality. It’s entirely possible that 3 years from now we look back and laugh about the current panic.

[/quote]

I’d much rather be laughing about how overly cautious we were three years from now than regretting a decision that turned out to have systemic consequences.

If we leave standalone secp256k1 out of P2MR for now and the concerns turn out to be unfounded, we can always revisit its inclusion once we have more information, potentially as early as next year.

Doing the opposite and trying to reverse course once millions of users have adopted it would be considerably more difficult.

I’m willing to accept a little less flexibility today if it improves Bitcoin’s chances of surviving a worst-case scenario tomorrow.

-------------------------

gmaxwell | 2026-12-21 22:34:19 UTC | #74

well mandating k1+r1+stateful shrincs would "maximize its chances" then if you're presuming large thefts that users opted into are a fatal risk to bitcoin (not a position I hold)... ISTM that you care about flexibility you intend to use while disregarding the choices of others.  I say better to for all to mind their own business.

-------------------------

Specter1 | 2026-12-21 22:36:11 UTC | #75

[quote="gmaxwell, post:72, topic:3835"]
No amount of risk that a user understood and voluntarily chose is a systematic risk, and restricting the protocol is the wrong move to solve an education problem.  No matter what any of us do, users can always choose to eat the suppository in spite the big red notice.

[/quote]

Whether a risk is systemic depends on its consequences, not on whether the individuals taking it understood and voluntarily accepted it.

Millions of people can individually understand and voluntarily accept the same risk without necessarily understanding or consenting to its collective consequences.

If a substantial portion of Bitcoin’s supply were compromised, do you believe the economic consequences would be confined to those who voluntarily accepted that risk?

And how do we know that users have actually understood the risk they’re taking? Can you guarantee that every wallet will clearly explain it to them beforehand?

Are we going to spend the next decade policing wallet implementations instead of addressing this particular risk once at the protocol level?

> No matter what any of us do, users can always choose to eat the suppository in spite the big red notice.

As for the suppository analogy, even if millions of people swallowed their suppositories, it wouldn’t affect the health of those who used them correctly.

-------------------------

Specter1 | 2026-12-21 22:40:03 UTC | #76

[quote="gmaxwell, post:74, topic:3835, full:true"]
well mandating k1+r1+stateful shrincs would “maximize its chances” then if you’re presuming large thefts that users opted into are a fatal risk to bitcoin (not a position I hold)… ISTM that you care about flexibility you intend to use while disregarding the choices of others. I say better to for all to mind their own business.

[/quote]

That would be fine if we were all operating in isolation. But we share the same protocol, and decisions that benefit you individually may have consequences for me and vice versa.

If I’m taking an interest in what you consider your own business, perhaps it’s because the consequences of your choices could become my business too.

I’m a strong believer in people being free to take whatever risks they want, as long as the consequences remain theirs

-------------------------

moonsettler | 2026-12-21 22:41:56 UTC | #77

[quote="Specter1, post:73, topic:3835"]
If we leave standalone secp256k1 out of P2MR for now and the concerns turn out to be unfounded, we can always revisit its inclusion once we have more information, potentially as early as next year.
[/quote]

NACK

[quote="Specter1, post:73, topic:3835"]
Doing the opposite and trying to reverse course once millions of users have adopted it would be considerably more difficult.
[/quote]

No need to panic. There is a need to educate instead. Anyone could use broken contracts today. Anyone could use 64 bit private keys or weak nonces. That is no concern for a protocol developer.

[quote="Specter1, post:73, topic:3835"]
I’m willing to accept a little less flexibility today if it improves Bitcoin’s chances of surviving a worst-case scenario tomorrow.
[/quote]

NACK

-------------------------

shinobi | 2026-12-21 22:43:16 UTC | #78

[quote="Specter1, post:60, topic:3835"]
Will users be explicitly warned that the protection offered by a SHRINCS fallback in the event of a secp256k1 break depends on keeping their secp256k1 public keys undisclosed? Or are we going to leave that part out?

And if your answer is that they should educate themselves, do you know every component in your car and how reliable it is, or do you trust the manufacturer to have done that work before selling it to you?

Many people buying Bitcoin place a similar degree of trust in the protocol and the wallets they use. Expecting every Bitcoin user to have an in-depth understanding of the underlying cryptography is hardly realistic.

Should they all sell their coins too?

[/quote]

If you think that how *other people* secure *their money* is any of your business or concern, then you do not understand Bitcoin. If you think you are entitled to dictate how other people *secure their own money* you do not understand Bitcoin. 

Go ahead and sell it.

-------------------------

Specter1 | 2026-12-21 22:45:35 UTC | #79

[quote="moonsettler, post:77, topic:3835"]
NACK

[/quote]

Could you elaborate on why?

> No need to panic. There is a need to educate instead. Anyone could use broken contracts today. Anyone could use 64 bit private keys or weak nonces. That is no concern for a protocol developer.

There’s a difference between someone deliberately choosing to use a 64 bit private key and an ordinary user setting up a reputable wallet that generates a P2MR address with a standalone secp256k1 spending path by default, without explaining what precautions are necessary for the SHRINCS fallback to actually protect their funds in the event of a break.

How can we call that an informed, voluntary risk?

Especially when protecting users against that very scenario is the whole reason we’re discussing this upgrade in the first place.

-------------------------

moonsettler | 2026-12-21 22:48:41 UTC | #80

[quote="Specter1, post:79, topic:3835"]
There’s a difference between someone deliberately choosing to use a 64 bit private key and an ordinary user setting up a reputable wallet that generates a P2MR address with a standalone secp256k1 spending path by default, without explaining what precautions are necessary for the SHRINCS fallback to actually protect their funds in the event of a break.
[/quote]

No there is actually no difference, the wallets were insecure (either by incompetence or on purpose), people lost funds, we made fun of them, or told them we are sorry for their losses.

-------------------------

Specter1 | 2026-12-21 22:49:08 UTC | #81

[quote="shinobi, post:78, topic:3835"]
If you think that how *other people* secure *their money* is any of your business or concern, then you do not understand Bitcoin. If you think you are entitled to dictate how other people *secure their own money* you do not understand Bitcoin.

Go ahead and sell it.

[/quote]

You’re taking your own experience and generalising it to everyone else.

If users knowingly chose a standalone secp256k1 leaf in P2MR, fully understanding that poor public key hygiene could leave them with little additional protection over existing output types in the event of a break, I wouldn’t have much of an objection.

If you could assure me that wallets would clearly explain those risks before users made that choice, I’d be perfectly happy to reconsider my position.

But once again, you’re assuming that ordinary Bitcoin users understand what they’re doing to the same extent you do.

I have no issue with people knowingly taking risks with their own money. My question is how confident you are that they’ll even know they’re taking them.

-------------------------

Specter1 | 2026-12-21 22:50:40 UTC | #83

[quote="moonsettler, post:80, topic:3835"]
No there is actually no difference, the wallets were insecure (either by incompetence or on purpose), people lost funds, we made fun of them, or told them we are sorry for their losses.

[/quote]

The difference is that nobody is seriously proposing 64-bit private keys as a legitimate feature of a Bitcoin upgrade.

Here, we’re explicitly discussing whether to include a spending option that even its proponents acknowledge requires specific precautions to remain safe in the event of a break.

If a reputable wallet offers that option without adequately explaining those precautions, are we really going to tell millions of users that we’re sorry for their losses and move on?

-------------------------

cmd | 2026-12-21 22:53:08 UTC | #84

I support hashstone, and opt-in tripwires. I do not support waystone, or the exclusion of secp256k1.

There is zero proof that 256k1 will break soon, however there is some evidence that quantum computation may compromise ECC in the future, and exposed public keys would be the first targets.

Taproot developers have been discussing this problem for several years, and some have contributed to P2MR before waystone was a proposal.

I do not understand why the waystone team believes taproot users are not allowed an easy migration path to a quantum-resistant output type, or access to a hash-based signature scheme.

It is mind-boggling that, based entirely on rumors and with **zero** evidence, we are being gate-kept from these upgrades, and given an all-or-nothing ultimatum: convert to 521r1, or stay behind on a quantum-weak output type.

The waystone team says that they have not been "briefed", yet it is incredibly suspicious how your team is deciding which ECC break scenarios are credible, and which are not. A break in ECC could mean the mempool is still safe, it could also mean 521r1 is completely broken.

I have not seen any credible argument to gate-keep P2MR and SHRINCS, and force taproot users to upgrade to 521r1. Many users are speaking out against this, especially outside of this forum. It is causing a rift in the community that doesn't need to exist.

If you force taproot users to upgrade to 521r1, many will not, and you risk further damage to Bitcoin in the event that long-exposure attacks become possible (the *only* scenario with any actual proof).

-------------------------

conicalflask | 2026-12-21 22:52:36 UTC | #85

[quote="Specter1, post:79, topic:3835"]
without explaining what precautions are necessary for the SHRINCS fallback to actually protect their funds in the event of a break.

[/quote]

It should be explained to them. That's the 'need to educate'. You keep bringing up Nunchuk, I wonder whether you're assuming that everybody here approves of their mockup? I don't, but then I've never been a fan of off-the-shelf signing solutions.

[quote="Specter1, post:83, topic:3835"]
Here, we’re explicitly discussing whether to include a spending option that even its proponents acknowledge requires specific precautions to remain safe in the event of a break.

[/quote]

Specific precautions would be required to remain safe on P521 in the event of a break, too. The same ones, in fact.

-------------------------

moonsettler | 2026-12-21 22:53:07 UTC | #86

[quote="Specter1, post:83, topic:3835"]
Here, we’re explicitly discussing whether to include a spending option that even its proponents acknowledge requires specific precautions to remain safe in the event of a break.
[/quote]

And herein lies the real problem. They are wrong about that.

-------------------------

Specter1 | 2026-12-21 22:55:16 UTC | #87

[quote="conicalflask, post:85, topic:3835"]
It should be explained to them. That’s the ‘need to educate’. You keep bringing up Nunchuk, I wonder whether you’re assuming that everybody here approves of their mockup? I don’t, but then I’ve never been a fan of off-the-shelf signing solutions.

[/quote]

Given the urgency surrounding this migration, do we realistically have time to educate millions of Bitcoin users about public key exposure and the precautions they need to take?

> Specific precautions would be required to remain safe on P521 in the event of a break, too. The same ones, in fact.

Sure, if P-521 itself were broken, the same precautions would apply. But the whole point of P-521 is to offer a relatively inexpensive alternative to SHRINCS while potentially buying us additional time to migrate if k1 becomes vulnerable first.

-------------------------

Specter1 | 2026-12-21 22:56:28 UTC | #88

[quote="moonsettler, post:86, topic:3835"]
And herein lies the real problem. They are wrong about that.

[/quote]

Could you clarify what exactly you think they’re wrong about?

-------------------------

moonsettler | 2026-12-21 22:57:56 UTC | #89

[quote="Specter1, post:88, topic:3835"]
Could you clarify what exactly you think they’re wrong about?
[/quote]

They are wrong about pushing a huge UX drift in such a short order. As opposed to adding like extra 12 vbytes (doable in script today) to keep the classical security assumptions about public keys and script details being exposed.

-------------------------

gmaxwell | 2026-12-22 02:16:32 UTC | #90

I suspect the public discourse on all this is tainted by a clash between two minority groups:

1. people and businesses that are stuck coping and defending short term market price by downplaying concerns of K1's security and overplaying the practical effect of mitigation like trying to conceal the pubkey purely because they literally have no other option than using k1 at the moment. -- it's the best they can do right now, no surprise some people are committed to the position that it's enough!

2. People who are anxious and are catastophizing concerns about k1 security in ways that actively contradict the best available information and if anything are wildly pessimistic without supporting justification and overly dismissive of techniques that likely provide some benefit for some users (e.g. avoiding reuse, breaking up larger outputs, and avoiding pubkey disclosure where not needed), partially in an attempt to compensate for the exaggerations of the other group. ...and maybe a bit because prime field ECC security story was very stable for atypically long some people have just never really experienced a cryptosystem break/weakening before.

Everyone should keep in mind all these discussions (here and in the twit verse) are tiny little bubbles, and won't be representative of behavior in a bigger audience or when people actually have choices available for how they secure their coins.

Both sides of this are fatiguing people, creating unnecessary political risk, and potentially slowing deployment of new choices which essentially everyone wants to have.

To the first: Stop selling, insisting k1 is safe is making *this* audience more afraid of it. To the second: have some faith. Bitcoin doesn't work if most of the people  are idiots most of the time, we can give people choices and it will be okay.. and if it's not it was doomed to begin with. :slight_smile:

-------------------------

Specter1 | 2026-12-21 23:25:47 UTC | #91

[quote="gmaxwell, post:90, topic:3835"]
1. People who are anxious and are catastophizing concerns about k1 security in ways that actively contradict the best available information and if anything are wildly pessimistic without supporting justification and overly dismissive of techniques that likely provide some benefit for some users (e.g. avoiding reuse, breaking up larger outputs, and avoiding pubkey disclosure where not needed), partially in an attempt to compensate for the exaggerations of the other group.

[/quote]

I broadly agree with you. What I’ve been trying to get across throughout these discussions is that the consequences of being wrong on either side are very different.

If those advocating continued reliance on standalone secp256k1 are wrong, the worst-case scenario could be existential for Bitcoin.

If we’re being overly cautious, we may end up paying slightly higher fees, giving up some flexibility and spending time on a migration that turned out to be premature. And even then, we’d have done much of the work towards an eventual post-quantum migration. We could even revisit adding standalone secp256k1 to P2MR if this all turns out to be a nothingburger.

Of course, rushing a poorly reviewed upgrade carries risks of its own, but I have a lot of confidence in the developers working on it and the wider Bitcoin community reviewing their work in parallel.

There’s a reason Bitcoiners tend to be paranoid. Bitcoin doesn’t always give you a second chance. We’re no longer in 2010, when the ecosystem was small enough to recover from things that would be considerably harder to deal with today. A catastrophic loss of confidence in Bitcoin could take a generation to recover from, if we ever recover at all.

I don’t think the worst-case scenario is necessarily the most likely one. I’d just rather be looking back in three years and laughing at how paranoid we were.

That’s ultimately why I favour Waystone.

-------------------------

darioAnongba | 2026-12-21 23:28:05 UTC | #92

I think this post summarised well the current state of the discourse and I stand by it.

"Have some faith", let people choose freely and they might surprise you.

-------------------------

Specter1 | 2026-12-21 23:30:54 UTC | #93

[quote="darioAnongba, post:92, topic:3835"]
“Have some faith”, let people choose freely and they might surprise you.

[/quote]

I’d love to be pleasantly surprised, but the data we have on public key exposure and address reuse gives me little reason to expect that.

What makes you think people will fundamentally change their behaviour, assuming they’re even aware of the risks we’re discussing here?

And even if they do, how confident are you that they won’t gradually fall back into old habits after a few years without anything happening?

Maybe I’m being pessimistic, or maybe I’m just being realistic. Either way, I think a healthy dose of paranoia is part of how Bitcoin survives in the long run.

-------------------------

conicalflask | 2026-12-21 23:34:52 UTC | #94

> Given the urgency surrounding this migration, do we realistically have time to educate millions of Bitcoin users about public key exposure and the precautions they need to take?

Maybe, maybe not. It doesn't really matter. I'll say it one more time: I'm perfectly fine with recommending people who are worried that secp256k1 might be dangerously weakened use something else. I'm perfectly fine with pressuring wallets to default to that something else. What I'm not fine with is attempting to coerce people into changing signing schemes for unrelated upgrades which provide actual, real benefits to them both in the current context, and outside of it (p2mr, and fallback signing algos).

Unnecessarily exposing public keys unnecessarily increases risk, especially when an alternate spending condition is on the table.

There are scenarios where sharing public keys is necessary (eg: Lightning). There are scenarios where sharing public keys makes things significantly easier (eg: multiparty multisig). The vast majority of public key exposure is due to bad practice which has been bad practice forever.

Address reuse is bad practice, and we should be educating people and designing wallets to minimize it as much as we can.

Sharing xpubs unnecessarily is bad practice (go re-read the 'Implications' section of BIP32), and we should be educating people and designing wallets to minimize it as much as we can. xpubs are also *not an option* for most PQ schemes, and so if you are concerned about CRQCs, we'll need to reduce dependence on them regardless.

Signing arbitrary messages with Bitcoin keys to 'prove' ownership of coins, or an address, does not prove ownership of coins, or an address, and as such is unnecessary risk.

-------------------------

Specter1 | 2026-12-21 23:39:51 UTC | #95

[quote="conicalflask, post:94, topic:3835"]
What I’m not fine with is attempting to coerce people into changing signing schemes for unrelated upgrades which provide actual, real benefits to them both in the current context

[/quote]

If you consider secp256k1 sufficiently safe, what’s stopping you from continuing to use existing output types?

Presumably, one of the main reasons you want standalone secp256k1 in P2MR is precisely because you acknowledge the possibility that you might need to spend through a SHRINCS fallback someday.

Given that uncertainty, why would we make secp256k1 the cheapest and most familiar spending option in the new output type, knowing how attractive that would be to both wallet developers and users?

We’ve already seen Nunchuk’s mockup advertising it as the “Low fees” option. Now imagine how much more attractive that becomes if widespread SHRINCS adoption puts significant pressure on block space. Transaction fees don’t necessarily increase linearly with demand.

We’ve already seen how much wallet defaults influence adoption with Taproot. More than five years after activation, many wallets still don’t offer it as the default when creating a new wallet. Taproot accounts for less than 1% of the BTC held in the UTXO set.

Why should we expect wallet defaults to be any less influential this time around?

At what point does an option intended to give experienced users additional flexibility become the default choice for millions of ordinary users?

-------------------------

moonsettler | 2026-12-21 23:45:05 UTC | #96

[quote="Specter1, post:95, topic:3835"]
Given that uncertainty, why would we make secp256k1 the cheapest and most familiar spending option in the new output type, knowing how attractive that would be to both wallet developers and users?
[/quote]

Can't believe I read that... That is precisely why it should be added.

-------------------------

xstoicunicornx | 2026-12-21 23:49:29 UTC | #97


[quote="Specter1, post:95, topic:3835"]
If you consider secp256k1 sufficiently safe, what’s stopping you from continuing to use existing output types?

[/quote]

No one is arguing that secp256k1 is sufficiently safe. Its disingenuous to pretend that you think this is the argument being made.

[quote="Specter1, post:95, topic:3835"]
Given that uncertainty, why would we make secp256k1 the cheapest and most familiar spending option in the new output type, knowing how attractive that would be to both wallet developers and users?

[/quote]

Why would we *REMOVE* such a convenient spending option prematurely? What if secp256k1 doesn't break for 10 more years? What if it never costs less than $1M to execute the attack?

Bitcoin incentives work because people are greedy. This is the same incentive we should rely on for people to use wallets that have properly implemented quantum protection. Otherwise we are introducing human judgement into governing how bitcoin should be used.

-------------------------

nick | 2026-12-21 23:49:26 UTC | #98

I agree with gmax.

What people use is actually what matters and a recommendation from core along with hashstone would likely have most wallets making sane choices.

It seems to be a good amount of work to do bare secp256k1 and say with a straight face you won’t have to worry about where your pubkeys have been later.

Those that yolo can win yolo prizes, but I have a feeling not many will, since this is literally money after all.

let them build the “I think this is a psyop but I want an out just in case” wallet.

-------------------------

Specter1 | 2026-12-21 23:50:21 UTC | #99

[quote="moonsettler, post:96, topic:3835"]
Can’t believe I read that… That is precisely why it should be added.

[/quote]

It’s attractive because it would be the cheapest option within the new output type. If it’s not offered there, how many ordinary users do you realistically expect to go out of their way to select an older address format, particularly if wallets no longer recommend those formats because they lack a SHRINCS fallback?

There’s a difference between choosing the cheapest option presented to you and actively seeking out a cheaper alternative.

-------------------------

xstoicunicornx | 2026-12-21 23:55:23 UTC | #100

[quote="Specter1, post:99, topic:3835"]
It’s attractive because it would be the cheapest option within the new output type.

[/quote]

Yes, we should want good/attractive options in the new output type. Why shouldn't users have a cheap option? Especially if it comes with alternate spending paths that allow spending via quantum secure schemes?

-------------------------


Specter1 | 2026-12-22 00:00:17 UTC | #101

[quote="xstoicunicornx, post:100, topic:3835"]
Yes, we should want good/attractive options in the new output type. Why shouldn’t users have a cheap option? Especially if it comes with alternate spending paths that allow spending via quantum secure schemes?

[/quote]

Because in the event of a secp256k1 break, the protection offered by that fallback depends on users maintaining good public key hygiene. And as on-chain data has repeatedly shown, that’s far from common practice across the Bitcoin ecosystem.

I feel like I’m repeating myself at this point. I’ve spent quite some time discussing both the benefits and drawbacks of allowing standalone secp256k1 in P2MR. I understand the appeal, but I think the potential consequences for Bitcoin as a whole outweigh those benefits.

-------------------------

xstoicunicornx | 2026-12-22 00:07:26 UTC | #102

[quote="Specter1, post:101, topic:3835"]
And as on-chain data has repeatedly shown, that’s far from common practice across the Bitcoin ecosystem.

[/quote]

I think you are aware that many large entities have recently been rapidly improving their behavior regarding maintaining good public key hygiene in light of the recent uncertainty. I think it is unfair to use historical data, which was produced in an entirely different environment, to predict how users will behave in the current environment.

-------------------------

MattCorallo | 2026-12-22 04:17:19 UTC | #103

[quote="gmaxwell, post:57, topic:3835"]
Where are these fee minimizing wallets? are they in the room with us right now? :stuck_out_tongue:

[/quote]

Let's ignore the "fee-minimizing wallets" for a moment - we've seen a *ton* of "I dont believe 256k1 can ever be cracked" comments this week, lots of *irrational* actors will use 256k1-only outputs, which is quite possibly worse as they're likely to give much less attention to carefully avoiding pubkey exposure (including the careful user education required for that).

[quote="gmaxwell, post:57, topic:3835"]
and it’ll come from people failing to upgrade at all because the upgrade got unnecessarily mired in drama

[/quote]

Sadly, the "public keys behind a hash is safe" meme took hold years ago - in the absence of any actual way to store Bitcoin in a quantum-secure manner people reasoned their way into thinking that hashed-public keys was a reasonable solution and now want nothing more than to double-down on their delusion.

I do not fear people not upgrading as more information comes out showing 256k1 is weak (or not upgrading if information comes out showing it is not weak, even better!), I fear people upgrading and being told they're safe without the level of precaution needed to rework the ecosystem around private public keys (e.g. a user copying their seed into another wallet which reveals their public key to a compromised server or their compromised laptop). Worse, in such a world the argument for freezer forks may well become stronger as no one can convincingly demonstrate the level of ecosystem risk in vulnerable coins.

-------------------------

MattCorallo | 2026-12-22 00:14:17 UTC | #104

[quote="Specter1, post:66, topic:3835"]
Would you consider Nunchuk a bad wallet? Because this is what they recently proposed:

[/quote]

If they ship that, then, yes, I'd consider them a bad wallet - only the last option ("Always SHRINCS") is meaningfully quantum-safe, making this an overt lie to their users :)

-------------------------

plutoshine | 2026-12-22 00:19:14 UTC | #105

I feel like I'm missing something important in this discussion. Why are the proponents of Hashstone so fixated in also including secp256k1 in their proposal when ancient output descriptors such as P2PK and P2PKH are still around, and the Waystone proposal will not deprecate them?

I mean, if you have such high confidence in secp256k1 you can continue using all the existing output descriptors based on it! In fact, if the fees were the same (I know they're not), would you be advising people that it's perfectly fine to be using P2PK in 2027?

-------------------------

Specter1 | 2026-12-22 00:26:24 UTC | #106

[quote="plutoshine, post:105, topic:3835"]
I mean, if you have such high confidence in secp256k1 you can continue using all the existing output descriptors based on it! In fact, if the fees were the same (I know they’re not), would you be advising people that it’s perfectly fine to be using P2PK in 2027?

[/quote]

Because they want a SHRINCS fallback in case something goes wrong. What I think they’re underestimating is how much that fallback depends on users keeping their secp256k1 public keys undisclosed.

And looking at the on-chain data on address reuse and public key exposure, I don’t see much reason to be confident that this will happen at scale.

-------------------------

shafemtol | 2026-12-22 00:36:30 UTC | #107

[quote="plutoshine, post:105, topic:3835"]
Why are the proponents of Hashstone so fixated in also including secp256k1 in their proposal when ancient output descriptors such as P2PK and P2PKH are still around, and the Waystone proposal will not deprecate them?
[/quote]
There are some conceivable practical reasons, e.g.:
- Using P2TR now, but don't want the ECC key directly exposed.
- Using P2PKH now, but want to be able to spend with a SHRINCS key in the future in case secp256k1 becomes insecure.

I posted [Stonehedge: secp256k1 on Waystone with spend-time-optional Tripwire](https://delvingbitcoin.org/t/stonehedge-secp256k1-on-waystone-with-spend-time-optional-tripwire/3838) as a potential solution to addressing the concerns from both sides of the discussion about standalone secp256k1, with the idea that the differences between the Hashstone and Waystone camps were all about these practical outcomes.

But the differences actually seem to be mostly about what the consensus layer should care about and maybe the process of who decides this.

-------------------------

CornHarvest | 2026-12-22 00:33:52 UTC | #108

| Address type | 3 Dec 2026 | 22 Dec 2026 | Change |
|----|----|----|----|
| Legacy, starts with 1 (P2PKH) | 1,161,420 | 924,971 | −236,449 |
| Starts with 3 (P2SH) | 1,146,557 | 554,862 | −591,696 |
| SegWit single key (P2WPKH) | 2,235,396 | 1,477,241 | −758,156 |
| SegWit script (P2WSH) | 800,530 | 771,417 | −29,113 |
| **Total (BTC)** | **5,343,904** | **3,728,490** | **−1,615,414** |

There is early and compelling evidence that coins with exposed public key through address reuse are being actively moved. Data from https://bitview.space/exposed/

-------------------------

Specter1 | 2026-12-22 00:37:15 UTC | #109

[quote="CornHarvest, post:108, topic:3835"]
There is early and compelling evidence that coins with exposed public key through address reuse are being actively moved. Data from https://bitview.space/exposed/

[/quote]

That’s encouraging, but how much of this behaviour is driven by the current sense of urgency? If six months go by without anything happening, how many people will remain as cautious?

I’d also imagine that some of these users are taking temporary precautions while waiting for alternatives like P-521 and SHRINCS to become available. That doesn’t necessarily mean they’d be comfortable relying on public key hygiene as a long-term security model.

-------------------------

andrewtoth | 2026-12-22 00:39:43 UTC | #110

I support this proposal.

Given the current uncertainty, we should aim for maximum optionality.

Using a bare secp256k1 leaf is opt-in. If and when we have more information, wallets can decide whether to use it. On the other hand, it will be very difficult to add it back if it is excluded at the protocol level.

-------------------------

shafemtol | 2026-12-22 00:43:11 UTC | #111

[quote="andrewtoth, post:110, topic:3835"]
On the other hand, it will be very difficult to add it back if it is excluded at the protocol level.
[/quote]
Technically, it's the opposite. It's easy to just add standalone secp256k1 as another key type in a later soft fork. The hard part would be convincing enough people that it's worth adding to the output type. It would be impossible to remove it once added, as that would be confiscatory for anyone who have no backup leaf.

-------------------------

sipa | 2026-12-22 00:43:55 UTC | #112

It is technically trivial, but needs another consensus change of course. Adding a new pubkey type is just assigning meaning to a previously undefined pubkey length or prefix (that's already the case in tapscript even).

*Removing* an option once it is in use is impossible though (without confiscation).

-------------------------

andrewtoth | 2026-12-22 01:05:44 UTC | #113

[quote="sipa, post:112, topic:3835"]
It is technically trivial, but needs another consensus change of course

[/quote]

Indeed, the technical part is not what is difficult.

-------------------------

shesek | 2026-12-22 09:50:12 UTC | #114

[quote="Specter1, post:101, topic:3835"]
And as on-chain data has repeatedly shown, that’s far from common practice across the Bitcoin ecosystem.

[/quote]

Actually the numbers are quite surprising (at least to me), according to this recent analysis: https://x.com/intangiblecoins/status/2134112702016430355

It seems that reuse is mostly happening with large custodians and not so much by end users. Reuse is common volume/value-wise, but quite rare address-count-wise. (And large custodians would be the first and easiest to move off of exposed secp256k1 use.)

Quoting from the thread:

> only 5.8% of addresses that have spent ever received bitcoin again
>
> but by value it's the norm. in 2026, 65.9% of outputs and 87.4% of the BTC received went to an address that had already signed, both record highs

> most keys sign once
>
> of 1.57B addresses ever funded:
>
> * 89.5% spent in exactly one transaction
> * 2.9% never spent
> * 6.4% spent in 2 to 10
> * 1.2% spent in more than 10

> 81% of all BTC sits at addresses that have never signed a transaction

> count addresses and gmaxwell's picture holds: keys sign once and most BTC sits at addresses that have never signed
>
> count value in motion and sipa's holds: most of it runs through keys that sign again and again

---

Edited to add: Concept ACK, Hashstone is currently my preferred approach. I shared some more about my reasoning [on twitter](https://x.com/shesek/status/2135281412341141880).

-------------------------

eddieoz | 2026-12-22 01:32:14 UTC | #115

[quote="gmaxwell, post:57, topic:3835"]
It’ll come from nonces being computed insecurely, private keys being computed insecurely, reuse of stateful shrincs, etc.

[/quote]

And among all potential issues, it introduces a clear attack vector: a hack for a small rewrite of a stateful counter (or a leaf reuse) can enable a forge. If the transaction is in the mempool, the wallet could be drained in the next block.

-------------------------

Specter1 | 2026-12-22 01:32:45 UTC | #116

[quote="shesek, post:114, topic:3835"]
Actually the numbers are quite surprising (at least to me), according to this recent analysis: https://x.com/intangiblecoins/status/2134112702016430355

[/quote]

Interesting data. Do you have the same breakdown weighted by BTC value rather than address count, particularly for currently unspent outputs? I think that would be more informative when assessing systemic risk.

-------------------------

shesek | 2026-12-22 01:58:15 UTC | #117

[quote="Specter1, post:116, topic:3835"]
Do you have the same breakdown weighted by BTC value rather than address count, particularly for currently unspent outputs?

[/quote]

I only have what's in the thread :slight_smile:

There doesn't seem to be exact historical value-weighted breakdown, but [it does say](https://x.com/intangiblecoins/status/2134112750062506049) that currently 81% of BTC value sits in addresses that never spent.

Also, [this chart](https://x.com/intangiblecoins/status/2134112765790806124/photo/1) has a reuse breakdown for <100 BTC vs >=100 BTC outputs, showing that reuse is much more dominant with the >=100 BTC group -- roughly 4x before the recent drop due to large custodians moving to fresh addresses. Would be interesting to see this broken down further.

> I think that would be more informative when assessing systemic risk.

That recent drop is a great demonstration of the large custodians' ability to move quickly and act responsibly to protect their coins, so I actually think that reuse mostly happening there is encouraging and shows that there's less systemic risk. The footgun concern is more relevant for end users, which seem to already largely avoid reuse.

-------------------------

gmaxwell | 2026-12-22 02:52:18 UTC | #118

[quote="plutoshine, post:105, topic:3835"]
I mean, if you have such high confidence in secp256k1 you can continue using all the existing output descriptors based on it

[/quote]

The new output type potentially gives you spend time optionality-- this is particularly a concern due to the existence of tokenomics motivated PQ freezers: conjecture about future cryptosystem weakness has given some people an excuse to create a fork that eliminates coins they deem "insecure" even where there is no immediate prospect of a practical attack and wager that they'll profit from the reduction in supply.   Even if your convinced that such a fork is a sure loser, you'll need to be able to access your coins on the fork to sell them because any non-trivial fork will inevitably split off a portion of Bitcoin's value.

Making sure your coins can be spent on any freezer forks will cost very little and this risk is a lot less speculative than any of the cryptosystem breaks being discussed becoming pratical.

Beyond forks the spend time optionality is valuable to some users-- ones who use core or electrum or other wallets that aren't engineered to depend on xpub sharing and for whom the only major reuse concern is irrelevant dusting.  In that case you can secure your coin with multiple schemes and make your decision at spend time based on a current risk assessment and fee conditons.

Philosophically, for those who are concerned about the risk of engineered weaknesses of psyops is also sending an inadvertent red flag: "If the new thing is so great why are you SO committed to \*forcing\* me (under threat of losing coins in a freezer fork to use it??".   This is an unforced error.  While I don't share the concern that the new stuff is weak, I think the logical chain of suspecting the motivations of people trying to constrain your choice is a reasonable heuristic.

[quote="xstoicunicornx, post:97, topic:3835"]
No one is arguing that secp256k1 is sufficiently safe

[/quote]

[quote="MattCorallo, post:103, topic:3835"]
we’ve seen a *ton* of “I dont believe 256k1 can ever be cracked” comments this week, lots of *irrational* actors will use 256k1-only outputs

[/quote]

Yes, there are some people making an unjustified defense of K1 -- and as I argued that this is an \*expected\* consequence of them having no other option than using K1 now.  They're coping and in some cases trying to defend the market price of their coins.  Many people's tone will change when they have other options, esp ones that some other cryptocurrencies lack.  By arguing with these positions to the death you may well be creating more harm by cementing people in their positions, and you're \*absolutely\* giving them much more attention... I have not yet found one except by reading your replies.

And to whatever extent some people adopt a position that is stupid and reckless-- that's fine.  You're not their personal savior. People lose their shirts taking foolish risks all the time.  The best you can do for them is offer good advice and reasons,  eroding their trust by trying to compel them against their will harms them instead.

[quote="MattCorallo, post:103, topic:3835"]
I fear people upgrading and being told they’re safe without the level of precaution needed to rework the ecosystem around private public keys

[/quote]

But it doesn't (and shouldn't!) stop the proposal from offering stateful shrincs, where a wallet import leave \*my laptop\* able to steal their coins.  Depending on keeping your scriptpubkey private is a similar kind of not current ecosystem compatible requirement.  But in the case that someone fails to do so for K1 a break requires a \*purely\* conjectural absolutely zero evidence very low marginal cost attack on K1. If we're in the land of anxiety driven pure conjecture then it might also be the case that 521r offers no security. Not likely, sure, but not impossible.   The reason it's okay for a K1 option to exist is the same reason that it's okay for stateful shrincs to exist as an option, or for allowing r1 to be used without k1: users can decide how they handle their own coins and if they want someone elses idea of secure they can adopt it voluntarily.

[quote="MattCorallo, post:103, topic:3835"]
Worse, in such a world the argument for freezer forks may well become stronger as no one can convincingly demonstrate the level of ecosystem risk in vulnerable coins.

[/quote]

Freezers are absolutely fine with moving forward with patoshi and other random legacy coins at issue, for most of them-- if they admit it (as some do) or not-- it's about a tokenomices profit ploy. Many discussions have even just used "a million coins" as the boogyman.  It's better for their efforts if fewer active users are impacted, since anyone who would lose their funds will obviously resist while people who are safe only resist out of principle and recourse to Bitcoin's long term fundamental value proposition.

Also virtually all of the freezertalk is driven by CRQC pixiedust computer talk and they take as a premise that all ECC is \*equally\* busted--  when your threat is a computer that no one knows how to build then you're free to invent whatever scaling parameters you want.  Use of realistic parameters doesn't work because they currently return "can't be built".  The commitment to not even attempting to keep scriptpubkeys private even where they could easily be leaves waystone more vulnerable to the fevered imaginations of quantum grifters and their tokenomics fellow travelers.

[quote="Specter1, post:101, topic:3835"]
And as on-chain data has repeatedly shown, that’s far from common practice across the Bitcoin ecosystem

[/quote]

A lot of that 'shown' is misleading... e.g. counting keys as 'reused' when the reuse is some random dust. The right criteria there is amount confirmed only after the key was public.  And this is all in a world where no effort is seriously being made.  E.g. I'm aware of no wallets that warn on reuse (just an explorer), I'm aware of no wallet that automatically sweeps the whole address-group when it spends, etc. even though both behaviors are major privacy wins without any key security concern, and I'm aware of none that support automatically sweeping on reuse.  -- all are basic features you'd expect in a world that was actually making an attempt.  In spite of this most coins aren't exposed by reuse now.

Given that shrincs and presumably other future signature schemes cannot support public derivation (and stateful shrincs has risks that are somewhat mitigated by avoiding reuse) -- it would be pretty good to start deploying anti-exposure / anti-reuse practices in any case, regardless of what we think of the utility of keeping ECC keys behind a hash (I think it's of some value but also massively overstated in some recent discussions).

The stats on the chain show a vast \*majority\* of coins already look good with respect to key revelation, and as shesek the big reusers are often these custodial exchanges that often have the ability to Just Stop Doing That.  Beyond their own incentives if wallets started whining about reuse they probably would (and wallet's should: accidentally sending to the prior payee is a FREQUENT mistaken from copy and paste and would be caught by "you're sending to somewhere you sent before, addresses shouldn't be reused, and this may be a sign of a money losing mistake, are you sure?"

[quote="eddieoz, post:115, topic:3835"]
it introduces a clear attack vector: a hack for a small rewrite of a stateful counter (or a leaf reuse) can enable a forge
[/quote]

persistent counters without rollback are much harder than most people realize and have been a frequent source of attacks on smartcards.  Crashing or powering off the target at the right time can be all that it takes and the engineering validation to assure it won't happen is expensive and hard to get right and not something bitcoin ecosystem is experienced with yet.  I've even seen an SSD just randomly roll back the most recent writes because that was the FTL's undocumented behavior in the case of an uncorrectable error in the write log.   ... but in spite of those risks, stateful shrincs has compelling efficiency that may be critical in the future.   I'm very glad it's in the spec, and I'll happily warn people off of using it when they haven't done the work to be confident its safe for their usage.  I trust that the users of Bitcoin are adults, responsible for their own choices, and that they'll figure it out.  ... and those who can't get my sympathy!

-------------------------

Specter1 | 2026-12-22 02:36:20 UTC | #120

[quote="gmaxwell, post:118, topic:3835"]
The stats on the chain show a vast \*majority\* of coins already look good with respect to key revelation,

[/quote]

Even if the vast majority of users do everything right, we could still be left with millions of BTC exposed. I’d consider that a systemic risk to Bitcoin as a whole, regardless of how small a percentage of users are responsible for it.

I don’t think poor key management by some users should put everyone else at risk. We could afford to be less concerned about public key exposure when we were more confident in secp256k1. I’m not sure we can anymore.

> I’m aware of no wallet that automatically sweeps the whole address-group when it spends, etc. even though both behaviors are major privacy wins without any key security concern, and I’m aware of none that support automatically sweeping on reuse. – all are basic features you’d expect in a world that was actually making an attempt. In spite of this most coins aren’t exposed by reuse now.

But isn’t that precisely what Matt and others have been pointing out? We’ve spent over a decade building an entire ecosystem around the assumption that exposing public keys isn’t a security concern, and now we’re expecting everyone to rethink how their wallets work in a matter of months?

I agree with the safeguards you’re suggesting. But I thought the whole argument was that we shouldn’t be trying to control how people use Bitcoin and that individual freedom should take precedence over security concerns?

Yet here we are discussing how wallets should actively discourage certain behaviours and even automate decisions on behalf of users. 

At the end of the day, we both want to steer ordinary users away from practices we consider unsafe. 

I understand that wallet policies and consensus rules are two different things. Where we disagree is how much we can actually rely on wallets to implement these safeguards.

You’ve just listed several basic features that would have benefited Bitcoin users for years, yet you can barely name a wallet that implements them. What makes you think that’s going to change anytime soon?

And who’s going to keep an eye on all these wallets? The Hashstone police?

-------------------------

gmaxwell | 2026-12-22 02:48:22 UTC | #121

[quote="Specter1, post:120, topic:3835"]
we could still be left with millions of BTC exposed.

[/quote]

We have just barely millions of coins exposed by reuse *now*.  -- https://quantum.glassnode.com/ claims 3.75m from operational practices (down from 5.3m last month).  It'll obviously be much less with other options available and strong advice.

And keep in mind the Quantum alarmists consider all ECC broken, so if avoiding key exposure isn't part of the story waystone is kinda boned regardless from their perspective.

[quote="Specter1, post:120, topic:3835"]
I don’t think poor key management by some users should put everyone else at risk

[/quote]

So, my wallet protects you and your wallet protects me?

[quote="Specter1, post:120, topic:3835"]
and now we’re expecting everyone to rethink how their wallets work in a matter of months

[/quote]

If your case is working in a way that does that, then you should be EXTRA urged to not use k1 (and maybe not use r1 either).  To the extent that a k1 branch makes sense to use its most interesting for known low-value high-volume where the usage doesn't have meaningful reuse and doesn't share the script with others-- this represents a significant portion of all usage already.

[quote="Specter1, post:120, topic:3835"]
Yet here we are discussing how wallets should actively discourage certain behaviours and even automate decisions on behalf of users.

I understand that wallet policies and consensus rules are two different things.

[/quote]

In this comment you seem not to! It's good to be opinionated in things like wallets where people have the possibility to say "no thanks", bad otherwise.

Why assume advanced planned one size fits all consensus rules know more about what a user and usecase needs than market constructed solutions provided at point of use, designed specifically for their purpose?  If we can't broadly trust the wallets to get users what they need (within the realm of possible) then we certainly can't trust someone to create consensus rules that apply to everyone.

At least when wallets get it wrong there is recourse to use another wallet... unless the correctly fitting behavior is consensus prohibited.

[quote="Specter1, post:120, topic:3835"]
And who’s going to keep an eye on all these wallets? The Hashstone police?

[/quote]

The same public that usually, but not always, manages to keep users off coinharvester malware 'wallets'

(sorry for typos, delving is basically busted on browsers without JIT or whatever other lockdown measures I have, so I can't see what I'm typing until many seconds later)

$$
$$

-------------------------

MattCorallo | 2026-12-22 02:50:39 UTC | #122

[quote="gmaxwell, post:118, topic:3835"]
Yes, there are some people making an unjustified defense of K1 – and as I argued that this is an \*expected\* consequence of them having no other option than using K1 now. They’re coping and in some cases trying to defend the market price of their coins. Many people’s tone will change when they have other options, esp ones that some other cryptocurrencies lack. By arguing with these positions to the death you may well be creating more harm by cementing people in their positions, and you’re \*absolutely\* giving them much more attention… I have not yet found one except by reading your replies.

[/quote]

The OP of this thread has stated many times that they think its all nonsense and there's no reason to worry about 256k1 at this time.

[quote="gmaxwell, post:118, topic:3835"]
But it doesn’t (and shouldn’t!) stop the proposal from offering stateful shrincs, where a wallet import leave \*my laptop\* able to steal their coins. Depending on keeping your scriptpubkey private is a similar kind of not current ecosystem compatible requirement.

[/quote]

These are very different. First of all, I haven't found anyone running around saying they're gonna aggressively use stateful SHRINCS (hell, I haven't found much in the way of people who want to use SHRINCS as a solo key at all). Secondly, stateful SHRINCS is something an individual signer can implement safely on their own (at least for a signer that doesn't allow seed export), this is not something that can be done for a "public keys are private" model with an external signer - it must be compatible with the existing ecosystem in some useful way.

[quote="gmaxwell, post:118, topic:3835"]
But in the case that someone fails to do so for K1 a break requires a \*purely\* conjectural absolutely zero evidence very low marginal cost attack on K1.

[/quote]

No it doesn't - one important group for which address avoidance is a problem is institutional holders. Not large custodians who have engineers on staff to get this stuff right, but hedge funds or private equity vehicles of various forms that have smart people, but not necessarily highly technical people. Compromising the laptop of these types would be an incredibly juicy target where even a relatively high marginal cost to attack a K1 key is far from unreasonable.

Yes, if we're assuming that the only people who would possibly use a K1 wallet are very small holders that would be different, but I see no reason to make that assumption when the proposers here are arguing very strongly that the security model of private public keys should be seen as acceptable and even compelling.

[quote="gmaxwell, post:118, topic:3835"]
Freezers are absolutely fine with moving forward with patoshi and other random legacy coins at issue, for most of them-- if they admit it (as some do) or not-- it’s about a tokenomices profit ploy. Many discussions have even just used “a million coins” as the boogyman.

[/quote]

Sure, people will try irrespective of the actual number of coins at risk, but that doesn't mean reducing the number of coins at risk has no impact - the probability of success of some freezer fork when a million coins are a risk vs the probability of success when 10 million coins are *potentially* at risk is drastically different.

[quote="gmaxwell, post:118, topic:3835"]
It’s better for their efforts if fewer active users are impacted, since anyone who would lose their funds will obviously resist while people who are safe only resist out of principle and recourse to Bitcoin’s long term fundamental value proposition.

[/quote]

Possibly, but I dunno, look around at the bitcoin community and I'm very skeptical this matters at all - for your argument to hold here those at risk would have to be quite active and know they're at risk and cause them to speak out where they otherwise wouldn't. Given the strong feelings among nearly every bitcoiner I don't believe there are really any that wouldn't speak out and suddenly learn they're at risk and now speak out (rather than moving their coins to not be at risk and moving on with their day).

[quote="gmaxwell, post:118, topic:3835"]
Also virtually all of the freezertalk is driven by CRQC pixiedust computer talk and they take as a premise that all ECC is \*equally\* busted

[/quote]

That was true a month ago, yes, I find it incredibly unlikely this will be true in six months let alone a year.

-------------------------

Specter1 | 2026-12-22 02:52:24 UTC | #123

[quote="gmaxwell, post:121, topic:3835"]
So, my wallet protects you and your wallet protects me?

[/quote]

In a way, yes. Like it or not, we’re all in this together. Our individual decisions can have consequences for the entire ecosystem. What we can do is try to keep those risks small enough that they never become systemic.

> Why assume advanced planned one size fits all consensus rules know more about what a user and usecase needs than market constructed solutions provided at point of use, designed specifically for their purpose?

I understand your point, and I agree that wallets are better placed to accommodate different use cases.

But if users wanted to continue using the cheapest curve even after it was established that it was no longer secure, would you still defend that choice? Do individual preferences always take precedence over the interests of the ecosystem as a whole?

> The same public that usually, but not always, manages to keep users of coinharvester malware ‘wallets’

So we’re taking that risk on the assumption that the community will put enough pressure on wallet developers to implement all the safeguards you’ve described against address reuse and public key exposure?

If I were confident that this would actually happen across the ecosystem, I’d be perfectly happy to accept standalone k1.

As I’ve said before, I’m a strong believer in people being free to take whatever risks they want with their own money, provided they actually understand those risks.

If everyone choosing standalone k1 fully understood what that entailed, having been clearly warned by their wallet, I’d have very little to object to. That would be an informed choice.

But given what we’ve seen from wallets over the years, I’m not convinced those risks will always be clearly communicated.

You’re assigning wallet developers the responsibility of educating their users. Have you considered that some of them might not see that as their responsibility either?

-------------------------

Specter1 | 2026-12-22 03:11:54 UTC | #124

[quote="MattCorallo, post:122, topic:3835"]
Not large custodians who have engineers on staff to get this stuff right, but hedge funds or private equity vehicles of various forms that have smart people, but not necessarily highly technical people. Compromising the laptop of these types would be an incredibly juicy target where even a relatively high marginal cost to attack a K1 key is far from unreasonable.

[/quote]

Wouldn’t we expect many of these institutional holders to opt for SHRINCS anyway, given that they’re primarily interested in long-term storage and transaction fees are relatively insignificant to them?

I’d be curious to know which large holders would have a strong incentive to use standalone k1 frequently.

That said, even if we exclude addresses holding 100 BTC or more, over 12.7 million addresses holding between 0.01 and 100 BTC collectively account for more than 7.6 million BTC.

Even if only a fraction of those funds ended up being at risk, I’d still consider that far too much

I also wonder whether hundreds of thousands of ordinary users losing their savings simultaneously would have an even greater impact on confidence in Bitcoin than a handful of institutions losing the same amount.

Either way, I think that’s far too much risk to take. Public keys and xpubs could become a goldmine for attackers, and we’d effectively be asking people to protect them almost as carefully as their private keys.

I don’t think we should underestimate what such a fundamental change in Bitcoin’s security model would mean in practice.

-------------------------

AlanSchaefer | 2026-12-22 03:31:04 UTC | #125

[quote="gmaxwell, post:118, topic:3835"]
Yes, there are some people making an unjustified defense of K1 – and as I argued that this is an \*expected\* consequence of them having no other option than using K1 now. They’re coping and in some cases trying to defend the market price of their coins. Many people’s tone will change when they have other options, esp ones that some other cryptocurrencies lack. By arguing with these positions to the death you may well be creating more harm by cementing people in their positions, and you’re \*absolutely\* giving them much more attention… I have not yet found one except by reading your replies.

And to whatever extent some people adopt a position that is stupid and reckless-- that’s fine. You’re not their personal savior. People lose their shirts taking foolish risks all the time. The best you can do for them is offer good advice and reasons, eroding their trust by trying to compel them against their will harms them instead

[/quote]

I find some of your remarks rather concerning. References to “quantum grifters”, “tokenomics profit ploy” and “CRQC pixiedust computer talk” do very little to advance a constructive technical discussion.

More importantly, the inclusion of standalone secp256k1 in the new output type serves an explicitly declared governance objective.

From the Hashstone proposal itself:

> «Bringing k1 along also ensures that future consensus participants can’t incidentally retire Bitcoin’s original crypto system by, for example, freezing “old, unsafe” output types.»

Your arguments further reinforce this objective. I wonder how many of those who have expressed support for Hashstone fully appreciate its implications.

Waystone preserves backward compatibility. No existing spending conditions are invalidated. Standalone secp256k1 remains available through existing output types. Users remain free to use it.

This philosophical agenda is precisely the reason why Hashstone's supporters are fiercely opposing even a k1 separated upgrade. 

The disagreement is not about preserving existing freedoms. It is about deliberately carrying standalone secp256k1 into an environment designed to facilitate cryptographic migration.

Waystone excludes standalone k1 from the upgraded output type precisely because the purpose of that upgrade is to reduce exclusive reliance on k1, not to perpetuate it.

Now, let me remember you all why we are even talking about that in first instance. 

Secp256k1 may very well be practically secure today. However, even disregarding quantum computing entirely, we are living in unprecedented times for classical cryptanalysis. Within seven days, OpenAI announced major mathematical breakthroughs involving the Birch and Swinnerton-Dyer, Vojta and Beal conjectures. What might AI accomplish in seven years? The presumed 128-bit security of secp256k1 is not an unconditional mathematical guarantee. Generic group complexity bounds do not preclude non-generic algorithms exploiting the specific algebraic structure of the curve. If an undiscovered algebraic weakness can significantly reduce its effective security, increasingly capable AI systems may eventually uncover it. Multiple warnings about ECC, maybe exaggerated (we don't know), are already out. I'm the worst scenario, we could find ourselves facing something analogous to the Coldcard incident, but on a vastly greater systemic scale. What I mean is that the risk appear asymmetrical. The difference is that the vulnerability would reside in a shared cryptographic primitive rather than an individual implementation. Bear in mind that cryptographic best practices dictate that migrations to stronger primitives should be initiated well before existing ones become practically vulnerable. Waiting for definitive evidence of a cryptographic break before acting defeats the very purpose of proactive security engineering.

In virtually every other security-critical system, upgrading potentially vulnerable cryptographic primitives is a natural part of technological evolution. In Bitcoin, even a precautionary cryptographic upgrade risks being held hostage by philosophical agendas.

Whether Bitcoin should ever freeze vulnerable coins is a separate question. It deserves its own discussion and its own consensus process. A potential cryptographic threat should not be used as an opportunity to turn a cryptographic upgrade into a Trojan horse for a philosophical agenda.

Furthermore, I think you consistently underestimate the systemic consequences of inadequate security practices.

Individual negligence does not necessarily produce exclusively individual consequences. When millions of users share the same cryptographic exposure, their choices can affect the entire ecosystem, including those who have taken every reasonable precaution. This need to be taken in account when you are engineering complex systems like a peer to peer decentralized network. 

Ironically, deliberately perpetuating exposure (to k1) to discourage future contentious forks could increase the very risk of consensus fragmentation you are concerned about. This potential paradox is not well understood by Hashstone supporters. 

The priority here should be sound security engineering. Cryptographic agility. Effective migration. Systemic risk mitigation.

A cryptographic upgrade should not be used to engineer consensus on a separate governance issue.

-------------------------

Franky | 2026-12-22 03:35:17 UTC | #126

> @AlanSchaefer
> The insistence on including it in the new output type is driven by precisely this governance agenda and an underlying fear of future freezing that I consider unfounded as a justification for the present architectural choice.

> @AlanSchaefer Our sole priority at this stage should be to facilitate a secure and effective post-quantum transition, not to embed a far-reaching governance agenda into Bitcoin’s protocol architecture.

You seem to be arguing that you support one proposal over the other because one is dependent on a far-reaching governance agenda based on an underlying fear of future freezing is principled.

However, Sipa, who posted the Waystone proposal, stated:

> @sipa
>
> I think I haven’t been clear about why I think this information is valuable. Protecting their coins is absolutely the recipient’s responsibility. I think there may be some social value in being able to observe what software and services, not individual users, aren’t upgrading to better cryptography, but this is a minor point.

> @sipa 
> The main signal we get from seeing coins migrate, if that is a reliable signal, then if migration happens at scale it makes it clear how little value a freezing fork attempt would have. Nothing can be done about lost coins, but in a fortuitous scenario where a large part of active coins do migrate, it seems extremely valuable that this fact is uncontestable. Doubt about how much is exposed to secp256k1 will only encourage freezing, or make freezing forks more appealing.

As I see it, the Waystone author sipa directly appeals to his speculative opinion about how people will behave in a hypothetical future and what information will matter in this hypothetical future. What he calls the MAIN signal is not present for engineering principle but as part of a governance ploy he thinks will dissuade a future freezer fork.

In other words, both sides of the debate are engaging in this same type of governance argument, yet you only condemn the Hashstone authors. You further go on to make your own speculative argument:

> @AlanSchaefer In addition, minimizing the amount of Bitcoin that remains cryptographically vulnerable reduces systemic risk and, consequently, the incentives for other network participants to support future drastic measures.

I don't believe either of the argument you quoted from the Hashstone proposal or sipa's argument should be the MAIN reason for any consensus decision.

It concerns me that the Waystone author explicitly states his speculative conjectures about how freeze fork proponents will behave in the future are his MAIN reason for supporting migration observability.

Conversely, I support Hashstone, and I don't find the statements of its author to expose any more of a "manipulative governance agenda", as you called it, than the statements of the author of Waystone.

-------------------------

AlanSchaefer | 2026-12-22 03:42:18 UTC | #127

[quote="Franky, post:126, topic:3835"]
You seem to be arguing that you support one proposal over the other because one is dependent on a far-reaching governance agenda based on an underlying fear of future freezing is principled.

... Cut... 

[/quote]

First of all, Waystone is not my proposal, and my support for it does not imply that I endorse every argument made by its authors. Waystone is itself a compromise. I simply consider it the best proposal currently available from a security engineering perspective.

And yes, I consider it manipulative to use a cryptographic upgrade as a vehicle to advance a governance objective that should be debated and decided separately.

There is a fundamental distinction between making a reduction in cryptographic exposure observable and deliberately perpetuating that exposure to influence future consensus decisions.

It makes no sense to carry k1 in the proposal if the point is to upgrade. Upgrade is upgrade. Regardless, I'm OK with backwards compatibility and k1 can still be used even in Waystone. 

Reducing systemic exposure to a potentially vulnerable cryptographic primitive is not a speculative governance argument. It is a straightforward security engineering principle. The speculative part concerns how people might respond to that reduced exposure, not the security benefit of reducing it.

Whether Bitcoin should ever freeze vulnerable coins is a separate question requiring its own consensus. 

The priority here should be sound security engineering, cryptographic agility and effective risk mitigation.

A cryptographic upgrade should not be used to engineer consensus on a separate governance issue.

-------------------------

conicalflask | 2026-12-22 03:53:20 UTC | #128

[quote="AlanSchaefer, post:127, topic:3835"]
And yes, I consider it manipulative to use a cryptographic upgrade as a vehicle to advance a governance objective that should be debated and decided separately.

[/quote]

I consider it manipulative to arbitrarily and unnecessarily lock unrelated features (p2mr, SHRINCS fallbacks) behind a main-spending path curve change.

The 'cryptographic upgrade' Waystone achieves, in practice, is attempting to replace secp256k1 with P521, by holding SHRINCS fallback and p2mr hostage. Hashcover simply provides the cryptographic upgrade for those who want it, and the other features without condition.

-------------------------

AlanSchaefer | 2026-12-22 03:58:05 UTC | #129

[quote="conicalflask, post:128, topic:3835"]
I consider it manipulative to arbitrarily and unnecessarily lock unrelated features (p2mr, SHRINCS fallbacks) behind a main-spending path curve change.

The ‘cryptographic upgrade’ Waystone achieves, in practice, is attempting to replace secp256k1 with P521, by holding SHRINCS fallback and p2mr hostage. Hashcover simply provides the cryptographic upgrade for those who want it, and the other features without condition.

[/quote]

You are ignoring the explicitly declared governance objective of Hashstone: making future retirement of secp256k1 more difficult in order to discourage freezing forks.

That is precisely what I consider manipulative. A cryptographic upgrade should not be used to engineer consensus on a separate governance issue, particularly at the expense of cryptographic agility.

If this were genuinely about user optionality, P2MR with standalone k1 could be introduced under a separate output type. Users would retain the functionality you claim to be defending, while the migration-oriented output type would retain its stronger cryptographic baseline.

Yet several Hashstone supporters have already expressed opposition to this approach.

This exposes the fundamental contradiction in your argument. The insistence on including standalone k1 within the same output type is not merely about preserving user freedom. It also serves an explicitly declared governance objective.

Reframing this as a debate about individual freedom does not change what is written in the proposal itself.

-------------------------

gmaxwell | 2026-12-22 04:23:12 UTC | #130

[quote="AlanSchaefer, post:125, topic:3835"]
The disagreement is not about preserving existing freedoms.
[/quote]

I think I'll be the judge of my own causes for disagreement, thanks.  My only argument on forkers is that they say they intend to do it, and many people want their coins to be spendable or the forkers chain-- it's a very legit desire and explains why it's not sufficient to say just use native segwit to people who want to use k1 to minimize fees on lower value outputs, based on spend time fee and security considerations. Beyond that I think it's impossible to 5d chess them as the history shows that they'll do whatever they can to try to maximize their profits, and are basically unconstrained by any rules in the existing system.

[quote="AlanSchaefer, post:129, topic:3835"]
If this were genuinely about user optionality, P2MR with standalone k1 could be introduced under a separate output type. Users would retain the functionality you claim to be defending, while the migration-oriented output type would retain its stronger cryptographic baseline.

Yet several Hashstone supporters have already expressed opposition to this approach.
[/quote]

Can you cite that?  I think you have it backwards. In any case I personally advanced just having an address-visible flag to the waystone authors only to have it rejected, I think it would be silly to do so, but largely harmless. It would address the argument about user visibility in addresses, even though that was always an ANTI-goal in the past to avoid user discrimination ("we only pay to individuals, not businesses so we won't pay to multisig").

Edit: oh you mean without 521r or shrincs.  No absolutely not. I view that as kind of exactly the kind of manipulative response you claim to decry!

-------------------------

conicalflask | 2026-12-22 04:28:03 UTC | #131

[quote="AlanSchaefer, post:129, topic:3835"]
If this were genuinely about user optionality, P2MR with standalone k1 could be introduced under a separate output type. Users would retain the functionality you claim to be defending, while the migration-oriented output type would retain its stronger cryptographic baseline.

Yet several Hashstone supporters have already expressed opposition to this approach.

[/quote]

Just secp256k1 on p2mr on another address format would still be holding fallback signing algorithms hostage. If you mean implementing all of Hashstone alongside Waystone, on a separate address format, my *only* objection to that would be that it would seem completely pointless (in the sense it would effectively just be implementing Hashstone). I can see no reason for anybody to use Waystone in that case; people who don't want a secp256k1-only path can just not include one under Hashstone. Maybe I'm missing something.

[quote="AlanSchaefer, post:129, topic:3835"]
Reframing this as a debate about individual freedom does not change what is written in the proposal itself.

[/quote]

Just as Waystone isn't your proposal, Hashstone is not *my* proposal. That said, as far as I can tell, those willing to freeze/confiscate coins could fork out secp256k1 spend paths from Hashstone's p2mr at any time, just like they could fork out other formats which only support secp256k1. The only difference I can see that Hashstone makes is that those who value secp256k1's continued inclusion would have a way to spend their coins on such a fork (via their fallback paths).

-------------------------

Franky | 2026-12-22 04:24:22 UTC | #132

> @AlanSchaefer It makes no sense to carry k1 in the proposal if the point is to upgrade. Upgrade is upgrade.

There are numerous users who have expressed a desire to have the option NOT when funding to an address BUT when spending from an address to decide which cryptographic primitive they wish to use. Hashstone allows these users to make that decision at spend-time.

Security engineering relies on a set of trade-offs where it is not strictly better to use the more secure primitive.

You repeatedly cite the necessity for cryptographic agility. A knowledgable user has more cryptographic agility with the option of a standalone secp256k1 option.

In an environment where fees are high but a practical secp256k1 attack on low-value addresses has not yet occurred, the user can be nimble choose to use a low-fee option. (To be clear, no attack on any address has occurred at this time. No practical attack is publicly known to be possible either at this time, despite some recent public breakthroughs with AI that apparently have galactic constants still. The NSA itself even said the AI lab's breakthroughs "**do not present an immediate and widespread threat."** )

Once a relevant attack on secp256k1 has occurred, the user can immediately stop signing secp256k1 signature and use a more secure leaf at signing instead. Disallowing a standalone secp256k1 takes away the ability of an agile user from making the most profitable security trade-off for their situation and forces them to either pay higher fees for some indefinite time before a speculative attack occurs OR be insecure once the attack occurs.

This rationale makes sense and is consistent with cryptographic agility.

Conversely, relying on upgrading the bitcoin protocol to inform users about what primitives are currently safe is NOT an agile mechanism. We typically go many years between protocol upgrades. We should have added new cryptographic primitives for signing years ago. We need protocol flexibility so users can be agile.

> @AlanSchaefer If this were genuinely about user optionality, P2MR with standalone k1 could be introduced under a separate output type. Users would retain the functionality you claim to be defending, while the migration-oriented output type would retain its stronger cryptographic baseline.

> @AlanSchaefer Yet several Hashstone supporters have already expressed opposition to this approach.

As you accused me of putting you in a bin with the expressed opinion of the primary author of Waystone, you are now putting Hashstone supporters together in a bin.

In my first post, I stated:

> I genuinely believe it’s possible either Hashstone is adopted exclusively and/or both Hashstone and Waystone are adopted as separate address types.

As in, I take no issue with both Waystone and Hashstone activating. Although, I'd find it unfortunate if they are two separate code bases that must be audited by the community. I think the solution of adding two address types (one with and one without standalone secp256k1) is a perfectly fine compromise and addresses the relatively reasonable concern expressed by @MattCorallo that some less knowledgeable users may be confused about how secure their coins are, while also allowing knowledgeable users a more flexible address type that better fits their security needs.

-------------------------

AlanSchaefer | 2026-12-22 04:22:49 UTC | #133

Profit is not necessarily financial. Ideological influence, political leverage and the ability to shape future consensus decisions can also constitute forms of profit.

I am not concerned with your personal motivations. I am referring to the Hashstone proposal publicly presented here and its explicitly declared governance objective.

I do not currently believe that secp256k1 is seriously compromised. However, the future probability of a significant cryptanalytic breakthrough for 256 is not zero due the current unprecedented scenario. If such a breakthrough were to occur, deliberately perpetuating systemic dependence on k1 would prove to be a rather irresponsible architectural choice.

The same scrutiny you apply to the incentives of prospective forkers should also apply to those seeking to influence future consensus through architectural choices made today.

A cryptographic upgrade should prioritize security engineering, not a polarizing governance outcome.

-------------------------

gmaxwell | 2026-12-22 04:31:08 UTC | #134

We should be here to discuss the proposals, not people.   The substance of the hashstone proposal appears to be the right step, it wasn't even the authors original position but they took feedback.  It would be a terrible vulnerability to decline to do the right thing simply because someone sabotaged it with a disagreeable proponent or argument.

Forget for a moment who started the thread and imagine that it's my proposal instead-- because it is what I would propose, and it is what I *did* propose prior to the hashstone authors coming to the same conclusion.  I am retired and my only interest in this is that I own some bitcoin and care that it upholds the principals that make Bitcoin valuable to me. Now what is your issue with it?

-------------------------

shinobi | 2026-12-22 04:27:57 UTC | #135

[quote="MattCorallo, post:122, topic:3835"]
The OP of this thread has stated many times that they think its all nonsense and there’s no reason to worry about 256k1 at this time.

[/quote]

That is a pretty big mischaracterization, he has stated that there is *no concrete evidence at this time* that secp256k1 is materially broken, and argued like many of us that even in the face of a material security degradation it could remain very safely usable for different value use-cases. 

[quote="MattCorallo, post:122, topic:3835"]
These are very different. First of all, I haven’t found anyone running around saying they’re gonna aggressively use stateful SHRINCS (hell, I haven’t found much in the way of people who want to use SHRINCS as a solo key at all).

[/quote]

Well I might as well break it to you here, I fully intend on not only using stateful SHRINCS if I ever have to, I fully intend on building my own on-chain scanner to recover my state counter for cold storage. 

[quote="MattCorallo, post:122, topic:3835"]
No it doesn’t - one important group for which address avoidance is a problem is institutional holders. Not large custodians who have engineers on staff to get this stuff right, but hedge funds or private equity vehicles of various forms that have smart people, but not necessarily highly technical people. Compromising the laptop of these types would be an incredibly juicy target where even a relatively high marginal cost to attack a K1 key is far from unreasonable.

[/quote]

So you think the incredibly paranoid technology averse high net worth individuals would proactively go out of their way to use a new address type meant to alleviate the security risk that class of investor is chiefly worried about in a non-standard way that negates the type of passive protection that exact class of investor currently most focused on? 

That is contrived and absurd. 

[quote="MattCorallo, post:122, topic:3835"]
Sure, people will try irrespective of the actual number of coins at risk, but that doesn’t mean reducing the number of coins at risk has no impact - the probability of success of some freezer fork when a million coins are a risk vs the probability of success when 10 million coins are *potentially* at risk is drastically different.

[/quote]

I think you complete invert the logic of this situation. The reality is that the more people who can be known to unambiguously not be affected by a disabling of 256k1 the more emboldened to try such a fork people interested in doing that would be, the more unambiguous of a migrated population the less people who will be directly financially motivated to resist such a fork and take the effort to intentionally dump the other side.

-------------------------

AlanSchaefer | 2026-12-22 04:29:29 UTC | #136

[quote="Franky, post:132, topic:3835"]
In an environment where fees are high but a practical secp256k1 attack on low-value addresses has not yet occurred, the user can be nimble choose to use a low-fee option. (To be clear, no attack on any address has occurred at this time. No practical attack is publicly known to be possible either at this time, despite some recent public breakthroughs with AI that apparently have galactic constants still. The NSA itself even said the AI lab’s breakthroughs "**do not present an immediate and widespread threat."** )

Once a relevant attack on secp256k1 has occurred, the user can immediately stop signing secp256k1 signature and use a more secure leaf at signing instead. Disallowing a standalone secp256k1 takes away the ability of an agile user from making the most profitable security trade-off for their situation and forces them to either pay higher fees for some indefinite time before a speculative attack occurs OR be insecure once the attack occurs.

[/quote]

Nobody is disabling secp256k1. Waystone preserves backward compatibility.

You are conflating individual spend-time optionality with systemic cryptographic agility. These are not necessarily aligned.

Your argument also assumes that users will have sufficient warning to abandon their standalone k1 spending paths before any critical scenario. That assumption is precisely what prudent security engineering should avoid.

Regardless, if the objective is genuinely spend-time optionality, a separate P2MR output type supporting standalone k1 would accommodate that requirement. Yet it appears to be opposed by Hashstone supporters, regardless of what gmaxwell is saying. The reason is that their priority is their governance agenda. Not the "user freedom", which it is gaslighting and not really accurate of what Hashstone is bringing to the table. 

I am not grouping Hashstone supporters together. I am referring to an explicitly declared objective of the proposal itself, which remains unaddressed.

Individual optionality does not justify using a cryptographic upgrade to influence the outcome of a separate governance controversy.

-------------------------

MattCorallo | 2026-12-22 04:39:12 UTC | #137

[quote="gmaxwell, post:134, topic:3835"]
We should be here to discuss the proposals, not people. The substance of the hashstone proposal appears to be the right step, it wasn’t even the authors original position but they took feedback. It would be a terrible vulnerability to decline to do the right thing simply because someone sabotaged it with a disagreeable proponent or argument.

[/quote]

I don't think anyone disagrees with this, but I raised the OP in this context specifically because you stated "I have not yet found one except by reading your replies." :). More generally, though, proposals are not made in a vacuum - the recommendations specifications make, including the implied ones, *do* impact the decisions wallets make. Given the debate here is in large part around the decisions wallets will make, that context cannot be ignored.

[quote="gmaxwell, post:134, topic:3835"]
Forget for a moment who started the thread and imagine that it’s my proposal instead-- because it is what I would propose, and it is what I *did* propose prior to the hashstone authors coming to the same conclusion. I am retired and my only interest in this is that I own some bitcoin and care that it upholds the principals that make Bitcoin valuable to me. Now what is your issue with it?

[/quote]

The same issue that existed an hour ago :slight_smile: . The only change is that I'd have expected better from you than to have included a primary motivation for 256k1 of suggesting that people should keep public keys private :).

-------------------------

AlanSchaefer | 2026-12-22 04:39:36 UTC | #138

[quote="gmaxwell, post:130, topic:3835"]
Can you cite that? I think you have it backwards. In any case I personally advanced just having an address-visible flag to the waystone authors only to have it rejected, I think it would be silly to do so, but largely harmless. It would address the argument about user visibility in addresses, even though that was always an ANTI-goal in the past to avoid user discrimination (“we only pay to individuals, not businesses so we won’t pay to multisig”).

Edit: oh you mean without 521r or shrincs. No absolutely not. I view that as kind of exactly the kind of manipulative response you claim to decry!

[/quote]

You misunderstood my point. In addition, this was not a proposal, but a reductio ad absurdum.

If this were genuinely about user freedom, there should be no fundamental objection to making SHRINCS, P-521 and standalone secp256k1 available through separately identifiable address formats. "User freedom". 

Opposing such a distinction because it could facilitate future freezing would only reinforce my point about the governance agenda.

I fundamentally disagree with this agenda-first approach to protocol design. Much of the defence of standalone k1 revolves around philosophical preferences, rhetorical arguments and hypothetical freezing forks.

Meanwhile, I have yet to see a serious assessment of the implications of recent AI-driven mathematical advances for the long-term security assumptions underlying secp256k1. And no Hashstone supporter here is appreciating enough that Waystone is keeping k1 intact, no freezing planned. 

Security engineering should come first. Philosophical agendas should not dictate cryptographic architecture.

-------------------------

conicalflask | 2026-12-22 04:47:09 UTC | #139

[quote="AlanSchaefer, post:138, topic:3835"]
If this were genuinely about user freedom, there should be no fundamental objection to making SHRINCS, P-521 and standalone secp256k1 available through separately identifiable address formats. “User freedom”.

[/quote]

p2mr means that one UTXO can be secured by any of, or any combination of, the three, and the user can decide, at spend time, which spend path to execute. Each on a separately identifiable address format (which is not what Waystone is proposing) would require the user to pick a single signing scheme ahead of time by receiving the coins (or sending them from one address they control to another) into the corresponding address format.

The key difference between Hashstone and Waystone is that Hashstone allows some of those paths to be secp256k1-only, while Waystone doesn't. Both proposals support all three signing schemes under the same address format.

-------------------------

MattCorallo | 2026-12-22 04:43:52 UTC | #140

[quote="shinobi, post:135, topic:3835"]
That is a pretty big mischaracterization, he has stated that there is *no concrete evidence at this time* that secp256k1 is materially broken, and argued like many of us that even in the face of a material security degradation it could remain very safely usable for different value use-cases.

[/quote]

This is untrue. I dunno if you've bothered to watch many of the streams he's been on, but at the pubkey event last week I was at he reiterated a claim, as you did on spaces the other night, that there's a high probability this is some kind of "psyop" to get people to move away from 256k1.

[quote="shinobi, post:135, topic:3835"]
So you think the incredibly paranoid technology averse high net worth individuals would proactively go out of their way to use a new address type meant to alleviate the security risk that class of investor is chiefly worried about in a non-standard way that negates the type of passive protection that exact class of investor currently most focused on?

That is contrived and absurd.

[/quote]

No, I think the not-very-paranoid technology-averse funds will use the software that wallets implement, following the standards put forth by a bitcoin developer community. In the context of today, where developers are going to hardware wallets' githubs and telling them authoritatively that they should consider implementing the required work to migrate to a public-keys-are-private "security" model as *the* way the bitcoin space is moving to post-quantum "security" that is neither contrived nor at all far-fetched.

[quote="shinobi, post:135, topic:3835"]
I think you complete invert the logic of this situation. The reality is that the more people who can be known to unambiguously not be affected by a disabling of 256k1 the more emboldened to try such a fork people interested in doing that would be, the more unambiguous of a migrated population the less people who will be directly financially motivated to resist such a fork and take the effort to intentionally dump the other side.

[/quote]

Ultimately this is all speculation, so I'll simply let it rest - I disagree with your conclusion and prefer my speculation over your speculation, but, well...speculation :slight_smile:

-------------------------

Franky | 2026-12-22 04:43:05 UTC | #141

> @AlanSchaefer Nobody is disabling secp256k1. Waystone preserves backward compatibility.

I think it should have been apparent I was referring to a standalone secp256k1 LEAF, given the overall context of my post, which discusses the user being able to switch from secp256k1 to a more secure leaf under the Hashstone proposal.

Waystone does not allow a standalone secp256k1 leaf option. 

I did not mean to express that old address types would be sunset but was discussing the differences in leaf optionality between Waystone and Hashstone, as the overall context of my comments show.

-------------------------

gmaxwell | 2026-12-22 04:46:59 UTC | #142

[quote="MattCorallo, post:137, topic:3835"]
More generally, though, proposals are not made in a vacuum - the recommendations specifications make, including the implied ones, *do* impact the decisions wallets make.
[/quote]

Not entirely untrue, but that was an avoidable error on your part and the other waystone authors.  You could have taken feedback but instead you responded lecturing that your paternalism was necessary (in your case) or empathized the importance of 5d-chess with the freezer's (in Pieter's case). The result is that you've ceded some influence on norms to authors with a (IMO) clearly superior, more bitcoin-aligned, and more publicly acceptable proposal.

I'd like to move past who proposed what and focus on getting everyone the plain and simple security upgrade they need, and not try tying other agendas to it.

In the interest of good discourse, please respond to the Alan below to confirm that the *Waystone* authors rejected choice of address type-- the move he's attributing without attribution to hashstone (maybe they also did)-- but Alans logic of "If this were genuinely about user freedom, there should be no fundamental objection to making" applies to anyone denying people a choice.

-------------------------

AlanSchaefer | 2026-12-22 04:48:09 UTC | #143

I understand the distinction. 

My objection concerns the explicitly declared governance objective behind that architectural choice and its potential systemic consequences.

Individual spend-time optionality should not be confused with systemic cryptographic agility.

Unfortunately, P2MR alone is not a robust solution to cryptographic exposure. Its protection against attacks targeting public keys depends on those keys remaining undisclosed. Address reuse, xpub sharing and established wallet practices undermine that assumption.

A stronger fallback leaf does not protect funds if an attacker can exploit a weaker alternative spending path.

Expecting millions of users to maintain impeccable public-key hygiene indefinitely is not a sound foundation for systemic security. Nor should we underestimate the economic incentives that could perpetuate reliance on standalone k1 across the ecosystem.

These are security engineering concerns, not philosophical objections to individual freedom.

A cryptographic upgrade should prioritize systemic risk mitigation rather than attempt to engineer consensus on a separate governance issue.

I believe that the Waystone proposal is far from perfect. But it's the best available now, so far.

-------------------------

AlanSchaefer | 2026-12-22 04:53:41 UTC | #144

[quote="gmaxwell, post:142, topic:3835"]
In the interest of good discourse, please respond to the Alan below to confirm that the *Waystone* authors rejected choice of address type-- the move he’s attributing without attribution to hashstone (maybe they also did)-- but Alans logic of “If this were genuinely about user freedom, there should be no fundamental objection to making” applies to anyone denying people a choice.

[/quote]

Criticizing Waystone does not make Hashstone a better proposal.

The burden remains on Hashstone proponents to explain why standalone secp256k1 should be carried into a cryptographic upgrade specifically intended to reduce dependence on it.

Major technology companies are already preparing transitions away from potentially vulnerable elliptic curve cryptography. Recent security warnings and AI-driven mathematical advances deserve serious technical consideration, not dismissal on philosophical grounds.

Meanwhile, Hashstone explicitly states:

> «Bringing k1 along also ensures that future consensus participants can’t incidentally retire Bitcoin’s original crypto system by, for example, freezing “old, unsafe” output types.»

The governance objective is written in black and white. It is not something I have inferred.

Deliberately undermining future cryptographic agility to pursue a governance objective is fundamentally at odds with sound security engineering.

I find this agenda-first approach unacceptable. Attacking Waystone does nothing to resolve this fundamental problem with Hashstone. 

A cryptographic upgrade should be designed around security requirements, not around an attempt to influence the outcome of a separate governance dispute.

-------------------------

gmaxwell | 2026-12-22 05:14:51 UTC | #145

[quote="AlanSchaefer, post:144, topic:3835"]
«Bringing k1 along also ensures that future consensus participants can’t incidentally retire Bitcoin’s original crypto system by, for example, freezing “old, unsafe” output types.»
[/quote]

It's just plainly an error in any case, no need to get worked up about it -- the proposal literally cannot have that effect and so it should be no issue for the authors to remove it. (Freezers will obviously freeze any k1 only branch)

[quote="AlanSchaefer, post:144, topic:3835"]
proponents to explain why standalone secp256k1 should be carried into a cryptographic upgrade
[/quote]

It's been explained many times in this thread:  Because spend time selection is a viable strategy for many users particularly for small frequently transacted amounts, and the alternative is that they will suffer a more certain loss of those outputs to fees and the risk of losing them to an attack is acceptable relative to their value particularly as they already use wallets that do not disclose their scripts to third parties.  Moreover, the forceful *removal* of choice strikes many people as a red flag, and feeds conspiracies that the new schemes are less secure-- on the basis of the heuristic that if its a good thing people should be expected to adopt it completely free of coercion.

[quote="AlanSchaefer, post:144, topic:3835"]
Recent security warnings and AI-driven mathematical advances deserve serious technical consideration
[/quote]
These warnings were quoted in a prior post by another poster and you appear to have conspicuously ignored them.

-------------------------

MattCorallo | 2026-12-22 05:02:53 UTC | #146

[quote="gmaxwell, post:142, topic:3835"]
Not entirely untrue, but that was an avoidable error on your part and the other waystone authors. You could have taken feedback but instead you responded lecturing that your paternalism was necessary (in your case) or empathized the importance of 5d-chess with the freezer’s (in Pieter’s case). The result is that you’ve ceded some influence on norms to authors with a (IMO) clearly superior, more bitcoin-aligned, and more publicly acceptable proposal.

[/quote]

Is your honest view that we’ve somehow ignored feedback? After updating a substantial proposal to upgrade Bitcoin’s core cryptographic assumption twice over the course of a week and a half?

I understand you disagree with some of our conclusions, but suggesting we shouldn’t push back on things we disagree with and instead accept protocol changes we think are not in the Bitcoin system’s best interest just because it might lead to people liking those bad ideas due to years of toxic and broken social dynamics in the Bitcoin space seems very strange to me. Should we always include features in protocol changes to make sure the most vocal critics of “Bitcoin Core” will hold their breath?

[quote="gmaxwell, post:142, topic:3835"]
I’d like to move past who proposed what and focus on getting everyone the plain and simple security upgrade they need, and not try tying other agendas to it.

[/quote]

Strongly agreed, I just think we disagree on the security upgrade most in the best interest of Bitcoin.

[quote="gmaxwell, post:142, topic:3835"]
In the interest of good discourse, please respond to the Alan below to confirm that the *Waystone* authors rejected choice of address type

[/quote]

I believe you suggested to me having multiple address types - one with 256k1 and one without after the Waystone proposal came out, not before. I have no idea if you mentioned it to others prior to that. Nearly every possible idea, including that, has of course come up in the course of conversation over the past two weeks, though it suffers from many of the same issues as having a 256k1-only leaf on its own and I don’t recall it having been discussed or analyzed in any substantial detail - there have been more important fish to fry for most of the past two weeks and I’m quite confident at this point such a proposal would not satisfy critics.

-------------------------

gmaxwell | 2026-12-22 05:23:54 UTC | #147

[quote="MattCorallo, post:146, topic:3835"]
I believe you suggested to me having multiple address types - one with 256k1 and one without after the Waystone proposal came out, not before. I have no idea if you mentioned it to others prior to that.
[/quote]
My that's not what I asked you to clarify, now is it? 

I didn't have any conversation with you about these proposals until after waystone came out-- because before then I'd been lead to believe by Andrew that the revised proposal would be in substance what hashstone now proposes (just letting users choose and no mandatory tripwire, hashstone didn't exist yet or at least wasn't known to me).  But when we did converse and I mentioned the bc1zq/bc1qp you claimed that you had also proposed that division and that it was not supported by the other waystone authors. I also know that I was not alone in suggesting it.

This was no surprise to me because Pieter had rejected the idea when I discussed it with him. Because while it is (somewhat) responsive to your concern about user risk, having the option arguably undermines his stated intent for the proposal (to get as many people as possible not using k1). (I say arguably because as he admits one result will be some users staying on a legacy output type entirely rather than upgrading , rather than upgrading but he believes that would be fewer than the number of people with a k1 leaf if that was an option.-- and I think that's probably true)

-------------------------

MattCorallo | 2026-12-22 05:09:01 UTC | #148

[quote="gmaxwell, post:147, topic:3835"]
My that’s not what I asked you to clarify, now is it?

[/quote]

There were several messages and sentences that your comment could have referred to so I’m honestly not sure which it was. Feel free to specify and I’m happy to clarify, though it’s likely to be tomorrow at this point.

-------------------------

shinobi | 2026-12-22 05:28:07 UTC | #149

[quote="AlanSchaefer, post:138, topic:3835"]
Meanwhile, I have yet to see a serious assessment of the implications of recent AI-driven mathematical advances for the long-term security assumptions underlying secp256k1.

[/quote]

I have yet to see such a serious assessment for secp521r1, or even the consideration of a possible vulnerability or exposure to such advances.

-------------------------

AlanSchaefer | 2026-12-22 05:31:49 UTC | #150

[quote="gmaxwell, post:145, topic:3835"]
These warnings were quoted in a prior post by another poster and you appear to have conspicuously ignored them.

[/quote]

No. What I really mean is that we are losing the focus of the problem. AI advances are not discussed in depth in this topic, meanwhile there's a non zero chance of future classical attacks on 256 (low, but not zero. The risk is asymmetrical). 

Then again, the majority of Hashstone supporters focus appear to be freeze not freeze. Removing that paragraph about Hashstone agenda will not change anything. Hashstone would still driven precisely by that agenda. Meanwhile, I agree with you that this explicit paragraph was an auto goal... in the sense that freezing coins could be in theory still possible, but more difficult. 

The main point is that there's no technical reason to include k1 on this upgrade. Let's reduce the dependancy on k1, meanwhile keeping the current k1 spending outputs still viable for anyone who has a *fetish* for Satoshi's original choice or need to spend the least fees as possible. Bear in mind that 512 fees are not really that high and could be sustainable even for low balance wallets, that's precisely the point about why Waystone included it. 

I perfectly understand the reason why k1 could still be useful for very low balance users. However, my point is that Waystone could still accommodate that with the current spending options. K1 is still operational under Waystone as highlighted above by many users. 

About distinct addresses... While nothing is guaranteed safe, probably putting a k1 upgrade on a separated distinct address could satisfy some Hashstone opposers and help to reach a rough consensus. Besides the characterizations that I've read above. 

If that's about the user freedom I don't see a real technical problem to implement this distinction... At least big enough that could be a concern for Haststone supporters. My point, then again, was a *reductio ab absurdum* not to really suggest that as a viable technical improvement. 

In fact, I prefer not to bother to suggest this as a compromise. I believe Waystone already dropped a lot to be a competitive proposal.

-------------------------

shinobi | 2026-12-22 05:45:54 UTC | #151

[quote="MattCorallo, post:140, topic:3835"]
This is untrue. I dunno if you’ve bothered to watch many of the streams he’s been on, but at the pubkey event last week I was at he reiterated a claim, as you did on spaces the other night, that there’s a **high probability** this is some kind of “psyop” to get people to move away from 256k1.

[/quote]

Emphasis mine, no I did not. I said it was a **possibility**. One that you seem okay flippantly dismissing in a situation where **none of us have any concrete information whatsoever**. *EDIT* And also, I didn't say it was to get US to move off secp256k1, I said it was possible labs were bullshitting about an attack they knew would hit a floor that was still relatively secure simply as a fear play to push regulation of AI favorable to them as incumbents. 

[quote="MattCorallo, post:140, topic:3835"]
No, I think the not-very-paranoid technology-averse funds will use the software that wallets implement, following the standards put forth by a bitcoin developer community. In the context of today, where developers are going to hardware wallets’ githubs and telling them authoritatively that they should consider implementing the required work to migrate to a public-keys-are-private “security” model as *the* way the bitcoin space is moving to post-quantum “security” that is neither contrived nor at all far-fetched.

[/quote]

This is the most ridiculous contrived nonsense on Earth. I speak to this kind of user pretty regularly, as do many of the people I know. One of the sole concerns they have about Bitcoin as a long term investment is exposure to things like AI, and quantum computers, at a fundamental cryptographic level. This is the first group of users who would migrate to a truly quantum safe setup, and the most likely class of users to setup SHRINCS only wallets.

The availability of a wallet setup protecting against some longterms threat would become one of the most discussed subjects amongst that group of users, and awareness would spread rapidly. Your entire characterization of this group of people is so disconnected from reality it borders on intentional fiction.

-------------------------

jamesob | 2026-12-22 05:36:01 UTC | #152

[quote="AlanSchaefer, post:129, topic:3835"]
You are ignoring the explicitly declared governance objective of Hashstone: making future retirement of secp256k1 more difficult in order to discourage freezing forks.
[/quote]

Nowhere has anyone expressed this as a goal of Hashstone.

Our "philosophy" section in OP above lists what the proposal is about:

[quote="jamesob, post:1, topic:3835"]
1. The right approach is the most minimal change that solves for a possible secp256k1 failure.
2. secp256k1 could still be very useful even under weakened security.
3. P2MR is a useful concept in its own right.
4. Making use of a hash-based signature scheme or a larger ECC system should not require users to adopt new, unrelated assumptions or rules.
[/quote]

-------------------------

gmaxwell | 2026-12-22 05:44:27 UTC | #153

[quote="AlanSchaefer, post:150, topic:3835"]
I perfectly understand the reason why k1 could still be useful for very low balance users. However, my point is that Waystone could still accommodate that with the current spending options. K1 is still operational under Waystone as highlighted above by many users.
[/quote]

Waystone only allows k1 in combination with much larger schemes concurrently, blowing those fee considerations.  And legacy script types do not provide alternative spend paths that would work in forks that disable k1, nor alternatives should the user prefer to sign with other schemes instead.

I'd qualify "very low balance", it's a question of outputs more than balances and low has to be relative to fees. And it's easily conceivable that widespread use of stateless shrincs by conservative commercial players could result in $100 tx fees again. In such environments, the difference in signature sizes could make a real dent in frequent transactors.

The combination answers concerns that r1 might have unknown or engineered weaknesses that k1 lacks. But allowing it as an OR is necessary for fee considerations.

[quote="AlanSchaefer, post:150, topic:3835"]
AI advances are not discussed in depth in this topic, meanwhile there’s a non zero chance of future classical attacks on 256
[/quote]

the challenge here is that once we're in the land of speculation then anything is possible and an L_(1/3) attack would leave 521r 'insecure' too in the same sense we worry k1 might become now.  One can't engineer from "anything is possible" -- this is why agility is essential, and keeping ecc points hidden is a conservative position against potential unknown threats now that the security story of ECC is unstable.  I think there is essentially nothing further to discuss on this point.

-------------------------

AlanSchaefer | 2026-12-22 05:45:39 UTC | #154

[quote="jamesob, post:152, topic:3835"]
Nowhere has anyone expressed this as a goal of Hashstone.

Our “philosophy” section in OP above lists what the proposal is about:

[/quote]

Your stated philosophical principles do not negate the explicitly declared governance objective in the proposal itself.

> «Bringing k1 along also ensures that future consensus participants can’t incidentally retire Bitcoin’s original crypto system by, for example, freezing “old, unsafe” output types.»

The rationale for retaining standalone k1 within the same output type is explicitly linked to discouraging hypothetical future freezing forks.

It's extremely difficult for you to deny that this would require a different governance assessment. It is also difficult to deny that Waystone is not supporting or facilitating freeze. In summary, you are not opposing a freeze proposal. 

If I am mistaken, and user optionality is indeed the objective, I challenge you to make the full Hashstone functionality available under a distinct, identifiable address format. 

No functionality would be lost. No spend-time optionality would be sacrificed. Users would remain entirely free to choose.

That would substantially undermine my criticism of Hashstone as an agenda-first proposal.

Until then, the governance objective explicitly stated in your own proposal remains unaddressed. Reiterating your supposed philosophical principles does not resolve that contradiction.

-------------------------

gmaxwell | 2026-12-22 05:48:50 UTC | #155

[quote="AlanSchaefer, post:154, topic:3835"]
I challenge you to make the full Hashstone functionality available under a distinct, identifiable address format.
[/quote]

Hashstone as proposed is already a strict superset of waystone, so nothing more is needed. Waystone's authors told me that they would not accept a version that enables a k1 only branch under an identifier, so there is nothing hashstone's authors can do to heal that schism since the waystone authors that expressly reject user choice.

-------------------------

AlanSchaefer | 2026-12-22 05:50:04 UTC | #156

[quote="gmaxwell, post:153, topic:3835"]
the challenge here is that once we’re in the land of speculation then anything is possible and an L\_(1/3) attack would leave 521r ‘insecure’ too in the same sense we worry k1 might become now. One can’t engineer from “anything is possible” – this is why agility is essential, and keeping ecc points hidden is a conservative position against potential unknown threats now that the security story of ECC is unstable. I think there is essentially nothing further to discuss on this point.

[/quote]

“Anything is possible” is not a meaningful security argument. P-521 offers an exponentially greater security margin against known generic classical attacks than secp256k1. Even a hypothetical L(1/3) attack would not establish equivalent practical insecurity for both curves. Its complexity, constants and concrete computational requirements would matter.

More importantly, we are not dealing with purely hypothetical concerns in a vacuum. We are witnessing unprecedented AI-driven mathematical advances and explicit warnings from major cybersecurity institutions.

You may distrust the NSA, question its motivations or believe it is overstating the threat. But dismissing these developments would hardly constitute a prudent security engineering approach.

Nobody is claiming that P-521 is invulnerable or that secp256k1 is already broken. The objective is to increase our security margins under uncertainty.

Even independently of the recent NSA warnings, Bitcoin's cryptographic upgrade is long overdue. Cryptographic agility means preparing for technological change, not waiting until existing assumptions have demonstrably failed.

-------------------------

xstoicunicornx | 2026-12-22 05:53:33 UTC | #158

[quote="Specter1, post:109, topic:3835"]
That’s encouraging, but how much of this behaviour is driven by the current sense of urgency?

[/quote]

If you took the time to follow the link that CornHarvest kindly provided you would see that its a steep drop starting in November. Here is the link again https://bitview.space/exposed/

[quote="Specter1, post:109, topic:3835"]
I’d also imagine that some of these users are taking temporary precautions while waiting for alternatives like P-521 and SHRINCS to become available. That doesn’t necessarily mean they’d be comfortable relying on public key hygiene as a long-term security model.

[/quote]

Agree (I don't know if anyone was even arguing that this is what it means), however it does mean that we can't draw conclusions about users pubkey hygiene from historical trends as you argued here:

[quote="Specter1, post:101, topic:3835"]
Because in the event of a secp256k1 break, the protection offered by that fallback depends on users maintaining good public key hygiene. And as on-chain data has repeatedly shown, that’s far from common practice across the Bitcoin ecosystem.

[/quote]

Clearly user behavior is actively changing in light of the recent fear of a secp256k1 break.

-------------------------

AlanSchaefer | 2026-12-22 05:55:03 UTC | #159

[quote="gmaxwell, post:155, topic:3835"]
Hashstone as proposed is already a strict superset of waystone, so nothing more is needed. Waystone’s authors told me that they would not accept a version that enables a k1 only branch under an identifier, so there is nothing hashstone’s authors can do to heal that schism since the waystone authors that expressly reject user choice.

[/quote]

That is precisely the response I expected.

The refusal to distinguish outputs supporting standalone k1 (then again as a *reductio ab absurdum* argument) , while invoking user freedom as the primary justification, only reinforces my criticism.

Hashstone is  a manipulative and unacceptable proposal because it prioritizes an explicitly declared governance agenda under the guise of user freedom.

Security engineering and cryptographic agility should take precedence over attempts to influence future governance decisions.

I believe that's incredibly clear. I see little value in repeating facts.

-------------------------

xstoicunicornx | 2026-12-22 05:59:21 UTC | #160

[quote="AlanSchaefer, post:159, topic:3835"]
Security engineering and cryptographic agility should take precedence over attempts to influence future governance decisions.

[/quote]

If I have more optionality on how to spend my bitcoin with hashstone than waystone, doesn't hashstone have more cryptographic agility than waystone? If not please explain.

-------------------------

shinobi | 2026-12-22 05:59:51 UTC | #161

[quote="AlanSchaefer, post:159, topic:3835"]
The refusal to distinguish outputs supporting standalone k1 (then again as a *reductio ab absurdum* argument) , while invoking user freedom as the primary justification, only reinforces my criticism.

[/quote]

What the hell are you talking about? Refusing to force users to dox their internal script structure means...he doesn't support user choice? Because he won't go along with you demanding users are coerced into making the choice YOU want them to? 

That is incoherent. Are you just spitting LLM slop?

-------------------------

zkchesterton | 2026-12-23 23:42:55 UTC | #162

I've thought and talked a lot about this proposal since it was announced, and the conclusion that I have come to is that Hashstone is actually the more conservative proposal over Waystone because it takes fewer assumptions as to whether, to what degree, and under what timelines these hypothetical breaks may occur.

As best as I can tell, the only counter argument to allowing k1 standalone by Waystone camp is that it is irresponsible to allow for a situation in which a user may reveal a naked pubkey that might end up being toxic waste in the future. This coupled with the promotion of a 521 standalone obviously begs the question of where on earth is the confidence coming from with everything that's happening to draw the line of assumed security so precisely at a \~2x keysize increase? The answers to this range between "intuition" and "rumours". When you point out that the inclusion of a SHRINCS branch / pre-existing promotion of tripwire necessarily assumes the possibility naked 521r pubs are unsafe the responses seem to either stop entirely or spiral into extremely long purely philosophical screeds with very little informational content.

A genuine question I have for people in the Waystone camp, are you really comfortable publicly promoting the safety of naked 521r pubs right now (I certainly am not) and if so how can you square that with simultaneously promoting SHRINCS?

If there is even a remote possibility that 521r may become strictly necessary at some point in the future then the maximally responsible thing to do is to become deadly serious about avoiding address re-use / xpubs for 256k right now.

If there is even a remote possibility that SHRINCS may become strictly necessary at some point in the future then the maximally responsible thing to do is to become deadly serious about avoiding address re-use / xpubs for 256k AND 521r right now.

Since both camps agree in the possibility that SHRINCS may become strictly necessary, they should be agreeing about what the maximally responsible thing to do is, but despite the fact that the hashstone camp is home to the people who think this whole thing is almost certainly a nothingburger, these conversations suggest that somehow hashstone is **also** home to the people that think that 521r should not be considered safe for business-as-normal use.

I can't explain this logically, the only guess I have is that it comes down to Hashstone having a philosophy that is more intellectually humble, which is a real boon in an environment where intellectual pride is increasingly becoming an attack vector in all kinds of ways.

Bottom line is Hashstone's philosophy seems to be "prepare for the worst, hope for the best", with the understanding that there are very real and concrete costs associated with NOT hoping for the best, and Waystone's philosophy seems to be "prepare for the worst, sort of".

Ack Hashstone.

-------------------------

shinobi | 2026-12-22 06:10:06 UTC | #164

I did, by trivially pointing out the internal contradiction. So I will repeat my question, are you just reposting the output of LLMs, or the condensed and rewritten output of LLMs?

-------------------------

AlanSchaefer | 2026-12-22 06:26:14 UTC | #165

[quote="xstoicunicornx, post:160, topic:3835"]
If I have more optionality on how to spend my bitcoin with hashstone than waystone, doesn’t hashstone have more cryptographic agility than waystone? If not please explain

[/quote]

More options don't guarantee better cryptographic agility. Real agility means moving off phased out primitives in a decent timeline. If incentives keep people on the weakest option, it's not an engineering best practices , and picking a stronger spending path doesn't stop attackers from exploiting a weaker one. I repeat. Individual choice isn't the same as systemic resilience...

-------------------------

Franky | 2026-12-22 06:28:54 UTC | #166

[quote="AlanSchaefer, post:159, topic:3835"]
Hashstone is a manipulative and unacceptable proposal because it prioritizes an explicitly declared governance agenda under the guise of user freedom.

[/quote]

I'm still unclear how you can so strongly moralize that Hashstone is inherently manipulative and unacceptable but don't apply that some logic to Waystone despite lead author @sipa 's own explicitly declared governance agenda to deter freeze attempts:

> The main signal we get from seeing coins migrate, if that is a reliable signal, then if migration happens at scale it makes it clear how little value a freezing fork attempt would have. Nothing can be done about lost coins, but in a fortuitous scenario where a large part of active coins do migrate, it seems extremely valuable that this fact is uncontestable. Doubt about how much is exposed to secp256k1 will only encourage freezing, or make freezing forks more appealing.

[Source](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/123)

I realize you don't agree with @sipa , but if you can support Waystone despite objecting to some of the author's rationals, isn't it reasonable that people can support Hashstone even if they don't agree with every word written by its author?

Furthermore, the Hashstone author subsequently clarified is not the proposal's goal or philosophy, yet you are criticizing people who didn't write that sentence and are not proposal authors as having the same secret, malign intentions.

Given the Hashstone website says that "staying on taproot while others move to the new output type splits the anonymity set in two, worsening privacy for everybody." (https://hashstone.org/), the proposers have already expressed a technical goal of the proposal that would justify not having two prefixes \[e.g. bc1zk and bc1zr\] that has nothing to do with a governance agenda related to a freeze fork (albeit in a different context).

Personally, I'd just have two address types because ... just get me upgraded, thanks, but I think the premise of your ultimatum:

> If I am mistaken, and user optionality is indeed the objective, I challenge you to make the full Hashstone functionality available under a distinct, identifiable address format.

> No functionality would be lost. No spend-time optionality would be sacrificed. Users would remain entirely free to choose.
>
> That would substantially undermine my criticism of Hashstone as an agenda-first proposal.
>
> Until then, the governance objective explicitly stated in your own proposal remains unaddressed. Reiterating your supposed philosophical principles does not resolve that contradiction.

is flawed, because... if condensing the anonymity set of both secp256k1 and upgraded users is a goal of Hashstone, as stated ... then that goal would be sacrificed by accepting your ultimatum.

-------------------------

xstoicunicornx | 2026-12-22 06:38:25 UTC | #167

[quote="AlanSchaefer, post:165, topic:3835"]
Real agility means moving off phased out primitives in a decent timeline

[/quote]

Are you suggesting that we turn off secp256k1 for existing outputs? If not, then this will never be accomplished. If so, then I think we have fundamental differences.

[quote="AlanSchaefer, post:165, topic:3835"]
If incentives keep people on the weakest option, it’s not an engineering best practices

[/quote]

Incentives will keep people on the safe option because people are incentivized not to lose their money.

[quote="AlanSchaefer, post:165, topic:3835"]
picking a stronger spending path doesn’t stop attackers from exploiting a weaker one

[/quote]

In the context of one specific output, yes it does. In the context users in general, sure but there is no way to turn off existing vulnerable outputs (unless you do aim to turn off existing outputs).

[quote="AlanSchaefer, post:165, topic:3835"]
Individual choice isn’t the same as systemic resilience

[/quote]

Systemic resilience is built on individual choice. What is your criteria for systemic resilience?

-------------------------

AlanSchaefer | 2026-12-22 06:40:35 UTC | #168

[quote="Franky, post:166, topic:3835"]
flawed, because… if condensing the anonymity set of both secp256k1 and upgraded users is a goal of Hashstone, as stated … then that goal would be sacrificed by accepting your ultimatum.

[/quote]

The REAL Hashstone goal is not anonimity but... unfortunately... Agenda-first proposal. This is under the disguise of "user freedom". I mean... This is not me speculating, it's literally in the first post and in their proposal content. 

Eventual trolling against me doesn't change the arguments that I have raised. 

About your Waystone concerns, i already replied above... 

It's the other way around, in a technical assessment. I forward you to my replies above. 

I'm glad that this discussion is public, by the way.

-------------------------

AlanSchaefer | 2026-12-22 06:42:00 UTC | #169

[quote="xstoicunicornx, post:167, topic:3835"]
Are you suggesting that we turn off secp256k1 for existing outputs? If not, then this will never be accomplished. If so, then I think we have fundamental differences.

[/quote]

No. Never suggested that. I've stopped reading here because you're ignoring the messages in this topic. So replying to you is useless unfortunately.

-------------------------

shinobi | 2026-12-22 06:44:14 UTC | #170

You seem awfully confident about the contents of other people's heads.

-------------------------

shinobi | 2026-12-22 06:57:19 UTC | #172

You are literally sitting here repeatedly accusing other

[quote="AlanSchaefer, post:171, topic:3835"]
You have already multiple flagged posts by several users all around this forum.

[/quote]

You mean by you? 

And accusing me of ad hominem while you are repetitively ignoring the clearly stated goals other people have laid out, and stating their real goals are actually things you are just baselessly asserting, is ironic to say the least.

-------------------------

xstoicunicornx | 2026-12-22 07:03:10 UTC | #174

[quote="AlanSchaefer, post:169, topic:3835"]
No. Never suggested that. I’ve stopped reading here because you’re ignoring the messages in this topic. So replying to you is useless unfortunately.

[/quote]

Convenient. So many replies but the one where you can't reconcile your two opposing statements is the one that its "useless" to reply.

[quote="AlanSchaefer, post:165, topic:3835"]
Real agility means moving off phased out primitives in a decent timeline.

[/quote]

I genuinely just want to know how you can say this must be a goal of the pq softfork when you also recognize that freezing existing outputs is not an option and it will never be phased out.

-------------------------

gmaxwell | 2026-12-22 07:13:13 UTC | #175

Someone argued that argument that users with bad security choices
could have 'systemic consequences' as a basis for restricting those choices.

@shinobi responded, with the rhetorical point (post repeated in entirety:)

> You know what, stupid uneducated people could vote wrong.
>
>If a lot of stupid uneducated people vote wrong, that has systemic consequences for society at large!
>
> I think we shouldn't allow stupid people to vote.

This was an on-topic and on the mark rebuttal for the point, and if anything just a bit weak (voting fairly directly chooses policy for everyone, bad wallet scripts directly impact just those who use them).

I don't agree that K1 branch users would be stupid/careless/etc. but some commenters apparently think they are, but even if they were this should be addressed with education (or darwinism :( ) and not restrictions at the consensus protocol level. 

It was not insulting any participant here, contributed to the discussion, and should not have been removed.

[quote="AlanSchaefer, post:173, topic:3835"]
The answer of gmaxwell and the subsequent development rigidity confirmed the agenda-first proposal.
[/quote]

I have no involvement with the development of hashstone or any other part of bitcoin. And, contrary to your implication *I* promoted the "two address type" to the authors of waystone as a compromise between the demands, only for them to reject it.  According to you this substantiates that they have an "agenda-first" proposal.

-------------------------

shinobi | 2026-12-22 07:10:58 UTC | #176

[quote="AlanSchaefer, post:173, topic:3835"]
My points are raised verbatim from the first post. The original Hashstone proposal

[/quote]

And? Raising a singular goal out of many does not magically invalidate, or make illegitimate, the other goals of the proposal. Which is what you keep doing and claiming. Such as your insistence that "privacy isn't a real goal!" so not making compromises that would undermine that goal in service of another proves that it's not a real goal!

A very circular incoherent argument, which at its root, is buttressed solely by you going "No, your stated goal isn't real, you made it up and you're lying, so just do what I say!"

-------------------------

AlanSchaefer | 2026-12-22 07:11:51 UTC | #177

Your whole reply was based on the premise what I wanted to freeze old outputs... False. I stated it clearly. 

That's why I didn't even reply. The premises would be wrong and your entire message is therefore useless. 

Bear in mind. You are not even on Twitter or Facebook. I expect that the bare minimum is reading all the messages, out of respect of all partecipants who are dedicating their FREE time for that. Nagging "too many messages" appear to be not constructive and a waste of time for anyone.  My 2 cents.

-------------------------

hugomofn | 2026-12-22 07:20:18 UTC | #178

Hugo, Nunchuk founder here. I'm going to respond to @Specter1's posts.

A few clarifications and thoughts from our side:

1. **Missing context and defaults.** If you are going to quote us, please include the full post. That screenshot was part of a longer post (quoted in full below) where we explicitly noted that options 1 and 2 require avoiding address reuse and keeping wallet config files private, and that it was an early UI concept. Most users stick with wallet defaults, which is why `(secp256k1 + P-521)` is the first, pre-selected, and **Recommended** option.

2. **Tier labels.** I actually agree that labeling option 2 "Lowest fee" frames it around cost rather than reduced protection. This was a first-pass mockup to help users and devs visualize P2MR flows and gather feedback. In a real implementation, we'd likely rename the tiers to something like *Single / Double / Triple protection* for simplicity and add explicit warning screens explaining the trade-offs whenever a user moves off the Recommended default.

3. **Waystone's internal contradiction.** Waystone bans standalone `secp256k1`, yet explicitly allows standalone `P-521` (and I doubt many Waystone proponents would object if our lower-fee option used standalone `P-521` instead). `P-521` is still ECC: if ECC breaks classically or once quantum computing becomes practical, both fail the same way, while standalone `P-521` adds near-term risk from newly retrofitted, less battle-tested libraries. That means Waystone contradicts its own premise while still leaving wallets to warn users about public-key exposure, address reuse, and private descriptors anyway.

4. **Consensus can't really prevent standalone secp256k1 usage.** Even under Waystone, wallets with legacy hardware signers that only support secp256k1 could still end up pairing them with a dummy or hot P-521 key just to satisfy consensus rules, giving users the illusion of double-curve protection while adding protocol complexity and extra witness weight.

For full context, here is the original post accompanying the mockup:

> We've updated our quantum-safe wallet proof of concept for Hashstone: Hashcover plus P-521, a much larger curve than Bitcoin's secp256k1. Unlike Waystone, Hashstone still allows standalone secp256k1, so wallets and users can choose.
>
> Using these primitives, Nunchuk could offer 3 protection levels:
>
> 1. Double protection (recommended): everyday spends require both secp256k1 and P-521 (\~30% higher fees than Lowest fee). Adds SHRINCS as a fallback if a quantum threat appears.
> 2. Lowest fee: secp256k1 only on everyday spends, with a SHRINCS fallback if needed.
> 3. Always SHRINCS: all three signatures on every spend, from day one. Stays protected even if your public keys or wallet config file are leaked. About 10× the fee, for coins you rarely move.
>
> (For options 1 and 2: avoid address reuse and keep your wallet config file private for best security.)
>
> Concept only. Hashstone, P2MR, and SHRINCS are still drafts.

-------------------------

AlanSchaefer | 2026-12-22 07:47:43 UTC | #179

[quote="shinobi, post:176, topic:3835"]
proposal. Which is what you keep doing and claiming. Such as your insistence that “privacy isn’t a real goal!” so not making compromises that would undermine that goal in service of another proves that it’s not a real goal!

A very circular incoherent argument, which at its root, is buttressed

[/quote]

No incoherence. You are just mad that Hashstone supporters shoot themselves in the foot by exposing their manipulative tactics even in their first post.

A proposal can have several legitimate objectives and still be unacceptable because of one controversial design objective. I do not need to invalidate every other goal of Hashstone to oppose its explicitly declared governance agenda.

On top of that, you are ignoring all my technical comments about why Waystone makes MORE sense from an engineering perspective... Besides the fact that it's far from perfect.

It's wildly unacceptable that this agenda-first proposal is marketed under the disguise of "user freedom". At least drop this disguise for a fucking decent amount of transparency.

Then again, your tone is unacceptable. Don't be condescending crying that I am responsible of some reporting, lol. I told you that you was already flagged way before I joined the forum.

-------------------------

xstoicunicornx | 2026-12-22 07:20:52 UTC | #180

[quote="AlanSchaefer, post:177, topic:3835"]
Your whole reply was based on the premise what I wanted to freeze old outputs

[/quote]

Actually I asked you a question, which you took to be an accusation.

A lot of hot air about why you didn't reply but still didn't reply to my simple question.

[quote="xstoicunicornx, post:174, topic:3835"]
[quote="AlanSchaefer, post:165, topic:3835"]
Real agility means moving off phased out primitives in a decent timeline.

[/quote]

I genuinely just want to know how you can say this must be a goal of the pq softfork when you also recognize that freezing existing outputs is not an option and it will never be phased out.

[/quote]

I still genuinely want to know.

-------------------------

RobinLinus | 2026-12-22 07:23:55 UTC | #181

Giving users and wallet devs optionality is generally a good thing IMO. I doubt holders of a substantial share of the bitcoin supply would knowingly accept a material risk of losing their funds just to save on fees.

I therefore struggle to see how allowing standalone secp256k1 leaves would introduce material systemic risk unless market forces were fundamentally broken, in which case we'd have bigger problems than signature schemes.

ACK Hashstone.

-------------------------

gmaxwell | 2026-12-22 07:26:33 UTC | #182

Thanks for following up, I hope your proposal adds a r521+k1 branch as an OR to the k1 option, in addition to the shrincs.  Because you have the shrincs branch I believe it will cost the users absolutely nothing in the common spend path, and it may be bacon saving if later k1's weakness becomes material and fees are high enough to make the shrincs path an unattractive rescue option.

Regarding dummies, I agree. it takes ~1 line of python and one constant to construct a valid 521r1 signature with a static pubkey and nonce (say the ones for a private key of 4).  If someone is going to do something less secure they shouldn't have an extra incentive to hide it.

-------------------------

shinobi | 2026-12-22 07:28:03 UTC | #183

[quote="AlanSchaefer, post:179, topic:3835"]
It’s wildly unacceptable that this agenda-first proposal is marketed under the disguise of “user freedom”. At least drop this disguise for a fucking decent amount of transparency.

[/quote]

How is discouraging the confiscation of people's valid and spendable bitcoin by consensus "disguising" with disingenuous "user freedom."

Can you coherently explain that?

-------------------------

AlanSchaefer | 2026-12-22 07:28:13 UTC | #184

Already replied above. Summarizing there but better explained in my previous messages. 

You’re mixing up two different things: phasing out an old cryptographic primitive and invalidating existing spending conditions.

A smooth migration doesn’t mean necessarily freezing legacy coins. It means offer option and guidance to users toward stronger cryptography so the system’s overall exposure shrinks over time.

The more Bitcoin moves to post-quantum security, the smaller the vulnerable supply gets. That actually lowers both the economic incentive and the security argument for a freezing fork. Ironically, keeping people tied to k1 just to avoid a freeze could end up doing the exact opposite. Bear in mind, Hashstone devs reject a distinction of any k1 address (k1 is upgraded at the same time of pq). 

Backward compatibility doesn’t mean dragging every legacy primitive into every new output type. And whether vulnerable old outputs should ever be frozen is a completely separate debate that needs its own consensus.

-------------------------

shinobi | 2026-12-22 07:38:05 UTC | #186

[quote="AlanSchaefer, post:185, topic:3835"]
Stop namecalling if you cannot even fucking read.

[/quote]

...where did I call you any names? I most certainly did not do that.

-------------------------

Franky | 2026-12-22 07:35:33 UTC | #187

[quote="AlanSchaefer, post:168, topic:3835"]
The REAL Hashstone goal is not anonimity but… unfortunately… Agenda-first proposal. This is under the disguise of “user freedom”. I mean… This is not me speculating, it’s literally in the first post and in their proposal content.

Eventual trolling against me doesn’t change the arguments that I have raised.

About your Waystone concerns, i already replied above…

It’s the other way around, in a technical assessment. I forward you to my replies above.

I’m glad that this discussion is public, by the way.

[/quote]

You are free to believe as you wish.

Nevertheless, I pointed out in the post you're responding to that your (as you called it) "*reductio ad absurdum*" argument for that belief falls apart logically once you consider that 'user freedom' and 'manipulative agenda proposal' are not the only two possible motivations someone might support or oppose separate address types. If a third reason exists, your *reductio* setup is incomplete so the *absurdum* endpoint does not follow.

And that wasn't even just a logical point... I cited a relevant third reason directly from the proposal content.

Your giving out an ultimatum to accept two address types, while arguing that refusal to accept the ultimatum is evidence someone doesn't actually believe in user choice but instead has a manipulative agenda... does not hold up logically.

-------------------------

AlanSchaefer | 2026-12-22 07:38:59 UTC | #188

[quote="gmaxwell, post:175, topic:3835"]
I have no involvement with the development of hashstone or any other part of bitcoin. And, contrary to your implication *I* promoted the “two address type” to the authors of waystone as a compromise between the demands, only for them to reject it. According to you this substantiates that they have an “agenda-first” proposal.

[/quote]

Yes. I know this is not your proposal and your attempt for the compromise was in good faith. However, in the current shape and forms I can't see Hashstone to be approved in that way, especially when agenda-first concerns are unfortunately unaddressed. Technical concerns are also unaddressed. 

Our only aim should be moving to a stronger encryption. We will keep k1 but in a way we should try to encourage people to willingly move to stronger encryptions...

-------------------------

AlanSchaefer | 2026-12-22 07:43:48 UTC | #189

My objection doesn't depend on guessing every possible motivation behind this.

Hashstone's governance goal is spelled out right in the proposal itself, so I don't need to infer it from your pushback against separate address types.

I'm also not saying that privacy and user choice aren't legitimate goals alongside it. They can be.

But having other valid goals doesn't erase my problem with the governance objective. Right now, you're arguing against a side point while leaving my main criticism unanswered.

Devs should sit down and counter argument with a real thing. Not by rethoric. Mine was just a practical suggestion that you are completely entitled to ignore and dismiss.

-------------------------

xstoicunicornx | 2026-12-22 08:01:58 UTC | #190

[quote="AlanSchaefer, post:184, topic:3835"]
You’re mixing up two different things: phasing out an old cryptographic primitive and invalidating existing spending conditions

[/quote]

How do you phase out an old cryptographic primitive without invalidating existing spending conditions? I think this is the root of my question.

[quote="AlanSchaefer, post:184, topic:3835"]
The more Bitcoin moves to post-quantum security, the smaller the vulnerable supply gets.

[/quote]

Agree. There are 3 different groups that I can tell:

1. lost coins
2. those who want pq scheme (with or without k1)
3. those who want only k1 (think pq is 100% a scam)

Only 1 and 3 are going to be part of the vulnerable supply. Why would giving a k1 only path make group 3 any bigger? Any one in group 3 wouldn't be interested in waystone nor hashstone. Moreover, the size of those in group 3 pales in comparison to the size of group 1, which we can do absolutely nothing about. So offering k1 only spend path doesn't seem to meaningly impact the volume of the vulnerable supply. Do you see these groups differently?

[quote="AlanSchaefer, post:184, topic:3835"]
And whether vulnerable old outputs should ever be frozen is a completely separate debate that needs its own consensus.

[/quote]

It doesn't need debate we aren't freezing coins.

-------------------------

ajtowns | 2026-12-22 08:01:34 UTC | #191

[quote="jamesob, post:1, topic:3835"]
For SHRINCS, we add a dedicated opcode. This allows us to keep the large witness elements necessary for SHRINCS confined to a single opcode, and makes all changes backwards compatible to a P2TR environment.
[/quote]

FWIW, I don't think that makes much sense: (a) putting shrincs signatures into p2tr leaves still leaves the coin vulnerable to secp256k1 breaks via the key path, and without a secp256k1 break, a shrincs spend is just more complicated and expensive than a secp256k1 spend; (b) with a new address type, reusing the existing CHECKSIG opcodes and just keying off pubkey length or length+prefix for whether a large signature is permissable should work fine.

Also, would be easier if the default branch on the hashstone/bips repo was the current version of the proposal.

-------------------------

hugomofn | 2026-12-22 08:04:04 UTC | #192

Great point. Adding a free `P-521 + secp256k1` middle escape hatch top the k1 option is a nice win. We'll incorporate that into the next iteration. Thanks, Greg!

-------------------------

hugomofn | 2026-12-22 08:20:36 UTC | #193

Updated our mockup, incorporating your idea.

X post: https://x.com/nunchuk_io/status/2135289106540499150

![choose-protection-v2|666x500](upload://x8qLcRDvRbH9S0T5D9c7yLPFWls.jpeg)

-------------------------

cmd | 2026-12-22 08:34:28 UTC | #194

I think both sides are at an impasse. But there's a marginalization coming from the other side that is alarming. When one side openly dismisses the other as a "loud minority", next step is to force through a decision while claiming "consensus". I hope that is not the case.

ACK Hashstone. What is the best way to contribute?

-------------------------

gmaxwell | 2026-12-22 08:34:27 UTC | #195

Have patience, these things take a little bit and underlying software is being developed in any case so it's not (yet) a delay.

-------------------------

darioAnongba | 2026-12-22 10:46:24 UTC | #196

[quote="cmd, post:194, topic:3835"]
I think both sides are at an impasse.

[/quote]

I wouldn't say this yet. Most of the conversation has been monopolised by a handful of accounts here, most among them are not authors of the proposal (and sound like bots?) 

In the grand scheme of the proposal, we're only discussing a tiny discrepancy and we yet have to hear from the other Waystone authors. 

I say we give it time

-------------------------

Specter1 | 2026-12-22 11:04:10 UTC | #197

[quote="hugomofn, post:178, topic:3835"]
3. **Waystone’s internal contradiction.** Waystone bans standalone `secp256k1`, yet explicitly allows standalone `P-521` (and I doubt many Waystone proponents would object if our lower-fee option used standalone `P-521` instead). `P-521` is still ECC: if ECC breaks classically or once quantum computing becomes practical, both fail the same way, while standalone `P-521` adds near-term risk from newly retrofitted, less battle-tested libraries. That means Waystone contradicts its own premise while still leaving wallets to warn users about public-key exposure, address reuse, and private descriptors anyway.

[/quote]

I don’t see the contradiction. The whole point of P-521 is to offer a relatively inexpensive alternative to SHRINCS without continuing to rely on secp256k1, given the uncertainty surrounding it.

The other benefit is that if 256-bit curves become practically vulnerable first, P-521 could buy us valuable time to migrate towards post-quantum signatures without having to do so in a panic.

Sure, if a new attack renders both curves practically vulnerable at the same time, that advantage disappears. But why should we assume that’s how things will play out?

Nobody is claiming P-521 is a permanent solution.

> **Consensus can’t really prevent standalone secp256k1 usage.** Even under Waystone, wallets with legacy hardware signers that only support secp256k1 could still end up pairing them with a dummy or hot P-521 key just to satisfy consensus rules, giving users the illusion of double-curve protection while adding protocol complexity and extra witness weight.

Sure, a wallet could deliberately use a dummy P-521 key to maintain compatibility with older hardware. But how many reputable wallet developers would be willing to publicly defend such an implementation?

There’s a considerable difference between deliberately bypassing a security requirement and offering standalone secp256k1 as a perfectly legitimate low-fee option to ordinary users.

The goal isn’t to make it impossible for someone to rely solely on secp256k1. It’s to avoid encouraging its continued use at scale in the new output type.

And if they’re going to pay the additional transaction fees associated with P-521 anyway, one of the main incentives for sticking with standalone secp256k1 is already gone.

-------------------------

Specter1 | 2026-12-22 11:16:29 UTC | #198

[quote="hugomofn, post:193, topic:3835"]
Updated our mockup, incorporating your idea.

[/quote]

I appreciate the updated mockup. I don’t know what share of the market Nunchuk represents, but getting this right across the entire ecosystem would require a coordinated effort between wallets and exchanges, along with educating millions of users, all within a relatively short timeframe that I’m not convinced we have.

At the very least, standalone secp256k1 should be an explicit opt-in, with a clear warning that address reuse or public key disclosure could put your funds at risk in the event of a break, even with a SHRINCS fallback.

You could make the same argument about P-521, of course. But the immediate concern that prompted this whole discussion is the security of 256-bit curves. I haven’t seen the same level of concern expressed about P-521.

If we could get broad agreement among wallet developers to favour the other signature schemes by default and reserve standalone secp256k1 for advanced users who explicitly opt in, I wouldn’t be opposed to its inclusion. But how do we make sure that actually happens?

Greg argues that the community will put pressure on wallets and exchanges to do the right thing. Fair enough, and this updated mockup is a good example of that working. But how much of the wallet and exchange market is actually represented in this discussion and what makes us confident that other wallets and exchanges, many of which aren’t even participating in these discussions, will be equally receptive?

And why introduce something that requires the community to constantly police wallet implementations when we could avoid that particular problem altogether by leaving standalone secp256k1 out?

Everyone’s paying attention right now. How many people will still be doing so six months or a year from now, especially if nothing happens.

-------------------------

kryptomacht | 2026-12-22 11:55:37 UTC | #199

secp256k1 should stay the underlying backbone of Bitcoin, otherwise there are other cryptographic currencies people can migrate to. If wallet devs want to add SHRINCS or even p-521, ok fine, but there is no logical or factual reason the Bitcoin Core dev team should be pushing anything.

Something that is really worrisome is that the Bitcoin Core devs are all one way or the either forcing this change and the worse part is that it feels very.....Stalin-isque Dictator like. Nobody even asked for this, but it's ripping the community apart because there is no evidence of the claim that Bitcoin's current cryptography has been weakened in anyway. For those who grew up in East Germany, this was remembered as the Stasi telling people what was good for them, what was not good for them and I just think this is not how Bitcoin Core should come off.

Either bring the facts and evidence about secp256k1 or leave it alone. Everything else is getting owned except for Bitcoin, lets keep it that way please.

-------------------------

vukolic | 2026-12-22 12:26:00 UTC | #200

This discussion does not seem to be converging. We should hence upgrade with two address types (one for Hashstone, the other for Waystone). 

Nice side-effect is we would be able to track "who was more right" without forking the chain.

-------------------------

adam3us | 2026-12-22 12:35:31 UTC | #201

if there is indicative information that few coins are affected, that's useful information to the market and to migration initiatives. markets like information and signals. IMO it's unproductive to think in terms of tactical signal hiding, on either view, just have best effort, opt-in signaling and trust the market. if 2015 fork war taught us anything, it should be that the market resolved it not politicking, not technology, not developers, not miners. and how else would or could it be resolved in a bearer free market money.

[quote="shinobi, post:135, topic:3835"]
the more people who can be known to unambiguously not be affected by a disabling of 256k1 the more emboldened to try such a fork people interested in doing that would be

[/quote]

i think the opposite, and I'm a trader. there's less financial incentive as people can with more conservative, wider range of more assumptions relax that the market can smoothly absorb smaller amounts of coins, preserve bearer unfreezability, avoid a contentious fight, and assume some economic rationality of the people stealing residual lost coins, or un-migrated coins.

on the plus side there was indication in the last few weeks already that coins wrongly thought "lost" were pre-emptively migrated to p2wpkh or p2wsh hashed address formats, and so the trope that most early coins are lost is already being part dispelled even before there's a upgrade to migrate to.

-------------------------


AdamISZ | 2026-12-22 12:36:18 UTC | #202

[quote="vukolic, post:200, topic:3835"]
This discussion does not seem to be converging. We should hence upgrade with two address types (one for Hashstone, the other for Waystone).
[/quote]

Interestingly, I've proposed this option in private and I learned in this thread that @gmaxwell did also; in his case he said it was 'rejected'. I think it's quite revealing the asymmetry: those of us supporting this proposal have no problem with 2 address types (even if it's silly, arguably), whereas the other side reject it - at least that's what I understand.

Worth thinking about why that is true and how a lot of rather twisty logic starts appearing when your goal is to steer people to one configuration, rather than allow options. As has been observed a ton, the reason "keep options open" over "steer" should win here is because of the extremely low state of information we are in with regard to the threat.

-------------------------

Nuh | 2026-12-22 12:51:10 UTC | #203

Literally the main argument against Hashstone is that most people will use the cheap route (secp256k1 only), so they already know that the market is going to use Hashstone if anyone is going to migrate at all. Waystone proponents can't be satisfied with optionality, when their entire goal is to limit optionality.

-------------------------

Nuh | 2026-12-22 12:55:13 UTC | #204

Yes and we will soon learn whether or not Bitcoin has a committee of gatekeepers that can veto users' freedom. Historically the argument against GSR or even OP_CAT was that there is not enough consensus for a soft fork... now that there is clear consensus on the need for a soft fork, and most of the people who want to make a soft fork want Hashstone instead of Waystone, if Hashstone didn't pass, it will clearly be an evidence that we fail to have GSR because the Waystone people are the true gatekeepers.

Bitcoin having such a small minority gatekeepers is important information for the market as well.

-------------------------

Specter1 | 2026-12-22 13:06:28 UTC | #205

[quote="AdamISZ, post:202, topic:3835"]
Interestingly, I’ve proposed this option in private and I learned in this thread that @gmaxwell did also; in his case he said it was ‘rejected’. I think it’s quite revealing the asymmetry: those of us supporting this proposal have no problem with 2 address types (even if it’s silly, arguably), whereas the other side reject it - at least that’s what I understand.

[/quote]

I don’t think the asymmetry is particularly surprising. If your goal is to maximise individual choice, having two address types fully achieves that goal.

If your goal is to reduce Bitcoin’s systemic reliance on secp256k1, introducing a second address type that explicitly allows continued reliance on it doesn’t necessarily achieve yours.

Having two address types might tell us which one is more popular. It won’t necessarily tell us who was right about the risks.

Isn't that the very disagreement we've been having all along?

-------------------------

jamesob | 2026-12-22 13:13:30 UTC | #206

[quote="ajtowns, post:191, topic:3835"]
(b) with a new address type, reusing the existing CHECKSIG opcodes and just keying off pubkey length or length+prefix for whether a large signature is permissable should work fine.
[/quote]

Yeah, I think you're right about this. As the proposal was evolving out of Hashcover, we just kind of "bolted on" the 521r opcode, but after some discussing I think we're close to converging on what you're saying here.

[quote="ajtowns, post:191, topic:3835"]
Also, would be easier if the default branch on the hashstone/bips repo was the current version of the proposal.
[/quote]

I'm going to at the very least try to reorganize the repo by EOD to have BIPs presented obviously as PRs within that repo, and likewise for the `bitcoin` fork. When things solidify, we'll merge to master on both and file PRs upstream.

-------------------------

ajtowns | 2026-12-22 13:19:55 UTC | #207

You can just set github's "Default branch" for the repo to be the current revision without having to merge to master. Probably more workable than merging, in case you want to rebase without losing history.

-------------------------

plutoshine | 2026-12-22 14:04:54 UTC | #208

I see that in good old Bitcoin fashion, emotions are flaring wild and the discussion is heating up!

My reading of the recent crypto-drama is that there is something substantial behind the rumours that EC is not as strong as once believed. I will not be at all surprised if in a few months we have an announcement that EC has n^(1/3) security instead of the n^(1/2) we assumed until now.

These priors make me prefer Waystone over Hashstone. However, I'm on board with Hashstone if the community leans towards it. I'd never use the sec256k1 branch of Hashstone, and my expectation is that if Hashstone gets chosen and activated, its support for sec256k1 will quickly be discouraged by the community. It will still be available, of course, but available the same way that P2PK is technically still available.

In summary, Waystone vs Hashstone is too small a hill to die upon. And I reckon I'm not the only one who feels that way!

-------------------------

CorySwan | 2026-12-22 14:09:05 UTC | #209

Both can be true.

1. The less bitcoin exposed to a potential cryptographic break, the less financial incentive there may be to pursue a freeze.
2. The fewer Bitcoiners personally affected by disabling standalone k1, the less economic opposition there may be to doing so.

Under Hashstone, the amount of bitcoin secured by standalone k1 could decline dramatically even as the number of Bitcoiners regularly using it INCREASES.

10 million Bitcoiners each keeping 100,000 sats in a spending wallet with standalone k1 and an independent SHRINCS spending path would collectively hold just 10,000 BTC.

That’s less than 0.05% of Bitcoin supply, and 10 million Bitcoiners with a direct economic interest in preserving the ability to spend with k1.

Another argument for Hashstone imo.

-------------------------

moonsettler | 2026-12-22 14:11:42 UTC | #210

[quote="plutoshine, post:208, topic:3835"]
I’d never use the sec256k1 branch of Hashstone, and my expectation is that if Hashstone gets chosen and activated
[/quote]

It's just script. You can do whatever in it with the building blocks (including broken insecure things), there are no premade leaf scripts afaik, I would be on the warpath if anyone tried that.

-------------------------

janb84 | 2026-12-22 14:41:59 UTC | #211

We are operating in a low-information environment regarding how (and if) ECC is broken. As good shepherds of the protocol the responsible move is to prepare without over-committing. In this light, and not knowing exactly what we will need to change, I find this proposal the most flexible.


If later in the process new information comes to light, we can adapt (for example by dropping secp256k1 from this proposal). The reverse is harder, once consensus has ruled a useful path out, putting it back in becomes a heavier lift.


Given how little of a difference there is now between the two proposals, I suggest we start working on the more adaptable version (this proposal) and tighten it later if the evidence demands it. In a fast-moving environment, that is the lower-risk path.

ACK on Hashstone.

-------------------------

Nuh | 2026-12-22 14:42:48 UTC | #212

Exactly, which means that anyone who supports Waystone will forever reject any soft fork fixing Script, so no GSR, no Simplicity, no OP_CAT even, nothing ... people who support Waystone want an enumerable set of pre-approved spending conditions ... I won't be surprised if they try to disable BitVM too.

-------------------------

hugomofn | 2026-12-22 14:47:47 UTC | #213

[quote="Specter1, post:197, topic:3835"]
I don’t see the contradiction.

[/quote]

The contradiction is that Waystone bans standalone secp256k1 as too risky, while explicitly allowing standalone P-521 and giving it a vote of confidence. Yet by including SHRINCS, Waystone also admits P-521 will eventually fail.

If you expect both curves to fail, banning one while blessing the other is inconsistent. Broadly speaking, Waystone bakes an implicit ranking of risks into consensus (assuming secp256k1 breaks first and standalone P-521 holds) without any solid evidence that the ranking is justified.

[quote="Specter1, post:198, topic:3835"]
You could make the same argument about P-521, of course. But the immediate concern that prompted this whole discussion is the security of 256-bit curves. I haven’t seen the same level of concern expressed about P-521.

[/quote]

Even if P-521's math and parameters are sound, there is real implementation risk. P-521 isn't used in Bitcoin today, so nodes, wallets, and hardware signers will have to ship brand-new code or retrofit third-party crypto libraries (which have a long history of subtle ECC bugs). None of it will be nearly as battle-tested as libsecp256k1.

In theory, P-521 gives you a better security margin. *In practice*, we don't know which breaks first. I want to see the same level of scrutiny applied to P-521 as secp256k1.

-------------------------

xstoicunicornx | 2026-12-22 15:00:36 UTC | #214

[quote="Specter1, post:205, topic:3835"]
If your goal is to reduce Bitcoin’s systemic reliance on secp256k1, introducing a second address type that explicitly allows continued reliance on it doesn’t necessarily achieve yours.

[/quote]

How do figure this? Are you measuring "systemic reliance" just by the number of output types or by the actual volume of outputs? Measuring by the number output types seems a bit shallow as a metric. Measuring by volume of outputs, I'm not sure I agree. See my previous breakdown:

[quote="xstoicunicornx, post:190, topic:3835"]
There are 3 different groups that I can tell:

1. lost coins
2. those who want pq scheme (with or without k1)
3. those who want only k1 (think pq is 100% a scam)

Only 1 and 3 are going to be part of the vulnerable supply. Why would giving a k1 only path make group 3 any bigger? Any one in group 3 wouldn’t be interested in waystone nor hashstone.

[/quote]

I don't see how waystone would be superior to hashstone in terms of reducing "systemic reliance" on secp256k1 given the grouping above. In fact, I would even argue that there is a subgroup within group 2 which will be resistant to migrating if there is no secp256k1 only spending path, making hashstone superior to waystone in terms of reducing "systemic reliance" on secp256k1. Do you see this grouping differently?

-------------------------

MiguelMedeiros | 2026-12-22 16:44:22 UTC | #215

Before going to two address types, would an opt-in Tripwire be worth considering?

It would be Hashstone plus one option: a wallet could put a Tripwire on a k1 or P-521 leaf when it creates the output. It doesn't settle the standalone k1 debate, but it gives users who are worried about either curve one more tool, without forcing it on anyone.

I wrote it up separately to avoid derailing this thread: 
https://delvingbitcoin.org/t/3953

I'd especially like to hear whether it's worth the extra consensus complexity.

-------------------------

MattCorallo | 2026-12-22 16:48:03 UTC | #216

This is still quite confusing in calling it a "Quantum-safe wallet", at least for the multisig setup - for single-sig of course its conceivable that public keys are kept private (though I assume you intend to also do address-reuse detection and show loud warnings in cases where that has happened) but for multisig much less so. Do you intend to switch to static addresses for multisig non-SHRINCS or should the wording be updated somehow?

-------------------------

shinobi | 2026-12-22 17:04:59 UTC | #217

I do want to point out here again, that it is possible to do multisig inside Tapscript like this:

```
OP_DUP OP_HASH160 <h1> OP_EQUALVERIFY OP_CHECKSIGOP_SWAP OP_DUP OP_HASH160 <h2> OP_EQUALVERIFY OP_CHECKSIGADDOP_SWAP OP_DUP OP_HASH160 <h3> OP_EQUALVERIFY OP_CHECKSIGADD...OP_SWAP OP_DUP OP_HASH160 <hn> OP_EQUALVERIFY OP_CHECKSIGADD<k> OP_NUMEQUAL
```

It's really crappy efficiency wise and you lose all the benefits of MuSig/FROST, but in a collaborative context where the owner is always a majority keyholder you can prevent public key leaks until signing time, and by requiring the service provider to sign first you can ensure that any potential key leakage due to public keys is always directionally towards the legitimate owner.

You would however still have to deal with the issue of xpub registration for change verification. I think a scheme of merkelizing a set of addresses and registering the root could allow merkle proofs in a PSBT to pass the needed data to verify that, but then you are placing more of a burden on device vendors to implement such a change.

-------------------------

hugomofn | 2026-12-22 17:52:17 UTC | #218

[quote="MattCorallo, post:216, topic:3835"]
I assume you intend to also do address-reuse detection and show loud warnings in cases where that has happened

[/quote]

Yes, we're releasing a feature this week that strongly warns against address reuse and helps users safely migrate vulnerable coins to fresh addresses (with coin control and randomized broadcast). We actually planned this before the current upgrade debate. The Coldcard and Ledger incidents made it clear that address reuse hurts security, not just privacy, and I expect more wallets to actively guard against it going forward.

[quote="MattCorallo, post:216, topic:3835"]
Do you intend to switch to static addresses for multisig non-SHRINCS

[/quote]

No, we don't plan to switch multisig to static addresses. As @shinobi's comment illustrates, working around xpubs breaks standard HD derivation and pushes heavy new complexity onto hardware wallets (like merklized address sets and Merkle proofs in PSBTs) just to handle change verification.

On the multisig point, I'd push back a bit on treating multisig as inherently less safe here:

1. **Self-managed multisig** (one person holding all keys across multiple hardware signers) has the same xpub privacy as single-sig, while removing single-device failure and RNG risks.
2. **Even in multi-party or collaborative multisig**, sharing xpubs privately inside a small, authenticated (E2EE) group is a very different threat model from permanently exposing pubkeys on-chain. We can keep improving operational security and descriptor file hygiene within the group (for example, running the coordinator on a dedicated device and keeping descriptor backups in encrypted, tamper-resistant storage to limit the attack surface) rather than treating every shared xpub as equivalent to public on-chain disclosure.

That said, in the multisig flow we can make the trade-off more explicit: reminding users that Double and Single protection assume cosigners keep the wallet config private, and pointing anyone who doesn't want that assumption to Triple (Always SHRINCS).

-------------------------

morehouse | 2026-12-22 18:42:15 UTC | #219

Concept ACK.

Hashstone is the simpler and better design for the consensus layer.  Independent signature checks can be combined in script however users need without defining special hybrid key types in consensus.  And given how little we know about if or when secp256k1 will weaken, wallets should have the flexibility to change defaults or add new combinations as more information comes to light.

I do think the OP oversells keeping public keys private.  There's obvious benefit to it, but xpubs get shared all the time, so wallet defaults shouldn't depend on it.  It would be great to have a clear recommendation that wallets reserve secp256k1-only leaves as an advanced, non-default option until we have a clearer picture of the cryptography landscape.

-------------------------

ChiliChilton | 2026-12-22 18:58:36 UTC | #220

Yukon stateless signature size

On stateless SHRINCS signature size, which has mostly dropped out of the Waystone/Hashstone debate:

@gmaxwell noted above that "widespread use of stateless shrincs by conservative commercial players could result in $100 tx fees again." The Waystone post lists stateless SHRINCS (BIP 363) at 5,777 bytes. Since Dec 16, the Yukon shrincspl.us challenge (https://www.yukon.org/shrincspl-us) has had Lean-certified stateless hash-based entries at 2,754 bytes. The current leader is jackylee0424's fold of several solvers' work. That is about 3,023 bytes, roughly 756 vB, less per stateless signature. Before anyone treats that as available headroom, a few caveats from reading the code (https://github.com/Layr-Labs/shrincs.golf):

1. **Security model.** The challenge certificate proves classical, single-user strong unforgeability in the random-oracle model. RULES.md says it does "not prove quantum or multi-user security, or security for a concrete hash implementation." BIP 363 targets NIST category 1 (128-bit classical, 64-bit quantum). Has anyone checked the quantum or multi-target security of the compressed-node, matched-sibling design behind the 2,754-byte entries?
2. **Different contract.** The challenge uses a 16-byte public key that also carries part of the top sibling, while SHRINCS uses 48 bytes. The verification ceiling is about 0.82 compressions per signature byte, and the leader uses exactly the 2,259 compressions allowed. This is not a drop-in replacement for BIP 363.
3. **Signing cost.** The leader's proved signing bound is about 63.1 billion model cycles, near the 2^36 termination limit. The submitter's own emulation reports a maximum around 10.8 billion. Smaller signatures may cost signer time, which matters for hardware wallets.
4. **Where it helps.** If P-521 is the everyday spend and stateless SHRINCS is the fallback or recovery path, a smaller stateless signature mainly helps fallback sweeps and fee spikes. It doesn't change the everyday fee comparison with standalone k1. Stateful SHRINCS (548–4,615 bytes) stays smaller, with its known state-reuse risks.

Questions for the BIP authors: is a smaller stateless encoding in scope for BIP 363, or deliberately out of scope for reviewability? And would a quantified stateless-size target change anyone's view of how often fallback spends are affordable?

-------------------------

ChiliChilton | 2026-12-22 18:59:11 UTC | #221

Hashcover / Hashstone spec and code questions

A few technical questions on the Hashcover/Hashstone drafts, from reading the BIPs and the Core branches:

1. bip-checkshrincs still pins SHRINCS to 7bfbd44 and gives stateful signatures as 548–4,619 bytes, and the Core code uses FXMSS_INDEX_BITS = 64. BIP 363 changed that to 32 bits on Dec 15 (c2072ddc29), with a 4,615-byte maximum. Which version is Hashstone targeting, and will the vectors be regenerated?
2. The 6,000-byte element limit applies to any tapscript that contains OP_CHECKSHRINCS\*, including unexecuted branches. The comment on bitcoin-hashcover/bitcoin#2 today reports that a dead OP_CHECKSHRINCS branch plus looped OP_HASH160/OP_RIPEMD160 over 6,000-byte elements validates about 9–10x slower than the BIP340 worst case, and still relays. Has anyone reproduced this? Would limiting the raised cap to signature operands, or charging hashing by input size, fix it?
3. Stateful SHRINCS checks are charged a flat 75. The same comment measured depth-255 checks at about 2.1x BIP340. Should the charge scale with the indicator byte?
4. Since #206 suggests moving SHRINCS to CHECKSIG with key-length or prefix dispatch, will the dedicated opcodes and the whole-script element rule be dropped? If so, how would large elements be scoped?
5. Script-composed hybrids don't have the SHRINCS signature cover the ECC signature. Is malleability of the weaker signature considered acceptable here, unlike Waystone's explicit hybrids?

-------------------------

ChiliChilton | 2026-12-22 19:00:08 UTC | #222

Standalone secp256k1 and mempool exposure

`+1` to `@gmaxwell` on #145 — carrying `k1` inside P2MR doesn't prevent a future freeze of `k1`-only branches; it just moves the branch inside a `bc1z` tree.

One extra gap in the OP's "automatic fallback" framing: if a user normally spends via a standalone `k1` leaf, non-reuse only hides the pubkey until broadcast. Once the tx hits the mempool, an attacker who can forge `k1` faster than confirmation time attacks *that* leaf directly, and the hidden P-521/SHRINCS fallback doesn't help unless you preemptively spend through it at higher fee/size. It would be clearer to frame standalone `k1` honestly as "cheap until `k1` is believed compromised, assuming an emergency migration to the fallback leaf before then," rather than automatic mempool protection. (Minor typo too: the OP says "SPHINCS" where it presumably means "SHRINCS.")

-------------------------

moonsettler | 2026-12-22 19:00:59 UTC | #223

[quote="ChiliChilton, post:220, topic:3835"]
is a smaller stateless encoding in scope for BIP 363, or deliberately out of scope for reviewability?
[/quote]

Wish more people asked questions like this!

-------------------------

jamesob | 2026-12-22 19:22:29 UTC | #224

[quote="ChiliChilton, post:222, topic:3835"]
Once the tx hits the mempool, an attacker who can forge `k1` faster than confirmation time attacks *that* leaf directly, and the hidden P-521/SHRINCS fallback doesn’t help unless you preemptively spend through it at higher fee/size.
[/quote]

This is only true if you are somehow broadcasting a k1-leaf spend at the exact time that some massively discontinuous break in k1 is weaponized for the first time.

Realistically, I think we'd see some kind of indication of a more gradual weakening that would prompt users to start using their non-k1 leaves instead, keeping the k1s hidden or migrating to entirely new output structures.

But it must be accepted that this risk is inherent in a use of k1 leaves alongside non-k1. But in my opinion, this is a vanishingly small risk and consequently a trade-off worth making possible to users.

-------------------------

KaixuanZ | 2026-12-22 19:42:06 UTC | #226

If I understand correctly, the main difference between waystone and hashstone is allowing pure ECC spending or not. If users want ECC, they can simply keep using existing ECC addresses. Why should a new quantum-resistant address type allow pure ECC spending?

More importantly, Hashstone seems to defer rather than solve the quantum risk. By keeping ECC spending paths valid, it shifts the migration burden and potential security crisis into the future, when quantum threats may be much harder to manage.

We should address the risk proactively, not pass it on to future users.

-------------------------

CorySwan | 2026-12-22 19:59:46 UTC | #227

I agree that we should address the risk proactively.

One important clarification is that BOTH proposals allow pure ECC spending. P-521 is also an elliptic curve, and under Waystone users can secure their bitcoin exclusively with P-521 without ever establishing a post-quantum spending path.

The principal disagreement is over whether to allow standalone secp256k1 spending within P2MR.

Consider the example of a Bitcoiner who is perfectly comfortable continuing to use k1 today but would also like to establish an independent post-quantum spending path as a precaution.

If he leaves his bitcoin in a standard single-sig Taproot address, his public key is exposed and he may find himself having to rely on k1 to migrate those coins at precisely the moment he’s lost confidence in k1.

Under Hashstone, he could move those coins into P2MR, conceal his new public keys from the blockchain, and establish an independent SHRINCS spending path on day one, while continuing to enjoy the considerable benefits of k1.

Provided he keeps his k1 public key private, he could subsequently spend those coins via SHRINCS without ever revealing that public key.

Nunchuk has already published a very nice mockup illustrating how this could work in practice, incorporating an additional intermediate fallback (k1 + P-521) suggested by Greg Maxwell.

"Much cheaper rescue: \~35% higher fees instead of \~10x with SHRINCS, which matters most if everyone rushes to move coins and fees spike."

"Built into every address from day one, with nothing to set up later."

https://x.com/nunchuk_io/status/2135289106540499150?s=20

My concern is that making the abandonment of standalone secp256k1 a prerequisite for adopting P2MR could result in a considerable number of Bitcoiners postponing the very preparations we’d all like to see them make as early as possible.

-------------------------

Danblitz | 2026-12-22 20:08:17 UTC | #228

[quote="CorySwan, post:227, topic:3835"]
Consider the example of a Bitcoiner who is perfectly comfortable continuing to use k1 today but would also like to establish an independent post-quantum spending path as a precaution.

[/quote]

That's a tiny, tiny minority, we should compromise on the security for this minority "comfortability", if they want to quantum proof the can use ecc-256, and a segwit native address. Is ridiculos that we have this discussions, so much pampering for a loud complacent minority.

We should have had better cryptography in btc years ago, but the same naysayer loud minority opposed, they opposed the tripwire which was a good idea as well. Everyone is moving off ecc-256, but no, some nostalgic bitcoiners know best.

-------------------------

CorySwan | 2026-12-22 20:21:26 UTC | #229

[quote="Danblitz, post:228, topic:3835"]
That’s a tiny, tiny minority, we should compromise on the security for this minority “comfortability”, if they want to quantum proof the can use ecc-256, and a segwit native address. Is ridiculos that we have this discussions, so much pampering for a loud complacent minority.

We should have had better cryptography in btc years ago, but the same naysayer loud minority opposed, they opposed the tripwire which was a good idea as well. Everyone is moving off ecc-256, but no, some nostalgic bitcoiners know best.

[/quote]

There’s a fairly important distinction here.

A native SegWit (P2WPKH) address allows a Bitcoiner to conceal his public key on-chain until he spends.  He still has to reveal that public key and rely on k1 to move his bitcoin.

Under Hashstone, he could establish an independent SHRINCS spending path and subsequently spend his bitcoin without ever revealing his k1 public key.

The Bitcoiner you labeled "complacent" in my example is willing to adopt post-quantum cryptography on the very first day it’s available.

Incidentally, if this really is a “tiny, tiny minority,” that would considerably weaken one of the principal arguments against including standalone k1 in P2MR, namely that its adoption would be so widespread as to pose a systemic risk to Bitcoin.

-------------------------

gmaxwell | 2026-12-22 20:36:21 UTC | #230

[quote="Specter1, post:205, topic:3835"]
I don’t think the asymmetry is particularly surprising. If your goal is to maximise individual choice, having two address types fully achieves that goal.
[/quote]

Not surprising but it's been accused that hashstone is also intended to inhibit output type censorship, .. e.g. you can see advocacy in the waystone thread that one of the freezer proposals starts by blocking payments to 'insecure' output types as a way to force active users onto outputs they won't freeze (as the freezer fork will be DOA if it freezes too many active users as they'll necessarily oppose it, while non-frozen users might be indifferent).   The fact that many (most?) proponents of allowing a k1 branch would also support it being address-visible undermines the claim that their desire is for the k1 branch is based on blocking those efforts. 

[Which is a pretty limited block, as the prospective freezers could just introduce an allowed address type that excludes the ability to have a k1 leaf at the time they'd go to impose their restrictions, though that would obviously have more friction against it]

In any case, even since p2sh times I think it's been an explicit goal to provide output type indistinguishably. Taproot/p2mr also gives you a degree of spend time indistinguishably (as you can't see unused branches and one all cooperative ecc branch could look pretty consistent between users).  But output type indistinguishably is it's own virtue because it inhibits output censorship, which is by no means a new concern.  E.g. there was a bit of businesses refusing to send to p2sh because "we only send to personal wallets" and concluding multisig meant businesses.  Freezers now being a current example of someone who wants to engage in output censorship... but it's not a new thing.  Your script is generally no business of the sender and in the niche cases where the sender needs to see it (e.g. escrow) it can be shared (which limits the ability of hashing to provide fallback protection) or proved in zero knowledge. 

Sadly cryptosystem diversity puts limits on indistinguishably, but I do hope the ecosystem settles on a pretty consistent usage pattern once the dust settles to reclaim some of it.

To be clear I don't think that most waystone proponents oppose the k1 leaf because of freezing plans, some do but many clearly don't.  Eg. matt is completely clear about wanting to prevent dumb wallets from setting users up to fail,  Pieter wants to maximize people's ability to use bitcoin without worrying that k1's failure will imperil their usage or value of their coins by getting as many coins as possible not depending on k1 for security.  I think both of these are great goals, but they're not the place of the consensus rules.

-------------------------

xstoicunicornx | 2026-12-22 20:41:44 UTC | #231

I don't think you understand correctly.

[quote="KaixuanZ, post:226, topic:3835"]
If users want ECC, they can simply keep using existing ECC addresses.

[/quote]

This is incorrect. Hashstone proponents don't want just secp256k1, they want secp256k1 spending path with additional pq spending paths. This way you can choose what path to use at spending time according to your own risk analysis. This is not something that existing addresses can do today.

[quote="KaixuanZ, post:226, topic:3835"]
More importantly, Hashstone seems to defer rather than solve the quantum risk. By keeping ECC spending paths valid, it shifts the migration burden and potential security crisis into the future, when quantum threats may be much harder to manage.

[/quote]

This is not correct either. As long as the secp256k1 spending path is kept confidential your output should still be safe even if secp256k1 breaks, and you can move it at any time using the pq spending paths.

Also - ECC also refers to the new P521 curve as well so its better to be specific and say secp256k1 rather than just ECC.

-------------------------

Danblitz | 2026-12-22 21:00:21 UTC | #232

[quote="CorySwan, post:229, topic:3835"]
Incidentally, if this really is a “tiny, tiny minority,” that would considerably weaken one of the principal arguments against including standalone k1 in P2MR

[/quote]

Not at all, if is there, uninformed people, the 95% of people will think is secure, because why would the devs put something insecure forward, makes no sense no? Everyone is moving of 256, serious companies like Apple, yet btc must remain behind to accommodate nostalgic complacent people.

-------------------------

xstoicunicornx | 2026-12-22 21:06:11 UTC | #233

[quote="Danblitz, post:232, topic:3835"]
Not at all, if is there, uninformed people, the 95% of people will think is secure, because why would the devs put something insecure forward, makes no sense no?

[/quote]

If there are people that think 256k1 is secure and don't want pq curves then they will not move regardless of whether we activate waystone or hashstone. As I said previously:

[quote="xstoicunicornx, post:214, topic:3835"]
[quote="xstoicunicornx, post:190, topic:3835"]
There are 3 different groups that I can tell:

1. lost coins
2. those who want pq scheme (with or without k1)
3. those who want only k1 (think pq is 100% a scam)

Only 1 and 3 are going to be part of the vulnerable supply. Why would giving a k1 only path make group 3 any bigger? Any one in group 3 wouldn’t be interested in waystone nor hashstone.

[/quote]

I don’t see how waystone would be superior to hashstone in terms of reducing “systemic reliance” on secp256k1 given the grouping above. In fact, I would even argue that there is a subgroup within group 2 which will be resistant to migrating if there is no secp256k1 only spending path, making hashstone superior to waystone in terms of reducing “systemic reliance” on secp256k1. Do you see this grouping differently?

[/quote]

-------------------------

Danblitz | 2026-12-22 21:07:13 UTC | #234

[quote="gmaxwell, post:230, topic:3835"]
I think both of these are great goals, but they’re not the place of the consensus rules.

[/quote]

Yes it does if is insecure, that's why we are even having these threads here, it was the only thing that moved the complacent btc community to finally act.

-------------------------

xstoicunicornx | 2026-12-22 21:15:37 UTC | #235

[quote="Danblitz, post:234, topic:3835"]
Yes it does if is insecure, that’s why we are even having these threads here, it was the only thing that moved the complacent btc community to finally act.

[/quote]

Neither of the goals gmaxwell listed are goals that ensure security - they are usability nudge goals. Those goals do not have a place in concensus.

Hashstone is in no way less secure than waystone.

-------------------------

KaixuanZ | 2026-12-22 21:21:40 UTC | #236

thank you for the clarification, I may have one more question. If I use a hashstone address and setup two spending paths: ecc256 and another PQC. If I spend with ecc256 once, does that mean the ecc256 public key is exposed?

That’s the case I am worried about. If spending once would expose my public key, then the new address becomes as vulnerable as current ecc256 address

-------------------------

Danblitz | 2026-12-22 21:28:33 UTC | #237

[quote="xstoicunicornx, post:235, topic:3835"]
they are usability nudge goals. Those goals do not have a place in concensus.

[/quote]

Usability is security, you are just making things out, if we were to have hashed addresses from the behind now we would even have issues with lost coins. Hashed addresses were a usability thing, because the public key was to long, and were argued against by narrow minded people.

-------------------------

xstoicunicornx | 2026-12-22 21:36:02 UTC | #238

If you spend with 256k1 pubkey A once and you send it to an address that has a 256k1 spending path that also uses pubkey A, then yes that public key is exposed and that output may by vulnerable. However, as long as you don't send to the exact same address with all the exact same spending paths, an attacker will not be able to tell that the new address uses the exact same pubkey A until you spend the new address. So if an attacker broke your pubkey A after seeing the first spend, they could potentially steal your funds from mempool after seeing your second spend also uses pubkey A (though if there are attackers breaking 256k1 pubkeys you probably should not use your 256k1 spend path anyway).

However, common practice is to not reuse pubkeys. If you follow common practice and send from secp256k1 pubkey A to secp256k1 pubkey B then you are not exposed at all.

So at rest you should not be exposed either way. If you reuse pubkeys, and continue to use 256k1 spend path even after 256k1 has been broken, you are vulnerable to long range attack, but they won't know to attack you until you attempt to spend. If you don't reuse pubkeys, and continue to use 256k1 spend path even after 256k1 has been broken, then you are vulnerable to short range attack.

 If I misspoke about any of this someone please correct me!

-------------------------

xstoicunicornx | 2026-12-22 21:45:49 UTC | #239

[quote="Danblitz, post:237, topic:3835"]
Hashed addresses were a usability thing, because the public key was to long, and were argued against by narrow minded people.

[/quote]

Sure I can understand how you would also label that as usability, but at the end of the day it also had an objective measure to justify it (less bytes). The goals that gmaxwell was highlighting from waystone proposal do not have an objective measure.

-------------------------

jamesob | 2026-12-23 02:08:13 UTC | #240

We've posted a draft of the BIPs: 

https://github.com/bitcoin-hashstone/bips/pull/4

The long and the short of it is that we've converged on introducing a new leaf version (`0xc2`) along with a length-based overload of the CHECKSIG* suite to deal uniformly with secp256k1, P-521, and SHRINCS keys.

This also confines an increase of the stack element size limit up to 6000 bytes to `c2` leaves (in order to accommodate SHRINCS signatures) without having to use some `OP_SUCCESS`-based limit increase within `c0` leaves.

Due to that increased limit, we also had to benchmark for DoS via repeated hashing of 6000 byte elements, which we have considerations for in the BIP.

---

On the implementation side, we have Core-compatible PRs here:
- Tracking: https://github.com/bitcoin-hashstone/bitcoin/pull/4
- https://github.com/bitcoin-hashstone/bitcoin/pull/6
- https://github.com/bitcoin-hashstone/bitcoin/pull/7

The split is due to the overwhelming amount of fairly generic crypto code that comes along with this change; `(2/n)` is the bitcoin-specific logic.

The libsecp521r1 subtree is subject to change depending on where the broader ecosystem lands, but should be easy to swap out.

`rbitcoin` and `libbitcoin` both have sister implementations:
- https://github.com/rbitcoin-org/rbitcoin/pull/2769
- https://github.com/libbitcoin/libbitcoin-system/pull/2284

---

All of this is of course subject to ongoing review and testing.  @reardencode will be doing a mailing list post shortly.

I'm going to be taking a few days off -- Merry Christmas and blessings to all!

-------------------------

erickcestari | 2026-12-23 03:15:23 UTC | #241

[quote="ChiliChilton, post:221, topic:3835"]
5. Script-composed hybrids don’t have the SHRINCS signature cover the ECC signature. Is malleability of the weaker signature considered acceptable here, unlike Waystone’s explicit hybrids?

[/quote]

With script-composed hybrids the stronger sig doesn't cover the weaker one, so after a break of the weaker scheme anyone can swap its sig and change the wtxid. Not a big deal since the txid doesn't change, but tapscript removed third-party malleability, so it'd be a step back.

Could Hashstone add a hybrid pubkey type? That would be two pubkeys concatenated into one script element (e.g. k1 + SHRINCS, P-521 + SHRINCS, k1 + P-521), checked by a single CHECKSIG. The weaker sig signs the sighash as usual, and the stronger one signs sighash || H(weaker sig). Swapping the weaker sig would then mean breaking the stronger scheme too. It could be identified by length, or by a one-byte tag like in Waystone to avoid length collisions. No new opcode needed, and it would cover the explicit hybrids Waystone has.

-------------------------

0300dbdd1b | 2026-12-23 08:51:45 UTC | #242

[quote="jamesob, post:240, topic:3835"]
The long and the short of it is that we’ve converged on introducing a new leaf version (`0xc2`) along with a length-based overload of the CHECKSIG\* suite to deal uniformly with secp256k1, P-521, and SHRINCS keys.
[/quote]

I still prefer prefixes over key-length differentiation but it's not a dealbreaker for me. <br>
Concept ACK on this latest design.

-------------------------

bruno | 2026-12-23 12:19:56 UTC | #243

+1 to the hybrid pubkey type suggested above.

To be precise about impact: script-composed ECC+SHRINCS hybrids do not reintroduce txid malleability, so pre-signed commitment/HTLC chains referencing txids remain safe. What they reintroduce, conditional on the ECC scheme breaking, is third-party *witness* malleability: anyone can swap the ECC signature and produce a new wtxid for the same commitment transaction.

Since the 0xc2 draft already dispatches CHECKSIG* by key type (by length today, or by prefix if that changes), an explicit hybrid key type (k1+SHRINCS, P-521+SHRINCS) where the stronger signature covers `sighash || H(weaker_sig)` seems incremental. If the authors consider wtxid malleability acceptable here, could the draft state that explicitly in the rationale, so wallet and Lightning devs can plan around it?

-------------------------

ToddB | 2026-12-24 13:08:20 UTC | #244

I am wondering whether there might be some middle ground between Hashstone and Waystone on standalone secp256k1.

What if a standalone secp256k1 key could be used to spend from a P2MR address at most one time? Multiple UTXOs could be spent in the same transaction, but any subsequent standalone use of that k1 key would be invalid. This would continue to allow smaller, more economical k1 signatures for most ordinary transactions while mitigating the risks associated with on-chain public key reuse.

The obvious downside would be requiring additional state to keep track of previously used k1 public keys. However, I wonder if this could be done efficiently with a probabilistic data structure such as a Bloom filter, with a small false-positive rate and zero false negatives.

The probabilistic nature of eligibility could actually be a feature. One of the concerns with allowing standalone k1 signatures is that the upgraded signature paths (P-521, SHRINCS, hybrids, etc.) would rarely be used and wallet developers (software and hardware) might not consistently implement them. However, if the standalone k1 path is likely but *not guaranteed* to be available, this creates a strong incentive for wallets to implement alternative spending paths. Occasional false positives would also result in regular use and testing of upgraded signatures while preserving the fee and block-space advantages of standalone k1 for the vast majority of ordinary transactions.

There are at least two approaches that might be worth considering. The first would be a scalable Bloom filter that aims to keep the false-positive rate below some threshold. The second would be a fixed-size filter that is allowed to gradually saturate over decades, effectively phasing out standalone k1 signatures as usage increases. In this respect, Hashstone could gradually transition toward Waystone as the filter saturates.

I also wonder whether requiring upgraded signatures for every P2MR spend from day one might inadvertently hinder network security by discouraging adoption. If the only options are more expensive signature types, some people simply won't upgrade. However, if they can migrate now while continuing to use economical k1 signatures in most circumstances, more people may be willing to establish upgraded spending paths, including post-quantum fallbacks, well before they become necessary.

Single-use standalone k1 signatures may introduce complications for pre-signed transactions such as those used in Lightning. There would also be no protection against public keys disclosed off-chain or against sufficiently fast attacks on unconfirmed transactions. Such an approach might also be compatible with a Tripwire mechanism disabling standalone k1 spending.

Has anything along these lines been considered previously? Does anyone think this is a promising direction worth exploring, or are there fundamental objections that would rule it out?

-------------------------

paz | 2026-12-24 14:12:56 UTC | #245

Leaving politics aside, allowing standalone secp256k1 in P2MR makes sense from a pure security standpoint.

Right now, the biggest win for security is moving coins out of addresses that expose public keys on-chain (like Taproot) and into P2MR, where the keys are hidden and a post-quantum backup is ready. 

If we ban standalone k1 in P2MR, upgrading becomes harder and more expensive, especially before P-521 and SHRINCS wallet support is ready. Because of that extra friction, many users and custodians will simply wait. That leaves their public keys exposed on-chain for much longer.

Allowing standalone k1 lets people upgrade in two easy steps: hide their public keys in P2MR now, and switch to new signing algorithms later. Making it easier to move to P2MR is a much more practical way to reduce risk than forcing everyone to switch everything at once.

-------------------------

pinheadmz | 2026-12-24 16:30:05 UTC | #246

Asking for clarity: If Anthropic / OpenAI disclosed their finding, would it impact the proposal here (either side)? Specifically if it was the $\sqrt[3]{n}$ algorithm, with proof. Would Hashstone drop the bare 256k1 support? Would Waystone add it back?

-------------------------

zkchesterton | 2026-12-24 17:00:00 UTC | #247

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

Danblitz | 2026-12-24 18:18:55 UTC | #248

[quote="paz, post:245, topic:3835"]
If we ban standalone k1 in P2MR, upgrading becomes harder and more expensive, especially before P-521 and SHRINCS wallet support is ready.

[/quote]

Why is that, with AI is easy to make code for these.

-------------------------

gmaxwell | 2026-12-24 20:34:39 UTC | #249

[quote="pinheadmz, post:246, topic:3835"]
: If Anthropic / OpenAI disclosed their finding, would it impact the proposal here (either side)? Specifically if it was the $\sqrt[3]{n}$ algorithm, with proof.
[/quote]

Your question is under-specified. We use concrete cryptography-- a set of specific fixed finite parameters. Asymptotic results are irrelevant except in so far as they suggest something about future concrete costs.  An asymptotically interesting attack is no threat to users with if it has galactic constants.

To underscore this, I can prove the answer to your question as posed is negative.   https://cr.yp.to/nonuniform/nonuniform-20130914.pdf  -- it was first published in 2013, and didn't stop anyone from using k1 in spite of being a cbrt algorithm. 

The author notes why: 

> The construction of the machine would involve 2^170 operations, an infeasible amount of computation.
>
> The machine would include a table of size 2^86, an infeasible amount of storage.
>
> The attack has latency 2^86, an infeasible amount of time to wait.

https://projectbullrun.org/statements/20261214-cuberoot.html

If it turns out that the concrete costs of the attack make it unfeasible and these costs remain durable to further analysis it would be a serious mistake to restrict the cryptosystem use in fee sensitive applications, equivalent to a significant blocksize reduction but with *added* node operating costs and ecosystem disruption. Funds lost to fees are real while funds lost to infeasible attacks are not.

Not all usage is fee sensitive I can imagine that some will be using stateless shrincs + r1 + k1 because "why not" all the time. Good for them, but that is not all usage particularly in a world where that bloated usage can exist.  It will be very good to get what funds we can off of being dependent on just a single kind of cryptography, but that doesn't mean the same is economically viable at all times/market-conditions and for all output values, usecase types/wallets.

-------------------------

rgrant | 2026-12-26 15:49:56 UTC | #250

"Choose Protection" does not explain that choosing the tree branch to sign is done at spending time, not at address creation time, and is a reversible choice.

Users are used to selecting different address types in their wallet up front and being committed to that.  This mockup looks like address selection but this decision is just "default fee selection at signing time" that can be overridden as events warrant.

If the ECC mathpocalypse FUD turns out to be significant, a responsible wallet's upgrade path should nudge users who have lone secp256k1 signatures as their default setting onto the more expensive spends.

If you believed that you had to pick your signature method ahead of time, then the Hashstone option that allows lone secp256k1 signatures would look like it was adding permenent risk to Bitcoin's ecosystem.

-------------------------

ekzyis | 2026-12-26 18:36:35 UTC | #251

I have previously [expressed my support](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/24) for Hashstone. FWIW, I'm hereby withdrawing my objection to leaving out a standalone secp256k1 leaf because I'm concerned about bikeshedding.

I agree with @jonasschnelli [here](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/17). I think what is most important is that users have a way to migrate to addresses which don't depend only on secp256k1 within the next 3-6 months (ideally next month). The discussion of adding an optional secp256k1 leaf is definitely worth having, but until we know more, it is reasonable to not include it *for now*. It is possible to include it later, but we won't be able to remove it when we know more.

To me, it looks like both sides don't know how broken secp256k1 is, and arrived at different conclusions: remove it vs keep it. In uncertain times like these, I think it makes a lot of sense to err on the side of caution and consider secp256k1 no longer suitable for bitcoin on its own *until we know more*.

Most of the discussion is now about this one leaf. Not supporting a proposal because we disagree about something that isn't the main goal is IMO the definition of bikeshedding.

To give more context: I'm quite concerned about the pace at which AI has reshaped our world. Four years ago, I used ChatGPT as a joke to help me with a reverse engineering exercise at university. I thought surely this thing was just another dumb chatbot. It gave me a lot of guesses, but the correct guess about how to exploit the code (some side-channel attack) was in there. My mind was blown.

Now, cryptographers like @real-or-random are [seriously considering the possibility](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588) that secp256k1 is broken. I don't think anyone would have believed a year ago that we would be in this position. I certainly would have laughed. I'm no longer laughing.

Aren't we all agreeing on 99% of Waystone already? Like @jonasschnelli, I think consensus should come first. Can we get it behind Waystone and then discuss whether we should add a standalone secp256k1 leaf, so that we don't block an important migration over a detail? I think a spend path with P-521 + secp256k1 is good enough.

-------------------------

Danblitz | 2026-12-26 19:52:48 UTC | #252

A post worth saving. While I argue for Waystone because safety first and fees are to low anyway for the network health, forking in January is what's truly matters.

-------------------------

KaixuanZ | 2026-12-26 22:14:17 UTC | #253

Appreciate a lot for your thoughts. I completely agree that we should have a new post-quantum address soon and also be conservative.

OpenAI and Anthropic models are about 6-12 months ahead of the open source models. We will likely know more about the ECC256 weakness in the coming year. I agree that we should adopt WayStone for safety purposes and discuss adding an ECC256 only spending path when we have more information.

-------------------------

shinobi | 2026-12-27 01:54:53 UTC | #254

[quote="rgrant, post:250, topic:3835"]
Choose Protection” does not explain that choosing the tree branch to sign is done at spending time, not at address creation time, and is a reversible choice.

Users are used to selecting different address types in their wallet up front and being committed to that. This mockup looks like address selection but this decision is just “default fee selection at signing time” that can be overridden as events warrant.

If the ECC mathpocalypse FUD turns out to be significant, a responsible wallet’s upgrade path should nudge users who have lone secp256k1 signatures as their default setting onto the more expensive spends.

If you believed that you had to pick your signature method ahead of time, then the Hashstone option that allows lone secp256k1 signatures would look like it was adding permenent risk to Bitcoin’s ecosystem.

[/quote]

This is fundamentally no different than a Taproot address constructed using Miniscript, the user must during spend time...actually choose which path to spend with. 

Ultimately your entire reply implicitly paints a narrative that users are incapable of learning or adapting to *anything* new in any way. If that is the framing that you are starting from then I don't see how any productive conversation is to be had, as literally any change requiring any shift of UX, user behavior, or steps a user must take to spend something, is unacceptable and for some reason beyond the mental capacity of the typical user.

-------------------------

uNetworkingAB | 2026-12-27 03:53:59 UTC | #255

Don't you think a reasonable compromise could be to allow Waystone as first upgrade and then wait for information regarding the (highly suspected) weakening of secp256k1 and if that information is not detrimental, aim to add back standalone secp256k1 to bc1z wallets?

That sounds very reasonable and makes Hashstone basically an add-on to Waystone that can be activated later on when we have more information?

Surely, there will be further upgrades with more crypto algos added over time.

-------------------------

btchodler | 2026-12-27 08:34:12 UTC | #256

How do you setup a multisig in the future P2MR output if ECC pubkeys are to be treated like secrets?


Since we are already overloading the CHECKSIG(ADD) OP codes, we could add 31 byte pubkey hashes. Or it could be the full hash extended by one byte indicating which curve is used. That would allow us to determine what is a hashed pubkey and what isn't. The signature would then have to add the pubkeys.

-------------------------

AdamISZ | 2026-12-27 10:30:08 UTC | #257

[quote="uNetworkingAB, post:255, topic:3835"]
Don’t you think a reasonable compromise could be to allow Waystone as first upgrade and then wait for information regarding the (highly suspected) weakening of secp256k1 and if that information is not detrimental, aim to add back standalone secp256k1 to bc1z wallets?

That sounds very reasonable and makes Hashstone basically an add-on to Waystone that can be activated later on when we have more information?
[/quote]

No, I don't think it sounds reasonable at all. Or perhaps more accurately: I don't think it sounds *plausible*.

Hashstone is a superset of Waystone. Anyone who wants the latter, has it, in this proposal.

The alternative is to vaguely wave hands and say 'oh we could add different leaf types later, or maybe different output types for other people's preferences'.

This ignores the reality of consensus updates on Bitcoin: they are almost impossibly hard to get through, and for very good reason. This specific time is a very, very special time: almost no one is arguing that we can't or shouldn't make a soft fork update, now.

It is deeply irrational imo to block this safety improving update in order to *prevent* some subset of people from using bare secp256k1 leaves in an upgraded-security output.

-------------------------

rgrant | 2026-12-27 13:18:52 UTC | #258

[quote="shinobi, post:254, topic:3835"]
Ultimately your entire reply implicitly paints a narrative that users are incapable of learning or adapting to *anything* new in any way. If that is the framing that you are starting from then I don’t see how any productive conversation is to be had, as literally any change requiring any shift of UX, user behavior, or steps a user must take to spend something, is unacceptable and for some reason beyond the mental capacity of the typical user.

[/quote]

Okay, that's a lesson in defensive writing interpretations(!), when ironically my purpose was to point out the unclear instructions on the prototype, and how someone else's read of the situation could lead them to model the risks incorrectly (if they had not read the prior BIPs and the full proposals).

I am saying yes, having unusable spend paths does not put the address at risk.  Users (through their wallets) do pick the branch at spend time.  As a result, adding a secp256k1 branch does not make the whole Merkle tree (ie. the address) a theft risk.  This is so obvious to most readers of Delving that I can see how you looked for another implicit point.

I really meant my contribution to be purely productive conversation about improving technical writing - not outlining what is acceptable and unacceptable - so I would like to point out that your interpretation also suggests trust is going down and tensions are going up.

I made a suggestion about how a Hashstone wallet "should" handle its UX if the ECC mathpocalypse turns out real, and I do think an informed nudge there is a no-brainer.  Maybe that was distracting from the point.

Lastly, I took the shown screen to be a setup-time screen, rather than a spend-time screen.  I would expect the spend-time screen to have a "select non-default signature method" widget.

-------------------------

rgrant | 2026-12-27 13:27:01 UTC | #259

[quote="ekzyis, post:251, topic:3835"]
and then discuss whether we should add a standalone secp256k1 leaf

[/quote]

We could have tried this if we did a soft fork every 6 months for the last six years, which would have created trust that Bitcoin wants forward-thinking engineering.  But ossification means that only the most existential of forks are possible.

In that interpretation, by saying "let's do this part later", you are merely saying, "I don't want to do this part at all".

-------------------------

gmaxwell | 2026-12-27 13:40:35 UTC | #260

at the very least no one should be saying "do it later" without being precise about under which criteria they, themselves, would vigorously support it later.  Without that it's just a conflict avoidant way of telling the other party to jog off.

-------------------------

KaixuanZ | 2026-12-27 17:30:39 UTC | #261

What if hashstone can give a criteria of disabling k1 only spending path in future? I would support hashstone if a criteria can be given.

For example, hashstone plus tripwire for k1 only spending path. Or also add tripwire for p521 spending path if people are concerned about its safety. The tripwire can be either opt-out or opt-in

-------------------------

gmaxwell | 2026-12-28 04:20:48 UTC | #262

I think most hashstone fans are okay with, even supportive of, opt in tripwires, but they have a lot more engineering surface and thus more political risk.  Like ... NUMS tripwire is obvious but arguably never trips, miner-does stuff tripwire just sounds like a terrible incentive to lobby sometimes-absentee miners to disable stuff for no good reason (with a minor potential conflict of interest in terms of driving up fee pressure).  

A nums disable is at least evidence that the attack is somehow "worth it" for worthless outputs.  I think no one would advocate for K1 in the spec (even as a hybrid! though they might want a second unrelated curve as a hybrid!) if a nums break existed today for K1.  In any case, opt in is also about preserving confidence against sabotage and protecting middle ground usage (e.g. no "opt in" is likely desirable for k1 in a multifactor script where other factors already guarantee more secure cryptosystems)

Once you're out of NUMS disabling... different users would rightfully have different key tolerances, if the security story becomes stable at 2^85 fully costed non-amortizable per key bitops that implies a certain energy cost so even though you could argue that it's "broken" with an attack at that level,  keys with a value a tiny fraction of that are as economically safe as anything else in Bitcoin.

-------------------------

ekzyis | 2026-12-28 17:11:50 UTC | #263

[quote="gmaxwell, post:260, topic:3835"]

no one should be saying “do it later” without being precise about under which criteria they, themselves, would vigorously support it later

[/quote]

Fair point! There are no criteria because I’m already supporting Hashstone. I still stand by what I said [here](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/24).

What I meant in my last reply is that I now *also* support Waystone:

[quote="ekzyis, post:251, topic:3835"]

I’m hereby withdrawing my objection to leaving out a standalone secp256k1 leaf because I’m concerned about bikeshedding.

[/quote]

My top priority is to secure my own coins with P-521 + secp256k1 as soon as possible, and that’s available in both proposals. I honestly don’t care how other people secure their coins.

However, I should mention that I’m less aligned with *the people* who support Hashstone. They seem to care more about standalone secp256k1 than P-521 + secp256k1. Standalone secp256k1 is nowhere near as important as P-521 + secp256k1 to me.

Maybe it would help if we all clarified what our priorities are, and on what timeline. Are Hashstone supporters ok with no migration for the next 6 months if that means standalone secp256k1 will be available in P2MR? Waiting 6 months is exactly what I’m trying to avoid. It’s not about Hashstone vs Waystone for me. It’s about the migration timeline. Framing the debate as Hashstone vs Waystone might be causing misunderstandings for others, too.

Is there a way to activate Waystone with a forced activation of Hashstone in a few months? I can imagine that those who object to a standalone secp256k1 leaf would object less if it’s delayed, so that users wait for more information before making a decision. If that’s possible, could this work for everyone?

Again, to clarify, I would be ok if we activated Hashstone tomorrow. I’m just trying to find a compromise between the two sides, because I seem to be caught in the middle of it with my desire to secure my coins additionally with P-521 as soon as possible.

-------------------------

Danblitz | 2026-12-28 17:45:33 UTC | #264

[quote="ekzyis, post:263, topic:3835"]
My top priority is to secure my own coins with P-521 + secp256k1 as soon as possible, and that’s available in both proposals. I honestly don’t care how other people secure their coins.

[/quote]

You should care because a flood of hacked coins will make yours worthless.

-------------------------

gmaxwell | 2026-12-28 18:55:29 UTC | #265

[quote="Danblitz, post:264, topic:3835"]
You should care because a flood of hacked coins will make yours worthless.
[/quote]

Even if we accept the speculative premise that there would ever be a bunch of hacked at once and not something retarded by per-key marginal costs, hashed pubkeys, and users migrating away from impending trouble:

That's a comment which is inconsistent with both history and economics.   Enormous amounts, including million scale coins have been stolen before.

The thieves are economic actors like the original owners, they will spend them or not spend them as they see fit and not just dump them. Historically thieves have been some of the best "hodlers" because going to prison is generally regarded as bad and spending stolen coins can sometimes cause that.  Were some clown-thief to exist that did just dump coins it would cause a short term disruption and phenomial profits for the brave bitcoin believers who bought them up.

In short, people getting robbed *sucks* -- for them. It's a personal tragedy.  But economically it's not your concern.  A big even may generate news which may have an impact on how people value bitcoin (it's gone both directions on both good and bad news), but those effects have been transitory. And as much as you can argue for bad effects on perception it's also easy to argue for good: in particular this is something that people have fudded about since the start, and if it happens and people see bitcoin is still tick tock next block-- and that all those who followed known best practices were fine-- it will certainly increase confidence for many.

And perhaps most of all: it's moot,  no matter what is done with the bc1z address type there will almost certainly be significant amounts of older coins exposed such that any more marginal k1 use in the new address will be a rounding error.  Any evidence and motivation that somehow eliminated that exposure would *also* eliminate it on the new address type.

-------------------------

Danblitz | 2026-12-28 21:03:07 UTC | #266

But is not a thief from a legal point of view, is a cryptography hack, that won't stand in the court of law that is stealing, is like finding gold on the street. 

About the economical impact, one of the reason the previous cycle was so stunted with an apathetic short lived high was because mt gox dumped, and that was much less than exposed coins, which are millions. 

You can draw historical comparisons as you want, but this situation is unprecedented, not even mt gox hack was this bad and that crippled btc for years.

-------------------------

moonsettler | 2026-12-28 23:54:15 UTC | #267

[quote="ekzyis, post:263, topic:3835"]
I can imagine that those who object to a standalone secp256k1 leaf would object less if it’s delayed
[/quote]

Well the smart move would be to URSF Waystone at that point. Because this sounds like the most obvious bait and switch I have seen in a long time.

-------------------------

KaixuanZ | 2026-12-29 10:56:22 UTC | #268

Thank you for these information. I want to propose another idea for potentially reaching consensus. As you pointed out k1+tripwire may have some issues. Then what about going back to a delayed k1 only spending leaf?

For example say we activate hashstone, but k1-only spending leaf is forbidden for one year. After one year the k1-only leaf is activated, unless we reach another consensus that it is broken and should not be used.

Several benefits of this idea: it provides us a reasonable time to estimate the risk, also can provide PQC address soon if we reach consensus. k1 is remained in the consensus level for the new address, but also gives a clear signal that k1 is at risk. Users still have options in new address: people who want p521 or shrincs will migrate immediately and people who prefer k1 can migrate slightly later. Also I hope this idea is easy to implement from engineering perspective.

-------------------------

Phlebas | 2026-12-29 14:00:36 UTC | #269

[quote="gmaxwell, post:265, topic:3835"]
That’s a comment which is inconsistent with both history and economics. Enormous amounts, including million scale coins have been stolen before.
[/quote]

But thefts like Mt. Gox were **out of bounds**. I don’t know of any comparable **in bounds** theft caused by Bitcoin’s signature scheme itself failing.

In 2010, a consensus bug let someone create about 184 billion BTC in block 74,638. After the fix, the network did a 51 block reorg to a chain without that block. I fully support how that was handled. [Satoshi’s patch announcement](https://bitcointalk.org/index.php?topic=827.0)
Whoever submitted the transaction was never publicly identified, and the reorg wiped out the coins the bug had created.

If a quantum computer or some novel algorithm breaks the signature scheme and people lose coins even though they kept their private keys safe, I’d call that **in-bounds theft**. Also, we know about this risk in advance, so the community can decide how to respond before it happens.

I agree the economic impact is hard to predict. But I don’t like thieves. If we can prevent the theft, we should.

-------------------------

ajtowns | 2026-12-29 17:31:45 UTC | #270

[quote="gmaxwell, post:265, topic:3835"]
The thieves are economic actors like the original owners, they will spend them or not spend them as they see fit and not just dump them.
[/quote]

In the event of a viable nation-state level attack against bitcoin's cryptographic primitives (that costs less to deploy and run than a 51% hashrate attack), shouldn't we expect the possibility of a non-economic attack from a currency provider who simply wants to push people back to fiat rails or cause significant disruption in competitor nations' economies?

-------------------------

gmaxwell | 2026-12-29 21:25:40 UTC | #271

[quote="ajtowns, post:270, topic:3835"]
In the event of a viable nation-state level attack against bitcoin’s cryptographic primitives (that costs less to deploy and run than a 51% hashrate attack), shouldn’t we expect the possibility of a non-economic attack from a currency provider who simply wants to push people back to fiat rails or cause significant disruption in competitor nations’ economies?
[/quote]

States are subject to economics no less than anyone else-- the 'less cost than a hashrate attack' assumption is itself a concession to that.  How do traditional bad actor states like Iran approach bitcoin? They're a major user!  How did the US approach stealing a huge number of Bitcoins from Iran? Not by dumping it.

Nothing is impossible of course, but if you're going down that route a conjectured outside-of-economics attacker has a multitude of cheap attacks available already -- including taking a completely impractical abstract mathematical result with galactic constants and creating fear and paranoia over it and exploiting that to hobble bitcoin. To the extent that zombies, vampires, and attackers not ultimately directed by economics are ever a factor one simply has to deal with it if it ever happens.

And that couldn't be more true here because, -- sorry to belabor it-- I don't think anyone is even arguing that bc1z lacking k1 would be more than a rounding error in aggregate k1 exposure even against a totally surprise attack.

For the hypothetical destroy confidence attacker too they also have to contend with the very real possibility that their actions could have quite the opposite effect:  Steal bitcoin, dump on market to crash prices.  Lucky opportunists buy it up at bottom basement prices and a life long bugaboo is vanquished.  Unlike a hashpower attack or a social attack it's not something you can just do again when you feel like it-- that would create a temporary disruption and with it in the past it would, if anything, be a reason for greater confidence.   People have been predicting Bitcoin's death since the start and when it doesn't happen they have more reason to believe it won't.  I don't want any break powered theft to happen to happen, but I think it's credible, and even likely that in the long run it's confidence increasing.  The hypothetical attacker would have this concern too.

What *isn't* confidence inspiring from my perspective is responding to the attack or anxieties about the potential attack with moves that erode Bitcoin's reasons for existing.  Bitcoin was created to be money where other people don't tell you how to use it, and not created to be money that's impossible to screw up.

As far as the waystone advocates who have now turned to arguing that stealing coins via breaking cryptography is "in bounds" and otherwise not a crime-- that's plainly wrong. Among other reasons if it were true stealing it through a multitude of other mechanisms (e.g. practically every other attack through exploiting flaws in bitcoin software!) wouldn't be either and we can already see that isn't the case-- but in any case, the fact that it is a crime is only a reason why bitcoin thieves tend to be atypically "hodl", and it's not a necessary point for my argument as to why we don't need to worry too much about this in the long run.  Even if their actions were to not subject to criminal law, they're still subject to the 'law' of supply and demand.

[Hard to not laugh at the image of a bike thief saying "no way man, the padlock was easy to shim, this bike is my property free and clear!"]

-------------------------

ekzyis | 2026-12-30 02:11:54 UTC | #272

[quote="moonsettler, post:267, topic:3835"]
this sounds like the most obvious bait and switch I have seen in a long time.
[/quote]

Why did you not include the sentence before that, where I considered someone saying exactly this? I could say your quote is the most obvious out-of-context quote I have seen in a long time.

[quote="ekzyis, post:263, topic:3835"]
Is there a way to activate Waystone with a forced activation of Hashstone in a few months?
[/quote]

I have never written an activation client before, so maybe I'm wrong, but I think it's possible to have one activation client that activates both at different block heights. Am I wrong, or would you still oppose that?

-------------------------

moonsettler | 2026-12-30 02:19:29 UTC | #273

[quote="ekzyis, post:272, topic:3835"]
Why did you not include the sentence before that, where I considered someone saying exactly this?
[/quote]

Don't take it personally! I was responding to the idea. (I'm not even in camp Hashstone strictly speaking. I think these reactionary code-minimalist forks are not the correct response to such massive uncertainty. But that is all besides the point.)

[quote="ekzyis, post:272, topic:3835"]
I have never written an activation client before, so maybe I’m wrong, but I think it’s possible to have one activation client that activates both at different block heights. Am I wrong, or would you still oppose that?
[/quote]

I mean we could debate that in the abstract. It sounds technically doable, but not everything technically doable is a good idea (see relying on pubkey secrecy for security!).

-------------------------

Phlebas | 2026-12-30 07:46:54 UTC | #274

[quote="gmaxwell, post:271, topic:3835"]
As far as the waystone advocates who have now turned to arguing that stealing coins via breaking cryptography is “in bounds” and otherwise not a crime-- that’s plainly wrong.
[/quote]

I haven’t seen anybody claim that. In-bounds or out-of-bounds, it’s theft either way.

The question is whether Bitcoin’s consensus rules should do anything about it. For in-bounds theft, where Bitcoin’s own spending protections fail, I’d say yes. For out-of-bounds theft, I’d say no.

-------------------------

ChiliChilton | 2026-12-30 17:09:03 UTC | #275

**Test results on the Hashstone drafts and code: SHRINCSnet, benchmarks, differential fuzzing**

Caveat: I'm not a cryptographer or Core dev. I asked an AI research assistant to build, test and benchmark the current Hashstone drafts and implementations, and these are the results. Please verify them yourself. This is a step away from the tripwire and theft discussion: it's data on the shared layer (0xc2, SHRINCS, P-521) that matters whichever way the standalone-k1 question goes.

Versions tested: bips `8d59a4c3`, bitcoin-hashstone/bitcoin `05f4d622` (#7), rbitcoin #2769 (`bc7f1740d`), libbitcoin-system #2284 (`4bfaf4b`), SHRINCSnet binary `8067cc7` (checksum verified). Everything ran on a local machine or regtest. Nothing was broadcast.

**1. Spec vs. code: SHRINCS charges (reproduced on SHRINCSnet)**

I raised the code side on bitcoin-hashstone/bitcoin#7. The draft charges 250/1,000 since `1b9d8fa8`, but the code, all three implementations and SHRINCSnet still use 160/750 (BIP vectors #38 and #40 are still accepted by all three).

* A node synced to SHRINCSnet height 4,204 enforces exactly 160/750. Exact-budget pairs pin it: 5 stateful checks pass at budget 800 and fail at 799, and 8 stateless checks pass at 6,000 and fail at 5,999.
* Reusing one signature via `OP_2DUP OP_CHECKSIGVERIFY` costs only 2 witness bytes per extra check. With real signatures on regtest running the same binary, spends with 3-5 stateful checks or 6-8 stateless checks pass `testmempoolaccept` and get mined, but would fail under 250/1,000.
* None of the \~252k 0xc2 spends on SHRINCSnet so far would violate 250/1,000, so nothing has been exploited. The test network just doesn't match the spec yet.

**2. Benchmarks: is 250/1,000 right?**

Measured in Core `05f4d622` code with the signature cache not storing entries, as in ConnectBlock. The machine was an 8-core Xeon with SHA-NI, loaded by other jobs, so runs were pinned to idle cores and the medians are reported.

| Check | Ratio to BIP 340 | Implied charge (50 × ratio) | Code / spec |
|----|----|----|----|
| Stateful SHRINCS, depth 255, no SHA-NI | 3.61–3.67× | \~181–184 | 160 / 250 |
| Stateful SHRINCS, depth 255, SHA-NI | 1.16× | \~58 | 160 / 250 |
| Stateless SHRINCS, slowest of 30, no SHA-NI | 11.8–12.3× | \~591–616 | 750 / 1,000 |
| P-521 (valid, invalid, R=P, R=-P) | 4.92–5.03× | \~246–251 | 201 / 201 |

* Most of the stateful gap is the signature-cache key hashing the full 4.6 KB signature on every replayed check (+13.7%). That matches @jonatack's 3.57× figure. 160 undercharges by about 13–15% on CPUs without SHA-NI, and 250 leaves roughly 36% headroom. 1,000 is comfortable for stateless.
* Full 4M-weight regtest blocks, validated single-threaded with no signature cache: max BIP 340 block 2.87 s; max P-521 block 3.80 s (+\~33%); stateful SHRINCS at 160: 1.07 s with SHA-NI (estimated \~1.15× the BIP 340 block without it).

**3. P-521 at 201**

As measured above, P-521 costs about 246–250, so a worst-case block is about a third slower to validate than today's worst case. I understand 201 is a deliberate cap so n-of-n P-521 scripts don't run out of budget. These numbers are just meant to put a measured figure on that trade-off. The equal/opposite-point cases showed no slowdown in libsecp521r1.

**4. Large items: the 14 GB `OP_EQUAL` case**

* Reproduced as the draft describes: three separate identical 6,000-byte items with `OP_3DUP` / `OP_EQUALVERIFY` force 14.31 GB of comparisons in one block.
* In Core with glibc it validates in 0.47 s (vs 0.30 s when the items are shared), because vectorized `memcmp` runs at about 90 GB/s. With a byte-by-byte `memcmp` (like the musl case fixed in rbitcoin #2769), the same 14.31 GB takes about 4.8 s, about 1.7× the worst BIP 340 block.
* Hashing is safe in Core: `SharedStackItem` caches hashes and `CastToBool` for items over 520 bytes, so repeated `OP_SHA256` on a shared 6,000-byte item was faster than uncached 520-byte hashing today. Trying to defeat the cache with distinct pushes topped out at 664 items.
* So it isn't a DoS on Core today, but the protection depends on how each implementation is written, not on a consensus rule. Would a consensus limit (or a normative requirement in the BIP) be worth considering, so other implementations can't get it wrong?

**5. Unknown key types (data for the earlier review thread on bips#4)**

On regtest, outputs with 67- and 133-byte SEC1 P-521 keys, and with the 80/98/114-byte lengths a concatenated hybrid key would have, are spent with a 1-byte junk signature and mined. Only relay policy (`DISCOURAGE_UPGRADABLE_PUBKEYTYPE`) stops them. SHRINCSnet has zero unknown-length keys so far. I understand the upgradability argument; this just confirms that relay policy is the only protection, so wallet guidance on SEC1 encodings matters.

**6. What looks solid**

* Core: 952 unit tests and the full functional suite pass, including the five Hashstone/Taproot tests.
* About 108k differential script cases ran through Core, rbitcoin and libbitcoin: all 200 BIP vectors, the 175 Core vectors, key/signature/push-size boundary cases, 286 real-signed BIP 340 / P-521 / SHRINCS spends, and 100k mutations. They found zero accept/reject disagreements under mainnet flags.
* SHRINCS verifiers (BIP 363 Python, Core, rbitcoin, libbitcoin) agreed on 3,130 cases. P-521 verifiers agreed on 30,435 (Core vs libbitcoin) and 5,200 (Python vs libsecp521r1).
* About 40M ASan/UBSan libFuzzer executions across seven targets (`tapscript_c2_shared_stack`, `shrincs_verify`, `p521_verify`, `script`, `script_flags`, `script_interpreter`, `eval_script`) found no crashes.

**7. Minor**

* libbitcoin-system applies P2MR rules only when Taproot rules are also on. With P2MR on and Taproot off, it accepts spends that Core and rbitcoin reject. That combination can't occur on mainnet.
* Standalone libshrincs (`e33b4a6`) still uses 4-byte `GRIND_PAD` where BIP 363 uses 8 (since shrincs-bip `f004961`), and disagrees with the BIP Python in 551/2,000 WOTS+C cases. None of the node implementations uses it.

**Suggestions**

1. Update the reference code, tests and SHRINCSnet to 250/1,000 (the measurements support those numbers).
2. Note the measured P-521 cost (\~246–250) next to the 201 cap in the rationale.
3. Consider making the large-item sharing and caching assumption normative, or limiting it by consensus.
4. Add wallet guidance on SEC1 P-521 encodings if unknown key types stay anyone-can-spend.

I can share the scripts and raw results if useful. Just trying to help move this forward.

-------------------------

adam3us | 2026-12-30 20:07:28 UTC | #276

[quote="hugomofn, post:213, topic:3835"]
secp256k1 as too risky, while explicitly allowing standalone P-521 and giving it a vote of confidence. Yet by including SHRINCS, Waystone also admits P-521 will eventually fail.

If you expect both curves to fail, banning one while blessing the other is inconsistent.

[/quote]

I don't think that's a correct comparison. Consider by analogy the 1999 logjam attack. 512-bit (non-elliptic) discrete log in export SSL ciphers become breakable in < 1minute (after parameter set shared pre-computation).  1024-bit more expensive but rightly considered at risk from a resourced attacker.  The solution was 3072bit keys for DL. That remains secure today 25 years later.

Absent quantum computers, and it remains to be seen when if and when they materialize, there is fair scope for 521r1 to last the test of time.

-------------------------

yancy | 2026-12-30 23:54:06 UTC | #277

[quote="adam3us, post:276, topic:3835"]
there is fair scope for 521r1 to last the test of time.

[/quote]

NIST guidance gives about 2 years it looks like: https://csrc.nist.gov/projects/crypto-transitions

-------------------------

conicalflask | 2026-12-31 09:42:02 UTC | #278

I don't think an inflation bug is a very good comparison. Bitcoin is a protocol executed by imperfect software. That there can be no more than 21 million Bitcoin is protocol consensus. If an implementation of the protocol contains a flaw which breaks consensus, the implementation needs to change; the protocol itself is unaffected.

In Bitcoin's protocol, private keys sign for transfers. There's *absolutely nothing* we can do to defend against somebody stealing private keys (by any means) at the protocol level. The correct protocol level response in the event of widespread theft of private keys from people using the protocol in a standard manner is to adjust the protocol to allow those users to avoid theft wherever possible; recovery spend paths for hash-covered addresses, not rollbacks or freezes.

A situation more comparable to the inflation bug would be an implementational flaw which allows people to sign for transactions *without* access to the correct private key (eg: some bug which caused a signature for one input to cause the acceptance of another, without a valid signature). In that case, we would (and should) implement a fix, which would likely *necessitate* a 'rollback' because the theft transactions would not be consensus valid (note the difference: the orphan blocks were *never* consensus valid, only accepted by a broken implementation).

-------------------------

jonathanbulkeley | 2026-12-31 09:37:00 UTC | #279

[quote="gmaxwell, post:265, topic:3835"]
That’s a comment which is inconsistent with both history and economics. Enormous amounts, including million scale coins have been stolen before.

[/quote]

With everyone rightly focused on the signature discussion these past few weeks, I've been thinking hard about the coins that never migrate. I hate the idea of thieves getting anything, but a freeze is a guaranteed loss of a different kind. I agree with @gmaxwell that history and economics point the same way here. No protocol choice will prevent theft entirely, and the market will absorb those risks, and any stolen coins, in fairly (dare I say it) "rational" ways. Where I land is leaving most of the theft question for later, while putting a few prudent mechanisms in place now for owners who are asleep or apathetic during this transition. 

Several proposals for that next phase are starting to take shape and will likely be the next major thread for us to weigh in on. In the end, doing nothing may well carry the day. Let nature take its course, so to speak.

-------------------------

Phlebas | 2026-12-31 10:08:01 UTC | #280

[quote="conicalflask, post:278, topic:3835"]
I don’t think an inflation bug is a very good comparison.
[/quote]

I was just using that example because it actually happened.

[quote="conicalflask, post:278, topic:3835"]
There’s *absolutely nothing* we can do to defend against somebody stealing private keys (by any means) at the protocol level.
[/quote]

For me, using a novel algorithm or a quantum computer is in-bounds stealing. To me, that is also a bug in the Bitcoin system. The system is obviously not working as it was designed. And we can do something about it. You just wouldn't like it.

For **out-of-bounds theft**, like an exchange hack, I agree that Bitcoin should not act. Definitely no rollback like the one CZ publicly discussed after the Binance hack. [CZ’s AMA](https://www.binance.com/en/blog/from-our-ceo/332782515450425344)


[quote="conicalflask, post:278, topic:3835"]
A situation more comparable to the inflation bug would be an implementational flaw which allows people to sign for transactions *without* access to the correct private key (eg: some bug which caused a signature for one input to cause the acceptance of another). In that case, we would (and should) implement a fix, which would likely *necessitate* a ‘rollback’
[/quote]

I’m glad to see we agree that Bitcoin should act in that case.

-------------------------

deuteragenie | 2026-12-31 10:14:38 UTC | #281

[quote="Danblitz, post:266, topic:3835"]
ut is not a thief from a legal point of view, is a cryptography hack, that won’t stand in the court of law that is stealing, is like finding gold on the street.

[/quote]

I believe this is still stealing.  If you leave the door of your home unlocked while on leave, and a thief enters and steals your preferred coffee machine, this is theft.

-------------------------

Franky | 2026-12-31 11:12:18 UTC | #282

[quote="Danblitz, post:266, topic:3835"]
But is not a thief from a legal point of view \[...\] is like finding gold on the street.

[/quote]

Other posters have already made good points that picking a lock does not make bike theft legal and walking into someone's unlocked property does not making theft of items located on the property legal.

But even in your example of finding gold on the street, it is STILL legally theft if you decide to just keep it for yourself and deprive the rightful owner: https://legalclarity.org/is-it-stealing-if-you-find-something/

Of course, @gmaxwell pointed out a much more relevant scenario that locked bikes are not legally fair game to take just because they have cheap locks that can be picked, and lost property law isn't particularly relevant here... but even if it was, you'd STILL be incorrect "from a legal point of view."

(That site is specific to America, but I couldn't in five minutes of asking a modest AI find find ANY country where "finders keepers" is actually the law. Do you have a counterexample?)

-------------------------

jonathanbulkeley | 2026-12-31 11:22:05 UTC | #283

[quote="Franky, post:282, topic:3835"]
(That site is specific to America, but I couldn’t in five minutes of asking a modest AI find find ANY country where “finders keepers” is actually the law. Do you have a counterexample?)

[/quote]

This is a little "off topic" for the thread, but International Maritime Law is an interesting potential analogy. Here's a copy paste. I'm going to noodle on whether there is anything we could adapt (probably not, too complicated technically for Core). 

**How Maritime Salvage Works**

When you recover a drifting boat, maritime law treats you as a "salvor" rather than a new owner. To legally claim a reward, three main conditions usually must be met:

* **Marine Peril:** The boat must be in actual danger (e.g., drifting unmanned into shipping lanes, heading toward rocks, or taking on water).
* **Voluntary Action:** You must not have a pre-existing legal duty to save it (for example, Coast Guard personnel or the boat's own crew cannot claim salvage).
* **Success:** You must successfully bring the vessel to a safe port or harbor.

**What You Get Instead of the Boat**

Once you bring the boat to safety, you must report it to local maritime authorities (such as the Coast Guard or, in Sweden, the Coast Guard / *Kustbevakningen* and Police).

* **Financial Reward:** Instead of keeping the boat, you can file a salvage claim. A maritime court or arbitrator will determine a financial reward based on the boat's value, the level of danger involved, and the effort and expenses you incurred during the rescue.
* **Maritime Lien:** While your claim is being processed, you have a legal claim (a lien) against the vessel, meaning the owner cannot simply take it back and sail away without settling the salvage fee.
* **Unclaimed Vessels:** If authorities cannot locate the owner after a statutory waiting period (which varies by country, often several months to a year), the boat may be auctioned off to pay your salvage award, or ownership may eventually be transferred to you.

**Important Exceptions**

* **Sovereign Immunity:** Warships, government vessels, and military aircraft never lose their sovereign status, regardless of how long they have been drifting or abandoned. You cannot claim ownership over them.
* **Inland vs. Open Waters:** Rules can differ slightly depending on whether the boat is found in international waters or within a specific country's territorial waters, where local "finders" or wreck laws apply.

Interesting, eh?:smiley:

-------------------------

Jkk | 2027-01-01 01:13:32 UTC | #284

[quote="Franky, post:282, topic:3835"]
Other posters have already made good points that picking a lock does not make bike theft legal and walking into someone’s unlocked property does not making theft of items located on the property legal.

[/quote]

There is no practical difference between cracking a key and finding one on a usb stick on the street. Without hacking that your can prove forensically, any cracked keys will be as found keys, and in most countries the coins will be found goods.

The discussion is moot, as many countries don't see crypto as true property worth spending resources to defend, so they won't prosecute it. Then there is NK that will make it their mission to sweep any exposed keys. The law won't protect vulnerable keys.

-------------------------

Franky | 2027-01-01 06:06:25 UTC | #285

[quote="Jkk, post:284, topic:3835"]
There is no practical difference between cracking a key and finding one on a usb stick on the street. Without hacking that your can prove forensically, any cracked keys will be as found keys, and in most countries the coins will be found goods.

The discussion is moot, as many countries don’t see crypto as real property so they won’t prosecute it. Then there is NK that will make it their mission to sweep any exposed keys. The law won’t protect vulnerable keys.

[/quote]

Bitcoin is personal property, even if not real property, in many(/most?) countries. Real property isn't the only property that can be stolen. Personal property is illegal to steal too. 

Whether that theft will be *successfully* prosecuted or these laws will protect people from having their coins stolen (and potentially never recovered!) are separate questions, but these factors are not too different from other previous bitcoin thefts (which also are often not prosecuted or recovered).

(EDIT: note this poster retroactively stealth edited to say "true property worth spending resources to defend" after I posted.)

Fortunately, you don't have to just take my word that it's theft to crack someone's keys then take their Bitcoin. Here's a (UK) legal article on the "The Impact of Quantum Computing on Nakamoto's Investment":

> This article focuses on one such question: What is the legal position of a third party who is unrelated to Nakamoto and who employs a quantum computer to derive the private keys corresponding to the Nakamoto public keys embedded in the Bitcoin blockchain, and who then uses those keys to transfer or liquidate the BTC?

> The article concludes that no jurisdiction offers a clean legal basis for the third party to retain the BTC with impunity, that the bearer instrument analogy is legally untenable, that bona vacantia cannot easily apply to decentralised intangible assets, and that **the most likely legal characterisation involves theft or conversion accompanied by significant money laundering exposure — irrespective of whether any criminality was subjectively intended.**

https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6671921

Despite that this seems to be a popular position among some posters here on Delving, I can't find much serious legal debate over whether stealing bitcoin by cracking its cryptography with the intention to keep that bitcoin for yourself is theft. To the extent there are legal differences of opinion related to what happens after a quantum(/classical) attack, it seems to be over more nuanced legal arguments.

[quote="jonathanbulkeley, post:283, topic:3835"]
International Maritime Law is an interesting potential analogy

[/quote]

There's some interesting thought on the salvage idea from a relevant article published today by a Polish law firm that's attempting to tangle with legal implications that follow if the bitcoin community stops with the current proposals (i.e. add new signatures then leave old coins to their fate):

> The authors of the Google paper start from the premise that introducing new signatures will not secure dormant coins: they will remain a sitting target. They therefore find a two-track approach coherent: states could legalize “digital salvage” as a legal backstop while advising the Bitcoin community to burn the coins that could be recovered that way.
>
> The first idea is more dangerous than it looks. The analogy fails at the outset: salvage rewards one who rescues another’s property from peril, while whoever computes someone else’s key rescues nothing and merely exploits a peril that he himself embodies. Even in maritime law the salvor is as a rule paid an award and does not keep the cargo. And if the recoverer handed the coins to the state, as under American unclaimed property laws, this would still be a compulsory taking of another’s property without proof of abandonment, by the decision of a single state.

https://kancelaria-skarbiec.pl/en/bitcoin-quantum-computer-satoshi-coins-bip-361/

The author concludes:

> For almost eighteen years two questions in Bitcoin usually had the same answer. The protocol decided which transaction was valid, the law decided whose the coin was, and since as a rule only the owner had the key, few needed to tell the two apart. A machine that can compute a key, quantum or classical, will separate them on a scale not seen before. Taking coins with a key computed from another’s public key will be a crime under Polish law whatever the network accepts. A freeze would be an interference with property that nobody formally carries out and for which perhaps nobody will answer. The authors of the December 30 proposals want neither: they offer new signatures and leave old coins to their fate. If the community stops there, the choice will be made by whoever first unites key and title, most likely a state.

(I personally support leaving the coins to their fate, but I find this article that attempts to imagine what that outcome looks like legally to be an interesting exploratory read at the least \[without endorsing any particular conclusion it makes about what that future holds, and I think I also disagree on some points like that few needed to tell the owner and key holder apart previously (bitcoin theft is quite common)\])

Also, re: @Jkk 's thoughts that cracked keys are "found", this article also chimes in:

> The intuition that this is found property, not stolen property, assumes that old coins belong to nobody. They do not.

[quote="jonathanbulkeley, post:283, topic:3835"]
This is a little “off topic” for the thread

[/quote]

:slight_smile: Thanks for the course correcting note. Hah!

To tie back into the topic: Danblitz, arguing against including standalone secp256k1 leafs, argued we should care about a flood of hacked coins that would make yours worthless. Gmax responded that thieves have historically been relatively good hodlers because spending coins risks going to prison. Danblitz followed up by saying from a legal point of view, a cryptography hack won't stand in a court of law as stealing.

I think any legal theory that allows someone who breaks the keys is likely much more complex than "it's safe to dump because it's a cryptography hack not theft", so dumping will be constrained either by whichever legal theory a good actor is trying to act under OR by the same constraints to dumping as any other large bitcoin coin theft is constrained by.

Also on-topic: much appreciation to those who supported the concept behind Hashstone, whose inputs had a real impact on the Waystone proposal to include standalone secp256k1 leafs.

-------------------------

Jkk | 2027-01-01 01:59:11 UTC | #286

If you look at who is buying now, is just Strategy and they are buying what is mined mostly. You don't need many coins to crash the price because there are no buyers. I think people will evaluate their "beliefs" about freezing coins if price goes to 10k-20k and stays there for months because there won't be buyers since no one will want to buy stolen/hacked coins.

Everyone says it will only be temporary, it will recover but now we have 2 negative years, that never happened before, maybe we will get a third year. Of course there are people that say they don't care about the price, but without the price what is btc, is not a currency, the remaining use case is store of value.

There is even the issue of fungibility, I will personally stop any buying in case of an ecc break or quantum because I might buy Statoshi's coins and when I try to deposit into coinbase to sell I'm banned because they might think I'm the hacker. I see no one addressing this point.

My personal belief is that there will be two forks and let the market decide, the winning fork will probably be decided by the big guys, for example if Strategy buys on one fork and dumps on the other, or the miners on which fork mine.

There is also a third option of a proactive action, like rate-limiting and hourglass, which don't sound bad as a compromise, but not sure will achieve consens. I think many in community will postpone and postpone until will be to late.

-------------------------

