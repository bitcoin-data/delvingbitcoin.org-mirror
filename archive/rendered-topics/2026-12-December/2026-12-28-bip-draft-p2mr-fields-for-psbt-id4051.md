# [BIP Draft] P2MR fields for PSBT

jeanpablojp | 2026-12-28 00:17:08 UTC | #1

BIP 360 doesn't say how a PSBT carries a P2MR input or output, so I started a draft BIP for that: [bip-p2mr-psbt.mediawiki](https://github.com/jeanpablojp/bips/blob/00c46952accbf8228766054ecb7c7bf4f3bf8a46/bip-p2mr-psbt.mediawiki). It only has the fields and the rationale so far.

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

