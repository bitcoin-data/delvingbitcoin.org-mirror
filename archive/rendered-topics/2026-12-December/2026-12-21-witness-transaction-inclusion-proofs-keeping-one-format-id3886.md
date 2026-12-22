# Witness transaction inclusion proofs: keeping one format

jeanpablojp | 2026-12-21 15:12:47 UTC | #1

There's no BIP for proving that a transaction is in a block by its wtxid, so I wrote a [draft](https://github.com/jeanpablojp/bips/blob/e21008dfd6a86dc48bdcef4306c7d4d376360faf/bip-witness-inclusion-proofs.md) ([mailing list](https://groups.google.com/g/bitcoindev/c/TRghxgpNc94)). It has two formats, and I'd like to keep only format 2. 
Format 1 is a plain Merkle branch per transaction, as in the [Bitcoin Core](https://github.com/Sjors/bitcoin/pull/116) and [Electrum protocol](https://github.com/spesmilo/electrum-protocol/pull/16) drafts. Format 2 uses BIP 37 partial trees in the two cases @ajtowns described on [bitcoin/bitcoin#32844](https://github.com/bitcoin/bitcoin/pull/32844#discussion_r2478855640). Without a witness commitment it's the same bytes as Knots's `gettxoutproof` with `prove_witness`, and with one the coinbase transaction gets a plain branch and the proven transactions a partial tree of the witness tree.

Medians over 996 mainnet blocks from height 481,824 to 980,212, in bytes, with every proof verified:

| Transactions | Format 1 | Format 2 | Format 2 vs 1, same proof |
|---|---:|---:|---:|
| 1 | 1,177 | 1,179 | +0.6% |
| 2 | 1,579 | 1,469 | -6.2% |
| 10 | 4,916 | 3,379 | -30.6% |
| 10 consecutive | 4,916 | 1,464 | -69.7% |
| 100 | 42,717 | 16,246 | -61.4% |

For one transaction format 2 is at most 7 bytes larger. From two on it was smaller in all 87,318 proofs and took fewer SHA256d calls to verify. Knots's layout is 39 to 42 bytes larger than format 2 in every proof, the cost of its second partial tree over a plain branch.

Since the mailing list post the draft dropped the JSON form and took this shape for format 2. It now ignores the padding bits of the last flag byte, as Core and Knots do ([changes](https://github.com/jeanpablojp/bips/compare/48aa583e...witness-inclusion-proofs)). The scripts and the block list are in [this gist](https://gist.github.com/jeanpablojp/0dfcd191f3f48cd4fe1868dc83750b53).

@sjors and @SomberNight, if the Core or Electrum protocol drafts need format 1, or if anyone sees a problem with format 2.

Feedback is welcome.

-------------------------

