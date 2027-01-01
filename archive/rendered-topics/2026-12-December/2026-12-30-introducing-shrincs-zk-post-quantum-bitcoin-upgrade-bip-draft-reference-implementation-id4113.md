# Introducing SHRINCS-ZK: Post-Quantum Bitcoin Upgrade (BIP Draft & Reference Implementation)

sku31 | 2026-12-30 21:36:50 UTC | #1




### **Khalil brahim chergui** <cherguikhalilibrahim@gmail.com>

### 

| 22:18 (il y a 12 minutes) |  |  |
|---:|---:|---:|
|  |  |  |


| À bitcoindev | ![](upload://co84kRo5eefwC6rrqw6AdrITTvv.gif) |
|----|----|

Hello

I am reaching out to introduce SHRINCS-ZK, an open-source post-quantum upgrade proposal for the Bitcoin protocol, and to share our technical repository for your review and feedback.

SHRINCS-ZK proposes a native SegWit v2 output type (P2MR, Pay-to-Merkle-Root) that replaces quantum-vulnerable elliptic curve cryptography (ECDSA and Schnorr) with strictly hash-based primitives built on Bitcoin's battle-tested double-SHA256.

Key technical highlights include:

1. Hybrid 48-Byte Public Key: Combines a 24B stateful XMSS Merkle root for compact everyday signing with a 24B stateless SLH-DSA fallback for safe wallet recovery.
2. Native SHA-256d Primitives: Requires zero new cryptographic hardness assumptions beyond double-SHA256.
3. Succinct ZK-Proof Layer: Uses a FRI-based Zero-Knowledge proof (Fiat-Shamir commitment) to enable signature aggregation and reduce on-chain witness size.
4. Break-Even Witness Economics: Stateful signing paths range from 548 to 4,615 bytes to maintain fee parity while delivering end-to-end quantum resistance.

The repository includes the full BIP draft specification, a Python reference implementation (shrincs_p2mr), an end-to-end spend flow demo, and a 44-case automated test suite:
https://www.google.com/url?q=https://github.com/Sku31/The-SHRINCS-ZK-solution&source=gmail&ust=1798751736025000&sa=E

I would welcome the opportunity to walk you through the architecture and discuss potential collaboration, peer review, or integration with Bitcoin L2s and ZK-rollups. Please let me know if you are available for a brief technical call in the coming days.

Best regards,
Chergui Khalil Brahim
Founder, Kaizen Tokens Labs
Oran, Algeria
Email: [cherguikhalilibrahim@gmail.com](mailto:cherguikhalilibrahim@gmail.com)
Phone: [+213 771 68 83 49](tel:+213%20771%2068%2083%2049)

-------------------------

Satoshi1-lang | 2027-01-01 11:46:36 UTC | #2

I'll look into it I'll have to see how it fit's into it

-------------------------

