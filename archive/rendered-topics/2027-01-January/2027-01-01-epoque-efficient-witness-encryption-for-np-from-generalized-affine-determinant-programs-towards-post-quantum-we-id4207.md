# EPOQUE - Efficient Witness Encryption for NP from Generalized Affine Determinant Programs. Towards Post-Quantum WE

nemothenoone | 2027-01-01 22:55:40 UTC | #1

## TL;DR

We recently published **[EPOQUE](https://www.allocinit.xyz/uploads/epoque.pdf)** (“epoch”) – *Efficient Witness Encryption for NP from Generalized Affine Determinant Programs Towards a Post-Quantum Era* – advancing practical witness encryption on three fronts:

* **Efficiency:** EPOQUE reduces the estimated ciphertext size by over 420× compared to [February 2026 AADP paper](https://eprint.iacr.org/2026/175), from approximately 338 TB to 0.80 TB on the same BN254 benchmark. We also provide a preliminary estimate of approximately 2 TB for BLS12-381.
* **Security:** EPOQUE establishes formal conditions under which an entire class of algebraic distinguishers fails in an idealized model. We complement this theoretical result with extensive cryptanalysis of the concrete construction.
* **Post-quantum security:** EPOQUE provides a concrete path towards end-to-end post-quantum witness encryption. Its core construction avoids discrete logarithms and bilinear pairings, allowing us to pursue post-quantum security through integration with hash-based proof systems.

This post is authored by Handan Kılınç Alper.

## Witness Encryption Enhances Bitcoin PIPEs v2

Witness encryption (WE) lets you lock a secret — such as a Bitcoin signing key — behind any verifiable computational statement, so only someone with a valid cryptographic proof can decrypt it.

Applied to Bitcoin, this allows us to enforce computational conditions on access to a signing key while Bitcoin itself continues to verify an ordinary signature.

This is the central idea behind [Bitcoin PIPEs v2](https://eprint.iacr.org/2026/186), enabling complex spending conditions on Bitcoin without introducing new opcodes or requiring consensus changes. See our previous [post](https://delvingbitcoin.org/t/bitcoin-pipes-v2/2249) to see how it enhances Bitcoin’s functionality.

Two of the main obstacles to realizing this approach have been the efficiency and security of witness encryption. EPOQUE advances both.

## **Security of EPOQUE**

Following the publication of our [previous construction](https://eprint.iacr.org/2026/175) in February 2026, we launched an open cryptanalysis challenge that uncovered structural algebraic attacks against both our construction and its predecessor.

These findings motivated a broader investigation into whether we could establish formal security guarantees against entire classes of algebraic distinguishers.

**What can we prove?**

In EPOQUE, we introduce an idealized model capturing a class of algebraic distinguishers that exploit the structure of the underlying construction.

Within this model, we establish sufficient conditions under which every distinguisher belonging to this class fails. The formal result is presented in Theorem 5 and Appendix E of the paper.

**What security do we conjecture?**

For Bitcoin applications, we are particularly interested in *extractable security*.

We conjecture extractable security for the proposed construction and support this conjecture through an analysis of several attack families, including:

* Tensor-flattening and commutator attacks.
* MinRank-based attacks.
* Correlated-span attacks.
* Linearization attacks.
* Gröbner basis attacks.

For the proposed parameters, we conjecture that recovering the encrypted message without a witness requires at least $2^{100}$ field operations.

## **Ciphertext size estimates for classical and post-quantum variants**

One of the particularly interesting outcomes of this research is that the changes motivated by security considerations also enabled substantial improvements in efficiency.

| Construction | SNARK verifier | Estimated ciphertext size |
|----|----|----|
| AADP (February 2026 version) | BN254 | 338 TB |
| EPOQUE | BN254 | 0.80 TB |
| EPOQUE | BLS12-381 | \~2 TB |
| EPOQUE — post-quantum candidate | Spartan + WHIR + Poseidon | \~390 TB (preliminary) |

Importantly, these ciphertexts are stored and processed off-chain. Their size does not translate into additional Bitcoin block space or computational overhead for full nodes validating the resulting spend.

A major contributor to this improvement is the Homogeneous Quadratic Arithmetic Program (HQAP) transformation, which allows us to represent a large arithmetic constraint system using a substantially smaller number of hidden evaluations.

This transformation simultaneously addresses the circuit sparsity exploited by earlier attacks and reduces the amount of information that must be encoded into a ciphertext.

We retain BN254 for direct comparison with our previous construction. Given recent concerns regarding its security margin, we also provide an estimate for BLS12-381.

The security of the resulting application additionally depends on the soundness of the underlying SNARK.

## **Towards post-quantum witness encryption**

The reliance on pairings in our classical instantiations comes from the SNARK verifier. In Section 7, we outline a hash-based alternative that takes advantage of a WE decryptor's ability to tolerate longer proving times in exchange for smaller proofs, targeting proof sizes below 20 KB.

Interestingly, **our preliminary post-quantum ciphertext estimate is already comparable to where our classical construction stood in February 2026.** Whether similar efficiency improvements can be achieved in the post-quantum setting remains an open research question.

Establishing end-to-end post-quantum security will additionally require confidence in the underlying WE assumptions against quantum adversaries.

## **Implications for Bitcoin PIPEs v2**

Bitcoin PIPEs v2 was designed to be modular with respect to its underlying witness encryption scheme. EPOQUE can therefore be integrated into the existing architecture without fundamentally redesigning higher-level protocols, including Bitcoin PIPEs Vaults. This modularity is particularly relevant given the pace at which witness encryption research is progressing. Improvements in the underlying cryptography can benefit Bitcoin applications independently of changes to Bitcoin consensus.

The post-quantum direction is also relevant to ongoing discussions around Bitcoin's cryptographic migration. Even if Bitcoin adopts post-quantum signatures, applications built around additional cryptographic primitives will need to address their own quantum security assumptions. EPOQUE explores how witness encryption could remain a viable building block in such an environment.

## **Ongoing Research**

One of our main research priorities is developing a fully post-quantum instantiation of EPOQUE and establishing stronger security guarantees against quantum adversaries. This is particularly relevant to Bitcoin's ongoing discussions around cryptographic migration. **A post-quantum signature scheme alone cannot protect a signing key encrypted using a quantum-vulnerable encryption scheme.**

Our ongoing research focuses on three complementary directions.

* **Post-quantum security.** Developing a deeper understanding of the security of EPOQUE's underlying algebraic assumptions against quantum adversaries.
* **Post-quantum efficiency.** Optimizing hash-based proof systems specifically for witness encryption and further reducing ciphertext sizes.
* **Stronger security guarantees.** Extending our theoretical results towards practical parameter ranges and strengthening the security foundations of the construction.

We welcome independent scrutiny and feedback from the Bitcoin and cryptography research communities.

-------------------------

