# Covenants can smooth a PQ migration, but cannot make it cheap

vnprc | 2026-12-10 15:43:28 UTC | #1

**A shared root can reduce emergency migration weight by up to one output per participant. CTV or TEMPLATEHASH makes that root non-interactive and cheap to redeem; neither is required for the emergency saving itself.** Legacy input signatures still dominate most wallets' migration cost, and lifetime blockspace does not fall. The benefit is concentrated among one-UTXO holders and short migration windows.

The construction is straightforward. During a finite window in which legacy signatures are still secure, participants collaboratively spend their existing UTXOs into a keyless covenant output. That output commits to a fanout tree whose leaves are their eventual PQ outputs. Once the root confirms, a quantum attacker cannot redirect the pooled funds. The tree can be expanded after the legacy-signature deadline.

This applies Jeremy Rubin's [CTV congestion-control trees](https://rubin.io/bitcoin/2021/12/09/advent-12/) and the shared-UTXO trees used in [Ark](https://delvingbitcoin.org/t/the-ark-case-for-ctv/1528) to a different problem. The mechanism is prior art; the migration accounting is the focus of this [research repository](https://gitlab.com/vnprc/covenant-pq-migration-analysis).

## What is actually saved?

The strongest **direct** non-covenant baseline is not millions of independent consolidations. It is a collaborative transaction with all the same legacy inputs and **one PQ output per participant**, optimally batched. Against that baseline, the root saves one 43-byte P2MR-style output per participant, less one root output per batch. For a batch of `B` participants, the saving is approximately `43 × (1 − 1/B)` vB each. A 100-party batch already captures 99% of the available output saving.

There is also a non-covenant alternative that matches the emergency saving: every participant fully pre-signs a fanout tree, then funds a P2MR N-of-N PQ multisig output, with N including every contributor. A smaller quorum could rug users and would not be equivalent. It needs no CTV or TEMPLATEHASH, but requires a signing ceremony before the root and potentially enormous redemption witnesses. Covenants' distinctive benefits are non-interactive tree construction and small redemption witnesses, not a unique emergency byte saving.

I used the [open UTXO-type snapshot](https://github.com/SpdVpr/written-in-bitcoin-data) at block 978,959: 161.66 million modeled UTXOs, including a lower-bound script-visible cohort of 54.74 million P2PK, P2TR, and bare-multisig UTXOs. Address-reuse exposure is not fully visible in that table. More importantly, UTXOs are not owners. Since there is no reliable public UTXO-to-owner mapping, the analysis varies `m`, the number of UTXOs per participant (not the number of multisig cosigners), rather than inventing a holder count. For `U` UTXOs, `P = U/m`: participant count drives total output savings and coordination, while `m` merely expresses that unknown count using observable UTXO totals.

![Emergency blockspace](upload://2Bw0p79tNoNjqXLI2odUkkYcx0E.png)

*Full-block-equivalent emergency time. The all-UTXO case is an upper bound; the script-visible cohort is a lower-bound exposure cohort. At 25% capacity, multiply days by four.*

For all modeled UTXOs, direct collaborative migration falls from 149.3 to 101.0 full-block days at `m=1`: 6,946 blocks, or 32.3%. At `m=5`, the saving is 1,384 blocks (8.7%); at `m=20`, 341 blocks (2.3%). For the script-visible cohort, the corresponding savings are 40.4%, 11.9%, and 3.2%.

At 25% of block capacity, the all-UTXO root still needs about 404 days. Direct migration at `m=5` needs 443 days. For the script-visible cohort at `m=5`, a 90-day window requires 30.4% of all block weight directly versus 26.8% with a root. A shorter deadline increases the value of a fixed saving, but does not change its size and cannot make an arbitrarily short migration feasible.

## Small holders, emergency fees, and lifetime costs

The relative benefit is largest for one-UTXO participants:

| Input | Direct emergency vB | Covenant root vB | Reduction |
|----|---:|---:|---:|
| P2TR key path | 100.5 | 57.5 | 42.8% |
| P2WPKH | 111.0 | 68.0 | 38.7% |
| P2PKH | 191.0 | 148.1 | 22.5% |

![Holder fragmentation](upload://5nZQB4sxGNdlTxmbzkLbH4cqEZP.png)

This can let roughly 1.75 times as many one-UTXO P2TR claims, or 1.63 times as many P2WPKH claims, secure funds per emergency block. It does **not** give small holders a lifetime fee subsidy. Their absolute emergency saving is the same approximately 43 vB as everyone else's, and they still must pay for redemption. Dust, fee-bumping, and storing tree data may be harder for precisely these users.

Nor is deferral free. In a million-leaf example, a binary tree adds 94 vB per participant over the construction's lifetime. Radix four adds 31.3 vB. Even a maximally standard radix-2,324 tree adds 0.041 vB per participant; lifetime cost never falls below direct migration.

![Tree tradeoff](upload://1gZI4mQEM2e872G5NiY5yxIE44a.png)

High radix minimizes on-chain overhead but increases the data each user needs in order to verify and reconstruct a path: about 1.7 KiB at radix four versus 195 KiB at radix 2,324 in our output-vector estimate. CTV commits to a complete output vector, not a per-output Merkle proof. If the necessary fanout data disappears, funds can become unspendable rather than stolen.

## CTV, TEMPLATEHASH, and P2MR

For this fixed use case, the two opcodes have almost identical emergency economics. Their outputs are both 43 bytes in the model, and both commit to child outputs while omitting input outpoints and spent amounts. A P2MR TEMPLATEHASH node costs only 0.25 vB more than a P2MR CTV node. Activation dependencies and wallet policy matter more than that difference.

* CTV can use a bare, P2WSH, or P2MR keyless output. Bare CTV is cheapest; P2WSH is keyless without requiring P2MR.
* TEMPLATEHASH is Tapscript-only, so P2MR is its natural keyless deployment. Its stack-accessible hash is useful for more flexible protocols, but this migration does not exploit that flexibility.
* Ordinary P2TR is unsuitable even with a NUMS/unspendable-key narrative. Its key path remains valid for anyone who can sign for the public output key. P2MR removes that path; a P2MR tree must also avoid EC-only fallback leaves.

Both opcodes' omission of spent amounts makes fee handling a central weakness. Root and internal-node fees are fixed before confirmation. A low fee can strand redemption until fees fall or CPFP/package techniques succeed; a high fee overpays miners. Multiple fee variants and anchors add complexity and cannot eliminate forecasting risk.

Finally, this is not a Q-day rescue. The root still reveals legacy public keys in the mempool and must confirm before the deadline with reorg margin. A coordinator cannot redirect funds **if** every participant verifies its complete path before signing. Coordinators can still censor, abort, leak privacy, or withhold data, and a shared implementation bug has batch-wide blast radius.

## Assessment

Covenant-assisted migration is a plausible, narrow congestion-control tool for active one-UTXO holders during a credible but non-catastrophic migration window. It is not a general fix for PQ migration. Input signatures still dominate, redemption adds lifetime bytes, and data availability and fee coordination are substantial new assumptions. A fully pre-signed, all-participant PQ multisig tree can obtain the same emergency root without either opcode, so the percentages above are shared-root savings, not savings unique to CTV or TEMPLATEHASH. The strongest reason to consider these opcodes is non-interactive construction and cheap redemption; the strongest reasons for caution are operational.

Detailed [assumptions](https://gitlab.com/vnprc/covenant-pq-migration-analysis/-/blob/main/docs/assumptions.md), [security analysis](https://gitlab.com/vnprc/covenant-pq-migration-analysis/-/blob/main/docs/security-coordination.md), [prior art](https://gitlab.com/vnprc/covenant-pq-migration-analysis/-/blob/main/docs/prior-art.md), [full results](https://gitlab.com/vnprc/covenant-pq-migration-analysis/-/blob/main/docs/results.md), serialized transaction vectors, and reproduction code are in the repository.

-------------------------

