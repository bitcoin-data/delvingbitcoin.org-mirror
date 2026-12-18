# TheGreyCow: UTXO lineage tracking and coin selection across KYC and non-KYC origins

LenenaIker | 2026-12-16 21:29:26 UTC | #1

If you move bitcoin in and out of KYC environments, one careless spend can link coins you wanted to keep apart, or undo a coinjoin. I built TheGreyCow to catch that before you sign.

It is a local, read-only wallet companion. It keeps a family tree for every UTXO (exchange withdrawal, P2P trade, coinjoin rounds) and:

- warns about or blocks harmful merges, and explains why
- estimates the privacy cost of a spend, for a chain observer and for the recipient
- proposes coin selections and writes an unsigned PSBT
- works with descriptors and BIP-329 labels (Sparrow, Wasabi)

It never holds keys, signs or broadcasts. The core is pure Python and can be used on its own.

The README also sketches an idea that is **not built**: provenance proofs. You would show an exchange or bank where one coin came from, even after a coinjoin, without revealing the rest of your wallet. The goal is fewer problems when depositing, not hiding the origin of funds. I'd be interested in what people here think of it, especially its limits.

**Status:** unfinished and unmaintained. Tested on regtest and briefly on testnet4, never on mainnet, with no external security review. Apache-2.0, so use it, fork it or take the parts you like.

https://github.com/LenenaIker/bitcoin-utxo-lineage

-------------------------

