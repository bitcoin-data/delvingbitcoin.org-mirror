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

liamjackson | 2026-12-23 13:19:21 UTC | #2

Going from 14.7s to 4.7s on the same device is a big jump, and the cache speedup figures for stateful XMSS are wild. I don't have a dev board to benchmark, but I'm curious how much of that NEON work carries over to other ARM chips. I came across [Trezor Safe 3 Solar Gold Review: Crypto Hardware Wallet with Secure Element](https://ratethepick.com/product/trezor-safe-3-crypto-hardware-wallet-solar-gold) while digging into wallet specs lately.

-------------------------

FoundationKen | 2026-12-23 20:28:45 UTC | #3

Hi Liam,

I think all the optimizations will carry over to another ARM-based device with NEON instructions.  For different ARM instructions sets, the assembly code would differ, but it should be trivial to have your AI port the assembly from one family to another.

We'll open source the final version, but if anyone is interested, I can share the WIP files too.

Ken

-------------------------

joaozinhom | 2026-12-25 19:35:44 UTC | #4

Is the repo for this optimized implementation public? I would love to take a look at how you structured it.
I am currently working on a SHRINCS experiment on Krux (K210) as well. It is still in progress, and I plan to share my results here soon.
I have some questions about the design choices:
Caching the full public Merkle tree seems like a good idea for small trees (like depth 8 to 10, under 50 KB per key), since it holds no secret material and avoids recomputing the auth path. Are you keeping it only in RAM and rebuilding it when needed, or persisting it across reboots? Also, how do you see this working if a wallet has to manage many keys or larger trees?
What is your approach for managing and maintaining the stateful leaf counter over time in your implementation? Specifically, how would you handle backups or multiple devices: do you see a way for other devices to share state and keep signing statefully, or would only the original device sign statefully while any restored or secondary device falls back to stateless-only?

-------------------------

FoundationKen | 2026-12-27 19:37:54 UTC | #5

Hi, I am caching it persistently in flash storage (Passport has 64GB of total flash).  Because of the available space, multiple keys and larger trees are no issue for this device to store the caches.

For managing state, we have a Magic Backup system that allows each app to save state to a specific folder in its private storage space and have that metadata encrypted and backed up to the cloud so that if you later restore it, the state will be restored.  This goes through our QuantumLink Bluetooth connection to your mobile device and to the Foundation servers.

We haven't implemented this to full product level yet, of course, since all of these algos still proposals, but we will need to handle the possibility that a user restores a backup after making a new transaction, but before that new index metadata has been backed up.  A couple of ways to handle this:

* On restore, always assume that the next n indexes are tainted and increment the index by n
* Ignore the XMSS spend path on restore and require signing with SLH-DSA and suggest rotating to a new key so the user can go back to cheaper XMSS signatures.

Multiple devices are really the biggest concern, and there is no bulletproof solution that I can see except forcing SLH-DSA on restore.  Even then, a user can just install the same seed on another wallet and accidentally reuse an index.  There is going to have to be education.

I can put the repo up shortly to share the code.  It is preliminary, and mostly AI-generated just to see what was possible, but should give you the gist.

We will reimplement once proposals are finalized.

Ken

-------------------------

FoundationKen | 2026-12-31 18:38:33 UTC | #6

The repo is up: https://github.com/Foundation-Devices/shrincs-signer (MIT). It has the ARM NEON code, the raw device timings and the Lean proofs, with the limits of the proofs noted.

The \~4.65 s SLH-DSA figure is the default build.

It's a preliminary benchmark, not a production signer. @joaozinhom, I'd like to compare numbers when your Krux results are ready.

-------------------------

