# Cryptographic review request: ark0-rescue, VOLE-in-the-head seed-preimage proofs on the Ark-0 signet

duncan0k | 2026-12-17 11:16:46 UTC | #1

I'd like cryptographic review of [ark0-rescue](https://github.com/duncan0k/ark0-rescue), a VOLE-in-the-head proof of seed knowledge. Ark-0, an experimental signet that may be reset at any time, accepts it in place of an elliptic curve signature in executed `0xe0` P2MR leaves. This [rescue lane](https://github.com/duncan0k/bitcoin-p2mr-patches/blob/d01cc79128c8a3ce350dc129993bef9dc7b9814b/ark0/NETWORK.md#rule-change-at-height-51000-m4-r) is not a proposal for Bitcoin.

Statement `0x01` proves knowledge of a 32-byte seed `x` with `HMAC-SHA256(K, x || suffix) = y` for public `K`, `suffix` and `y`, as a zero-knowledge signature of knowledge on a message. It is FAEST v1.1's VOLE-in-the-head skeleton with v3.0's AES-independent hardening, generic degree-2 Boolean constraints (QuickSilver) instead of the AES relation, and SHAKE256 for the protocol's hashing and PRG. With λ = 128 and 24 GGM trees (8 of depth 6, 16 of depth 5), a proof is 130,218 bytes. The code is MIT-licensed.

Python (reference prover and verifier), Rust (verifier, a prover written to be constant time, C interface) and Go (a verifier from the [spec](https://github.com/duncan0k/ark0-rescue/blob/0f31fa9e690fa7562d1cbe8c175874cf1c60641d/SPEC.md) and vectors alone, standard library only) implement it, and the three verifiers agree on all 800 [cross-check](https://github.com/duncan0k/ark0-rescue/blob/0f31fa9e690fa7562d1cbe8c175874cf1c60641d/crosscheck/REPORT.md) cases, 100 valid and 700 altered. That shows they match each other and the spec on these tests, not that proofs can't be forged.

On Ark-0, a tripwire disabled EC signatures in `0xe0` leaves before the lane opened. From height 51000, `OP_CHECKSIG`, `OP_CHECKSIGVERIFY` or `OP_CHECKSIGADD` on a 32-byte key with a rescue token as its signature, in an executed `0xe0` leaf at depth one or more, is a rescue check (at most one per input): the token's `y` must be the checked key's secret key, and the proof in the input's annex must verify. The node itself checks `0 < y < n` and that `y·G` has the checked key's x coordinate; `verify` doesn't. Each proof binds three 32-byte fields: the rescue sighash (SIGHASH_ALL-type only, covering what BIP 341 SIGHASH_ALL does without the annex), a network id and a public key commitment.

Even a well-formed invalid proof needs a full verification, so each rescue check is charged 130,000 validation weight beyond the usual 50. Speed is why there are 24 trees: single-threaded on the one Zen 2 VM measured, the Rust verifier's median is 33 to 38 ms and the proof covered its weight in every run; with v0.1's 16 trees (about 113 ms) it didn't.

An [on-chain drill](https://github.com/duncan0k/bitcoin-p2mr-patches/blob/d01cc79128c8a3ce350dc129993bef9dc7b9814b/ark0/rescue-drill/README.md) spent two outputs at a purpose-built address outside the web wallet templates in one mined transaction, with a proof in each input's annex; its record says it shows nothing about the proof system's soundness. The lane is not a general way to recover frozen coins. Every address template in the Ark-0 web wallet docs has a spend path that needs no rescue, given the keys.

`0x01` is the one statement defined so far. It covers some 32-byte seed satisfying the relation and doesn't verify a BIP 39 mnemonic or a BIP 32 derivation, or show it is the wallet's original seed.

Publishing a rescue spend reveals the Schnorr secret key `d` (it is `y`), burning it: anyone who sees it can then use it wherever EC checks still work. Consensus doesn't require the freeze to be in force: mempool policy checks it, as must a producer bypassing the mempool, and a reorg undoing the freeze turns EC checks back on for the published key. Wallets must first move the key's other spendable outputs, rescue all its frozen ones in one transaction, and never reuse the key, none of which nodes can check. No wallet I know of makes rescue spends, the node's own included; proofs are made off the node with the ark0-rescue prover.

Nobody outside has reviewed the cryptography. Security rests on a classical ROM argument for a 128-bit target without formal proof, QROM security is conjectured, and the Rust prover's constant-time and zeroization claims haven't had external review. Internal review findings and dispositions are in NOTES.md. A published proof caps `x` and its derived keys at NIST category 1 against quantum attackers (about 2^64 Grover iterations find a hidden leaf seed, then `x`), so post-quantum keys need an independent seed. With under 128 bits of min-entropy in the seed, the lane is weaker than the proof system.

Oleksandr Kurbatov's voleith-minikey ([bitcoindev](https://groups.google.com/d/msgid/bitcoindev/a81ba9e6-9000-438b-9e85-9cffbc850ed4n%40googlegroups.com)) takes the same approach for Casascius minikeys. It publishes `sk`, so the plain ECDSA path for those outputs must already be off, and proves knowledge of its preimage `sk = SHA256(minikey)` with the transaction digest in the Fiat-Shamir transcript. He reports 0.11 s proving, 87 ms verifying and 6.7 KiB proofs in optimal mode on an Apple M4 Pro. My proof is about 19 times as large, and I haven't attributed the gap item by item or studied how he gets to 6.7 KiB. Here the circuit has two SHA-256 compressions to his one and 42,071 witness bits at 3 bytes each, the 23 correction vectors being 94% of the proof; going from v0.1's 16 trees to 24 grew it from 87,506 to 130,218 bytes; and I skip BAVC, `T_open` and grinding, which the spec says would save a few hundred bytes.

The [notes](https://github.com/duncan0k/ark0-rescue/blob/0f31fa9e690fa7562d1cbe8c175874cf1c60641d/NOTES.md#2026-11-05-review) point to three places in the spec where I'd most like eyes:

1. §5.4 with §13.2: the replacement VOLEHash, sub-cube lemma and straight-line extraction. "A mistake here would cost soundness, down to about `2^−5` per tree."
2. §13.4 and §8 with the rescue message: do strong unforgeability and simulation extractability cover how consensus binds a proof, given that the sighash skips the annex, the owner of `x` can change the wtxid and the spender picks `(K, suffix)`?
3. §13.1, §13.5, §13.6: are category 1, conjectured QROM security and the seed-entropy precondition acceptable and fully recorded for this signet?

More [open questions](https://github.com/duncan0k/ark0-rescue/blob/0f31fa9e690fa7562d1cbe8c175874cf1c60641d/NOTES.md#open-questions-for-reviewers) are in the notes. Even a look at item 1 alone would help.

-------------------------

