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

moonsettler | 2026-12-21 15:51:17 UTC | #2

I think secp256k1 + SHRINCS is better than "salting", because it adds a layer of protection against footguns related to the stateful spend paths and also masks the reuse of the SHRINCS pub until that path is opened.

The secp256k1 leaf should be guarded by an additional hash-lock (gating but not binding) for a fully PQ script under the usual security assumptions about privacy of details and public keys.

-------------------------

shesek | 2026-12-22 02:52:00 UTC | #3

[quote="optout, post:1, topic:3881"]
Unlinkability suffers when switching to PQ spend. When the SHRINCS spend path is used, the fixed public key S is revealed, thus spent coins become linkable. \[...\]

With SHRINCS, if stateful signatures are used, state-management rules apply. Reusing a stateful one-time leaf allows signature forgery.

[/quote]

If Q day approaches and since coins are going to be linked anyway, it seems reasonable for users to sweep all their coins into a new wallet with no EC-only spend paths.

However as you note there's a reuse footgun with the SHRINCS stateful path (that applies for same-tx cross-input sigs too), and there's also going to be a considerable fee cost for the SHRINCS signatures (esp with stateless, but stateful too).

There's an interesting proposal by @JeremyRubin that can help avoid cross-input reuse as well as reduce signature sizes and costs, by enabling a single signature to authorize multiple inputs. It's available here: [Scoped Authorization Delegation for P2MR](https://jeremyrubin.github.io/regscript/guide/text/scoped-authorization-delegation.html).

> **Motivation**
>
> Several outputs can share a signing policy and still require distinct input digests. That can mean repeating a large post-quantum signature for each input, or using a separate one-time key for each signature. The creator of a new output can instead let it follow a spend from an existing tree. The delegation leaf fixes which subtree can authorize the spend. Merely showing that subtree as a sibling in a control block does not prove that the source spent through it.

Historically cross-input sig sharing was frowned upon because it incentivizes address reuse. But maybe worth reconsidering for PQC world?

-------------------------

optout | 2026-12-22 05:22:58 UTC | #4

[quote="moonsettler, post:2, topic:3881"]
The secp256k1 leaf should be guarded by an additional hash-lock (gating but not binding) for a fully PQ script under the usual security assumptions about privacy of details and public keys.
[/quote]

The point is that the construction should be such that:
- an EC spend does not reveal any info shared across all derived addresses, as that would make them linkable once spent via EC (in the script tree constructions sibling script hashes are revealed as well)
- A watch-only wallet is possible, so a wallet in the possession of public keys can construct all addresses, all script hashes.

This is possible with salting, and probably by other hashing or hash-lock mechanisms as well.

-------------------------

optout | 2026-12-22 05:29:29 UTC | #5

[quote="shesek, post:3, topic:3881"]
If Q day approaches and since coins are going to be linked anyway, it seems reasonable for users to sweep all their coins into a new wallet with no EC-only spend paths.
[/quote]

In the setup I've described, the SHRINCS path is there mostly as a fallback, and the EC path is used (due to the HD features and/or lower fee). The SHRINCS path is there for the case of an EC doom day, to give a safe migration option should that happen.

I agree that in such a scenario, when most/all UTXOs are to be migrated, and they will be linked anyway, cross-input signature aggregation makes a lot of sense.

-------------------------

moonsettler | 2026-12-22 13:34:32 UTC | #6

[quote="optout, post:4, topic:3881"]
The point is that the construction should be such that:

* an EC spend does not reveal any info shared across all derived addresses, as that would make them linkable once spent via EC (in the script tree constructions sibling script hashes are revealed as well)
* A watch-only wallet is possible, so a wallet in the possession of public keys can construct all addresses, all script hashes.
[/quote]

Agreed and the logistics are a bit uncomfortable, but yes, it's possible within sane limits. The read only wallet only needs to hold the indexed hash book.

#### Scenario 1.

I'm thinking about a 3 device setup where 1 is amnesiac and only participates in the setup. 1 holds the secrets and has a very narrow interface and is not trusted with seed derivation or address generation, and 1 like a traditional phone wallet.

You have to verify the seed entropy you have to verify the xpub/spub derivation, and ofc you need to generate a few thousand fuses. An offline amnesiac PC running opensource code can do that (even a seedsigner style mini PC). The hww would be able to derive the secrets from the seed ofc.

This construction is less convenient somewhat (once) but significantly more secure.

#### Scenario 2.

If you were to be able to trust a phone app with forgetting secrets, then you could also export an xpriv for the hash-lock generation and use the hww as your primary trusted device and generate the hash book on the phone and not persist the xpriv. That's an option, I'm not sure it's worth it, but it does protect from post-setup hacks / exploits / malware / forensic search.

-------------------------

