# [BIP Draft] PSBT: sign all methods or none

oren-z0 | 2026-12-20 21:51:17 UTC | #1

I drafted a short BIP for PSBT signing when one device is asked for more than one signature method:

https://github.com/oren-z0/bips/blob/0e7904fb8382c62de29510e1b01f22b1fe926462/bip-psbt-sign-all-methods-or-none.mediawiki

The motivation is the user who signs with a single device.

Today, a P2WPKH spend asks that device for one secp256k1 signature. The user confirms, and signing either succeeds or fails. BIP 174 also allows a signer to skip inputs it cannot sign, which is reasonable for multisig and for devices that only support some script types.

Waystone, Hashcover, and Hashstone change that picture. A spend can ask the same device for several signatures under the hood: secp256k1, secp521r1 (a.k.a P-521), SHRINCS, or a hybrid of those. The user still sees one confirmation on one device. They will not, and should not need to, inspect which of those signatures came back.

If the device returns only some of the requested signatures, the wallet might treat that as a completed signing step. The user then has a confusing result: they approved the spend, the device appeared to sign, and the transaction is still incomplete. For a single-device wallet, that is the wrong default. Signing should succeed or fail as a whole, the same way it does for classical singlesig.

The draft adds `PSBT_GLOBAL_SIGN_ALL_METHODS_OR_NONE`. The wallet lists the fingerprint of a device that must sign this way. That signer then adds every signature requested from its fingerprint, or adds none and fails. Signatures for other fingerprints can still be left unsigned. After the device returns, the wallet app rejects a PSBT that contains only some of the signatures it asked that device for (i.e. if the device ignored the new standard).

The field is opt-in, so ordinary single-method PSBTs keep current BIP 174 behavior. Wallets that request multiple methods from one device can set it when they want that all-or-none rule.

Comments on the field, the fingerprint encoding, and the wallet-side check are welcome.

-------------------------

AntPower | 2027-01-01 06:50:37 UTC | #2

This is a real footgun for single-device setups once a spend needs more than one signature method. A few small things after reading the draft:

On fingerprint scope: BIP 32 origin fields assume one 4-byte master fingerprint from the secp256k1 root. If a device derives P-521 or SHRINCS keys from a separate root, they will not share the same 4-byte fingerprint, so listing one fingerprint will not tie those methods together. Worth clarifying whether the rule only binds methods under the same fingerprint, or how a coordinator should handle a device that exposes more than one.

For the value encoding, if multiple 4-byte fingerprints are concatenated (`4 * k` bytes), rejecting empty values and duplicates (and maybe specifying a canonical order) would save Combiners from pointless mismatches.

The wallet-side check is clearly the load-bearing part since older firmware will just ignore a new global key and return partial sigs. One small edge case there: if a multi-input PSBT already has some signatures from that fingerprint from an earlier pass, the wallet should check completeness against the full set of expected signatures on the returned PSBT, not just what was added in the last round-trip.

-------------------------

