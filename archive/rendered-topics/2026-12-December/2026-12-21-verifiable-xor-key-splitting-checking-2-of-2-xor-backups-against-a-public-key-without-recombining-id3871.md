# Verifiable XOR key splitting: checking 2-of-2 XOR backups against a public key without recombining

hatgit | 2026-12-21 05:26:05 UTC | #1

I've written a paper and created an app demonstrating a way for two custodians of XOR backup shares to check their own share against a known public key Q, with the shares kept apart.

- A public proof shows that the committed shares K and X satisfy K⊕X = log_G Q. It's tied to a proof that the dealer knows the scalar behind Q, which rules out a key nobody can spend.
- Each holder checks a private opening of their own share. The exact profile (~1.2 KB proof) also blocks a residue trick where a dealer proves with k+n but hands out k.
- The same circuit works for XOR shares of BIP-39 entropy against a committed value. This differs from Seed XOR, which has no check before recovery, and from SLIP-39, which only checks the secret after reconstruction.

**Paper:** attached
**Code, Python verifier and test vectors:** https://github.com/hatgit/HatXOR
**Interactive lab:** https://hatxor.stevenhatzakis.com

:warning: The lab and code are research demonstrations only and not for production use. Never enter real wallet material or fund any of the examples.

Feedback is welcome, especially an independent implementation from the spec and real-world cases where people back up keys by XOR at the scalar level.

-------------------------

