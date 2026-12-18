# QuHash: An efficient hash-based UTXO commitment

someone235 | 2026-12-11 13:41:53 UTC | #1

Due to the recent uncertainty regarding discrete log algorithms, we developed QuHash, a post-quantum scheme for UTXO commitments that is completely hash-based: https://arxiv.org/abs/2612.16808

UTXO addition and deletion are O(1), and the storage overhead is proportional to the UTXO set size. The implementation of QuHash is simple, and can be used to replace MuHash in Bitcoin Core.

-------------------------

