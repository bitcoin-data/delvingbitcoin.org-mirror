# A cryptographic bill of materials (CBOM) for Bitcoin Core v32.1

sorinb | 2026-12-20 20:56:48 UTC | #1

There are a lot of topics on migrating cryptography. The NSA recommended migration plan, including in the Dec. 2 advisory starts with "1) Inventory where cryptography is currently used".

I created such an inventory, a cryptographic bill of materials (CBOM) for the v32.1 release. Public at [https://github.com/Transilvania-Quantum/bitcoin-core-cbom](https://github.com/Transilvania-Quantum/bitcoin-core-cbom)

The CBOM file itself (`v32.1/cbom.cdx.json`) is in the standard CycloeDX format which is hard to read by humans, so there are also:

* a summary `v32.1/summary.md`
* a full report `v32.1/report.md`
* and interactive viewer  `v32.1/cbom-viewer.html`

It is a draft, so errors are likely, and corrections are welcome as issues or replies here.

Specific things I'd like feedback on:

1. Is anything cryptographic in the release missing from the inventory?
2. Are the descriptions of the wallet's signing and key-exposure behaviour accurate?
3. Is a per-release CBOM useful for tracking the migration, and what would make it more useful?

The plan is to produce one for every future release, so we can track what has been migrated and what still needs work.

-------------------------

