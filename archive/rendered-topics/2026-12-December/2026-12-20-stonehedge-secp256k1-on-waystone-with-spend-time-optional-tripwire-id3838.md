# Stonehedge: secp256k1 on Waystone with spend-time-optional Tripwire

shafemtol | 2026-12-20 23:07:30 UTC | #1

Here is a quick draft of a proposal that I would like to post for comments and discussion.

--- 

The current [Waystone proposal](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) omits a standalone `secp256k1` option, as part of its goal is to migrate away from `secp256k1`.

Some people have expressed a wish to be able to keep using standalone `secp256k1` as long as there is no proof of a practical attack on it, while maintaining the ability to use a more secure alternative such as SHRINCS or P-521 at the time of spending, should `secp256k1` later turn out to be insecure.

Further, while a demonstrated practical attack of `secp256k1` warrants protective measures on exposed keys and an eventual migration away from `secp256k1` altogether, some users may still want the option to use `secp256k1`, e.g. if their coins are of low enough value that a larger signature would be prohibitively expensive and they deem the attack too expensive to steal such small coins.

This proposal adds standalone `secp256k1` as a key type to Waystone, protected by a tripwire mechanism that prevents accidental or malicious use of the old key after triggering, while at the same time maintaining the option to use a hidden `secp256k1` "tripwire override" key to spend the funds even after the tripwire has triggered.

The tripwire mechanism described here is adapted from the current [Tripwire proposal](https://gnusha.org/pi/bitcoindev/6D3D9B68-E125-48E5-8654-ABD6A77E5228@taoeffect.com/T/#m1a489ff0b7aab325968ad0238d17115c1d6b0ffc) as well as ideas discussed in the original [email thread](https://gnusha.org/pi/bitcoindev/yHRpA2LEJ2AugT4W2KiWO3ggSims4GuHBkr6rWtE-e1uVC2wh3ZqD4bUDyxXq1iEuPrezhZZeqDoG7uBLNvjbW0sk_UTorI1Pkz6LcKhXRA=@wuille.net/#t) on the bitcoindev mailing list.

## Specification

A new key type is defined with `secp256k1` public key $K_0$. The signature consists of either:
1. a regular `secp256k1` signature by $K_0$, or
2. an inner tripwire override key $K_1$ revealing the relation $K_0 = K_1 + G \cdot \text{SHA256}(K_1)$, followed by a signature by $K_1$.

Variant 1 is only valid before the associated tripwire has triggered. Variant 2 is always valid by the consensus rules, but nonstandard until _after_ the tripwire has triggered.

The tripwire is triggered by any transaction carrying an `OP_RETURN` with the following data in a particular structure:
- A preimage $P$
- A tweak $t$
- A hashed message $m$
- A `secp256k1` Schnorr signature that signs $m$ with key $K_\text{NUMS} = \texttt{lift\_x}(\text{SHA256}(P)) + G \cdot t$

As in the original Tripwire proposal, the trigger does not affect transactions within the same block, only those in every subsequent block.

## Possible improvements and further ideas

The inner key $K_1$ could itself hide another key and so on, which could be used for multiple tripwire/override levels, for example to differentiate between long-range and short-range attacks.

The outer key $K_0$ could be made implicit in the script, with the signing key always part of the signature itself and the leaf hash implicitly committing to $K_0$. This would save 32 bytes for tripwire-override spends, making them just as small as pre-tripwire spends. An extra byte may be added to indicate which key is being used.

The same idea could be used to provide P-521 keys with a tripwire that can be overridden at spend time.

## Rationale

### Won't this let users keep depending on potentially insecure curve that we should be moving away from?

With the tripwire, it's a strict improvement in security from P2PKH and P2TR outputs. By offering P-521 and SHRINCS as optional additional leaves, it also lets `secp256k1` users incrementally move towards more secure schemes.

### How can we ensure that users will also use a more secure leaf as a fallback?

We can't, but that is not a big issue:
- Those who want P-521 or SHRICS will of course add that in a separate leaf.
- Those who want to move from P2TR to a hash-protected key get that protection and tripwire as a bonus.
- Those who just want a tripwire, or just want a "bc1z" address because they heard that's the more secure option, get what they want and reduce the problem of what we have to do with all the exposed keys on chain.
- Those who don't want P-521, SHRINCS or a tripwire at all will stay on P2PKH/P2TR anyway.

The need for a "mandatory" PQC leaf in the original Waystone proposal was tied to the mandatory tripwire, which is now optional.

### Why one signature variant that's only valid before and one that's only valid after a trigger?

Before a trigger, the post-trigger variant is nonstandard so that a user cannot unwittingly use this and then miss the warning if the tripwire later triggers. It's still valid by the consensus rules, so that e.g. wallet designers can more easily test their scripts.

After a trigger, this protects previously exposed keys from attackers as they would now need the inner key that's protected by a hash. Users also can't unknowingly do an insecure `secp256k1` spend thinking `secp256k1` is still safe, they will be able to make an informed choice about whether to use a more secure leaf or to keep using `secp256k1` for now.

### Why trigger from a separate proof and not automatically from a transaction with an exposed NUMS key? Why the additional tweak value?

This provides for more ways to prove an attack.

For example, Taproot outputs can have their key-path spends disabled by having the internal key derive from a NUMS point. This makes the corresponding private key unknown to anyone who cannot break the security of the curve. The exposed public key is the internal key plus a tweak, so even if the internal key is a known NUMS point, an attacker cannot distinguish it from any other point on the curve. An attacker going after Taproot outputs therefore risks performing a key-path spend on an output with a supposedly unspendable key path. The spend itself cannot automatically trigger the tripwire, as the victim would have to provide the tweak value in order to prove that the public key was actually a NUMS point.

See Anthony Towns' [reply](https://gnusha.org/pi/bitcoindev/aj9SkwXqdRbuVZxH@erisian.com.au/) on the original email thread.

### Why allow any SHA-256 hash as a NUMS? Why not other values that are not SHA-256 hashes?

As noted in the current Tripwire proposal, there are some additional cryptographic assumptions implied when basing the NUMS on an arbitrary hash output. I do not think those assumptions are an issue for the purpose of this tripwire mechanism.

If an entity intends to prove a break without putting P2TR unspendable-key-path coins at risk by attacking a known NUMS, they can use an arbitrary NUMS that they know nobody else has used.

I'm open to suggestions if there are well-known non-SHA-256 NUMS values in use.

### Why put the proof in an `OP_RETURN` and not in e.g. the coinbase transaction?

This makes it easier for any victim to provide their proof to the network.

### There's a chance the tripwire won't trigger before a massive attack has already started!

With enough evidence of an attack, the tripwire could also be manually activated by a soft fork. Such manual activation will be less contentious than if the tripwire meant a mandatory deactivation of standalone `secp256k1` spends. Informed users without exposed keys can protect themselves before the tripwire activation by simply not using a `secp256k1`-only leaf when spending.

### Why the name "Stonehedge"?

The proposal lets users stay on `secp256k1` while giving multiple ways to hedge against a break on the curve, as well as hedging against the tripwire disabling the curve at an inconvenient time. It's also a play on Waystone, of course, and Stonehenge, being an old artifact that still remains, a little like `secp256k1`.

-------------------------

moonsettler | 2026-12-20 03:58:43 UTC | #2

You could even hide a PQ delegation (like a SHRINCS pubkey) in the tweak as well. The problem with it is the reliance on the *tripwire* itself.

To invert this reliance you could do some variant of

```text

                      [root]
                     /      \
[seckp256k1 + hash lock]  [secp256k1 + SHRINCS]
```
where the preimage of the hash lock acts as a "fuse". This could be built into SHRINCS too, or implemented in script or with leaves. Preimage of the hash lock could be held by a hww and be specific to the EC key (hardened parallel derivation).

-------------------------

shafemtol | 2026-12-20 04:09:57 UTC | #3

[quote="moonsettler, post:2, topic:3838"]
You could even hide a PQ delegation (like a SHRINCS pubkey) in the tweak as well.
[/quote]
Yes, although it would require more data in the witness whether you'd want to use the PQ delegation or the override key (since the override key must not be revealed if you want PQ). At that point I think it's cleaner sticking to the already existing P2MR tree for alternative key types.

-------------------------

moonsettler | 2026-12-20 04:22:03 UTC | #4

[quote="shafemtol, post:3, topic:3838"]
At that point I think it’s cleaner sticking to the already existing P2MR tree for alternative key types.
[/quote]

I would argue that if someone can trigger such a tripwire, then you probably don't want to use EC only anyhow (not for significant amounts). But ofc, that should be an individual choice. I'm personally more worried about secp256k1 breaking without the tripwire being triggered.

Also one more thing? In your scenario K<sub>1</sub> would be derived from the xpub and the read-only wallet knows how to open the commitment?

-------------------------

shafemtol | 2026-12-20 04:26:22 UTC | #5

[quote="moonsettler, post:4, topic:3838"]
In your scenario K<sub>1</sub> would be derived from the xpub and the read-only wallet knows how to open the commitment?
[/quote]
Yes, if you were to use the current xpub system to derive addresses. For SHRINCS you would need something different anyway, in that case something similar could be used here that maybe only shows the leaf hash at most.

-------------------------

moonsettler | 2026-12-20 12:18:03 UTC | #6

[quote="shafemtol, post:5, topic:3838"]
For SHRINCS you would need something different anyway
[/quote]

Easiest is to use hybrid/additive SHRINCS as an option and reuse the SHRINCS pub. Keep using EC only, till it becomes uncomfortable, the script hashes would be differentiated by the EC pub derived by a read only wallet.

However, if the security assumption is that the xpub or exact script details do not leak, then the scheme is not secure under today's standards. Trusting a hardware device with address generation is also a huge departure from independently verifiable xpub derivation based address gen.

-------------------------

shafemtol | 2026-12-20 13:51:28 UTC | #7

[quote="moonsettler, post:6, topic:3838"]
However, if the security assumption is that the xpub or exact script details do not leak, then the scheme is not secure under today’s standards.
[/quote]
In a scenario where you need a potential adversary to be able to generate all addresses from some small starting value like an xpub, and you don't trust secp256k1 to hold against them, then do note for one that there exists no secure scheme with a standalone secp256k1 leaf, other than through some kind of tripwire mechanism that disables all secp256k1 keys that the adversary may be aware of.

The current scheme allows for a wallet that forgoes the override key during wallet setup, instead deriving $K_0$ directly from the xpub. Then you would have to rely on a separate P-521 or (static) SHRINCS leaf as a fallback in case the tripwire triggers.

The only alternative way I can see for an override in this scenario is a static override key that the adversary only learns the hash of. Revealing this would enable the override on _all addresses_ in the wallet, meaning it would only be applicable for smaller wallets and you should empty the wallet immediately once revealed. You could do this in the current scheme as well, with a separate leaf with a static override key, that the adversary only learns the leaf hash of.

[quote="moonsettler, post:6, topic:3838"]
Trusting a hardware device with address generation is also a huge departure from independently verifiable xpub derivation based address gen.
[/quote]
There are other ways a hardware device could cheat here, like giving the wrong xpub. A more secure way to verify addresses would be to load the same securely generated seed into two devices from two independent vendors and verify that they give the same set of addresses.

-------------------------

moonsettler | 2026-12-20 14:06:59 UTC | #8

[quote="shafemtol, post:7, topic:3838"]
In a scenario where you need a potential adversary to be able to generate all addresses from some small starting value like an xpub, and you don’t trust secp256k1 to hold against them, then do note for one that there exists no secure scheme with a standalone secp256k1 leaf, other than through some kind of tripwire mechanism that disables all secp256k1 keys that the adversary may be aware of.
[/quote]

I just showed you one off-hand. But yes, it's not just from the xpub. There are other public pieces that need to be exported. Maybe it would help to highlight the difference where an address generated by the wallet may have a defunct "fuse" worst case, instead of public keys not derivable from seed. I keep thinking about independent verification by an other offline device, but hashes are indeed unforgiving.

[quote="shafemtol, post:7, topic:3838"]
There are other ways a hardware device could cheat here, like giving the wrong xpub.
[/quote]

Hence why I said independently verifiable. It would be a foolish way to try to cheat because repeating the same process on an other implementation would catch that immediately.

-------------------------

cryptoquick | 2026-12-21 16:14:09 UTC | #9

Tripwires are inelegant, paternalistic, assume a lot, and don't make any sense from a game theoretic or economic incentive standpoint.

Additionally, with so few curve options, they run a real risk of blocking all network spends, even hybrid commitments that would otherwise be perfectly safe, because that's part of the point of hybrid constructions; even if one cryptosystem is broken, not all are, so it's not unsafe. You can still use broken cryptography in the sense that cryptographers use if you take reasonable precautions. So, a tripwire is unnecessarily prescriptive and coercive.

Also, the other part of the point of hybrid constructions is that you don't have a reduction in security assumptions. So, secp256k1 must be used even after ECDLP concerns are proven, out of an abundance of caution, and fortunately it's also not that expensive to keep that in your P2MR wallet descriptor, comparatively.

Wallets should commit to every variety or hybrid construction, but it should ultimately be left to the users and things like BIP 362 to thoughtfully inform users as they use Bitcoin for its intended purpose, as a permissionless and trustless monetary network.

Devs should do better to understand their stewardship role and giving actual users options, not making arbitrary protocol decisions that don't make any sense and then shoving them down their throats.

Hashstone is elegant because it preserves all existing use cases that are still safe against long exposure, resolves long exposure vulnerabilities that are present in P2TR, provides the efficient MAST construction absent in P2WSH, doesn't overcomplicate things with novel tripwires, and includes a larger curve in case people want it (a clever compromise over their earlier Hashcover proposal).

-------------------------

moonsettler | 2026-12-21 16:16:13 UTC | #10

[quote="cryptoquick, post:9, topic:3838"]
Tripwires are inelegant, paternalistic, assume a lot, and don’t make any sense from a game theoretic or economic incentive standpoint.
[/quote]

Yes, but worst of all, unreliable in the end. If you want to make sure of your personal security, you have to assume they will fail.

-------------------------

cryptoquick | 2026-12-21 16:22:32 UTC | #11

All cryptography has a half life. That's why the algorithmic agility afforded by P2MR is so critical in this moment.

-------------------------

cryptoquick | 2026-12-21 16:27:22 UTC | #12

Also, if people really want to FAFO with tripwire commitments in their wallets, I'm actually fine with that, so long as it's voluntary and ideally done as a completely separate SegWit version, not done with SegWit v2 as done in P2MR, so that it is abundantly obvious that bc1z addresses run very little risk of disabling cryptosystems they're currently using even in hybrid commitments.

It all seems like a very blunt instrument but I would prefer to see actual BIPs for these things because the devil's always in the details and there are far too many things that remain unclear, unspecified, and easily objectionable.

-------------------------

shafemtol | 2026-12-21 16:32:39 UTC | #13

[quote="cryptoquick, post:9, topic:3838"]
they run a real risk of blocking all network spends
[/quote]
I'm not sure what you are replying to here. With the **spend-time override** ability described here, there is no risk of the tripwire blocking a spend.

-------------------------

cryptoquick | 2026-12-21 16:37:49 UTC | #14

Then what is the point of a tripwire that can be overridden?

Outer keys aren't exposed under P2MR, so that's nonsense.

And there's little practical difference between a tripwire as you explain it and BIP 362, which also warns users about exposed public keys, except yours has more cryptographic handwaving.

We shouldn't be putting into consensus that which belongs in the application layer.

-------------------------

shafemtol | 2026-12-21 22:23:09 UTC | #15

[quote="cryptoquick, post:14, topic:3838"]
Outer keys aren’t exposed under P2MR, so that’s nonsense.
[/quote]
Sure, until the first time a spending transaction for the given address is broadcast. Do you expect address reuse to somehow disappear under P2MR? And what about short-range attacks? Do users deserve to have their coins taken away from them if they reuse addresses or don't follow the latest developments about attacks on secp256k1 before spending?

-------------------------

cryptoquick | 2026-12-22 01:01:56 UTC | #16

> Sure, until the first time a spending transaction for the given address is broadcast.

Assumption 1: That people will always want to broadcast their transactions to public mempools.

> Do you expect address reuse to somehow disappear under P2MR?

Assumption 2: BIP 362 is never implemented in wallets

> And what about short-range attacks?

Assumption 3: That people won't use hybrid constructions (the term used in BIP 360 is short exposure attack, to be precise)

> Do users deserve to have their coins taken away from them if they reuse addresses or don’t follow the latest developments about attacks on secp256k1 before spending?

Assumption 4: Users need protocol decisions made for them instead of doing the work to give them the tools to understand what works and what doesn't

We are proving those assumptions in real time.

You have not disproven or addressed fully really any of my concerns, but if you want to play with fancy cryptographic schemes, I would recommend you redo this as an application layer BIP that augments and extends BIP 362.

There is no legitimate reason to include this or any tripwire in consensus. It is wisest to put similar functionality in wallets and layers and build better software that way.

-------------------------

