# Private proofs of P2MR spending rules before the first deposit

vnprc | 2026-12-20 20:37:10 UTC | #1

Suppose an insurer wants to know whether every withdrawal from a Bitcoin vault requires a signature designed to resist quantum computers. Can the custodian prove that before anyone deposits bitcoin, while revealing little about who can spend it or how recovery works?

I created [p2mr-policy-prover](https://gitlab.com/vnprc/p2mr-policy-prover) to try this with [Pay to Merkle Root (P2MR)](https://github.com/bitcoin-hashcover/bips/blob/d8af116806fadf8092167b71ec69bda1fa772659/bip-0360.mediawiki). The custodian sends a proposed address and a zero-knowledge proof, and the insurer verifies the requirement offline. The code runs against experimental Bitcoin rules on a private network. You can [run the demo](#run-the-p2mr-vault-demo) locally or verify the nine proofs included in the repository.

## Ordinary and recovery paths

A *spending path* is one way to authorize a withdrawal. An ordinary spend uses the usual signers. A recovery path lets someone move the funds if a signer becomes unavailable.

[AnchorWatch describes](https://www.anchorwatch.com/faqs) a vault where the client and AnchorWatch normally sign together. After a delay, AnchorWatch and a recovery partner can help if the client loses access. An insurer checking just the ordinary path could miss a weaker recovery rule.

The post-quantum requirement here is hypothetical. I use these arrangements to show why a proof must cover every path.

## Signatures for deposits and withdrawals

Consider insured self-custody, where the owner is also the custodian. In this example the owner holds every key. A custodian acting for a client could supply such a proof.

The owner has a coin at a Taproot address that requires one Schnorr signature on the secp256k1 curve, which I call a *secp signature*. The owner still has that key. Its signature alone moves the coin into the proposed P2MR address, A.

**Spending from A** requires two signatures.

* For an ordinary payment, the owner signs with a new day-to-day secp key and a [SHRINCS](https://github.com/bitcoin-hashcover/bips/blob/d8af116806fadf8092167b71ec69bda1fa772659/bip-checkshrincs.md) key. SHRINCS is a proposed hash-based signature scheme.
* If the day-to-day key is lost, the owner can use a separate backup secp key for recovery. The same SHRINCS key is still required.

The owner can choose either path immediately, without proving a loss. Both paths reuse one SHRINCS key, so losing it closes both.

<p align="center">
  <img src="images/audit.png" width="390" alt="The insurer checks A before the deposit. One signature from the old key pays into A. Spending from A requires two signatures.">
</p>

## The insurer’s checks before and after funding

A *script* tells Bitcoin nodes how to check a spend. P2MR combines the scripts in a tree. The address encodes a fingerprint of the whole policy, called the Merkle root. Changing any script changes the address.

An ordinary payment reveals the script used and only a fingerprint of the recovery script, so the insurer can’t tell whether the backup key alone would have sufficed.

<p align="center">
  <img src="images/paths.png" width="420" alt="An ordinary spend shows one script. The proof program privately checks both scripts against the same root.">
</p>

1. The insurer requests a proof when the address is proposed, or later for a funded address. Both parties agree on the network and rules, and the insurer chooses the requirement.
2. The custodian runs the prover locally with the complete tree. It checks the signature requirement on every path and rebuilds the root. The custodian sends the address and a proof file called a *receipt*. No signing keys are needed.
3. The insurer derives the expected output from the address and verifies the receipt against it, the requirement and the agreed rules. A missing proof leaves the policy unknown.
4. After funding, the insurer checks the active rules, the output, its value and whether it remains unspent on its own node.

The receipt has no expiry. It describes the address under those rules, so it still verifies after the coin is spent. Anyone with the scripts can produce it. It is transferable, so the custodian cannot restrict it to one reader. The proof stays off chain, but the insurer can link the address and later transactions to the customer.

## Recovery paths under two signature failure models

The insurer chooses which signature schemes to treat as unreliable. One prover and one verifier answer both questions.

* `secp` assumes a classical break confined to secp256k1. Does every path still require P-521 or SHRINCS? P-521 uses Schnorr on a different curve.
* `pq` assumes a cryptographically relevant quantum computer (CRQC) could forge signatures on both curves. Does every path still require SHRINCS?

Keep A’s ordinary path and change only recovery. Each new recovery rule gives a different address of the same output type. Before any deposit, the program checks all six combinations privately on the owner’s machine.

| Recovery requires | `secp` | `pq` |
|---|---|---|
| A · backup secp and SHRINCS | Pass | Pass |
| B · backup secp alone | Fail | Fail |
| C · P-521 alone | Pass | Fail |

Each receipt covers one address and one requirement. A qualifies under both, and C under `secp` alone. B fails both because the backup secp key alone can authorize a withdrawal, so the insurer receives no proof and treats the policy as unknown.

A receipt states only that every path requires a signature from a scheme that survives the chosen failure. The [checker](https://gitlab.com/vnprc/p2mr-policy-prover/-/blob/master/docs/specification.md#receipt-format) accepts a mandatory SHRINCS check followed by any supported script, or a specific bare P-521 form for `secp`. The public statement omits thresholds, the number of paths, other signing requirements, the public keys and any reuse of them, who controls each key and whether anything can be spent.

## SHRINCS checks in three Miniscript vaults

[Miniscript](https://github.com/bitcoin/bips/blob/0920e60638546bbb982dd5f2b7ad21a9f4617ea6/bip-0379.md) describes rules such as "any two of these three keys must sign." The [vault compiler](https://gitlab.com/vnprc/p2mr-policy-prover/-/blob/master/docs/specification.md#try-your-own-vault) compiles them and puts a mandatory SHRINCS check first in each P2MR script, which changes the address. That signature remains necessary even if every other condition succeeds. The prover also rejects instructions that would let the script succeed before the first check runs.

I used three [Trident configurations](https://www.anchorwatch.com/faqs) as starting points for my own P2MR examples. Each passes both requirements before funding. The table shows the secp signers. **Each option also requires its own SHRINCS key.**

| Example | Ordinary withdrawal | Delayed alternatives |
|---|---|---|
| One client key | Client and provider | Recovery pair, or later the client alone |
| Three client keys | Provider and two client keys | Two client keys |
| [Three institutions](https://www.anchorwatch.com/custody/mic) | Any two institutions | None |

The demo holds all test keys in one process. In practice, each SHRINCS key holder could veto that path. The proof doesn’t verify the delays or key holders.

## Key loss and the limits of a policy proof

[Lean](https://gitlab.com/vnprc/p2mr-policy-prover/-/blob/master/checker/Vault.lean) checks the mathematical argument. Assuming the root binds the scripts, every successful spend in the model needs a valid signature from a scheme the insurer still trusts. RISC Zero produces a STARK receipt so the insurer can verify that the approved [Rust program](https://gitlab.com/vnprc/p2mr-policy-prover/-/blob/master/prover/vault.rs) checked this exact address without seeing the scripts.

| Failure | What the proof establishes |
|---|---|
| Recovery can skip SHRINCS | The `pq` check refuses the policy. |
| A branch is missing or the address differs | The root won’t match. |
| A safe script puts the check in an unsupported order | The prover refuses it, though the requirement may hold. |
| A key is lost, copied or unusable | A correctly sized key field can pass. Nobody has to sign. |
| Recovery reuses the lost key, or the wallet can’t complete a spend | The policy can pass even if the money is stuck. |
| SHRINCS fails or the network enforces different rules | The assumptions no longer hold. |

**Could the custodian also sign a message?** To test both paths at A, the insurer could ask all three keys to sign a fresh challenge tied to the address and audit. Sharing the scripts would let the insurer match those keys to A, at the cost of revealing the backup plan.

A [proposed extension](https://gitlab.com/vnprc/p2mr-policy-prover/-/blob/master/docs/security.md#signed-challenges) could check that match privately, with backup signers and a fresh proof for each audit. It would show the signers could respond then. Testing whether the wallet can actually recover funds still takes a rehearsal.

## Run the P2MR vault demo

The commands below run on x86-64 Linux with Nix flakes and user namespaces. `verify` checks the committed receipts offline. `demo` reproduces everything on an isolated chain running [a test fork](https://github.com/shrincsnet/bitcoin-dev/blob/52785a92f5cbfa7af4be66354b151d7717b0b38f/doc/p2mr-pqc.md), which tests spending conditions and differs from the proposals discussed below.

```sh
git clone https://gitlab.com/vnprc/p2mr-policy-prover.git
cd p2mr-policy-prover
nix develop -c make -j2 verify
nix develop -c make -j2 demo
```

One verifier checks all nine receipts the demo produces. Two cover A, one covers C and six cover the institutional vaults.

The demo funds A from an old Taproot coin with one secp signature. The node rejects a recovery withdrawal from A missing either signature and accepts it with both. B is funded separately, and the node accepts a withdrawal signed only by its backup secp key. C is never funded. The node accepts each of the six institutional spending paths and rejects each one missing its SHRINCS signature.

The first build needs network access. After that, `verify` runs offline.

The [specification](https://gitlab.com/vnprc/p2mr-policy-prover/-/blob/master/docs/specification.md) shows how to substitute your own Miniscript.

Production use needs deployed rules, wallet support and independent review. Equivalence between Lean, Rust and the node is unproved. Proof size, timing and repeated requests can leak information. The [security guide](https://gitlab.com/vnprc/p2mr-policy-prover/-/blob/master/docs/security.md) lists what a passing receipt leaves open.

## Insurance checks and public migration data

For insured custody I prefer [Hashcover](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559)’s approach. The insurer can ask for evidence about the exact address it plans to cover. The owner can provide that evidence without publishing the spending policy or asking other Bitcoin users to classify their coins. Anyone who receives a copy can verify it.

[Waystone](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) addresses a different problem. Excluding standalone secp keys from P2MR encourages migration away from reliance on secp alone. It also lets observers measure that migration on chain. Voluntary proofs leave gaps in a network-wide count. The output type alone still couldn’t tell A from C.

[Hashstone](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835) adds P-521 to Hashcover and lets all three policies share an output type. To an observer looking only at that type before a spend, A, B and C look alike. If owners like B would otherwise adopt P2MR, excluding them reduces the anonymity set for everyone who uses it.

Is Waystone’s public observability worth fracturing the P2MR anonymity set when custodians can readily prove in private that every spending path requires a post-quantum signature?

-------------------------

