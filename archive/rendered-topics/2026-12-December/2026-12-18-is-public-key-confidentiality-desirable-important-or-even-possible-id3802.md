# Is public-key confidentiality desirable, important, or even possible?

Jordi | 2026-12-18 15:51:02 UTC | #1

First of all, I would like to thank everyone for the effort being put into developing a proposal that achieves the broadest possible consensus. In the spirit of converging on a well-founded and thoroughly assessed proposal, I would like to steer the discussion towards a specific issue that I believe will help us better understand why one solution may be more appropriate than another.

**Objective:** Since the main disagreement I see regarding the latest proposal concerns the inclusion of a standalone secp256k1 spending leaf, I would like to focus the discussion on the specific point on which the different parties fundamentally disagree.

**Disclaimer:** I have not been able to read everything that has been shared here, so someone may have already raised this issue. If that is the case, feel free to stop reading.

**Claim A:** A standalone secp256k1 leaf should be retained because it can remain usable until secp256k1 is demonstrated to be insecure (Q/AI Day). The argument is that the public key remains protected by a cryptographic hash commitment, provided that it has never been disclosed and that an alternative, secure spending path relying on another signature scheme is available.

**Claim B:** A standalone secp256k1 leaf should not be included because, although its public key appears to be protected by a cryptographic hash commitment, there are numerous scenarios in which users disclose their public keys, thereby undermining this protection.

Therefore, I believe that we should focus our discussion on whether it is desirable, necessary, and technically feasible to keep public keys confidential.

**Important remark:** Please avoid arguments such as "It makes no sense to require public keys to remain private, since their primary purpose is to be public." This argument is not particularly relevant in the context of a transition from existing public-key signature schemes to new ones, especially when considering hybrid proposals in which certain public keys may never need to be disclosed. If the terminology is problematic, simply refer to the private key as the signing key and the public key as the verification key.

What matters is identifying the processes in which public keys are disclosed and evaluating whether this information can remain confidential without compromising the functionality of the ecosystem.

We can distinguish between two different settings: single-user and multi-party scenarios.

In single-user settings public-key exposure mainly arises from the separation between key management, transaction signing and wallet coordination.

The most relevant processes are:

* Watch-only wallets: exporting an xpub to an online device for address derivation and balance monitoring.
* Hardware wallet integration: sharing xpubs and descriptors with wallet management software.
* Address generation: delegating the derivation of receiving and change addresses.
* Personal multisig: exchanging public keys between signing devices and coordinators.
* Wallet synchronisation, backup and recovery: exporting xpubs or descriptors between devices or storage systems.
* Transaction and message signing: revealing public keys through PSBT metadata, scripts or signatures before the corresponding UTXOs are spent.

Most of these exposures result from architectural decisions rather than inherent cryptographic requirements. Consequently, they can largely be mitigated by replacing xpubs with precomputed address sets and adapting signing procedures.

In multi-party settings, public-key exposure mainly arises from the need to delegate wallet functionality, coordinate spending policies and perform collaborative cryptographic operations across independent trust boundaries.

The most relevant processes are:

* Collaborative custody and multisig: exchanging xpubs and descriptors between independent cosigners or custody providers.
* Payment infrastructure: sharing xpubs with payment gateways and e-commerce platforms to generate receiving addresses.
* Financial monitoring: providing xpubs to accounting, portfolio tracking and blockchain monitoring services.
* Collaborative transactions: revealing public keys and signatures during CoinJoin and PayJoin protocols.
* Proof of ownership and reserves: exposing public keys or signatures to demonstrate control over funds.
* Non-interactive payment protocols: exchanging public keys in BIP-47 and Silent Payments to derive payment destinations.
* Collaborative signing protocols: sharing individual or aggregated public keys in MuSig2 and MPC schemes.
* Layer-2 protocols and smart contracts: exposing public keys during channel establishment, state updates and contract execution in Lightning Network, atomic swaps and DLCs.

Operational processes involving address generation and monitoring can generally be adapted using precomputed address sets. However, processes involving public-key aggregation, key agreement or advance signature verification require more substantial cryptographic and protocol redesign.

In my view, this is where we should focus our discussion. Having identified the main scenarios in which public keys are exposed, we should address the following questions:

1. Feasibility: Can we preserve the confidentiality of public keys across all these scenarios without modifying Bitcoin's consensus rules?

2. Limitations: If not, which scenarios are fundamentally incompatible with public-key confidentiality, and which are limited merely by current implementations?

3. Acceptable trade-offs: Are we comfortable foregoing certain functionalities or protocols to achieve protection against long-exposure quantum attacks? What would be the impact on the Bitcoin ecosystem?

4. Infrastructure adaptation: For the scenarios that can be protected, what changes would be required? For example, periodically sharing batches of precomputed addresses rather than exporting an xpub.

* Are these changes technically and economically acceptable?
* How would they affect usability, scalability and interoperability?
* Would the additional operational complexity introduce new vulnerabilities or undermine existing security guarantees?

As an initial assessment, It coiuld be distinguished between three categories of scenarios. First, those that can be readily adapted, such as watch-only wallets, payment gateways and accounting services, where xpubs can be replaced with precomputed address sets. Second, those requiring more substantial modifications, such as multisig, hardware wallets, PSBT and collaborative custody, where preserving public-key confidentiality would require changes to wallet architectures and coordination protocols.

Finally, there are scenarios that are fundamentally incompatible with public-key confidentiality under their current specifications, such as Lightning Network, MuSig2 and Silent Payments. For these, we would need to consider redesigning the underlying protocols, replacing them with alternative solutions, or accepting a certain degree of residual quantum vulnerability.

In conclusion, I believe that the discussion at this stage should focus not on whether to include a standalone secp256k1 spending path, but rather on why it should or should not be included. The arguments supporting either position should be grounded in a thorough analysis of the issues raised above, particularly the feasibility of preserving public-key confidentiality, the infrastructure changes required, and the associated security and functionality trade-offs. Only then can we make a well-founded decision on its inclusion.

-------------------------

instagibbs | 2026-12-18 17:08:02 UTC | #2

Thanks for this conversation starter.

One thing I didn't see was "address re-use" which is astoundingly common, and hard to stop without careful wallet use.

[quote="Jordi, post:1, topic:3802"]
First, those that can be readily adapted, such as watch-only wallets, payment gateways and accounting services, where xpubs can be replaced with precomputed address sets.

[/quote]

I think the costs spending redoing all the architecture to work around this fundamental layer violation mismatch could be better served updating cryptographic assumptions. One requires redoing entire flows for questionable gain, the other keeps today's flows, but secures the user in the case of fatal 256k1 weakening.

If we're doing it anyways, just do it properly?

I suspect most people are imagining cold coins under hashes only, where user logs off for months or years, and there there is some marginal benefit, but conveying that to users as a *security concern* is really difficult.

I suppose one argument could be: We could do it in parallel. Maybe. But I think gains are somewhat limited still and additive only.

-------------------------

Jordi | 2026-12-18 20:11:05 UTC | #3

Address reuse is obviously the first thing that comes to mind when discussing this topic, but my point in the post was to emphasise that there are many other scenarios in which public keys may be disclosed, some of which may be beyond the user's control.

In fact, avoiding address reuse largely depends on the user's behaviour, something that cannot be technically enforced (although Silent Payments can help mitigate the problem). Users following best practices will not intentionally reuse their addresses.

It is true that address reuse currently poses a problem primarily for privacy rather than for the security of one's coins, so users may not be sufficiently cautious about preventing it. However, once address reuse poses a threat to the security of their funds rather than merely their privacy, users will probably act more diligently. One example is the recent movement of a substantial amount of coins from reused addresses to fresh P2WSH addresses.

There is also the argument that, even if you do not reuse addresses yourself, someone else can reuse one of your previous addresses and send funds to it. I do not find this argument particularly compelling in the context of ordinary commercial transactions. When someone pays you in exchange for goods or services, you can provide them with a fresh address. If the payer reuses one of your previous addresses, you can either attempt to move the funds immediately upon receipt or refuse to acknowledge the payment and withhold the service because the payment was not made to the designated address.

Of course, this does not prevent unsolicited payments to previously used addresses, but it does allow users to discourage address reuse in legitimate payment flows.

-------------------------

dplusplus1024 | 2026-12-19 02:54:55 UTC | #4

With tripwire for P-521 and the exclusion of bare secp256k1 leaves there is literally no reason to have to turn public keys into secrets. We can fully prevent this entire can of worms from opening.

-------------------------

Connoravila1 | 2026-12-19 04:23:49 UTC | #5

I think there's an option between A and B, where the coins don't depend on the public key staying secret. The secp256k1 leaf can also commit to a random secret, so a spend needs the signature and the secret. Your wallet derives it from the seed, and watch-only wallets and payment processors never need it. If your public key leaks through a hardware wallet integration or a PSBT, whoever breaks it still can't spend. Ethan Heilman suggested requiring a preimage like this \[last year\]( https://delvingbitcoin.org/t/1811/23 ).

In P2MR you can do it with a salt next to the secp256k1 leaf, for about 8 vB per spend. I built it into the secp256k1 leaf in \[P2QOP\](https://qop.avilalabs.org), where a spend is 66 vB with the secret included.

Watch-only wallets and payment processors would work from lists of addresses, like you describe. In a multisig with a custody service, you'd keep the secret and the service wouldn't have it. It doesn't fix Lightning or Silent Payments.

@instagibbs address reuse is still a problem after a secp256k1 spend, because that spend shows both the key and the secret. Anything left at that address, or sent there later, is exposed once secp256k1 breaks. In P2QOP the wallet has to retire the address at that point. Spending with the hash-based key doesn't reveal the secret, so reuse after that is fine on the secp256k1 side.

-------------------------

conicalflask | 2026-12-19 07:20:24 UTC | #6

I already wrote a fair amount on this, linked below. In short, it **is** desirable to keep your public key a secret, because it offers defense in depth, and recovery options from catastrophic asymmetric cryptography breakage (of the quantum or classical varieties). It's **entirely** possible to keep your public keys secret, including never touching an internet connected computer, for scenarios which don't require collaborative signing with third parties, particularly with p2mr. Bitcoin's usage of asymmetric schemes is not like other usages.

Scenarios which genuinely require long-term exposure of public keys are almost all a tradeoff between cost of transacting, and maximal security. Sig agg offers some potential relief. The real 'problem' area WRT public key exposure is layers, but Lightning is already a significant (and worthwhile) security tradeoff.

As an additional point: xpubs are private information already, despite people treating them as if they aren't, because 1: they leak all forward secrecy and 2: an xpub + a non-hardened descendant priv of that xpub compromises the whole branch (up to the last hardened derivation).

There's actually minimal utility in being able to derive more keys from an xpub; every derivation path standard has everything hardened up to the not-change/change derivation path point, so you have to go back to private key material to derive other accounts, purposes, etc regardless. At the point at which you export your xpub, you could just as easily derive and export a bunch of addresses.

The problem of public key exposure is largely an ecosystem problem. Wallets not protecting/warning users against this, having bad support for JABOA watch-only wallets (even *Electrum* defaults to quietly reusing addresses for change in such a setup, and I'm not aware of a single wallet which allows you to import a list of addresses for receiving, and a list of addresses for change), exchanges actively encouraging address reuse (and engaging in it themselves), and an active push to deny the benefits of keeping public keys private to justify the architecture of TR.

As for signing messages for ownership proof, I could sign a message for any of my addresses, and hand it over to you. If my signing that message offers you material benefit, you might be willing to pay me to do so. For exchanges which use signing as evidence that money isn't being transmitted (Relai and PB at least used to do this), the person I'm transmitting money to can just as easily sign that message as I can. A signed message **does not** prove ownership. A signed *transaction* authorizes transfer. Very different things.

https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/33

https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/51

-------------------------

jonathanbulkeley | 2026-12-19 09:02:23 UTC | #7

[quote="Jordi, post:1, topic:3802"]
First of all, I would like to thank everyone for the effort being put into developing a proposal that achieves the broadest possible consensus. In the spirit of converging on a well-founded and thoroughly assessed proposal, I would like to steer the discussion towards a specific issue that I believe will help us better understand why one solution may be more appropriate than another.

[/quote]

The list of exposure routes is a good map, and I agree the practical question is which of them can be redesigned at a reasonable cost.

Building on Jordi's point that reuse can't be technically enforced, there is a further limit. Nodes can see keys revealed on-chain, but they cannot know if a key was also shared off-chain, for example through an exported xpub, a payment provider or a collaborative protocol. A key shared with a trusted service isn't necessarily compromised, but its confidentiality is no longer something consensus can verify.

For the standalone secp256k1 question, there are two issues to think about. Any on-chain count of exposed coins is a lower bound, and no consensus rule can tell a key that is still confidential from one already shared. The protection a hash commitment gives is real while the public key stays out of an attacker's hands, but only the owner knows whether that still holds. So the question is whether that path gives durable protection, or protection that holds for careful users but that consensus can't verify.

-------------------------

