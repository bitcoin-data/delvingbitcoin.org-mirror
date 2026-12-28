# Case for VAULT in the Post-Quantum migration era

moonsettler | 2026-12-27 20:14:40 UTC | #1

Some of the contention against [BIP-345](https://github.com/bitcoin/bips/blob/79c931ea252c154f3afee2e2ca2c174f329e97cc/bip-0345.mediawiki) was along the line "Okay, you recovered your funds into an other wallet, but your security hinges on keeping the keys for that a secret, just like the first one!"

In light of recent developments, I would like people to reconsider that! We have Elliptic Curve Cryptography that is fairly economic with block space and very user friendly. Then we have huge hash based signatures like SHRINCS, that are assumed to be quantum hard, and definitely hold up post ECC, but have very nasty UX tradeoffs overall.

One trivial way to stretch the useful life of ECC beyond what the most paranoid would consider is the "Targeted Unvault Flow". This means, that while in case the elliptic keys are compromised, the attacker has to commit on-chain to his attack, and a covenant locks the coins for a certain period of time, allowing for recovery to per-determined and immutable fixed path or paths.

Vault <sup>1</sup> would commit to a time-locked final CTV (hash locked) distribution, if that is unrecognized by the user (or his wallet) then the recovery path can be instantly executed. After the first transaction confirms, the final destination can not be altered. This is good, because users usually watch their transactions confirm a few times, and any short range attack would set off the "alarms" immediately.

The Vault <sup>1</sup> construct offers utility and increased security even in a world where ECC is standing strong and secure, but it also allows for individual "Quantum Recovery" (presupposing the existence of a PQ output type).

Given the uncertainty around the timeline and even if secp256k1 will ever break, the enormous difference in signature sizes and associated total blockchain bandwidth, the uncertainty around what will be the economically attackable UTXO size and how that changes over time, or that any "Tripwire" functionality can truly be relied upon for planning a robust security, I would like people to reconsider adding a covenant like OP_VAULT <sup>1</sup> alongside the new PQ signature scheme!

In my personal assessment this is magnitudes more useful than "Tripwire" schemes aimed at disabling signature types.

Special thanks to: @jamesob and @JeremyRubin, who's previous and largely unappreciated work this idea rests on!

<sup>1</sup> Assumption here is that OP_VAULT is adopted to P2MR instead of taproot.

-------------------------

reardencode | 2026-12-26 22:58:05 UTC | #2

BIP448+443. the time has come to actually resume solving real problems in consensus so that people can protect themselves in a variety of possible futures.

-------------------------

moonsettler | 2026-12-26 23:03:08 UTC | #3

Trying to sell a concept here, not a specific BIP. The whole "Tripwire" saga is nothing but exhausting. But we obviously want to keep using secp256k1 until it's very obvious we can no longer use it.

The notions about keeping public keys secret are also tiresome. You can try, but failure can have catastrophic consequences with no recourse available to you. Not so with reactive security! We could completely change this game to "Yeah you can try to steal but it's unlikely that you gonna succeed (and you need confidential information to even begin!)".

-------------------------

reardencode | 2026-12-27 00:15:19 UTC | #4

Agreed. 

This whole question of Tripwire or disabling 256k1 wouldn't exist if we had reactive security vaults already deployed. Then it's just a matter of adding the primitives and letting people truly protect themselves.

-------------------------

josh | 2026-12-27 17:22:17 UTC | #5

While better than a naked ECC leaf, I worry that reactive security could still result in a substantial loss of funds (unless the delay is quite conservative).

If there is a sudden ECC break, on-chain activity will spike, and a fee war could push the cost to "sweep" to ruinous levels, as users race to save their funds. Users with a small stack and a short delay might have no material protection at all.

Reactive security probably offers the most protection in the event of an ECC break where wallet descriptors and public keys aren't immediately known. Without on-chain congestion, users can reliably recover their funds if an unauthorized party tries to spend them.

Where I find reactive security perhaps most useful perhaps is in stateful SHRINCS spends. If one leaf offers a stateless spending path and another offers a stateful path protected by reactive security, users might have more confidence using stateful hash-based cryptography. This could provide a short-term solution until strongly vetted HSMs are ready.

-------------------------

moonsettler | 2026-12-27 17:42:44 UTC | #6

[quote="josh, post:5, topic:4041"]
a fee war could push the cost to “sweep” to ruinous levels
[/quote]

Worth noting that sweep to strong PQ wallet could be the cheapest spend out there due to being binding via hashes and can be gated with a hash lock instead of a signature.

This would also mean no bidding war with the attacker basically, the bidding would be on the start of the Targeted Unvault Flow. which is irrelevant to the recovery.

Edit: An attacker would not be incentivized normally to bid on your recovery sweep initiation, but maybe some form of mempool pinnig attack could actually be a concern. Which means maybe hash-lock gating is not going to be the best idea.

-------------------------

gmaxwell | 2026-12-28 06:17:38 UTC | #7

Does the two phase structure wipe out the weight savings of just using the alternative more secure crypto all the time?  I suspect it does unless your alternative is stateless shrincs.  If its stateful shrincs, or any combination of 521r1, stateful, and/or k1, then two txn washes it out.

(to be clear I'm not saying that people shouldn't be able to do it even if its arguably not very useful,  but this new argument for it might not be so strong as it seems at first glance.)

If not, a strawman cost accounting might clarify the gain!

-------------------------

