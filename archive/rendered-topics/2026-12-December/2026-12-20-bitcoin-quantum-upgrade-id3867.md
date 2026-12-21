# Bitcoin quantum upgrade

Michael18 | 2026-12-20 23:26:40 UTC | #1


---

**Stricter key type restrictions for P2MR**

I’d like to propose a more constrained set of allowed public key types in P2MR (BIP-360) leaves than currently defined in Waystone or Hashstone.

### Proposed allowed key types:

* `secp256k1 + secp521r1`
* `secp256k1 + secp521r1 + SHRINCS`
* `SHRINCS` (standalone)
* `SHRINCS + secp256k1`
* `SHRINCS + secp521r1`

### Explicitly disallowed:

* Standalone `secp256k1`
* Standalone `secp521r1` (P-521)

### Rationale

**1. Standalone secp256k1**
The primary motivation for a new output type is to reduce systemic reliance on 256-bit ECC. Allowing bare `secp256k1` keys inside P2MR reintroduces the same security assumption we are trying to move away from, while also weakening the signaling value of the `bc1z` address prefix.

**2. Standalone secp521r1**
I consider bare P-521 particularly problematic for two reasons:

* **Classical security concentration risk**: If a weakness (or worse, a structured vulnerability) is later found in secp521r1, a large fraction of users who chose it for lower fees and simpler implementation would be exposed. Unlike secp256k1, P-521 has a shorter history of adversarial scrutiny in the Bitcoin context.
* **Limited value against quantum adversaries**: secp521r1 remains fully vulnerable to Shor’s algorithm. The additional classical security margin it provides does not translate into meaningful post-quantum protection. In a quantum break of ECC, both secp256k1 and secp521r1 fall.

**3. Retaining secp256k1 + secp521r1**
While this combination is still not post-quantum, it provides additive classical security (both curves must be broken). It is also significantly more practical in terms of signature size, verification cost, and existing hardware support than any SHRINCS-containing option. This makes it a reasonable transitional choice.

**4. SHRINCS options**
Standalone SHRINCS and the two hybrid variants (`SHRINCS + secp256k1` and `SHRINCS + secp521r1`) should remain available. SHRINCS is currently the only scheme whose security reduces cleanly to the properties of SHA-256, making it the strongest long-term option under both classical and quantum threat models.

### Design goal

The intent is to prevent two failure modes:

1. Indefinite continuation of pure secp256k1 usage inside the new output type.
2. Large-scale migration to pure P-521 driven primarily by fee and implementation convenience.

This set of allowed types is stricter than Waystone (by removing bare P-521) and substantially stricter than Hashstone. I believe it offers a better trade-off between near-term usability and long-term cryptographic resilience.

Feedback welcome.

---

-------------------------

