# A small SHRINCS signature verification lab with fixed test vectors (regtest, offline)

btcguardianshq | 2026-12-18 10:55:41 UTC | #1

*Draft for discussion. Experimental and unaudited. Test data and fake keys only.*

Hi all,

I build BTCGuardiansHQ ([GitHub](https://github.com/Ashworth78/btcguardianshq)), an unaudited open-source inheritance prototype. It is regtest/Signet only, with mainnet locked. **It adds no post-quantum signatures and makes no post-quantum claims.** Separately, I set up a small offline lab to check SHRINCS signature verification.

It uses an unmodified copy of the Python reference in the SHRINCS draft BIP ([SHRINCS/shrincs-bip](https://github.com/SHRINCS/shrincs-bip) @ `e53fecc`).

### Off-chain: fixed test vectors

The vectors come from a public, fake 48-byte seed with `sf_structure` = `0003`. They hold two stateful signatures (548 and 564 bytes) and one stateless signature (5,777 bytes).

Each good signature must verify, then fail against a changed message, a wrong context, three single-bit flips, truncation and a flipped public key bit, plus one swapped-message check.

**Result: 25 passed, 0 failed.**

The lab also runs on Tails, offline (25/25 pass).

### On-chain: local regtest

On local regtest, I ran the public SHRINCSnet branch `shrincsnet/bitcoin-dev` @ `52785a9`, built on Bitcoin Core. Its `feature_p2mr`, `feature_hashcover` and `feature_hashcover_p2mr` tests passed.

My added test spends a P2MR output whose leaf is `<48-byte SHRINCS key> OP_CHECKSHRINCS`, using the same fake key:

- Good stateful and good stateless spends: accepted and mined.
- Three tampered or wrong-message spends: rejected with `Invalid SHRINCS signature`.

The lab's verifier agreed with the node on all five on-chain signatures. This reproduces published code paths, not a review of them.

### Relation to BIP39 derivation

[21Fruits' topic on deriving SHRINCS keys from a BIP39 seed phrase](https://delvingbitcoin.org/t/deriving-shrincs-keys-from-a-bip39-seed-phrase/3583) (prompted by a question from @kassandra) notes that the spec defines no deterministic key derivation yet, and that restoring the key does not restore the state or counter.

My lab does not attempt derivation: the fake seed is used as-is, and the lab is verify-only, so it keeps no counter. The same fake seed is reused across runs, which the README flags as fine for test data but unsafe with a real key.

Fixed vectors including the stateless "after restore" case might later help check restore behaviour.

### Ask

Would a small set of fixed, fake-seed SHRINCS test vectors like these be useful, and have I got anything wrong?

Thanks to the SHRINCS authors (conduition, Ethan Heilman, Mikhail Kudinov, Oleksandr Kurbatov, Jonas Nick and remix7531) for the draft BIP and reference; to the SPHINCS+ and SLH-DSA work SHRINCS builds on; to the Bitcoin Core contributors and functional test framework; to portlandhodl and the SHRINCSnet maintainers for the HashCover port; to 21Fruits and @kassandra for the derivation discussion; and to the Liana team, whose miniscript inheritance work BTCGuardiansHQ builds alongside.

— Marc (BTCGuardiansHQ, an unaudited prototype)

*Drafted with Grok, my AI assistant, and checked by me.*

-------------------------

