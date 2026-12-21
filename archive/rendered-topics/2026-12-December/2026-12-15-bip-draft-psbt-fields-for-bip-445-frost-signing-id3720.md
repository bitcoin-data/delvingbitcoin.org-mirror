# [BIP Draft] PSBT fields for BIP 445 FROST signing

jeanpablojp | 2026-12-15 19:18:27 UTC | #1

BIP 445 (FROST signing) has nothing on PSBTs, so I wrote a draft BIP with the fields for it: [bip-frost-psbt.mediawiki](https://github.com/jeanpablojp/bips/blob/11a3e024a56ee2caa7b8e903c3a77a3e78dbbe46/bip-frost-psbt.mediawiki). It's also on the [mailing list](https://groups.google.com/g/bitcoindev/c/oNNtHhP3X58).

It adds a field for the signers the updater selects, and follows BIP 373 for the public nonce and the partial signature. Those two are keyed by the key after the tweaks, as [Bitcoin Core](https://github.com/bitcoin/bitcoin/blob/65800c81b1aa85d1e5f4b0a9d515891d38cc1d15/src/script/sign.cpp#L357), [Ledger](https://github.com/LedgerHQ/app-bitcoin-new/blob/4a81b95bf4b21294173283eef705487824e5821d/doc/musig.md) and [Coldcard](https://github.com/Coldcard/firmware/blob/825ab7d7837f6466012b37155d99b0009a9d9033/shared/psbt.py#L2776-L2783) key the MuSig2 ones. A regtest Bitcoin Core node accepts the transactions the reference implementation signs.

@jarolrod, would these fields work for RoundTable's FROST sessions? I saw standard PSBT fields among its [open questions](https://delvingbitcoin.org/t/roundtable-a-protocol-for-multisig-coordination-over-public-nostr-relays/3451).

@salvatoshi @LLFourn, would the signer's rules fit a hardware signer like yours?

Feedback welcome.

-------------------------

bruce-104 | 2026-12-18 17:45:14 UTC | #2

I’d add one PSBTv2 handoff vector based on Session 10. The ordinary Taproot input in the existing fixture is already signed, so I made a before-and-after pair where that signature is added while FROST signing is still in progress. The FROST input map stayed byte-for-byte identical, and the transaction-modifiable field stayed absent.

Happy to share the vector and code if useful.

Thanks,

Bruce

-------------------------

bruce-104 | 2026-12-19 18:07:15 UTC | #3

Quick follow-up, Jean. I tried the same Session 10 handoff with libwally 1.6.1. Both combine orders preserved the pending FROST input byte-for-byte, and the only addition was the existing Taproot signature on the other input.

One detail worth making explicit in the vector: `TX_MODIFIABLE` stayed absent in the native PSBTv2 handoff, but libwally added `03` when converting from v0 to v2. I’d keep conversion out of the handoff test so it checks one thing at a time.

Happy to share the replay and code if useful.

Thanks,
Bruce

-------------------------

jeanpablojp | 2026-12-20 20:02:19 UTC | #4

Hi Bruce,

Your suggestion showed me that no PSBTv2 vector had a second input, so I made session 10 PSBTv2, built as v2 with no conversion and no `PSBT_GLOBAL_TX_MODIFIABLE`:

https://github.com/jeanpablojp/bips/commit/64f1c1db984ca338771e97c509101a7adb64c724

I left the handoff out. Wherever the other wallet's signature lands in the session, in v0 or v2, the FROST roles produce the same bytes, as you saw with libwally, so a vector for it wouldn't test anything this draft specifies.

Thanks for the review.

-------------------------

