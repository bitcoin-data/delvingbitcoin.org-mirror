# Case for VAULT in the Post-Quantum migration era

moonsettler | 2026-12-26 23:01:35 UTC | #1

Some of the contention against [BIP-345](https://github.com/bitcoin/bips/blob/79c931ea252c154f3afee2e2ca2c174f329e97cc/bip-0345.mediawiki) was along the line "Okay, you recovered your funds into an other wallet, but your security hinges on keeping the keys for that a secret, just like the first one!"

In light of recent developments, I would like people to reconsider that! We have Elliptic Curve Cryptography that is fairly economic with block space and very user friendly. Then we have huge hash based signatures like SHRINCS, that are assumed to be quantum hard, and definitely hold up post ECC, but have very nasty UX tradeoffs overall.

One trivial way to stretch the useful life of ECC beyond what the most paranoid would consider is the "Targeted Unvault Flow". This means, that while in case the elliptic keys are compromised, the attacker has to commit on-chain to his attack, and a covenant locks the coins for a certain period of time, allowing for recovery to per-determined and immutable fixed path or paths.

Vault would commit to a time-locked final CTV (hash locked) distribution, if that is unrecognized by the user (or his wallet) then the recovery path can be instantly executed. After the first transaction confirms, the final destination can not be altered. This is good, because users usually watch their transactions confirm a few times, and any short range attack would set off the "alarms" immediately.

The Vault construct offers utility and increased security even in a world where ECC is standing strong and secure, but it also allows for individual "Quantum Recovery" (presupposing the existence of a PQ output type).

Given the uncertainty around the timeline and even if secp256k1 will ever break, the enormous difference in signature sizes and associated total blockchain bandwidth, the uncertainty around what will be the economically attackable UTXO size and how that changes over time, or that any "Tripwire" functionality can truly be relied upon for planning a robust security, I would like people to reconsider adding a covenant like OP_VAULT alongside the new PQ signature scheme!

In my personal assessment this is magnitudes more useful than "Tripwire" schemes aimed at disabling signature types.

Special thanks to: @jamesob and @JeremyRubin, who's previous and largely unappreciated work this idea rests on!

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

