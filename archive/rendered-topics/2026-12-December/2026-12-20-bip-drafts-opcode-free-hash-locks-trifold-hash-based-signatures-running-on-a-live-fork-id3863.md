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

