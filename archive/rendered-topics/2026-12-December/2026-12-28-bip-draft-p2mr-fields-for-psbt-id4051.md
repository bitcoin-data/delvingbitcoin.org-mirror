# [BIP Draft] P2MR fields for PSBT

jeanpablojp | 2026-12-31 19:04:08 UTC | #1

BIP 360 doesn't say how a PSBT carries a P2MR input or output, so I started a draft BIP for that: [bip-p2mr-psbt.mediawiki](https://github.com/jeanpablojp/bips/blob/00c46952accbf8228766054ecb7c7bf4f3bf8a46/bip-p2mr-psbt.mediawiki)  (**my latest reply has the current version**). It only has the fields and the rationale so far.

It adds two input fields, `PSBT_IN_P2MR_LEAF_SCRIPT` and `PSBT_IN_P2MR_SCRIPT_SIG`, and reuses BIP 371 for the derivations of X-only keys and for the output tree.

The leaf gets its own field because deployed parsers check the key of `PSBT_IN_TAP_LEAF_SCRIPT` as a BIP 341 control block. That's where the open PR [bitcoinjs-lib#2312](https://github.com/bitcoinjs/bitcoinjs-lib/pull/2312) puts the P2MR one. I built PSBTs from [BIP 360's spend vectors](https://github.com/bitcoin/bips/blob/79c931ea252c154f3afee2e2ca2c174f329e97cc/bip-0360/ref-impl/common/tests/data/p2mr_spending.json) and decoded them. The first three rows have the leaf in `PSBT_IN_TAP_LEAF_SCRIPT`:

| PSBT | Bitcoin Core | HWI | btcd | rust-bitcoin | libwally | bitcoinjs-lib |
|---|---|---|---|---|---|---|
| Six inputs, one at depth zero | refused | refused | refused | refused | refused | accepted |
| Five inputs at depths 1 and 2 | accepted | accepted | refused | refused | refused | accepted |
| One input at depth 1 | accepted | accepted | accepted | accepted | accepted | accepted |
| The same three, leaf in an unknown field type | accepted | accepted | accepted | accepted | accepted | accepted |

Bitcoin Core and HWI refuse only the depth-zero input, where the tree is a single leaf and the control block is one byte. btcd, rust-bitcoin and libwally also read the first hash of the Merkle path as a Taproot internal key, and only about half of all hashes are valid X coordinates.

The signature gets its own field because of a check in Bitcoin Core. It expects `SIGHASH_ALL` by default unless the output is Taproot, so with a 64-byte P2MR signature in `PSBT_IN_TAP_SCRIPT_SIG`, `walletprocesspsbt` returns a sighash mismatch and the wallet doesn't sign its own inputs. The PSBTs and the script that builds them are in the [draft's folder](https://github.com/jeanpablojp/bips/tree/p2mr-psbt/bip-p2mr-psbt).

I found no problem with the derivation and tree fields, in the parsers or in the wallet. Should P2MR keep reusing them, or have a set of its own and leave the BIP 371 fields to Taproot?

The draft only covers 32-byte X-only keys. I'm leaving out the longer keys of [Waystone](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) and [Hashstone](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835) until those proposals or another one settles.

Feedback welcome.

-------------------------

AntPower | 2026-12-30 14:34:05 UTC | #2

Thanks for running that six-parser matrix. Seeing `btcd`, `rust-bitcoin`, and `libwally` try to parse the first Merkle sibling hash as a Taproot internal X-only key makes the case for separate `PSBT_IN_P2MR_LEAF_SCRIPT` and `PSBT_IN_P2MR_SCRIPT_SIG` fields pretty clear. From the BIP-174 v0 codec side, keeping them in dedicated new key types also lets existing strict parsers pass them through as unknown fields without colliding with BIP 341 control-block or Taproot sighash checks.

On your open question about reusing BIP 371's tree and derivation fields versus giving P2MR its own:

1. **`PSBT_OUT_TAP_TREE` on SegWit v2 outputs (verification behavior, not just parsing):**
   Even though `PSBT_OUT_TAP_TREE` carries no internal key on the wire (`depth || leaf_version || compact_size || script`), output-verification and change-detection code in wallets and hardware signers often couples `PSBT_OUT_TAP_TREE` with `PSBT_OUT_TAP_INTERNAL_KEY` to recompute the tweaked Taproot output key. For `OP_2 <32B>` P2MR outputs there is no internal key and no tweak; the witness program is the raw Merkle root. It may be worth checking whether HWI / `walletprocesspsbt` / hardware signer change checks accept an `OP_2 <32B>` output carrying `PSBT_OUT_TAP_TREE` without `PSBT_OUT_TAP_INTERNAL_KEY`. If any of them reject or misclassify that combination, a dedicated `PSBT_OUT_P2MR_TREE` keeps the two verification state machines cleanly separated by key type.

2. **`PSBT_IN_TAP_BIP32_DERIVATION` / `PSBT_OUT_TAP_BIP32_DERIVATION`:**
   Reusing BIP 371 here looks fine for today's 32-byte X-only Tapscript keys and avoids duplicating fields prematurely, as long as the draft explicitly scopes that reuse to 32-byte X-only keys (so implementers do not assume BIP 371 derivation fields will stretch to longer or flag-prefixed keys once Waystone, Hashstone, or another PQ signature proposal settles).

Overall, keeping the draft focused on BIP 360 as specified today and leaving longer PQ key encodings for a follow-up makes sense.

-------------------------

jeanpablojp | 2026-12-31 18:58:00 UTC | #3

I've updated the draft: [bip-p2mr-psbt.mediawiki](https://github.com/jeanpablojp/bips/blob/890fc5e0d56cad3b6e07f474624387738a92e2ea/bip-p2mr-psbt.mediawiki).

It now has five fields of its own, with proposed type numbers, and reuses none from BIP 371. I think that's a better design than my first version, because software that doesn't know P2MR can act on the BIP 371 fields, while it ignores the new ones. BIP 376 also chose new fields over existing ones for silent payments, derivation path included.

Before signing, the Signer must now check that the leaf belongs to the output, as BIP 174 asks for a witnessScript. The draft also covers the MuSig2 fields of BIP 373 and the sighash types. Test vectors and a reference implementation come in the next version.

I haven't added fields for SHRINCS or other new schemes. No merged BIP specifies them for leaf scripts yet, and I don't want to make up values. When one of them settles, I'll add its fields. The leaf and tree fields already work with any P2MR leaf, so only the key and signature fields would be new.

AntPower, thanks for the review. On the tree, `walletprocesspsbt` accepts a P2MR output with `PSBT_OUT_TAP_TREE` and no internal key. I also read how eight hardware signers handle outputs, and none of them rebuilds one from the tree. I still gave it its own field, because a P2MR tree is checked against the output without an internal key, as you said.

The derivation paths do cause a problem when the signer owns the key in the P2MR leaf, which my first post didn't cover. With the path in `PSBT_IN_TAP_BIP32_DERIVATION`, embit writes an ECDSA signature on the P2MR input and libwally returns an error. Both leave the input alone when the path is in a field type they don't know.

-------------------------

AntPower | 2027-01-01 06:46:48 UTC | #4

That `embit` finding is a nasty catch. Silently writing an ECDSA signature onto a P2MR input is much worse than an error, and it pretty much settles the case for five clean P2MR-only fields with no BIP 371 reuse.

Requiring the Signer to check leaf membership against the output script before signing makes sense too, matching the witnessScript rule in BIP 174. Once you post the test vectors in the next revision, I can run them through our Rust BIP 174 v0 codec and report back if anything trips up.

-------------------------

duncan0k | 2027-01-01 14:52:02 UTC | #5

I recomputed the test vectors in your `mr()` draft from the spec. All 23 scripts match, and the 11 invalid descriptors are rejected.

While doing that I read both of your drafts next to the [Waystone draft](https://github.com/BitcoinWaystone/bips/pull/2). It uses the same witness version and address format, so the same tree gives the same address. But there the whole first byte of the control block is the leaf version, and only 0xc2 is defined.

That matters for `mr(pk(KEY))`, because its leaf is 0xc0. Under BIP 360 a spend needs KEY's signature. Under Waystone that leaf has no rules, so anyone who knows KEY can spend it without one.

As you wrote, the leaf and tree fields already work with any P2MR leaf, as far as their layout goes. What changes is the first byte of the control block: for a 0xc2 leaf, "as specified in BIP 360" gives `c3...`, and a Waystone node rejects that. It needs `c2...`.

I don't think there's any need to choose between the two. Both drafts already say they follow BIP 360, so a short note that the same output has other leaf rules under Waystone should be enough to avoid confusion.

The bytes for these four spends and a few `rawleaf(HEX,VER)` descriptors are [here](https://github.com/duncan0k/p2mr-wallet-checks/tree/main/mr-rawleaf). I tried the spends in regtest blocks on two nodes, one for each set of rules, and the results match the above. Feel free to use any of it for your test vectors.

-------------------------

