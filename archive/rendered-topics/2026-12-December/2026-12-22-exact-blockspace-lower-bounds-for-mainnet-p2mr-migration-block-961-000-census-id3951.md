# Exact blockspace lower bounds for mainnet P2MR migration (block 961,000 census)

BlockSavvy | 2026-12-22 16:06:43 UTC | #1

**Summary.** We computed exact, block-level minimum completion times for migrating quantum-exposed mainnet outputs to P2MR (BIP-360), using the UTXO set at block 961,000 (2026-08-04 UTC). The headline figures below are best-case, fully sponsored minimums at a 10% blockspace share. Without fee sponsorship or a subsidy, only 1.603% to 33.340% of exposed outputs clear across the 216 fee scenarios we tested, and full unsponsored migration is infeasible in all 216. This is research-only analysis. It proposes no consensus change and ships no wallet or signing code. We would welcome technical critique, especially from people working on BIP-360, SHRINCS / BIP-363 and Bitcoin blockspace.

![p2mr-v14-confirmed-x-chart|690x388](upload://xtRJsVyVWEWywg0sLB5P8NEPhdS.png)

## Census

| Population | Outputs |
| --- | ---: |
| Strict reuse | 93,793,652 |
| All exposed | 94,014,109 |
| — P2PK | 44,634 |
| — P2PKH | 17,455,108 |
| — P2WPKH | 22,193,221 |
| — P2TR | 54,321,146 |

The figures below use the all-exposed population (P2PK, P2PKH, P2WPKH and P2TR).

## Sponsored minimums at 10% blockspace share

These are fully sponsored, block-exact envelope minimums: reserved blockspace, BIP-360 activation assumed, and days counted at the target cadence of 144 blocks/day (real mining time is random). Because real wallet ownership cannot be recovered from the UTXO set, each result is reported for three ownership tiers. **Pool** merges all outputs of a script type under one owner, **solo** treats every output as its own owner, and **detail** is one specific partition in between. For any ownership partition P, the optimum is bracketed by pool <= optimum(P) <= solo.

| Scheme | Depth | Ownership tier | Blocks | Target-cadence days |
| --- | --- | --- | ---: | ---: |
| SHRINCS (draft BIP-363) | 1 | pool | 72,083 | 500.576389 |
| SHRINCS (draft BIP-363) | 1 | detail | 341,018 | 2,368.180556 |
| SHRINCS (draft BIP-363) | 1 | solo | 360,806 | 2,505.597222 |
| SHRINCS (draft BIP-363) | 0 | detail | 334,449 | 2,322.562500 |
| ML-DSA-65 (FIPS 204) | 0 | detail | 1,369,721 | 9,511.951389 |
| SLH-DSA SHAKE-128f (FIPS 205) | 0 | detail | 4,099,074 | 28,465.791667 |

At 10% share on the all-exposed population, the pool tier is 72,083 blocks (500.576389 days) for every scheme in the table.

The closed SHRINCS depth-1 detail row, 341,018 blocks, breaks down as 5,220 sweep + 0 mid + 113,547 deposit + 222,251 successor blocks. It is backed by an inventory certificate of four cuts with excesses 3,611,885,229 / 612,567,954 / 257,496,972 / 1,805,001,716 ticks. Each cut needs 118,767 blocks before successors, and 118,766 are available. All 202/202 earlier projections are excluded.

## Fee-conditioned coverage without sponsorship

Across 216 fee scenarios, the fraction of exposed outputs that can pay their own way (fee-only admitted) ranges from 0.016030562 to 0.333396448, or 1.603% to 33.340%. Full completion without sponsorship or a subsidy is infeasible in 216/216 scenarios. With full sponsorship, admitted outputs equal the total in 216/216, and the sponsored block-exact tier ready blocks match the envelope table in 648/648 comparisons. The package also reports minimum full-coverage subsidies per tier and per output type. The least subsidy over unrestricted transaction graphs, and individual wallet values, remain UNKNOWN.

## Fee-market elasticity (conditional)

We fitted a fee-response model and label it **conditional, not causal**.

- **Training window** (n = 1,116): short-run elasticity 0.0192039, 95% CI [-0.0147280, 0.0531359], which includes zero. Long-run 0.3723023 [0.3116847, 0.4329200]. On the holdout (n = 796), log RMSE is 0.5108042 against 0.5427633 for persistence (Diebold-Mariano 7.8867636, p = 3.101240e-15).
- **Snapshot fit** (n = 1,912): short-run 0.0695998 [0.0430994, 0.0961001]; long-run 0.4365153 [0.3848701, 0.4881605]. On the post-snapshot window (n = 164, 2026-08-04 to 2026-12-18, not used for model selection), log RMSE is 0.4791982 against 0.5376835 for persistence (DM 7.4325236, p = 1.065451e-13).
- Fee bins at or below 1 sat/vB are censored (448/1,915 history, 446/797 holdout, 115/165 post-snapshot bins). The post-snapshot window has a gap from 2026-08-26T12:00Z to 2026-10-20T12:00Z.

In short, the model forecasts better than persistence out of sample, but we do not claim it describes how fees would causally respond to migration demand.

## Optimal pre-consolidation

For ordered, fee-aware lot consolidation, the joint table has 5,184 rows with 0 UNKNOWN. The upper bound under free reordering equals the ordered optimum on 5,184/5,184 rows. The free-reordering optimum is exact on 3,968/5,184 rows; the other 1,216/5,184 are certified intervals (maximum width 2,027 blocks). All 54 envelope groups have block-exact solo, detail and pool optima, and the bracket pool <= optimum(P) <= solo holds on 54/54.

## Exactness and verification

- Ownership envelope: 162/162 rows exact (gap 0). Delayed arrivals: 432/432 rows exact.
- Independent re-derivation: a standard-library-only derivation (lemmas L1-L11 with integer certificates) passes, and its certificates regenerate byte-identically. A separate reproducer wrote its own checker from the definitions and re-derived L1-L11 from the raw population.
- Full check: PASS. The manifest verified 193/193 files, reruns were byte-identical on all 32 CSVs (27,557 rows), and the exactness audits passed.
- Null test: the candidate passed and 0/840 decoys were accepted across 42 decoy classes (p = 0.0011890606420927466, alpha 0.01). Every class was rejected 20/20.
- Independent review: three fresh-context reviewers (reproduction, novelty and success criterion) each returned CONFIRMED, so the final status is CONFIRMED.
- Disclosure: an earlier run on the same package (v13) failed its null test, with 40/840 decoys accepted (p = 0.048751 > 0.01), because of a gap in our checker that skipped certificate contents. v13 stays recorded as failed. This v14 result is a new run and does not rescue v13.

Receipts (SHA-256):

- Preregistration: `b8f2973a80e1a995dac952fbaa73ab4ef23e1947b73c7df1e0367acb63c22b54`
- Source package archive: `4a50dd5cde25bee63b3b022d7059644b897ae9e1feb4923dd2d69effc96e352b`
- Null-test receipt: `fe540f8bcb9bd09835838bb43846c7a4fc5afe3a9c4129288cce5da186e15b1e`

## Caveats

1. All headline times are best-case sponsored minimums. They assume reserved blockspace and BIP-360 activation, and they are counted in target-cadence days at 144 blocks/day.
2. The real wallet ownership graph is UNKNOWN. Results are bracketed pool <= detail <= solo, and where detail sits relative to any other internal partition is UNKNOWN.
3. Full fee-conditioned coverage needs sponsorship or a subsidy.
4. The elasticity model is conditional, not causal, and its training short-run confidence interval includes zero.
5. SHRINCS is a draft (BIP-363) with an author-stated security target and no NIST validation. The NIST schemes ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) meet the >= 128-bit post-quantum security floor. Standalone WOTS+C and the Fireblocks PQB proxy configuration are marked UNKNOWN for security category.
6. Four dual price records used by the inventory certificate are inherited inputs. Their admissibility is verified, but the prices themselves are not re-derived.
7. This is research only. None of it is wallet, signing or consensus code.

## Prior work

The comparison table credits earlier migration-time estimates and related work, including arXiv 2410.16965, the Chaincode Labs May 2025 report, Delving Bitcoin topics 3446, 3489 and 3637, vnprc's covenant-pq-migration-analysis, Delving topic 2158 (SHRINCS), IACR ePrint 2025/2203, arXiv 1710.10377, and bitcoin-dev (Ruffing). If we have missed relevant work, please point us to it.

## Links

- Live lab page and estimators: https://pqcl.aiya.sh
- Full writeup: https://github.com/BlockSavvy/QRCLib/blob/16568f370239998ec8d1d20493b5d380bfb088b5/docs/p2mr-migration-bounds.md

## Questions for reviewers

- Is the pool / detail / solo bracketing the right way to present ownership uncertainty for migration planning?
- Are the sponsored 10%-share assumptions reasonable as a planning baseline, or would another share or funding model be more informative?
- Are the transaction-weight and phase assumptions for P2MR and SHRINCS consistent with the current drafts?
- What would make the fee-conditioned coverage results more useful: different fee regimes, different subsidy rules, or something else?

-------------------------

