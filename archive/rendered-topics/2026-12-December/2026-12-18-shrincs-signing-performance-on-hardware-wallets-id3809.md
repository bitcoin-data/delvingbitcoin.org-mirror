# SHRINCS Signing Performance on Hardware Wallets

FoundationKen | 2026-12-18 19:48:36 UTC | #1

We previously reported that Passport Prime was able to sign an SLH-DSA signature in about 14.7s. That was with the first pass implementation with no work put into optimization.

Since then I spent some time optimizing our SHA-256 implementation, the FORS and WOTS+C code and the overall signing code paths.  Passport Prime can now sign an SLH-DSA signature in \~4.7s.

The improvements come mainly from reimplementing some critical functions in assembly language, loop unrolling, using ARM NEON instructions, as well as some hash caching.

I also added LEAN proofs for the new code, which all pass.

![image|400x500](upload://500lWIGHrpGf4YgUuK5oa6ujYqU.png)

I invite other hardware wallet devs to post their results here.  Happy to share more on the details of what we did to optimize for Passport Prime.

This code is all still preliminary and we may still be able to make it faster.

Results as text:

**SHRINCS-BIP signing benchmarks on Passport Prime**

We benchmarked post-quantum hash-based signatures on Passport Prime running KeyOS 1.5.0, using our optimized ARM NEON ×4 implementation.

**Key Generation**

|  | Depth 8 | Depth 10 |
|----|----|----|
| Available XMSS states | 256 | 1,024 |
| Random seed | 0.548 ms | 0.528 ms |
| XMSS tree | 447.6 ms | 1,787.7 ms |
| SLH-DSA top tree | 1,003.8 ms | 1,003.9 ms |
| **Total key generation** | **1,452.6 ms** | **2,792.8 ms** |
| Tree cache per key | 24,686 B | 49,262 B |

**XMSS — Stateful signing**

|  | Depth 8 | Depth 10 |
|----|----|----|
| Cached signing | 2.613 ms | 2.552 ms |
| Uncached signing | 447.8 ms | 1,789.1 ms |
| Cache speedup | 171.4× | 701.1× |
| Verification | 2.405 ms | 2.466 ms |
| Signature size | 660 B | 693 B |

**SLH-DSA — Stateless signing**

|  | Depth 8 | Depth 10 |
|----|----|----|
| Cached signing | 4,652.5 ms | 4,656.2 ms |
| Uncached signing | 5,603.5 ms | 5,600.6 ms |
| Cache speedup | 1.20× | 1.20× |
| Verification | 14.4 ms | 14.5 ms |
| Signature size | 5,777 B | 5,777 B |

**Key takeaways**

* Stateful signatures in approximately **2.6 milliseconds**.
* Stateless signatures in approximately **4.65 seconds**.
* Up to **701× faster XMSS signing** by caching the full public Merkle tree.
* Less than 50 KB of tree cache per key, even at depth 10.

All measurements were taken on physical Passport Prime hardware, averaging three runs per configuration. All 24 signatures verified successfully.

Cheers!

Reference Thread: https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158

-------------------------

