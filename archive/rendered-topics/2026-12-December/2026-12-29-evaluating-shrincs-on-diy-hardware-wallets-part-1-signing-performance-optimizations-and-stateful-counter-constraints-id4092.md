# Evaluating SHRINCS on DIY Hardware Wallets (Part 1): Signing Performance, Optimizations, and Stateful Counter Constraints

joaozinhom | 2026-12-29 22:09:09 UTC | #1

Hi all,

I built a small research POC to test whether SHRINCS is practical on an air-gapped signer without a secure element. I used the Kendryte K210 (dual-core RV64 at 400 MHz, 6 MiB SRAM + 2 MiB AI SRAM, hardware SHA-256/AES), the chip used by Krux, a codebase I actively contribute to. Other MCUs (e.g. ESP32) are a planned follow-up.

Repo: https://github.com/joaozinhom/POC-shrincs (contributions welcome).

Disclaimer: SHRINCS is an unaudited draft with no peer-reviewed security analysis and no Bitcoin consensus rule. This is research code. Do not use it with real funds.

### Research questions

| RQ | Question |
|----|----|
| RQ1 | What do SHRINCS keygen, signing, and verification cost on a K210-class device? |
| RQ2 | How much do hardware hashing, caching, and hypertree pruning help, and at what cost? |
| RQ3 | How can an amnesic signer without a secure element manage stateful signing, and why must stateful mode be tied to a single physical device? |

### Methodology

No wallet UI is involved. One freestanding C99 core (\~69 KB: \~28 KB code, \~41 KB static RAM) runs in two environments:

1. **Renode 1.17.1 K210 emulator** (custom C# models of SHA-256, AES, SPI flash): the bare-metal binary gives exact retired instructions (`minstret`) and SHA-256 compression counts. Every signature matches the pinned reference `impl/shrincs.py` (`sha256: 37fd6d8a...`) byte for byte.
2. **Physical Yahboom K210**: the same core as a MicroPython native module (`modshrincs`), timed on-device with `time.ticks_ms()` around the native calls.

Emulator times are estimates: `minstret` / 400 MHz at 1.0 to 1.5 CPI. They are not calibrated against silicon (`mcycle` capture is pending). I also built a non-normative SHRINCS + P-521 hybrid (ECDSA `secp521r1`, SHA-512; the draft defines no hybrid format) to cross-check CPU-bound estimates against real hardware.

### RQ1: Baseline

Emulator, HW SHA with `quick_init`, no cache, no pruning. Stateful trees: `BXMSS-8` (256 leaves, 660 B) and `UXMSS-7` (8 leaves, 548 to 644 B); stateless SLH-DSA fallback is 5,777 B.

| Operation | Size | `minstret` | SHA compressions | Est. @ 400 MHz |
|----|----|----|----|----|
| Keygen BXMSS-8 | 82 B sk / 48 B pk | 739,284,784 | 845,309 | 1.85 to 2.77 s |
| Keygen UXMSS-7 | 82 B sk / 48 B pk | 514,500,203 | 588,381 | 1.29 to 1.93 s |
| Stateful sign BXMSS-8 | 660 B | 231,961,037 | 265,235 | 0.58 to 0.87 s |
| Stateless sign | 5,777 B | 3,029,213,251 | 3,398,038 | 7.57 to 11.36 s |
| Verify stateful | 660 B | 448,080 | 513 | 1.1 to 1.7 ms |
| Verify stateless | 5,777 B | 2,639,051 | 2,984 | 6.6 to 9.9 ms |

Memory is not a bottleneck: \~69 KB fits easily in 6 MiB (`BXMSS-20` cached, \~32 MiB, would not).

**Physical Yahboom** (on-device `time.ticks_ms()` around native calls; firmware still calls `sha256_init()` per hash):

| Operation | Measured | Notes |
|----|----|----|
| Keygen BXMSS-8 + P-521 (unpruned, 256 leaves) | 10.505 s | includes P-521 keygen (\~0.1 s in emulator) and 8,176 B tree cache; excludes flash state init |
| Stateful sign BXMSS-8 (cached) | 7 ms | sign only; excludes flash commit and self-verify (emulator 2.5 to 3.8 ms) |
| Stateful + P-521 hybrid | 911 ms sign / 1.024 s verify | \~904 ms P-521 sign delta; verify is SHRINCS + P-521 (emulator P-521: 0.57 to 0.86 s / 0.66 to 0.99 s) |
| Stateless sign (SLH-DSA fallback) | 40.473 s | sign only (5,777 B sig); emulator `quick_init` est. 7.57 to 11.36 s |
| Stateless + P-521 hybrid | 41.366 s sign / 1.056 s verify | \~893 ms P-521 sign delta; verify is +32 ms over stateful hybrid |

P-521 uses no hardware SHA, and its sign/verify times on the board (\~0.90 s sign, \~1.02 s verify) match the emulator at roughly 1.55 to 1.6 CPI, just above the assumed 1.0 to 1.5 window, so that window is slightly optimistic. For SHRINCS, unpruned BXMSS-8 + P-521 keygen is 10.505 s on the board vs 1.85 to 2.77 s (SHRINCS only) in the emulator, and stateless signing is 40.473 s vs 7.57 to 11.36 s (roughly the same \~3.9x stateless-to-keygen ratio as the emulator's 4.1x). The `sha256_init()` delay (below, \~4.2 s for keygen and \~16.9 s for stateless signing) explains roughly half of the gap in both cases; the rest is presumably bus and FIFO wait states, higher CPI, and throttled LCD progress redraws. Cached stateful signing takes 7 ms on the board (vs 2.5 to 3.8 ms in the emulator). Millisecond `ticks_ms()` timing on one board is still not a `mcycle` calibration.

### RQ2: Optimizations

Three things dominate: (1) uncached stateful signing rebuilds all 256 WOTS+C leaves for the auth path; (2) keygen is dominated by the top hypertree layer (layer 4, height 9, 512 WOTS-TW leaves; \~98% on UXMSS-7); (3) hashes are short (102 to 646 B, 2 to 11 blocks) and `F` dominates, so per-call overhead matters more than throughput.

**1. HW vs software SHA-256** (emulator `minstret`, an upper bound since bus and FIFO latency are hidden):

| Workload | Input | Iters | SW\* | HW `quick_init` | Ratio |
|----|----|----|----|----|----|
| `F` (with wrapper) | 102 B | 16 | 188,611 | 34,260 | 5.5x |
| `H` | 118 B | 16 | 172,643 | 18,165 | 9.5x |
| `T_sf` (32 chains) | 598 B | 4 | 207,291 | 20,513 | 10.1x |
| `T_sl` (35 chains) | 646 B | 4 | 227,567 | 22,269 | 10.2x |

\* Both SW and HW hash the full input from the initial SHA-256 IV (no cached `pk_seed || 48 zero bytes` midstate), because the K210 SDK SHA driver exposes no input chaining-state register to load a midstate. A midstate-cached software SHA-256 would cut `F` and `H` from 2 blocks to 1.

SDK pitfall (from reading `kendryte-standalone-sdk`, not yet measured): `sha256_init()` resets the peripheral each call via `sysctl_reset()` with `usleep(10)`. The emulator uses `quick_init`; the firmware does not yet. At 10 us per call, BXMSS-8 keygen (\~419k calls) would sleep \~4.2 s, and stateless signing (\~1.69M calls) \~16.9 s. Next I will benchmark `quick_init` against software SHA with a cached `pk_seed || 48 zero bytes` midstate (`F` and `H` drop from 2 blocks to 1).

**2. Public tree cache (BXMSS-8):** 511 nodes take 8,176 B of RAM (8,160 B below the root). It holds no secrets, is not state, and can be rebuilt from the secret key and checked against `sf_root`.

**3. Smaller tree + top-layer pruning** ([Davidson](https://github.com/Davidson-Souza)'s proposal, tested in the emulator): prune layer 4 to one real leaf (leaf 0, with the 9 auth-path siblings replaced by deterministic surrogates) and use `UXMSS-7`. Stateless signing then grinds `R` until the top index hits leaf 0 (\~512 expected tries; 730 here). The 5,777 B signature still verifies with unmodified `impl/shrincs.py`.

**Results** (emulator, `quick_init`, 400 MHz at 1.0 to 1.5 CPI; speedups vs the matching baseline):

| Profile | Extra RAM | Keygen | Stateful sign | Stateless sign |
|----|----|----|----|----|
| BXMSS-8, uncached | 0 | 1.85 to 2.77 s | 0.58 to 0.87 s | 7.57 to 11.36 s |
| BXMSS-8 + cache | 8,176 B | 1.85 to 2.77 s | 2.5 to 3.8 ms (\~232x) | 7.57 to 11.36 s |
| UXMSS-7, uncached | 0 | 1.29 to 1.93 s | not measured | 7.57 to 11.36 s |
| Pruned top-1 + UXMSS-7 | 0 | 21 to 31 ms (\~62x vs UXMSS-7, \~89x vs BXMSS-8) | 18 to 29 ms (\~31x vs BXMSS-8; different tree size) | 6.31 to 9.47 s (1.20x) |

Pruned profile detail: keygen 8,305,343 `minstret` / 9,454 compressions; stateful sign 7.3M to 7.8M `minstret` / \~8.4k to 8.9k compressions (548 to 644 B); stateless 2,524,583,444 `minstret` / 2,821,607 compressions; verify unchanged. All signatures verify against `impl/shrincs.py`.

Pruning alone cuts UXMSS-7 keygen \~62x (\~89x combined with shrinking the stateful tree from BXMSS-8 to UXMSS-7), while cutting stateless signing by only \~17% (skipping the 511 layer-4 siblings; FORS and the four lower layers still dominate). Trade-offs:

1. **Capacity:** stateless hypertree leaves drop 512x (`2^45` to `2^36`), pushing the safe stateless signing budget well below the draft's `2^40` target (keeping the same FORS collision margin implies a proportional \~512x drop, to roughly `2^31`).
2. **Fingerprinting:** pruned keys always use leaf 0 on layer 4, which is identifiable on-chain on stateless spends (the public key and stateful signatures do not expose layer 4).
3. **Backup:** the pruning policy must be stored to regenerate the key from the 48 B seed (`sf_structure` in the 82 B secret key covers only the stateful tree).

### RQ3: Stateful signing on an amnesic signer without a secure element

The cryptography operations fits on a K210. The state rules do not.

The draft requires the counter to be committed before signing (Store-then-Sign), never decremented, never backed up or restored, and kept in rollback-resistant storage. That conflicts with an amnesic air-gapped signer with no secure element in two ways:

1. **No hardware rollback protection:** the K210 has only SPI flash and an SD card, and Krux is normally used amnesically (keys are loaded per session, not permanently bound to the board). The POC uses A/B slots with a monotonic generation counter and SHA-256 check to survive torn writes, but cloning an SD card or flash and replaying old state defeats it. Leaf reuse is practical to exploit: with two signatures on one WOTS+C leaf, I forged a fresh-message signature in \~`2^26` `H_grind` calls (\~`2^27` compressions) on a lucky pair (best of 400 pairs: \~`7.9e7` calls, \~62 s in single-thread Python), and a median of \~`2^38` compressions for a random pair. Because of this, stateful mode stays research-only in the POC, and restored or imported keys are forced to stateless-only.
2. **Single-device lock-in from the protocol rules:** even on hardware with rollback protection, the "never back up or export the counter" rule ties stateful signing to one physical device. Two devices cannot share one key because counters cannot be synced safely offline, so spare signers are impractical. A seed restores only the stateless path, meaning device loss permanently pushes the user to 5.7 KB signatures and removes the size benefit.

If binding stateful signing to a single physical device is an intentional trade-off, the draft should say so explicitly. If not, I would like to understand why the protocol requires it and hear designs that avoid it.

### Next steps

This post is only the first part of a broader, ongoing research effort. Beyond measuring `quick_init` vs software SHA-256 with cached midstate on physical hardware, I am starting to explore three directions:

1. **Hardened per-address derivation (BIP-32 style) paired with aggressive pruning:** deriving independent SHRINCS subkeys from a single mnemonic (private-to-private) so typical users rarely reuse a key, which allows much smaller stateful trees and much more aggressive stateless hypertree pruning (combined with caching trade-offs). This does not solve the watch-only `xpub` UX gap (fresh receive addresses still require the mnemonic/signer), but it may significantly reduce keygen/signing cost and narrow the practical state problem mainly to heavy address reusers such as exchanges and Lightning nodes. I am still at the very beginning of working on this and am not ready to discuss or defend the design in detail yet, so I plan to cover it properly in a follow-up post once I have working code and numbers.
2. Explore encrypted external state with device binding, monotonic checks, or skip-ahead on restore (encryption alone does not stop rollback).
3. Make tree shape, depth, cache, and pruning configurable; repeat on other chips (e.g. ESP32).

### Questions

1. Is there a hardware-backed monotonic counter design a small air-gapped signer could realistically ship to satisfy the state rules?
2. Are official test vectors planned? They are still TODO, so my parity check is only as good as `impl/shrincs.py`.
3. Is "no backup of state" absolute? Would a restore with a safe counter skip-ahead, or disjoint leaf ranges per device, be acceptable for two or more devices sharing one key in stateful mode?

-------------------------

liamjackson | 2026-12-30 14:02:13 UTC | #2

The minstret-based estimates make sense, though I'm curious how the CPI assumption holds up once mcycle capture lands. Tying stateful mode to one physical device is the part that keeps nagging at me, since a lost or dead unit seems hard to recover from. For comparison, I was looking at [Trezor Safe 3 Solar Gold Review: Crypto Hardware Wallet with Secure Element](https://ratethepick.com/product/trezor-safe-3-crypto-hardware-wallet-solar-gold) to see how kits with a secure element frame it.

-------------------------

