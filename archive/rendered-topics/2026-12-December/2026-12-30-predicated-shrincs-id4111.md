# Predicated SHRINCS

adam3us | 2026-12-30 21:43:13 UTC | #1

The challenge with integrating SHRINCS in bitcoin is that scripts which always use both EC AND SHRINCS while conservative become impractically large (even with stateful SHRINCS), costing more in fees, and reducing transaction throughput. And so the favored approach for general use has become the merkle leaf mechanism EC leaf-OR SHRINCS and that only works in merkle contexts like P2TR or the new proposed P2MR.  In the case of P2TR because the top level has the default key spend, in the event 256k1 fails, the only way to avoid an attacker racing to spend with Schnorr is to soft-fork disable 256k1 key-spend, and in the case of P2MR to soft-fork disable 256k1 spends in that script context (which is itself opt-in), or tripwire which is basically a soft-fork social indicator.  (bellstone is clever too: have a defined smaller curve like 192k1 as the concrete benchmark that still leaves advanced warning and time before the resources would be available to attack larger).

Next I describe predicated SHRINCS which draws it's name from the predicated CPU instructions available on ARM32.  (Predicated CPU instruction can be skipped (or short-cut) depending on CPU status flags as an alternative to conditional branches and can be faster due to avoiding pipeline flushes from branch-misprediction, especially for short conditional instruction sequences).

So PRED_SHRINCS would be valid via two uses initially: a predicated (short-cut) "signature" of OP_TRUE is a valid way to have PRED_SHRINCS pass, or alternatively a valid SHRINCS signature will also pass.  For testing therefore the user can actually push a full SHRINCS signature, but in day to day use they just use OP_TRUE, which is very compact at 1 byte.

(Or analogous for the compound signatures in WAYSTONE).

If the bellstone is rang, ie if 192k1 NUMS is broken, then at that point a soft-fork can be coordinated and miner activated so that the predicated (short-cut) spend is no longer valid.  This has the effect of converting all 256k1 AND PRED_SHRINCS into 256k1 AND SHRINCS in effect so a valid shrincs signature has to be pushed (and a valid 256k1 signature).

A simple way to think about predicated SHRINCS is it's like being able to migrate from EC OR SHRINCS to EC AND SHRINCS via soft-fork.

Advantages vs tripwire:

* addresses concerns that a precedent is set that 256k1 is deprecated (even if only within an opt-in script context) - with predicated shrincs, 256k1 remains valid, and in fact must be provided to spend.
* it is simpler as most wallets today are not using merkle tree logic, with predicated shrincs that becomes optional. With merkle leaf SHRINCS use, it is necessary to replicate other script logic and keep that consistent between EC and SHRINCS branches, that requirement goes away.
* can work in non merkle contexts like P2WSH if desired
* can work even for a P2TR variant, where the top-level is a bare 256k1 public key, and predicated short-cut version is EC AND PRED_SHRINCS and the expanded version is 256k1 and script-path spend with SHRINCS. same logic: short-cut or long-form, and if the short-cut predicated version is disabled by soft-fork, the long-form still must include the 256k1 key-spend.
* in P2MR context power users may defensively use both leaf a: EC AND PRED_SHRINCS and leaf b: OR SHRINCS spend in addition (to cover the case the soft-fork is slow, if they have not reused addresses, and the public keys were not shared they can then spend).
* always including 256k1 AND SHRINCS after the soft-fork, improves stateful SHRINCS security as even counter-reuse is somewhat hardened by the residual 256k1 security.

the predicated mechanism could be combined with the compound CHECKSIG proposed in WAYSTONE. also the predicated mechanism could apply to other compounds like 256k1 AND predicate-521r1. where normally 521r1 is not used, but when the short-cut 521r1 is soft-fork disabled (after the bellstone rings on 192k1) then this becomes the 256k1 AND 521r1 which some power users may have preference for vs simple 521r1.

-------------------------

moonsettler | 2026-12-30 23:38:10 UTC | #2

If you want to rely primarily on EC, with a tripwired fallback to SHRINCS, then consider [optimizing](https://delvingbitcoin.org/t/hiding-pqc-delegation-in-ec-private-keys/3665) for the smaller sig, instead of mandatory expression of the SHRINCS pub in script!

This would have a couple of advantages especially if extended to CSFS contracts. Would keep things a lot simpler.

My problem is with the Tripwire mechanic itself. That's not a hard security guarantee from the user's pov.

-------------------------

adam3us | 2026-12-31 06:37:11 UTC | #3

tripwire is expected to be activated long in advance of an outright security failure of the curve - hence the discussion of bellstone - the idea that you use a demonstration of breaking a NUMS secp192k1 or (generated for purpose) 163k1 NUMS. so you are not waiting until coins are actually being compromised.

the alternatives have similar or worse problems.

the security of predicated SHRINCS is additive - it's strictly better than the alternative.

-------------------------

moonsettler | 2026-12-31 14:16:24 UTC | #4

[quote="adam3us, post:3, topic:4111"]
the alternatives have similar or worse problems
[/quote]

I disagree here. Hiding the SHRINCS pub in an EC key has several advantages. Fingerprinting resistance for example pre-tripwire. The EC internal key can be bip-32 derived and will naturally mask the reuse of SHRINCS pub which can not be xpub derived similarly until there is a need to actually use it.

It is also additive in security when both keys are used and fairly easy to ensure that the SHRINCS sig can not be omitted by committing to the secret commitment pieces revealed in the extended/hybrid sig in the EC envelope.

-------------------------

