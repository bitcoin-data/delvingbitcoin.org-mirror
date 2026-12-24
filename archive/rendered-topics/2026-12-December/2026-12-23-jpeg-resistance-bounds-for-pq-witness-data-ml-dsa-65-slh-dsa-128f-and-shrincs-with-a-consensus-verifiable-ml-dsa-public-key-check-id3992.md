# JPEG-resistance bounds for PQ witness data: ML-DSA-65, SLH-DSA-128f and SHRINCS, with a consensus-verifiable ML-DSA public-key check

BlockSavvy | 2026-12-23 16:23:20 UTC | #1


If post-quantum witness bytes get a discount, valid PQ signatures can carry arbitrary data cheaply. Ethan Heilman raised this on Delving (#1584). Below are reference-verified lower and upper bounds on that capacity for ML-DSA-65 (FIPS 204), SLH-DSA-SHA2-128f (FIPS 205) and SHRINCS (draft BIP-363), plus three mitigations with measured overhead.

Full writeup, receipts and caveats: https://github.com/BlockSavvy/QRCLib/blob/d7f23ba008b911f2b7d8034198b276326603c90a/docs/jpeg-resistance-bounds.md
Lab pages: https://pqcl.aiya.sh

Run: `2026-12-23-0620-jpeg-resistance-v5`. Status: `CONFIRMED`, full claim level, all three independent fresh-context reviewers confirmed it. Research-only; none of this is a consensus proposal or production code.

## Setup

- Capacity is measured **per fixed public key, per signature**, in bytes of arbitrary payload that decode from an otherwise valid signature.
- Two attacker models are kept apart throughout:
  - **Malicious key holder:** controls key generation and can pick degenerate keys.
  - **Compliant signer:** follows the signing spec and its determinism rules.
- Every stored candidate verifies under a reference implementation (pyca/cryptography 51.0.1, Go 1.27.3 `crypto/mldsa`, slh-dsa 0.2.5, OpenSSL 3.5.10, SHRINCS pinned at `SHRINCS/shrincs-bip` commit `72c56c18`).
- Stuffed signatures are **publicly decodable**. No stealth or covertness is claimed.

## Capacity table

| Scheme (signature size) | Model and regime | Verified lower bound | bits / sig byte | Analytical upper bound |
|---|---|---:|---:|---:|
| ML-DSA-65 (3,309 B) | Honest key `R_0` | 1,759 B | 4.253 | `UB_0(0)` 3,199 / `UB_{0,z}(0)` 3,171 B |
| ML-DSA-65 | Honest key `L_0(k=0)` | 1,820 B | 4.400 | 3,199 / 3,171 B |
| ML-DSA-65 | Honest key `L_0(k=4)` | 2,076 B | 5.019 | 3,200 / 3,172 B |
| ML-DSA-65 | Honest key `L_0(k=8)` | 2,114 B | 5.111 | 3,200 / 3,172 B |
| ML-DSA-65 | Honest key `L_0(k=12)` | 2,127 B | 5.142 | 3,201 / 3,173 B |
| ML-DSA-65 | Honest key `L_0(k=16)` | 2,136 B | 5.164 | 3,201 / 3,173 B |
| ML-DSA-65 | Malicious key `R_4` (not flagged by M-B) | 2,911 B | 7.038 | `UB_z` 3,199 B |
| ML-DSA-65 | Malicious key `R_5` (`s1 = 0`) | 3,199 B | 7.734 | **3,199 B (tight on the z-plane)** |
| SLH-DSA-SHA2-128f (17,088 B) | Malicious key holder | 16,480 B | 7.715 | **16,480 B (tight)** |
| SHRINCS stateless (5,777 B) | Malicious key holder | 5,072 B | 7.024 | **5,072 B (tight)** |
| SHRINCS stateful d=1 (548 B) | Compliant signer | 0 B free-choice (grind-only) | 0.000 | grind-only |
| SHRINCS stateful d=1 | Malicious key holder, `R` only | 16 B | 0.234 | `UB_sf(1)` 17 B |
| SHRINCS stateful d=1 | Malicious key holder, `R` + counter rank | 17 B | 0.248 | **`UB_sf(1)` 17 B** |

`k` is the bin-retry exponent (at most `2^k` expected bin trials). KeyGen public-key fields are separate, one-time channels: ML-DSA-65 `rho` 32 B, SHRINCS `pk_seed` 16 B.

## Prior work on stateful SHRINCS

The stateful SHRINCS rows independently verify what **shrincs.review** published on 2026-12-12/13: the WOTS+C constant-sum analysis, `p_240 = 0.0152263`, `E[K] = 997.87` valid counters, the non-minimal counter-rank channel, and the 128-bit `R`. What this run adds is 20 stored, reference-verified 17 B candidates, a 400-decoy null-test family for that row, the compliant-signer vs malicious-key split (0 B vs 16 B / 17 B), and a single bits-per-signature-byte comparison across all three schemes. The reference is pinned to `SHRINCS/shrincs-bip` commit `72c56c18`.

`UB_sf(1) = 17 B` is an expected-count bound. A particular fixed leaf can reach 18 B.

## Analytical bounds and the open gap

- `UB_z = 3,199 B`: the FIPS 204 `z`-field range count.
- `UB_0(k) = floor((H_z + k)/8)`: general decoder, under ROM + MSIS.
- `UB_{0,z}(k) = floor((H_z - log2(|C|) + k)/8)`: decoders that read only `z`.

These bounds are lab derivations, first written in an earlier lab run. Their stateful SHRINCS inputs come from shrincs.review. None of them is claimed as new.

**Open question (D2):** for an honest ML-DSA-65 key, the best construction found reaches `L_0(16) = 2,136 B`, while the analytical bound is `UB_{0,z}(16) = 3,173 B`. That leaves a **1,037 B gap** (1,065 B to `UB_0(16) = 3,201 B`). Is the true honest-key capacity closer to 2,136 B, or can a construction get near 3,173 B? I'd welcome attacks on either side.

## Mitigations

| Mitigation | Who enforces it | Consensus-verifiable? | vs malicious key holder | vs compliant signer |
|---|---|---|---|---|
| M-A deterministic signing | Signer / wallet policy | No | 0 B reduction | Removes signer-chosen `rnd` / `opt_rand` |
| M-B ML-DSA `pk` `t1` check (margin 2) | Any verifier | **Yes, from `pk` alone** | Flags 200/200 `R_5` keys, 0/200 `R_0` false positives; caps unflagged capacity at `R_4 = 2,911 B` (**-288 B**) | 0% false positives |
| M-C SHRINCS stateful determinism | Spec | Partial (constant-sum only) | Keeps 16 B / 17 B | 0 B free-choice |

M-B rejects a public key if `max(min(t1_i, 1023 - t1_i)) <= 2`. It costs 0.114 ms median per check (N = 600) and adds 0 witness bytes. It catches the degenerate `s1 = 0` key, which Bas Westerbaan (bitcoin-dev, 2025) already noted is easy to detect from a `t` with small coefficients. It does **not** flag `R_1..R_4`, so the residual malicious-key capacity stays at 2,911 B.

Deterministic signing (M-A) does nothing against a malicious key holder. FIPS 204 Section 3.4 also warns that deterministic signing needs extra care against fault and side-channel attacks.

## Verification

- 254 stored candidates in 14 bundles (239 distinct); the independent reproduction re-verified and decoded 254/254.
- 2,104/2,104 independently tampered inputs rejected.
- 20/20 Go 1.27.3 deterministic signatures match an independent OpenSSL 3.5.10 deterministic signer byte-for-byte.
- Null test: 9 families x 400 decoys, 0/3,600 passed, p = 0.0002777. A fresh-seed re-run also gave 0/3,600.
- Frozen preregistration and gate files stayed byte-identical through the run. The standalone checker passes.

## Lineage

An earlier lab run (v2) was `CONFIRMED_PARTIAL` and reported the ML-DSA-65 1,759 B / 3,199 B and SLH-DSA 16,480 B figures. Two later runs (v3, v4) ended `CONFIRMED_PARTIAL` on record and credit issues and are archived, not rescued. v5 is a fresh run that fixed those issues from the preregistration onward.

## Other credits

Herman Galteland and Kristian Gjøsteen, ePrint 2019/574 (subliminal channels in post-quantum signatures); ePrint 2025/1241 (public-key linting for ML-KEM and ML-DSA, covering `rho` and the matrix `A`, not the `t1` check); NIST FIPS 204 and 205; Ethan Heilman (Delving #1584); the SHRINCS and BIP-360 authors; Idrassi (ePrint 2026/053); m00dy.sh (2025).

## Caveats

- Public keys are not checked by standard verifiers unless a check like M-B is adopted.
- Empirical honest-key constructions are measured up to `k <= 16`.
- Only signature fields and KeyGen public-key fields are measured.
- SHRINCS and BIP-360 are drafts, and the witness-discount setting is hypothetical.

-------------------------

