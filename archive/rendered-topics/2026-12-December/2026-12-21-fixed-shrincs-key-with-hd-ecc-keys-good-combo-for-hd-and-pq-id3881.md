# Fixed-SHRINCS-key with HD-ECC keys: good combo for HD and PQ?

optout | 2026-12-21 07:30:26 UTC | #1

I've set out to analyze the SHRINCS-with-fixed-key + ECC-with-HD-keys combination, from the perspective of HD features and PQ safety.

Assumptions:

- The outputs are based on P2MR, with two distinct spending leaves (one for SHRINCS, one for ECC), according to the current "Waystone" proposal [1].
- For SHRINCS, the same **fixed** key pair (s, S) is used for all derived addresses.
- The EC used is secp521r1, with a "BIP-32-like" HD derivation (yet to be detailed). I use secp521r1 because the "Waystone" proposal does not allow secp256k1 as a single spending leaf (but the results would apply to secp256k1 as well).

As a basis for comparison, let's consider the "simpler" use cases:

1. secp256k1-only with BIP-32 HD keys, with no address reuse and XPub hygiene (the current bitcoin best practice)
2. SHRINCS-only with a fixed key
3. SHRINCS-only with derived private keys

The interesting questions are:

- Is it possible to use separate, unlinkable addresses for each UTXO, all derived from a single master key?
- Is it possible to generate public keys? This enables watch only wallets, and generation of a (new) receive address without private key access.
- Is the construction safe in the face of broken ECC? ("PQ-safe")
- Can it be used with "small" signatures? (small: non-SHRINCS, under 200 bytes)

None of the three simple use cases offer HD features and "PQ-safety" at once:

| | Unlinkable addresses from one master | Watch-only wallet | PQ-safe | Small signatures |
|---|---|---|---|---|
| 1. secp256k1/BIP-32 | Yes | Yes | No (no PQ spend path) | Yes |
| 2. SHRINCS, fixed key | No (or with salted leaves: Only until spent) | Yes (or with salted leaves: Only a cosmetic "new" address) | Yes | No |
| 3. SHRINCS, derived keys | Yes | No, public keys are not derivable | Yes | No |

The "SHRINCS/fixed + secp521r1/HD" combination, however, satisfies all, with some caveats.

Construction: With a fixed SHRINCS key pair (s, S), an ECC/HD master key pair (xpriv, xpub), and an index i, a P2MR output can be created with two leaves: one SHRINCS with public key S and a derived salt (e.g. HMAC(chaincode, i)), and one ECC, with the derived public key P_i. Without salting, the SHRINCS leaf hash would be constant, and every EC-path spend would reveal it (as the Merkle sibling), linking the spends.

- A series of different addresses can be constructed.

- A party in possession of (S, xpub) can derive all the addresses.

- Outputs must be spent via the PQ-safe SHRINCS leaf, should ECC be compromised.

- For as long as the EC spend path is used, "small" EC signatures are possible.

| | Unlinkable addresses from one master | Watch-only wallet | PQ-safe | Small signatures |
|---|---|---|---|---|
| 4. SHRINCS/fixed + secp521r1/HD | Yes (until spent via PQ) | Yes | Yes (for unexposed coins) | Yes (EC path) |

However, the important caveats are:

- Unlinkability suffers when switching to PQ spend. When the SHRINCS spend path is used, the fixed public key S is revealed, thus spent coins become linkable.
- As the same SHRINCS key is used across coins, the signing state is also reused. This makes state handling more challenging (when stateful signatures are used).
- If ECC becomes broken, and XPub is leaked, all unspent coins derived from that xpub become spendable through the EC spend path (provided EC spends remain valid under consensus).

Other general warnings apply:

- If the XPub is leaked, and S is leaked (e.g. one PQ spend path used), all addresses can be regenerated.
- If the XPub is leaked, and one EC private key is compromised, all EC private keys can be regenerated (non-hardened derivation; no quantum computer needed).
- If ECC is compromised, and an output is being spent via the EC leaf, it is susceptible to mempool attack.
- When the SHRINCS spend path is used, a larger signature has to be used.
- With SHRINCS, if stateful signatures are used, state-management rules apply. Reusing a stateful one-time leaf allows signature forgery.
- When two receives use the same address (e.g. user error), the UTXOs will be linkable.

"N-of-M" multisig is also possible with the combination, in the EC leaf as today (script multisig, or key aggregation where Schnorr is available; more detail needed).

*In conclusion*, the combination preserves the full HD workflow (address derivation, watch-only, unlinkable receiving), combined with a PQ recovery path that protects unspent, unexposed coins. The cost of the PQ path is spend-time linkability through S.

Corrections and additions welcome.

---

Reference: [1] "Waystone: Bitcoin cryptography upgrade proposal" https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789

-------------------------

