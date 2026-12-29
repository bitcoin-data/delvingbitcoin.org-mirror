# [BIP drafts] Opcode-free hash locks + Trifold hash-based signatures — running on a live fork

Holedozer1229 | 2026-12-20 20:56:36 UTC | #1

Hello — I have submitted two draft BIPs to bitcoin-dev (awaiting first-post moderation) and would value technical review here.

1. Opcode-free hash locks: a new SegWit witness version whose outputs are spent by satisfying structural, opcode-free lock types (PKH, PQH, HTLC, QHTLC, KNOT), program = SHA256(descriptor), BIP-341-style tagged sighash. Running live on the EXCAL fork (~64k blocks); KNOT bearer-reveal front-running is a known disclosed flaw that must be fixed before any Bitcoin deployment.

2. Trifold hash-based one-time signatures: ternary tree, Lamport leaves, witness ~24.6 KB, leaf-reuse forgery after ~4-6 reuses disclosed honestly vs XMSS/SPHINCS+/Winternitz.

Drafts + test vectors: https://github.com/Holedozer1229/excalibur-chain/tree/master/bip-drafts
Quantum Canary Race (100 EXCAL exposed key vs 100 hash-only): https://holedozer1229.github.io/excalibur-chain/canary.html

No BIP numbers claimed; editors assign. Criticism welcome, especially on witness-version coordination with BIP-360 and the KNOT front-running fix.

— Travis Dale Jones, Founder, AetherionEXCALibur

-------------------------

Holedozer1229 | 2026-12-29 06:43:02 UTC | #2

Update, Dec 28: I opened PRs to bitcoin/bips prematurely; Jon Atack closed both and directed conceptual discussion here / on the mailing list first, iterating to near-final before any PR. That was correct. No BIP number is claimed for either draft.

Since then I audited both drafts as an editor would and corrected what was correctable:

Hash-locks draft, narrowed:
- PKH and HTLC types removed. They duplicated P2WPKH/P2TR and Script HTLCs and kept curve keys in a post-quantum proposal. What remains is PQH (hash-based authorization) and QHTLC (claim/refund branches).
- PQH descriptor now carries the full 32-byte root, not hash160(root). The 20-byte identifier capped post-quantum security near 80 bits under Grover for zero on-chain saving.
- QHTLC refund timeout now uses CLTV-style semantics (nLockTime + non-final sequence) instead of containing-block height.
- Explicit dispatch table, validation order, quantum threat model, pre-activation anyone-can-spend hazard, and a byte comparison against BIP-360 P2MR leaves. Honest result: a P2MR leaf adds roughly 1% overhead on a ~16.8 KB witness and keeps composition. The fixed format's only claim is verifier simplicity and a finite branch set. If reviewers judge that insufficient, P2MR is the right container and the witness-version ask should die.

Trifold draft, frozen Bitcoin profile (distinct from the EXCAL legacy encoding):
- Public PATTERN constant dropped; leaf derivation binds tree height.
- Pair-hash leaf commitment: witness 24,996 -> 16,804 bytes at height 6. Still dominated on size by XMSS (2,500 B), SLH-DSA-128s (7,856 B, stateless) and SHRINCS (stateful with stateless fallback). The only niche claimed is verifier simplicity.
- Tagged hashes for leaf/node/message binding root, index and height.
- Height capped 1..10; counter record format and durability semantics specified; single-device / no-static-restore scoping stated in the abstract. Fail-closed restore merged in the reference wallet (PR #30).
- Reuse bound stated quantitatively: after k signatures from one leaf, ~256/2^(k-1) unknown positions remain; k=4 is roughly a 2^32 grind; chosen-message reuse is catastrophic immediately. Any reuse is a state incident, not a budget.

Specific questions where criticism would help most:
1. Is there any capability a fixed PQH/QHTLC format has that a Trifold verifier leaf under BIP-360 P2MR cannot replicate? If not, should this be re-scoped to a P2MR leaf proposal?
2. Does verifier simplicity ever justify a stateful scheme without a stateless fallback, given SHRINCS? What workload, if any, fits single-device/no-restore?
3. Is CLTV-style refund timing right for QHTLC, including the post-timeout claim/refund race?
4. Pair-hash Lamport at 16.8 KB vs WOTS+ — is freezing Lamport defensible for auditability, or is that nostalgia?

Drafts, standalone verifier and regenerated vectors: https://github.com/Holedozer1229/excalibur-chain/tree/master/bip-drafts
Local testing only; no independent audit, no security proof claimed.

— Travis Dale Jones, Founder, AetherionEXCALibur

-------------------------

