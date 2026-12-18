# OP_ROTATEKEYVERIFY: Making address reuse safe against slow quantum/ai attacks

oren-z0 | 2026-12-14 21:56:28 UTC | #1

I'd like to propose a Bitcoin Script extension that uses consensus-enforced key rotation to protect funds associated with exposed public keys against slow quantum attacks, without introducing a new signature algorithm.

# Motivation

When a Bitcoin secp256k1 public key is exposed, an attacker capable of solving the elliptic-curve discrete logarithm problem may eventually recover its private key. Even if the attack is slow and the transaction that exposed the public key is mined before the private key is recovered, the same key may still control additional UTXOs due to address reuse, leaving those funds vulnerable. The goal is to allow repeated spending under a stable primary key while requiring a fresh, previously hidden rotation key for each subsequent spend.

The threat model assumes that recovering a private key from its public key takes substantially longer than confirming the transaction that first exposes it. It does not protect against an attacker capable of recovering a private key from a public-key + signature faster than the transaction confirms, or against exposure of public keys outside this mechanism (e.g. from shared xpubs).

Implementing this mechanism in P2WSH via a soft fork would allow users to migrate to compatible wallets even before miner signaling and activation, although the rotation requirements would not be enforced until activation. For wallets that currently use singlesig, the witness size would be roughly comparable to that of a 2-of-2 multisig spend when addresses are not reused, and a 2-of-3 multisig spend when addresses are reused. Once the soft fork is activated, the mechanism would mitigate the risks associated with accidental address reuse.

# Proposed mechanism

In addition to the UTXO set, upgraded nodes maintain a consensus-level data structure, called `RPK`, which would be a map from a primary public key hash H(P), or from a multisig group identifier G, to its current rotation commitment - a hash of a rotation public key or a hash of a group of rotation public keys.

Primary keys and rotation keys should never mix - a new commitment must not appear as a key in the RPK map. On subsequent spends, the new commitment must also differ from the current commitment. For the singlesig case with an address generated for primary public key `P` and with rotation public keys `K1`, `K2`, `K3`, the state transitions are as follows:

* First spend: authorize the spend with P and also use P to authorize a commitment to H(K1). If the signatures are valid, H(P) and H(K1) are absent as keys from RPK, and H(P) != H(K1), set RPK\[H(P)\] = H(K1).

* Second spend: authorize the spend with P, expose K1 and use K1 to authorize a commitment to H(K2). If the signatures are valid, RPK\[H(P)\] == H(K1), H(K1) and H(K2) are absent as keys from RPK, and H(K1) != H(K2), set RPK\[H(P)\] = H(K2).

* Third spend: authorize the spend with P, expose K2 and use K2 to authorize a commitment to H(K3). If the signatures are valid, RPK\[H(P)\] == H(K2), H(K2) and H(K3) are absent as keys from RPK, and H(K2) != H(K3), set RPK\[H(P)\] = H(K3).

* Subsequent spends follow the same pattern.

Upon activation, transactions with invalid signatures or invalid RPK transitions will be rejected. Rotation commitments are not globally reserved, and nodes do not maintain a history of previously used rotation keys.

As with the UTXO set, a rotation consumes an existing commitment and creates a new one. The new commitment replaces the previous value in RPK. Blockchain reorgs must undo RPK updates.

Wallets must never reuse a rotation key for another rotation or use a primary key as a rotation key (or vice versa), including across different addresses and multisig groups. Consensus does not track historical rotation keys or public key exposure outside protected spends (opt-in wallets). Wallets must ensure that each newly committed rotation key is fresh and has never been exposed, including through transactions that never confirmed (e.g. by competing transactions that spent the same UTXOs). Separate, dedicated derivation paths for primary keys and rotation keys, distinct from those of existing wallet types, can help enforce this separation and prevent accidental key reuse.

For a single key, the hash function H will be HASH160, the same 160-bit hash function used for public keys in P2PKH and P2WPKH: `H(K) = RIPEMD160(SHA256(K))`.

For a multisig scenario, H will be HASH256 (see example below).

# Soft-fork implementation

Introduce `OP_ROTATEKEYVERIFY` by redefining a reserved `OP_NOPx` opcode. The opcode would inspect its arguments without changing the stack, and enforce the signatures and rules. Nodes that did not upgrade would interpret it as a NOP.

## Example P2WSH witness script

```
OP_DUP OP_HASH160 <H(P)> OP_EQUALVERIFY
OP_ROTATEKEYVERIFY OP_CHECKSIGVERIFY
OP_2DROP OP_DROP OP_TRUE
```

The witness stack contains five elements: the rotation signature, the rotation public key (or an empty element on first registration), the hash of the next rotation public key, the primary signature, and the primary public key. The stacks are shown from bottom to top.

First spend witness (excluding the witness script):

```
<rotation_sig_P> <empty> <H(K1)> <sig_P> <P>
```

Notice that the rotation signature is made with the primary private key corresponding to P, which is already present on the witness stack. The rotation public key element must be empty.

Second spend witness:

```
<rotation_sig_K1> <K1> <H(K2)> <sig_P> <P>
```

In this case the rotation proof consists of a signature made with the rotation private key corresponding to K1, followed by K1 itself in a separate stack element.

Third spend witness:

```
<rotation_sig_K2> <K2> <H(K3)> <sig_P> <P>
```

Before activation, OP_ROTATEKEYVERIFY is a NOP, OP_CHECKSIGVERIFY consumes the primary signature and public key, and OP_2DROP followed by OP_DROP removes the three remaining rotation arguments. After activation, OP_ROTATEKEYVERIFY verifies sig_P against P as OP_CHECKSIGVERIFY would, as well as the rotation signature and the RPK transition, without consuming its arguments. The subsequent OP_CHECKSIGVERIFY remains necessary for backward compatibility. If there is no OP_CODESEPARATOR between these two opcodes, both signature checks use the same scriptCode - so we could reuse the calculations efficiently. Notice that if addresses are not reused, the witness will contain two signatures, an empty element, one public key and one hashed public key. On rotation, the witness is larger because the empty element is replaced by the current rotation public key.

## Rotation proof encoding

The rotation proof occupies two separate witness stack elements: the DER-encoded rotation signature (at most 72 bytes) and the compressed rotation public key (33 bytes). On first registration, the rotation public key element must be empty, and the rotation signature is verified using P already on the stack. On subsequent spends, the rotation public key element must contain a value whose hash must match the current RPK commitment `RPK[H(P)]`.

The rotation signature is DER-encoded without a SIGHASH byte of its own. It inherits the SIGHASH type from the last byte of sig_P. The rotation signature signs a domain-separated hash of the BIP143 signature digest (calculated using that SIGHASH type), H(P) and the next rotation key hash.

For example, when rotating from K2 to K3:

```
sighash_type = sig_P[-1]
sighash_digest = BIP143(..., sighash_type)

rotation_digest = TaggedHash(
    "Bitcoin/RotateKey",
    sighash_digest || H(P) || H(K3)
)

rotation_sig_K2 = Sign(K2_private, rotation_digest)
```

## Example 2-of-3 P2WSH multisig (optional)

Consider a standard 2-of-3 multisig with distinct compressed primary public keys A, B and C in canonical lexicographic order. Instead of maintaining a rotation chain for each cosigner, which will be a problem when we have access to only 2 cosigners, we will maintain a single rotation chain for the entire multisig group. The RPK key is the 256-bit group identifier `G = HASH256(m || A || B || C || n)`, where m and n are encoded as single unsigned bytes (2 and 3 in this example) and `HASH256(x) = SHA256(SHA256(x))`. Rotation key commitments will also be `HASH256(m || K_A || K_B || K_C || n)`. OP_ROTATEKEYVERIFY recognizes multisig arguments by the public key count at the top of the stack.

The lock script will be as follows:

```
OP_2 <A> <B> <C> OP_3
OP_ROTATEKEYVERIFY OP_CHECKMULTISIGVERIFY
OP_2DROP OP_2DROP OP_2DROP OP_DROP OP_TRUE
```

First spend witness when A and B sign (ordered bottom to top):

```
<rotation_sig_A> <empty>
<rotation_sig_B> <empty>
<empty> <empty>
<HASH256(2 || K_A_1 || K_B_1 || K_C_1 || 3)>
<empty> <sig_A> <sig_B>
```

Each of the n primary keys has a corresponding pair of rotation-proof elements (signature followed by public key), in the same order of the primary public-keys. Participating signers supply their DER rotation signatures, while nonparticipating cosigners supply an empty signature element. On first registration, all n rotation public key elements must be empty because the primary public keys are already available from the witness script.

Second spend witness:

```
<rotation_sig_K_A_1> <K_A_1>
<rotation_sig_K_B_1> <K_B_1>
<empty> <K_C_1>
<HASH256(2 || K_A_2 || K_B_2 || K_C_2 || 3)>
<empty> <sig_A> <sig_B>
```

Third spend witness (for example, A and C sign):

```
<rotation_sig_K_A_2> <K_A_2>
<empty> <K_B_2>
<rotation_sig_K_C_2> <K_C_2>
<HASH256(2 || K_A_3 || K_B_3 || K_C_3 || 3)>
<empty> <sig_A> <sig_C>
```

OP_ROTATEKEYVERIFY verifies the ordinary primary signatures using the same ordered signature-to-key matching as OP_CHECKMULTISIGVERIFY. On initial registration, it additionally verifies the rotation signatures of the same m primary signers. These signatures authorize the initial commitment to the entire rotation key group, including the rotation keys of nonparticipating cosigners. The same first-registration checks apply as in the single-signature case, using G and the successor group hash, and then RPK\[G\] is set to that hash.

On subsequent spends, all n current rotation public keys are revealed in their respective public key elements, in the order corresponding to their primary keys. The opcode computes the current group hash and checks that it equals RPK\[G\] and that it does not appear as a key in RPK. The successor group hash must also be absent as a key from RPK and must differ from the current group hash. Each of the m primary signers must also provide a valid rotation signature made with its corresponding previous rotation key. A nonparticipating cosigner must supply an empty rotation signature element and its rotation public key. The rotation keys must be distinct, and their ordering is determined by the primary keys, not by sorting the rotation keys independently.

Every rotation signature commits to the same successor group hash. As in the single-signature case, the signature digest is calculated using the SIGHASH type of its corresponding primary signature. The rotation signatures have no SIGHASH byte of their own.

```
G = HASH256(2 || A || B || C || 3)
next_hash = HASH256(2 || K_A_next || K_B_next || K_C_next || 3)

# For each participating primary key P and its signature sig_P:
sighash_type = sig_P[-1]
sighash_digest = BIP143(..., sighash_type)

rotation_digest = TaggedHash(
    "Bitcoin/RotateKey",
    sighash_digest || G || next_hash
)
```

Each rotation key belongs to its own cosigner; no shared rotation private key is required.

For example, for the three example spends, the state transitions after successful signature and commitment validation are:

```
G1 = HASH256(2 || K_A_1 || K_B_1 || K_C_1 || 3)
G2 = HASH256(2 || K_A_2 || K_B_2 || K_C_2 || 3)
G3 = HASH256(2 || K_A_3 || K_B_3 || K_C_3 || 3)

# First spend
RPK[G] = G1

# Second spend
RPK[G] = G2

# Third spend
RPK[G] = G3
```

Before activation, OP_ROTATEKEYVERIFY is a NOP. OP_CHECKMULTISIGVERIFY consumes the ordinary multisig arguments (including the empty dummy element) and the three OP_2DROP opcodes followed by OP_DROP discard the six rotation-proof elements and the successor hash. In general, an m-of-n multisig requires 2n+1 rotation-related stack elements to be dropped later, using n OP_2DROP opcodes followed by OP_DROP. This construction is not efficient for large multisigs, since all n current rotation public keys must be revealed and m additional signatures must be provided. We can improve the witness size for the first-spend case by removing elements and assuming the elements' purpose following their size and position, but this will not change the fact that in a second spend from an address of a 2-of-20 multisig wallet, 20 rotation public keys will have to be revealed.

Wallets can coordinate future rotation public keys in advance, without sharing their private keys. A quorum can authorize a new group commitment without the consent of nonparticipating cosigners; wallets must therefore verify that the next group includes the intended keys before signing. All rotation keys, including those of nonparticipating cosigners, must be replaced with fresh keys after each spend, since all current rotation public keys are revealed. Wallets must not reuse individual rotation keys across rotations or multisig groups, and must not use primary keys as rotation keys or vice versa. Users should not share the same primary public keys between different multisig wallets.

# Mempool conflict handling

Just as nodes remove conflicting transactions from their mempools when a block spends their inputs, they could remove unconfirmed transactions whose RPK dependencies are invalidated by a newly connected block. For mempool policy, conflicting state transitions for the same RPK entry could be treated analogously to transactions spending the same UTXO, including when evaluating replacements under the node's replace-by-fee policy.

# Downsides

Unlike the UTXO set, which may grow and shrink, the RPK map only grows over time. However, RPK adds only one entry per registered primary key or multisig group; subsequent rotations overwrite its value rather than adding entries. Growth is bounded by transaction and block resource limits, and incurs transaction fees. A possible expiry rule for old entries could be considered, but would need to account for the loss of protection against previously exposed keys. Since nodes do not retain a history of rotation keys, the security of the mechanism also depends on wallets ensuring that each successor rotation key is fresh.

**Pre-signed transactions:** A confirmed key rotation may invalidate previously signed transactions spending other UTXOs associated with the same primary key or multisig group, even if those UTXOs remain unspent. This complicates protocols that rely on long-lived pre-signed transactions, such as timelock-recovery and inheritance mechanisms. However, these mechanism already assume that a pre-signed transaction is invalidated when any of its inputs is spent by a different transaction, so now the assumption will also include a different transaction spending an unrelated UTXO with the same address as one of the inputs.

# Related work

* Gregory Maxwell, Early bitcoin mining and unique addresses (2014) ([Early bitcoin mining and unique addresses](https://bitcointalk.org/index.php?topic=618468.0)): discussion of consensus-enforced restrictions on key/address reuse and the cost of maintaining a growing historical index.

* Key Event Receipt Infrastructure (KERI), Next Key Commitment (Pre-Rotation) ([KID0005 - Next Key Commitment (Pre-Rotation) - Commentary | keri](https://identity.foundation/keri/kids/kid0005Comment.html)): commits to hidden future rotation keys to retain control following compromise of previously exposed signing keys. The KERI specification ([KERI specification](https://trustoverip.github.io/kswg-keri-specification/)) also describes threshold-based key rotation.

* Stewart et al., Committing to quantum resistance: a slow defence for Bitcoin against a fast quantum computing attack (2018) ([Checking your browser - reCAPTCHA](https://pmc.ncbi.nlm.nih.gov/articles/PMC6030263/)): a commit–delay–reveal soft-fork proposal for migrating funds to quantum-resistant signing keys, rather than recurring key rotation.

* Nexus signature chains (https://medium.com/%40NexusOfficial/nexus-io-an-introduction-to-signature-chains-your-personal-blockchain-7c6a2f9b8ba9).

* Wouter van der Linde, Post-quantum blockchain using one-time signature chains (2018) (https://www.cs.ru.nl/masters-theses/2018/W_vd_Linde___Post-quantum_blockchain_using_one-time_signature_chains.pdf), particularly the discussion of long-term addresses and a separate key-hash database.

* BIP 65: OP_CHECKLOCKTIMEVERIFY ([bips/bip-0065.mediawiki at master · bitcoin/bips · GitHub](https://github.com/bitcoin/bips/blob/c1adae92e056679a24d0849d46a9909e5f3cbf93/bip-0065.mediawiki)) and BIP 112: CHECKSEQUENCEVERIFY ([bips/bip-0112.mediawiki at master · bitcoin/bips · GitHub](https://github.com/bitcoin/bips/blob/c1adae92e056679a24d0849d46a9909e5f3cbf93/bip-0112.mediawiki)), as precedents for upgrading reserved NOPs.

I would appreciate feedback on the feasibility of introducing such consensus-level state, potential attack vectors, and whether a simpler construction could achieve the same security guarantees under this threat model.

-------------------------

