# Washstone: secp160k1/192k1 canary wallets for pre-quantum alignment

polus-arcticus | 2026-12-22 12:47:22 UTC | #1

## Washstone: canary wallets on deliberately weak curves, an early warning for an ECC break

**Disclaimer first:** the code, BIP drafts and website for this proposal were written with an AI model (Claude). None of it has been reviewed by a cryptographer or a Bitcoin Core reviewer. The curves are deliberately weak. I'm posting to ask for scrutiny, not to ask anyone to trust it. Washstone is independent of Hashstone, Hashcover and Waystone, though it follows Hashstone's structure so the two can be compared side by side.

## The question it tries to answer

Both the [Waystone](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) and [Hashstone](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835) threads keep returning to one question: *how would we know?* In [#65](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/65) and [#69](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/69) people ask why large holders should be the early warning system, and whether we'd "laugh about the current panic" in three years. In [Waystone #9](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/9) the case for staying put is that secp256k1 has survived 17 years against a "$1 trillion+ bounty".

Today that bounty is implicit, and the first public sign of a break would be someone's stolen coins. Washstone makes the evidence explicit and puts it on the small side.

## Proposal

Add two deliberately weak curves, `secp160k1` and `secp192k1`, to tapscript:

* A 21-byte public key selects secp160k1 and a 25-byte key selects secp192k1, in `CHECKSIG`, `CHECKSIGVERIFY` and `CHECKSIGADD` (BIP342's unknown-key-type hook, the same approach Hashstone uses for 66-byte P-521 keys). No new opcode, leaf version or output type.
* Signatures are BIP340-shaped Schnorr (41 and 48 bytes), with the BIP341 tapscript sighash.
* Each weak signature costs 5x the usual validation weight (measured: libsecp256k1 Schnorr verify 24.5 us, ours 83 us and 100 us on one machine).

Two uses from the same change:

1. **Personal canaries.** Put a weak-curve leaf beside your real leaves, or lock a small amount on its own. If someone else spends it, you learn your curve class is under attack.
2. **A public bounty.** One canonical key per curve, funded by anyone. Whoever solves the discrete log sweeps the pool, so a bigger balance is a bigger prize. The funding output is a P2TR with the BIP341 NUMS internal key and a single `<key> OP_CHECKSIG` leaf.

Generic work factors: about 2^80 for secp160k1, 2^96 for secp192k1, 2^128 for secp256k1.

## What a fallen canary does and doesn't tell us

It is a measurement, not a defence. A brute-force solve of secp160k1 does not mean secp256k1 is broken. Quantum resource estimates for Shor's algorithm grow with curve size, so small curves fall to smaller machines first, which is the useful signal. The alarming case would be a solver publishing a method that is not generic brute force.

It is also opt-in: weak curves only ever protect coins whose owners chose them.

## Status

* Core fork: `secp160k1-secp192k1` branch. Verification uses no OpenSSL, a regtest-only buried deployment, interpreter changes, and unit, differential and functional tests. The full unit suite passes (878 cases), plus an end-to-end functional test with real sighashes.
* Independent Python reference, cross-checked against OpenSSL (keys and ECDSA on both curves), 140 test vectors, and 3,000 randomized differential cases with 0 mismatches against the C++ verifier.
* Two BIP drafts: Schnorr over the two curves, and the tapscript rules (mirroring the structure of Hashstone's P-521 pair).

## Known problems and open questions

* **Declared bounty keys.** The bounty keys are hand-picked x-coordinates, not hash-derived, so nobody can prove the authors don't know a private key. A hash-derived or rigid key (smallest valid x) would be provable. Which should the bounty use?
* **Spending BIP342 upgrade hooks.** Claiming key sizes 21 and 25 uses up upgrade hooks. Is that an acceptable price for canaries?
* **The 5x weight multiplier** is from one machine and an unoptimised verifier. It also means a spend needs at least 200 bytes of witness.
* **Pre-activation risk.** Until activation, 21- and 25-byte keys are anyone-can-spend, so nobody should fund canaries early. No mainnet bounty address is published.
* **Consensus surface.** Two more curves is more consensus code. Is a signet-only version enough? (There is an addendum of non-fork alternatives on the site.)
* **Interpretation.** What would we agree to do if a canary falls?

## Requests

Review of the verification code and the constants above all else, then of the weight rule and the bounty design. Please assume the crypto is wrong until shown otherwise.

* Site: https://bitcoin-washstone.github.io/washstone-website/
* Code: https://github.com/bitcoin-washstone/bitcoin/tree/secp160k1-secp192k1
* BIP drafts (diff against upstream): https://github.com/bitcoin/bips/compare/master...bitcoin-washstone:bips:secp160k1-secp192k1

-------------------------

