# Efficient post-quantum block compression algorithms

strahncryptography | 2026-12-31 19:22:14 UTC | #1

Our team here at Strahn has been working lately on efficient CPU algorithms to compress chain blocks at producer level (via only AVX2, on old Zen 1/2 architecture) so that it may be possible to reduce network load on Zcash and other chains. We recently worked on an algorithm we believe would be beneficial to Bitcoin.

We have developed an algorithm called Lightspeed based on our Loki+Binary proof system (potentially a draft BIP) which does not depend on lattices to compress SLH-DSA (FIPS 205 128s) and SHRINCS fallback signature witnesses via SNARKs, and our numbers so far are (**on a single Zen 2 Ryzen with no AVX-512, no GFNI hardware acceleration, no iGPU**): 

* Per-signature proving time (24 threads, 8 reserved for other tasks): 36ms (using chunk splitting), 41ms (one-go) (for larger proofs)

A block producer on a AVX2 home CPU with no GPU and 96 GB of standard RAM can use our algorithm to compress a block live such as (all of these are measured numbers), for SHRINCS fallback signatures: 

| Time | Number of valid inputs seen since previous chunk | Proving time spent | Done at | Chunk # |
|----|----|----|----|----|
| T+0 | 761 | Carried over from last block |  | 0 |
| T+28.2 | 1,024 | 32.1 seconds | T+60.3 | 1 |
| T+137.9 | 1,024 | 33.3 seconds | T+171.2 | 2 |
| T+247.6 | 1,024 | 35.0 seconds | T+282.6 | 3 |
| T+357.4 | 1,024 | 29.9 seconds | T+387.3 | 4 |
| T+467.1 | 1,024 | 33.1 seconds | T+500.2 | 5 |
| T+518.5 | 480 | 15.6 seconds | T+534.1 | 6 |

Then the block closes and a single decider runs for \~66 seconds to finalise the 1.77MB streaming proof at T+534 seconds, it is done by T+600 seconds, and publishes it to the network. Total RAM never exceeds 72 GB, leaving \~24 GB for other operations, and total prover wall time never exceeds 300 seconds either.

Thus, we prove that it is entirely feasible to run live SNARK-based block compression in a standard 10 minute epoch time **WITHOUT specialised hardware**, Threadrippers (notorious for being used in Succinct's Flock benchmark), or GPUs.

At the pace we describe, Lightspeed can sustain Bitcoin **at almost 6,300 transactions per block**, which translates to a **TPS of 10.5**! With a witness size of \~2 MB compressing all signatures, and the transactions themselves fitting in the other 2 MB, **it also lets Bitcoin keep its 4 MB virtual block size limit**.

Our proof system, Loki+Binary, its proofs for the streamed version verify in under 

As for signature resolution, our developers have come up with a manifest system: proofs declare a manifest of their public inputs as (pubkey, sighash) pairs, which are stored for 30-144 blocks in memory. Scripts call OP_CHECKATTACHMENT (or a similar opcode) checks with pubkey, which forces a single O(1) hash lookup for SHA256(pubkey || delimiter || sighash) in the attestation table in memory, **making sigops extremely cheap**. It also lets future soft forks swap what CHECKATTACHMENT means in the future, since it does accept a pubkey either way, such as in case of a major soundness break.

The 1.75 MB proof verifies in about 18-19ms on a home CPU with AVX2 for 5,600 signatures, making the average signature time 3-4 microseconds, well beating even Schnorr by a wide 10x margin, and beating SHRINCS itself by over 40x on the same AVX2 CPU.

The current proximity soundness is a target of 96-100 bits of hash-based proximity soundness on Binius64, with a formal 128-bit soundness version also being developed.

Is this something that may be of interest to Bitcoin? If so, we will continue development work on it, and will publish a draft BIP, and consider publishing the internal paper, full implementation and Lean proofs as well.

-------------------------

