# What is the shape of Bitcoin's full PQ migration?

show1225 | 2026-12-31 09:44:05 UTC | #1

It looks like that Waystone is finally reaching rough consensus after [adding the option to use standalone secp256k1](https://delvingbitcoin.org/t/waystone-updates/4108).
As the name implies, though, Waystone is just a stop gap. We still need a path to full PQ migration.

Taking into account [the latest NIST recommendation](https://csrc.nist.gov/projects/crypto-transitions), quantum computing roadmaps and accelerating AI progress, we may want to ship a full PQ migration solution by the end of 2028.

Recent discussions have made it clearer that SHRINCS stateful signature would be too difficult to handle (for now) but we want a cheap way to spend coins. Thus, we need a PQ scaling solution to make full PQ migration possible.
PQ scaling options I am aware of right now are:

1. ZK / STARK aggregation of PQ signatures
2. Better stateful PQ signature handling through wallet maturity or safer state management designs
3. Further optimization of SHRINCS
4. Steeper witness discount for PQ signatures
5. [CIGAR (Cross-Input Grouped Authentication Reuse / Scoped Authorization Delegation)](https://groups.google.com/g/bitcoindev/c/56J0xa4Ly20)
6. Layer-2 offloading

Which of these (or what combination) do you see as the most plausible path forward? Or do we need completely different ideas? I'd be interested in hearing current opinions of community members, albeit recognizing that more data & implementation challenges will become visible as we move forward with Waystone migration.

-------------------------

panicfarm | 2026-12-31 09:35:54 UTC | #2

It's been sitting unanswered for 6 hours, while two contradictory things happened today:

1. Waystone was modified to include standalone secp256k1 leaves.
2. [NIST declared](https://csrc.nist.gov/projects/crypto-transitions) 256-bit curves deprecated effective immediately and disallowed one year from now (*"[NIST recommends migrating off these curves now](https://csrc.nist.gov/projects/crypto-transitions#:~:text=NIST%20recommends%20migrating%20off%20these%20curves%20now.)"*).

-------------------------

